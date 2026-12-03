# Handler contract

What every handler in kb-core provides. A handler binds one platform-free driver to one device on a bus, one
configuration and one health record, and gives the HAL a typed API that returns `kb::Result`. It is the only object
a HAL manager uses for that chip. Decisions: [ADR-0023](../adr/0023-standard-follows-kb-core.md), kb-core ADR-0006,
ADR-0009 and ADR-0010; detail in kb-core's `docs/design/handlers.md`.

## Files and names

```text
kb-core/components/lib/handlers/
├── inc/kb/handlers/common/          HandlerCore, the facades, BusDomain, hook bases, seqlock, health, read-back
├── inc/kb/handlers/bindings/<name>.hpp   one binding per driver, namespace kb::handlers::<name>
└── tests/                           core, facade, thread and compile-fail tests
kb-core/tests/integration/<name>/    the binding against the driver's own chip model
kb-core/docs/handlers/<name>.md      the handler page
```

- `<name>` is the driver's `driver.yml` name (`pcal9555`, `tmc9660`). One header holds the whole binding.
- A handler compiles only when its switch is on: `KB_ENABLE_<DRIVER>` (names in `cmake/kb_drivers.cmake`). Its
  driver is a submodule in `components/drivers/driver-<chip>/`, pinned to a release or rc tag.
- Adding a handler adds one binding header, one test folder and one page; nothing in `common/` changes. A change to
  `common/` is a change to every handler and is reviewed as one.

## What a binding holds

| Item | What it is |
| --- | --- |
| `ToStatus(::<chip>::Error)` | The one mapping of every driver error to `kb::Status` ([errors.md](errors.md#driver-error-to-kbstatus)) |
| `Port<Bus>` | Satisfies the driver's port concept over a `kb::iface` contract, through the CRTP hook base for its bus (`I2cHooks`, `SpiHooks`, `UartHooks`, `AdcHooks`, `GpioHooks`) |
| `Config` | The driver's `Config`, the `HandlerConfig` (health thresholds, recovery, polling), deadlines, address |
| `Snapshot` | What the periodic read publishes (plain data) |
| `Op`, `Command`, `Reply` | The typed operations: an `Op` enumerator per driver feature, its arguments, its result |
| `Handler<Bus>` | Derives from `HandlerCore<Handler, Driver, Snapshot, Command, Reply>`; declares `kStartupPlan`, `kRequiresOwner`, `kBus`; implements the binding hooks (`EmplaceDriver`, `RunStage`, `Measure`, `Run`, `StopDriver`, ...) |
| App calls | Free functions templated on the access (`WriteOutputs(Access& io, ..., timeout)`) that work through either facade |

## Rules

### Construction and lifecycle

- The constructor stores references and configuration, does no I/O, touches no RTOS object and cannot fail, so a
  handler can be a static object.
- The driver lives in place (`std::optional<Driver>`), emplaced by the start-up plan and destroyed on a failed
  start or `Deinitialize()`. No `new`, `make_unique` or `shared_ptr`.
- `EnsureInitialized()` is the one start ([ADR-0021](../adr/0021-one-start-up-entry-point.md)). It runs the
  binding's `constexpr` `kStartupPlan` (stages `Power`, `HostReset`, `Boot`, `Link`, `Identify`, `Secure`,
  `Configure`, `Verify`, each listed once and in that order). On a failure it records a `StartupReport`, destroys
  the driver, and the next start begins at the first stage.
- `StartStep(now)` runs at most one step of the plan, so an owner task never blocks on a start-up.
- Reads and writes never start or restart the chip: before a start has succeeded they return `NotReady` and send
  nothing.
- Health is a `HealthRecord` (`Unknown`, `Starting`, `Ready`, `Degraded`, `Faulted`, `Recovering`), read
  lock-free. Failures in a row past the fault threshold, or a fatal driver error, make it `Faulted`; recovery is
  `Recover()` and the plan again.

### Access

- The core is single-threaded and holds no lock. Every mutating call takes a `ServiceKey`, which only the facades
  and the owner's service pass can make, so code that reaches a core another way does not compile.
- Each bus declares its thread model in its type: `BusDomain<Bus, ThreadModel::Owner>` or
  `BusDomain<Bus, ThreadModel::Guarded>`. A facade that does not match its bus does not compile.
- **Owner** (`OwnerAccess<H>`, the default for real-time buses): one thread owns the bus and calls `Service(now)`
  every step; other threads read `Latest()` and `Health()` lock-free and post `Request()`s the owner completes.
  The owner itself calls its handlers inline through `Held(hold)` (`OwnerHeld`), with no lock and no queue.
- **Guarded** (`Guarded<H>`, slow devices shared by several threads): every call takes the handler mutex, then the
  bus mutex, both with a bounded `TryLockFor`; a call that cannot get both in time returns `Timeout` and sends
  nothing. A chip with `kRequiresOwner = true` cannot be guarded.
- The two facades expose the same caller API (`EnsureStarted`, `Request`, `Sample`, `Latest`, `Health`,
  `Startup`, `RequestRecovery`, `Stop`), so a bus can change model without its callers changing.
- No lock is held across another handler or a user callback. Interrupts never call a handler; they set a flag or
  notify the owner.
- There is no `GetDriver()`, no driver pointer and no `VisitDriver()`. A driver feature the binding does not offer
  becomes a new `Op` in the binding (a kb-core PR); a HAL never reaches past the handler.

### Errors

- Every call returns `kb::Result<T>` or `kb::Result<void>`; the driver's error goes in `Detail()`
  ([errors.md](errors.md)).
- `ToStatus()` lists every driver enumerator and ends with `default: break;` (MISRA C++ Rule 9.4.2,
  [KB-CPP-053](../rules/cpp.md#kb-cpp-053)); `-Wswitch-enum` still flags a new driver value.
- A handler never returns a driver result type, an SDK error type or a bare `bool` from a call that can fail.

### Safe stop helpers

- A binding whose chip drives an actuator offers its stop sequence and a read-back with proof read in the same
  transaction (`kb::handlers::ReadBackProof`: identity, status bits, enable bit or a measurement). A read-back
  without proof is never "off" ([hal.md](hal.md#safe-stop)).
- The handler page has a "Safe stop" section that says which proof the chip gives.

### Platform and product independence

- Handlers include only the driver, `kb/interfaces/`, `kb/rtos/`, `kb/utils/` and `kb/handlers/common/`. No MCU,
  RTOS or board knowledge, no `#if` on a platform macro, no virtual functions.
- Board and product values (addresses, deadlines, channel masks, profile tables) arrive in `Config`.
- A driver is never changed to suit a handler; the binding adapts.

## Hot path

On an owner bus the path manager → handler → driver → port has no lock, no queue and no indirect call: the facade,
core, driver and port are templates on concrete types, and the `switch` on a constant `Op` folds away. `Guarded`
costs two bounded mutex calls per operation and `Request()` from another thread costs a queue round trip and up
to one owner period; neither belongs on a real-time path ([layers.md](layers.md#hot-paths)).

## Tests

- Core and facades: unit tests with `KB_RTOS=NONE`, thread tests on the host backend, compile-fail tests for a
  missing key, a mismatched facade and a guarded `kRequiresOwner` chip.
- Each binding: an integration test in `tests/integration/<name>/` over the driver's chip model: no I/O in the
  constructor, a failed start retried from the first stage, every bus failure mapped, `NotReady` before start, the
  health thresholds, and the stop read-back without proof reported as unconfirmed.
