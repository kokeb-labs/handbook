# Library contract

What the libraries between the drivers and the HALs provide: kb-core's parts, the MCU ports, the shared domain
libraries, and other standalone libraries. Decisions: [ADR-0013](../adr/0013-kb-core-monorepo.md),
[ADR-0022](../adr/0022-product-hals-on-kb-core.md), [ADR-0023](../adr/0023-standard-follows-kb-core.md); kb-core's
own records (ADR-0001, ADR-0006, ADR-0007, ADR-0014) hold the detail.

## kb-core

```text
kb-core/
├── components/
│   ├── lib/                one folder per part: utils, rtos, dma, interfaces, handlers (runtime: ADR-0037)
│   ├── ports/              esp32 (own CMake project, moves to port-esp32), host (the std::thread RTOS backend)
│   └── drivers/            driver submodules pinned to release or rc tags, and drivers.lock.yml
├── catalog/                compat.yml (generated) and the JSON schemas
├── dts/                    generic devicetree bindings with the kb, prefix
├── cmake/                  kb_build_settings.cmake (options), kb_drivers.cmake (driver list), MCU gates
├── tests/, tools/, docs/, examples/, configurator/, third_party/, deviations/, _config/
└── README.md, AGENTS.md, CHANGELOG.md, LICENSE, CMakeLists.txt, .gitignore, .gitmodules
```

Paths are decided once in kb-core's `tools/layout/paths.yml`; CMake and the tools read it.

### Parts

| Part | Target | Include root | Namespace | Depends on | Who may use it |
| --- | --- | --- | --- | --- | --- |
| `utils` | `kb::utils` | `kb/utils/` | `kb`, `kb::utils` | the C++ standard library | everyone |
| `rtos` | `kb::rtos` | `kb/rtos/` | `kb::rtos` | utils; one backend | everyone |
| `dma` | `kb::dma` | `kb/dma/` | `kb::dma` | utils | HALs, handlers, ports |
| `interfaces` | `kb::interfaces` | `kb/interfaces/` | `kb::iface` | utils, rtos | HALs, handlers, ports |
| `handlers` | `kb::handlers` | `kb/handlers/` | `kb::handlers` | interfaces and below; enabled drivers | HALs |
| `runtime` | `kb::runtime` | `kb/runtime/` | `kb::runtime` | handlers and below | HALs (kb-core ADR-0037) |

Rules for every part:

- One target and one include root per part; every public header is `#include "kb/<root>/<file>.hpp"`. Two parts
  MUST NOT ship headers that resolve to the same path.
- One version for all of kb-core; each part is also installable on its own (`find_package(kb COMPONENTS ...)`).
- `KB_PARTS` selects the parts a consumer builds; their dependencies are added. A project that needs only
  `kb::utils` gets nothing else.
- Platform-free: no SDK or RTOS header outside the boundary files listed in `deviations/boundary-files.yml`, and no
  `#if` on a platform macro anywhere.
- No virtual functions (kb-core and shared libraries sit below the real-time line,
  [ADR-0024](../adr/0024-virtual-functions-by-layer.md)). Contracts are concepts; a base class exists only where
  shared behaviour needs it, and each is a row of kb-core ADR-0006's register (the CRTP hook bases,
  `kb::rtos::Thread`, `HandlerCore`).
- No macros that leak (`MIN`, `MAX`, `ARRAY_SIZE`); public macros carry `KB_`.
- No heap, no exceptions, no RTTI. Host tests on gcc and clang; compiled doc snippets.

### utils

`kb::Status`, `kb::Result<T>` ([errors.md](errors.md)), the time types (`kb::Instant`, `kb::Microseconds`,
`kb::Milliseconds`), fixed-capacity containers and helpers (`static_vector`, `ring_buffer`, `fixed_string`,
`crc`, `endian`), and, with the runtime (kb-core ADR-0037), the vocabulary an application sees from its HAL
(`Reading`, `Outcome`, `Completion`, `Presence`, `PartSet`). No RTOS, no SDK, no global mutable state.

### rtos

The only scheduler access ([threading-and-timing.md](threading-and-timing.md)): `Mutex`, `RecursiveMutex`,
`LockGuard`, `Semaphore`, `EventFlags`, `Queue<T, N>`, `Timer`, `Thread<Derived, StackBytes>`, `CriticalSection`
with `SpinLock`, `Now()`, `SleepFor()`, `Periodic`. One backend per build (`KB_RTOS=NONE|HOST|FREERTOS|THREADX`);
static allocation only; the public API is the same on all of them.

### interfaces

