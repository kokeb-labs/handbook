# Layers

The Kokeb Labs stack, what each layer promises to the one above, what it may depend on, which includes are allowed,
and what each hop costs on a real-time path. The per-layer pages give the detail; this page is the contract between
them.

## The stack

```text
 layer                  where                                 namespace
 ─────────────────────  ────────────────────────────────────  ────────────────
 Product application    product repository                    <name>::app
 Product HAL            hal-<name>; firmware/boards/<board>/  <name>, API in
                        creates the ports and handlers        <name>::hal
 Shared domain library  lib-<domain> (optional)               kb::<domain>
 kb-core runtime        components/lib/runtime                kb::runtime
 kb-core handlers       components/lib/handlers               kb::handlers
 kb-core interfaces     components/lib/interfaces (concepts)  kb::iface
 kb-core rtos, dma      components/lib/rtos, dma              kb::rtos, kb::dma
 kb-core utils          components/lib/utils                  kb, kb::utils
 Chip drivers           driver-<chip>, in components/drivers/ <chip>

 MCU ports (components/ports/<mcu>/, later port-<family>) implement the interfaces
 contracts over one SDK; the HAL's firmware/boards/<board>/ instantiates them.
```

Dependencies point down only. A layer MUST NOT include, link or call anything above it, and the repository graph
MUST stay acyclic: product → HAL → shared libraries → kb-core → drivers; a port depends on kb-core's installed
contracts only.

