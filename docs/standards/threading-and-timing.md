# Threading and timing

One owner per bus and per manager, one clock, one way to wait, and one tick rate everywhere. Decisions:
[ADR-0006](../adr/0006-freertos-1khz-tick.md) (tick), [ADR-0022](../adr/0022-product-hals-on-kb-core.md) (owner
contexts), [ADR-0023](../adr/0023-standard-follows-kb-core.md) (the `kb::rtos` API).

## Who may call the RTOS

| Code | RTOS access |
| --- | --- |
| Drivers | None. Drivers do not lock, sleep or create threads; they wait only through the port's delay hooks. |
| kb-core `utils`, `dma`, `interfaces` contracts | None directly; `interfaces` MAY use `kb::rtos` types. |
| kb-core `rtos` | The only code that touches a scheduler, and only in the selected backend's boundary files (`backends/freertos/`, `backends/threadx/`, `backends/none/`; the host backend in `components/ports/host/`). |
| Handlers, runtime, HALs, products | `kb::rtos` only. |
| A port's boundary files, a HAL's `firmware/boards/<board>/`, a product's `firmware/images/` | MAY use the SDK and the RTOS directly for start-up and family-specific work. |

Raw `xTaskCreate`, `xSemaphoreTake`, `vTaskDelay`, `tx_thread_sleep`, `std::mutex` or `std::thread` anywhere else
is a defect.

`KB_RTOS=NONE|HOST|FREERTOS|THREADX` selects one backend; no platform macro is produced and code above `kb::rtos`
works on all of them.

## Owner contexts

- A thread that owns a bus or a manager is its owner context: the only caller of the handlers on that bus
  (`OwnerAccess`, [handler.md](handler.md#access)) and of the manager's mutators ([hal.md](hal.md#ownership)).
  Owner code needs no lock; a lock in owner code is a defect.
- State crosses threads only through kb-core channels: a handler's `Latest()` snapshot, a `kb::runtime` snapshot
  cell (latest value, one writer), a request ring (exactly once, one producer and one consumer) or the safe line.
  In one image a cell is a static object; between images it sits in a declared non-cacheable shared region that is
  checked at start.
- A cell holds plain words: no pointers, no `std::atomic` members, no 64-bit atomics. A reader copies it and never
  writes it.
- Real-time contexts do at most one bus transaction per bus per step. Slow work runs in a lower-priority owner
  context of its own bus, never as a second writer of a real-time manager.
- The safety context of a domain owns no bus and never waits on a bus, a mutex or a queue. It runs above every
  real-time context.
- Interrupts never call managers or handlers; they set a flag, write a cell or notify a thread. A stage-1 stop cut
  is the one action an interrupt may take on an output.
- No flash write while any actuator of the image is energised (on SMP parts a flash write stalls both cores).

## Locks

| Need | Use | Why |
| --- | --- | --- |
| A slow device shared by several threads | `kb::handlers::Guarded<H>` (handler mutex, then bus mutex, bounded) | One locking story per bus, visible in its type |
| Other shared state in a HAL or product | `kb::rtos::Mutex` with `LockGuard`, or `TryLockFor` with a bound | Bounded waits; priority inheritance from the backend |
| A few words shared with an interrupt or the other core | `kb::rtos::CriticalSection{lock}` over a `kb::rtos::SpinLock` in the shared object | Only sections on the same lock wait; the global `CriticalSection{}` makes every section contend |

- Locks are held for one call. No lock is held across a sleep, a callback into other code, or a call into another
  handler.
- Lock order: handler, then bus. A manager calls handlers without holding a lock of its own.
- New code SHOULD NOT use `RecursiveMutex`: it hides lock-order defects (kb-core ADR-0009).
- Nothing blocks, sleeps or calls kb-core inside a `CriticalSection`; it covers a few instructions.

## One clock

- The time source is `kb::rtos::Now()`, a `kb::Instant` of the 64-bit monotonic microsecond clock. Durations are
  `kb::Microseconds` and `kb::Milliseconds`, distinct types; conversions round in the safe direction
  (`ToMillisecondsCeil`).
- `esp_timer_get_time()`, `xTaskGetTickCount()`, `HAL_GetTick()` and `std::chrono::steady_clock` are not used
  outside the port and the rtos backends.
- A value crossing domains carries its sequence; readers age it on their own clock, never by comparing another
  domain's timestamp with their own.
- Deadlines compare 64-bit instants; there is no wrap to handle within the product's life.

## Waiting

A wait lasts **at least** the time asked, never less.

| Wait | Call | Behaviour |
| --- | --- | --- |
| 1 ms and longer | `kb::rtos::SleepFor(kb::Milliseconds{n})` | Blocks the thread. Converts to ticks rounding up, then adds one tick; at 1 kHz a 1 ms sleep waits 1 to 2 ms |
| Under 1 ms | the `BusyWait` contract, through the hook bases | Spins on the clock; no RTOS call |
| In a driver | the port's `DelayUs()` / `DelayMs()` hooks | The handler's hook base splits them: spin below 1 ms, `SleepFor` from 1 ms |
| A fixed rate | `kb::rtos::Periodic::Wait(period)` or a `Thread` with `ThreadConfig::period` | Wakes on a grid with no drift; an overrun is counted, not hidden |

- A spin longer than 100 µs SHOULD be avoided in threads above idle priority; restructure as a poll with a
  millisecond sleep.
- No code tests `ESP_PLATFORM` or an MCU macro to choose a wait; the backend and the port do.

## The 1 kHz tick

Every FreeRTOS project runs at 1000 Hz: products, HALs, kb-core examples and every driver's `examples/esp32`.
ESP-IDF's default of 100 Hz turns a 1 ms wait into 10 to 20 ms.

- Set `CONFIG_FREERTOS_HZ=1000` in `sdkconfig.defaults`. A generated `sdkconfig` is never committed
  ([ADR-0018](../adr/0018-sdkconfig.md)): a project that still has one deletes it and moves its settings into the
  defaults files, because a committed `sdkconfig` overrides them.
- Convert milliseconds only through `kb::rtos` (or `pdMS_TO_TICKS()` inside the backend). Never pass a raw tick
  count that assumes a rate.
- CI SHOULD fail a build whose effective `CONFIG_FREERTOS_HZ` is not 1000.
- ThreadX builds SHOULD use a 1 kHz kernel tick as well.

## Threads

- Threads are `kb::rtos::Thread<Derived, StackBytes>` (CRTP, static stack): the derived class supplies `Setup`,
  `Step` and `Cleanup`; the base runs the loop, the period, stop handling, statistics and the liveness beat.
- Threads are created by a HAL's composition or by the product, never by a handler or a driver.
- Priority, period and core are fields of `ThreadConfig`, set from one table per image (the HAL's context table,
  from board facts). `ThreadConfig::core` pins a thread where the backend supports it (`-1`: no affinity).
- On SMP parts, an interrupt is installed from its owning thread so it lands on that core. Shared code does not
  assume a core count.