The contracts of buses, pins, clocks and logs as C++20 concepts in `kb::iface` (`I2cBus`, `SpiDevice`, `UartPort`,
`GpioOutput`, `GpioInput`, `AdcChannel`, `CanBus`, `PwmOutput`, `MonotonicClock`, `BusyWait`, `LogSink`, ...), the
vocabulary types they use, type-erased `*Ref` values where a HAL needs a run-time choice, and the host test port
with fault injection (`kb::interfaces_host`).

- A `*Ref` is added for a contract only when a HAL needs one; it is the one recorded library deviation (MISRA Rule
  8.2.6, DEV-KBC-004) and costs one indirect call per operation ([layers.md](layers.md#hot-paths)).
- A contract that only one MCU family can satisfy (the ESP32 RMT) is still a concept; the drivers that need it are
  rows in the MCU gate table.

### handlers and runtime

One binding per driver over `HandlerCore` ([handler.md](handler.md)), and the product-HAL runtime
([hal.md](hal.md)).

## MCU ports

A port implements kb-core's contracts over one vendor SDK (kb-core ADR-0007, ADR-0008).

- It lives in `components/ports/<mcu>/` until the contracts are stable, then in its own repository
  `port-<family>` in `kokeb-labs-drivers`; new families start in their own repository.
- It is its own CMake project, uses kb-core only through the installed package, and has its own boundary files,
  deviations (`DEV-KBP-<MCU>-NNN`), SOUP rows, examples and CI.
- Code names: namespace `kb::port::<family>`, target `kb::port_<family>`, include root `kb/port/<family>/`.
- Every type proves its contract with `static_assert` beside its definition.
- Adding a family adds a port and one row to kb-core's supported-MCU list; no kb-core source changes.

## Shared domain libraries

Product-agnostic domain code that two HALs share (a valve bank, a pressure stream, an axis) lives in a `lib-<domain>`
repository ([ADR-0022](../adr/0022-product-hals-on-kb-core.md)).

| Home | What goes there | Test |
| --- | --- | --- |
| kb-core, by a kb-core ADR | mechanism with no domain meaning | Would a robot arm, a pump and a sensor hub all use it unchanged? |
| `lib-<domain>` | domain code used by two or more HALs: managers as templates, domain laws, host models | Does it name a domain (valves, pressure, axes) but no product, board or context? |
| the HAL | product and board meaning: part tables, compositions, roles, chosen laws, bindings | Does it name a board, a product role or a context? |

- Created only when a second HAL needs the code (extract on the second use), with a short record in the library
  naming both users.
- Depends on kb-core only, never on a HAL. Ships concepts, templates over handler concepts and host models; never
  a base class a HAL must inherit.
- Own CI, versioning (rc tags) and a pin in each HAL; private in `kokeb-labs` until a product ships.

## Other standalone libraries

A library that is not part of kb-core and not domain code (a utility used outside the stack) lives in its own
repository, is created from `kokeb-labs/driver-template` (`python3 tools/setup.py --kind library`), and follows the
driver root layout ([driver.md](driver.md#repository-layout), [ADR-0011](../adr/0011-repository-root-layout.md)): tool
configuration in `_config/`, one root `CMakeLists.txt`, platform code only in `examples/<platform>/`, and an
`examples/host/` program built and run by the host tests. It is versioned and released like a driver, with one
target and one include root.

## kb-core build

| Option | Values | Effect |
| --- | --- | --- |
| `KB_MCU` | `HOST` (default off target), `ESP32` (default under ESP-IDF), `STM32` (planned) | Selects the MCU gate and the default RTOS; compiles no MCU source |
| `KB_RTOS` | `NONE`, `HOST`, `FREERTOS`, `THREADX` | Compiles that backend only |
| `KB_PARTS` | any of `utils;rtos;dma;interfaces;handlers` | Builds those parts and their dependencies |
| `KB_ENABLE_<DRIVER>` | `ON`, `OFF` | Binds the driver (names in `cmake/kb_drivers.cmake`); adds the handlers part |

- kb-core links each enabled driver's `<chip>::<chip>` target from its submodule; it does not copy file lists out
  of a driver.
- **The MCU gate**: configure fails when an enabled driver's gate row names another MCU than `KB_MCU`. The table
  (`cmake/kb_mcu_gates.cmake`) agrees with each driver's `driver.yml` (`mcus`, `peripheral`), and CI checks it.
- Under ESP-IDF the root `CMakeLists.txt` is also the component; Kconfig options map onto the CMake options in
  one place.
- Selection is at build time and by data: a new driver is one row in `cmake/kb_drivers.cmake`, a submodule and a
  binding; a product never edits kb-core to choose what it uses.