Inside kb-core the direction is fixed: `utils` ← `rtos` ← `interfaces` ← `handlers` ← `runtime`, with `dma` on
`utils`. Each part is its own CMake target (`kb::utils`, `kb::rtos`, `kb::dma`, `kb::interfaces`, `kb::handlers`,
`kb::runtime`), so a wrong include fails to build ([library.md](library.md#kb-core)).

Drivers depend on nothing in kb-core. They meet kb-core in a handler binding, whose port satisfies the driver's port
concept over a `kb::iface` contract.

## What each layer promises and depends on

| Layer | Promises to the layer above | Depends on | Page |
| --- | --- | --- | --- |
| Chip driver | The chip's full feature set as typed calls returning `Result<T>`; no I/O before `EnsureInitialized()`; no heap, no platform code | The target library subset of the C++ standard library ([ADR-0017](../adr/0017-target-library-subset.md)) and its own port | [driver.md](driver.md) |
| utils | `kb::Status`, `kb::Result<T>`, time types, the application vocabulary (`Reading`, `Outcome`, `Presence`) | The C++ standard library | [library.md](library.md) |
| rtos | The only mutex, sleep, thread, queue, event and timer types; the same API on every backend | utils; the selected RTOS, only in its boundary files | [library.md](library.md) |
| interfaces | Contracts as concepts (`I2cBus`, `SpiDevice`, `GpioOutput`, `MonotonicClock`, `LogSink`, ...), `*Ref` for run-time choice, the host port | utils, rtos | [library.md](library.md) |
| MCU port | Types that satisfy the contracts on one SDK, proved by `static_assert` | kb-core's installed headers; the SDK in its boundary files | [library.md](library.md#mcu-ports) |
| Handler | A single-threaded core per chip behind an owner or guarded facade; typed operations returning `kb::Result<T>`; start plan; health | Drivers, interfaces, rtos, utils | [handler.md](handler.md) |
| Runtime | Part table, start runner, presence, cells, rings, safe stop, authority | handlers and below | [hal.md](hal.md) |
| Product HAL | A mission API of concepts and observations; one owner per bus and manager; presence per part; two-stage safe stop | kb-core, `lib-<domain>`, its ports | [hal.md](hal.md) |
| Product | The board's behaviour: modes, laws, protocols, faults | The HAL's `api/` target, utils, rtos | [product.md](product.md) |

## Three kinds of "specific"

Code is specific to a chip, to an MCU, or to a product. Each kind has one place
([ADR-0014](../adr/0014-three-kinds-of-specific.md)):

| Kind | Example | Where it lives | Rule |
| --- | --- | --- | --- |
| Chip-specific | The register map and start-up of a fictional ZP100 pressure sensor | Its driver and its handler binding | Fine there. Nothing else knows the chip's registers. |
| MCU-specific | ESP-IDF I2C master calls, the STM32 HAL, the ESP32 RMT | The MCU port's boundary files; a HAL's `firmware/boards/<board>/`; a product's `firmware/images/` | The build selects the port; no file outside those tests a platform macro. |
| Product-specific | A board's pins, a product's fault codes, its limits, which channels it uses | The HAL, its board tree, or the product | Never in kb-core, a driver or a `lib-<domain>`. A product need becomes a generic extension point there. |

### MCU-specific code

- `KB_MCU=HOST|ESP32|STM32` selects the MCU gate and the default RTOS. kb-core compiles no MCU source and produces
  no platform macro: the build picks folders, code does not pick itself.
- A port is its own CMake project that uses kb-core only through the installed package, with its own boundary
  files and deviations. It proves each contract with `static_assert(kb::iface::I2cBus<Port>)` beside the type.
- A driver that needs one MCU's peripheral (WS2812 timing on the ESP32 RMT) is a row in kb-core's MCU gate table.
  Enabling it for another MCU stops CMake at configure time.
- Differences between variants of one family use the vendor's capability macros, only inside that port.

### Product-specific code

Product needs reach kb-core, drivers and shared libraries only as generic extension points:

| Instead of | Use |
| --- | --- |
| `#ifdef MY_PRODUCT` around a channel or a feature | A mask in the driver or handler `Config` (`channel_mask`, `features`) |
| A hard-coded table of motor or sensor profiles | A table the HAL passes in (`std::span<const Profile>`) |
| A product's own transport or storage in core | A contract (concept) in `kb::iface` that the port or HAL satisfies |
| A product's log format in core | A `LogSink` the HAL provides |

For any change to kb-core, a driver or a `lib-<domain>`, ask: **could a second, made-up product with a different
board use it without editing core?** If not, it belongs in that product's HAL or repository, or it needs a generic
extension point first.

## Includes

| Code in | MAY include | MUST NOT include |
| --- | --- | --- |
| Driver (`inc/`, `src/`) | the target library subset; its own headers | anything from kb-core or another Kokeb Labs repository; any SDK or RTOS header |
| kb-core `utils` | standard headers; other `kb/utils/` headers | any other part; any RTOS or SDK header |
| kb-core `rtos` | standard headers; `kb/utils/`; the selected RTOS, only in its boundary files | interfaces, handlers, runtime |
| kb-core `interfaces` | `kb/utils/`, `kb/rtos/` | handlers, runtime; any SDK header; anything from `components/ports/` |
| kb-core `handlers` | its driver's headers; `kb/interfaces/`, `kb/rtos/`, `kb/utils/` | runtime; any SDK or RTOS header; any port |
| kb-core `runtime` | `kb/handlers/` and the parts below | any SDK or RTOS header; any port; HAL headers |
| MCU port | kb-core's installed `kb/<part>/` headers; its SDK in its boundary files | kb-core sources or private headers |
| `lib-<domain>` | kb-core headers | any HAL or product header; any SDK header |
| HAL outside `firmware/boards/` | kb-core parts, `lib-<domain>`, the generated `kb_dt_<domain>.hpp` | SDK and RTOS headers; port headers |
| HAL `firmware/boards/<board>/` | everything above plus its ports and SDK | another board's files; product headers |
| Product outside `firmware/images/` | the HAL's `firmware/api/` headers, `kb/utils/`, `kb/rtos/` | `kb/interfaces/`, `kb/handlers/`, `kb/runtime/`; drivers; ports; SDK or raw RTOS |
| Product `firmware/images/` | the SDK, for start-up, partitions, OTA and the console | handlers, drivers, managers |

Tests and `examples/` may include whatever they exercise; the rules apply to library code.

### How the rules are enforced

- **Drivers**: the host test build compiles every header with `-fno-exceptions -fno-rtti` and no platform include
  paths.
- **kb-core**: CMake visibility (backends and parts linked PRIVATE where the table says so), the include and
  dependency checker (`tools/include_checker/`), the poison build (an `#if` on a platform macro fails) and a symbol
  lint on linked objects.
- **HALs and products**: the same include checker with the HAL's own zone file, run over the HAL and the product.
- **Everyone**: reviewers check the tables above; a new exception is a change to this page.

## Hot paths

Drivers bind to their port at compile time (CRTP, [ADR-0003](../adr/0003-crtp-ports.md)). The layers above keep that
property on every real-time path ([ADR-0022](../adr/0022-product-hals-on-kb-core.md)). What each hop costs:

| Hop | Mechanism | Cost per call | Inlines |
| --- | --- | --- | --- |
| application → manager, same context | direct call, templated on the API concept | none | yes |
| application → manager through a `*Ref` | function pointer from a constant table and a context pointer | one indirect call; blocks inlining | no |
| read another context's data | snapshot cell or handler `Latest()` | a copy of the struct (retried if torn) | yes |
| intent to another context | snapshot cell publish | a copy; latency up to the receiver's period | yes |
| exactly-once command | request ring post, completion later | a copy; latency at least one owner step | yes, never on a hot path |
| manager → handler, owner context | owner pass (`OwnerHeld`), constant `Op` | none; the `switch` folds | yes |
| manager → handler through `Guarded` | handler mutex then bus mutex, bounded | two RTOS calls; priority inversion risk | no |
| caller → handler through `OwnerAccess::Request` | queue post, wait for the owner | a context switch and up to one owner period | no |
| handler → driver → port | CRTP on the concrete port type | none down to the SDK call | yes |
| driver → port through a `*Ref` port | function pointer per hook | one indirect call per hook | no |

The bus transfer itself dominates (microseconds for an SPI frame, milliseconds for a UART exchange). The hops that
matter are the ones that wait (mutexes, queues) and the ones that block inlining. Rules:

- Inside an owner context the control loop, manager, handler, driver and port MUST be templates on concepts,
  instantiated with concrete types by the HAL's composition.
- Type-erased `*Ref` values MUST NOT sit inside a real-time step or under a per-transfer hook when the type is
  known at build time. They are for cold boundaries: an application built without the concrete type, or a choice
  made once at start-up.
- No mutex and no queue on a real-time path. `Guarded` is for slow devices shared by several threads.
- Crossing a context costs a copy and a period. Cells carry small plain structs; a loop that writes an actuator
  every step runs in that actuator's owner context.
- No virtual functions and no function pointers on a chip-touching or real-time path; kb-core has none at all.
  Above the real-time path (application logic, a HAL's application side, tools) a class hierarchy is allowed where
  it is the clearest design, on the conditions of [ADR-0024](../adr/0024-virtual-functions-by-layer.md)
  (KB-ARCH-050): never called from a real-time step, an interrupt or the safe stop, never in shared memory, never on
  the heap, and only in folders listed in `.kokeb/handbook.yml`.

## Layer skips are defects

Code that reaches past the layer below it is a defect even when it works, because the skipped layer's ownership,
start-up or error mapping no longer applies. Fix it by adding the missing call to the layer that was skipped. A
layer is never skipped for speed: the owner path is already as fast as a direct call. Typical cases:

- A manager calling a driver directly, or a handler of a bus it does not own.
- An application including a handler, a port or a generated board header instead of the HAL's `firmware/api/`.
- A second thread calling a manager's mutator instead of posting to its owner.
