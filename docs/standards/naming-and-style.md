# Naming and style

How Kokeb Labs code is named, laid out and formatted. The naming rules are enforced by
`readability-identifier-naming` in the org [`.clang-tidy`][cfg-clang-tidy], and formatting by the org
[`.clang-format`][cfg-clang-format]. Decisions: [ADR-0008](../adr/0008-naming.md),
[ADR-0023](../adr/0023-standard-follows-kb-core.md) and, for drivers, [ADR-0012](../adr/0012-unbranded-drivers.md).

## Prefixes

| Code | Namespace | Macros | Includes | CMake |
| --- | --- | --- | --- | --- |
| A chip driver (`driver-<chip>`) | `<chip>` | `<CHIP>_*`, Kconfig `CONFIG_<CHIP>_*` | `"<chip>.hpp"` | `find_package(<chip>)`, `<chip>::<chip>`, options `<CHIP>_*` |
| kb-core | `kb` | `KB_*`, Kconfig `CONFIG_KB_*` | `"kb/<part>/..."` | `kb::utils`, `kb::rtos`, `kb::dma`, `kb::interfaces`, `kb::handlers`, `kb::runtime`; options `KB_*` |
| An MCU port (`port-<family>`) | `kb::port::<family>` | `KB_PORT_<FAMILY>_*` | `"kb/port/<family>/..."` | `kb::port_<family>` |
| A shared domain library (`lib-<domain>`) | `kb::<domain>` | `KB_<DOMAIN>_*` | `"kb/<domain>/..."` | `kb::<domain>` |
| A product HAL (`hal-<name>`) | `<name>`; the application API in `<name>::hal` | `<NAME>_*` | `"<name>/hal/..."`, `"<name>/<area>/..."` | `<name>_hal_api`, `<name>_hal_service` |

A driver never carries the `kb` prefix or any other org prefix; the prefix belongs to kb-core, its ports and the
shared libraries only.

## Namespaces

| Code | Namespace |
| --- | --- |
| A chip driver | `<chip>` (`pca9685`, `tmc9660`); internals in `<chip>::detail` |
| kb-core | `kb`, or `kb::<part>` (`kb::rtos`, `kb::iface`, `kb::handlers::<chip>`, `kb::runtime`) |
| An MCU port | `kb::port::<family>` |
| A shared domain library | `kb::<domain>` |
| A product HAL | `<name>`, its parts in `<name>::<area>`; the application API in `<name>::hal` |
| A product | `<name>::app` |

Namespaces are lower case. `using namespace` is not allowed in headers. Anonymous namespaces are for `.cpp`-local
helpers only.

## Identifiers

| Kind | Style | Examples |
| --- | --- | --- |
| Classes, structs, enums, unions, type aliases, concepts | `PascalCase` | `HandlerCore`, `Config`, `I2cBus` |
| A chip driver class | the part number | `PCA9685`, `TMC9660` |
| Template parameters | `PascalCase` | `Port`, `Derived`, `SpiType` |
| Functions and public / protected methods | `PascalCase` | `Initialize()`, `ReadPressurePa()`, `SetDuty()` |
| Private methods | `camelBack` | `writeReg()`, `selectBank()` |
| Parameters and local variables | `snake_case` | `channel`, `timeout_ms` |
| Public data members (struct fields) | `snake_case` | `config.ready_timeout_ms` |
| Private and protected data members | `snake_case_` | `initialized_`, `config_` |
| Constants (`constexpr`, `static const`, global `const`) | `kPascalCase` | `kNumChannels`, `kDefaultAddress` |
| Enumerators | `PascalCase` | `Error::NotInitialized`, `Oversampling::X8` |
| Macros | `UPPER_CASE`, prefixed with the repository or part | `PCA9685_VERSION_MAJOR`, `CONFIG_ZP100_ODR_HZ`, `KB_ENABLE_PCA9685` |
| Files | `snake_case`, named for what the file holds; `.hpp` headers, `.cpp` sources, `.ipp` included implementations | `handler_core.hpp`, `bindings/pcal9555.hpp`, `pca9685_i2c_interface.hpp` |

Allowed exceptions, also allowed by the tidy config:

- **Datasheet names** in `UPPER_CASE` for register addresses, bit fields and enumerators that mirror the datasheet
  (`MODE1`, `PRE_SCALE`, `GEN_CFG1`), and for `GpioSignal::ACTIVE` / `INACTIVE`.
- **Vocabulary-type members** `ok()`, `begin()`, `end()`, `size()`, `data()`, `empty()`, so `Result<T>` and
  containers read like the standard library.
- **Host test cases** named `test_<what>` in `tests/`.

## Verbs and units

- `Read*` touches the bus; `Get*` returns cached state and never does I/O; `Set*` / `Write*` change the chip;
  `Is*` / `Has*` return `bool` and do no I/O.
- Quantities carry their unit as a suffix, in the identifier's own case:

  | Unit | In `PascalCase` | In `snake_case` |
  | --- | --- | --- |
  | milliseconds, microseconds, seconds | `Ms`, `Us`, `S` | `_ms`, `_us`, `_s` |
  | hertz, kilohertz | `Hz`, `Khz` | `_hz`, `_khz` |
  | millivolts, volts | `Mv`, `V` | `_mv`, `_v` |
  | milliamps, microamps, amps | `Ma`, `Ua`, `A` | `_ma`, `_ua`, `_a` |
  | pascals, degrees Celsius | `Pa`, `C` | `_pa`, `_c` |
  | revolutions per minute, degrees | `Rpm`, `Deg` | `_rpm`, `_deg` |
  | percent, raw counts | `Pct`, `Counts` | `_pct`, `_counts` |

  `SetHitCurrentMa(uint16_t current_ma)`, `ReadTemperatureC()`, `timeout_ms`. Not `_mA`, `MilliAmps` or a `Unit`
  enum parameter.
- SI base units and integers are preferred. A `float` in a public API states its unit like any other value.

## Include roots and headers

- One include root per kb-core part: `#include "kb/interfaces/spi.hpp"`, `#include "kb/rtos/mutex.hpp"`,
  `#include "kb/utils/status.hpp"`. Drivers use their flat `inc/`: `#include "pca9685.hpp"`. A HAL's API:
  `#include "<name>/hal/valves.hpp"`. Relative paths that climb out of a repository or part
  (`"../../drivers/..."`) are not allowed.
- Every header has an `#ifndef` include guard, never `#pragma once` (MISRA C++:2023 Rule 19.2.1). Only comments
  come before `#ifndef GUARD` / `#define GUARD`, and `#endif` is the last line. The guard is the header's path below
  its include root in upper case, each part in snake case and `/` and `.` written `_`, with the repository's name
  (the chip, or the library's CMake package) in front unless the path already starts with it. A header outside an
  include root (tests, examples) uses its file name as the path. Deriving the name from the include path keeps it
  unique wherever the header is used, and for a driver's flat `inc/` it is the chip-prefixed name drivers already
  use:

  | Header | Guard |
  | --- | --- |
  | `inc/ads7952.hpp` | `ADS7952_HPP` |
  | `inc/ads7952_types.hpp` | `ADS7952_TYPES_HPP` |
  | `inc/max22200_spi_interface.hpp` | `MAX22200_SPI_INTERFACE_HPP` |
  | `src/ads7952.ipp` | `ADS7952_IPP` |
  | `inc/ads7952_version.h.in` (configured) | `ADS7952_VERSION_H` |
  | `kb/utils/status.hpp` (kb-core) | `KB_UTILS_STATUS_HPP` |
  | `kb/handlers/bindings/pcal9555.hpp` (kb-core) | `KB_HANDLERS_BINDINGS_PCAL9555_HPP` |
  | `<name>/hal/valves.hpp` (a HAL) | `<NAME>_HAL_VALVES_HPP` |
  | `tests/mock_ads7952.hpp` | `ADS7952_MOCK_ADS7952_HPP` |

  No leading underscore and no double underscore: those names are reserved. No `#pragma` of any kind and no
  `_Pragma`; compiler options live in the build. `python checks/source_checks.py guard --repo . <path>` prints the
  guard a file needs, and `python checks/source_checks.py scan --repo .` runs the check CI runs
  ([KB-CPP-019](../rules/cpp.md#kb-cpp-019)).
- Include order: the file's own header, then standard headers, then other repositories, then this repository;
  one blank line between groups. `clang-format` sorts within a group.
- A header includes what it uses and compiles on its own.

## Keep it simple

Safety comes from few mechanisms that a reviewer can see, not from many clever ones.

- **No mechanism without a named hazard.** A type, state or flag that exists for safety or concurrency names, in
  its Doxygen comment, the hazard or review finding it closes. One that cannot is removed.
- **Reuse before writing.** A mechanism kb-core already has (owner pass, start pipeline, liveness monitor, seqlock,
  snapshot cell) is used, not written again.
- **One way per need.** Crossing a context, reporting a result, starting a part and stopping an output each have
  one mechanism; a second needs an ADR.
- **Order you can read.** A fixed sequence (an owner step, a stop sequence) is written out where it runs, and a
  test proves it; a helper type is not added only to enforce an order.
- **Enums stay small.** A state or result value is added when code branches on it, not in advance.
- **Extract on the second use.** Shared code moves to kb-core or a `lib-<domain>` when a second user exists.
- **One exit.** Functions SHOULD follow kb-core's style: a result variable, no early return, no side effects in
  conditions (kb-core ADR-0037, MISRA C++:2023 profile).

## Formatting

[`config/.clang-format`][cfg-clang-format]: LLVM base, 2-space indent, 100-column limit, pointer and
reference attached to the type (`uint8_t* data`), attached braces, short functions only when empty, template
declarations on their own line.

The column limit is 100 everywhere.

Markdown wraps at 120 columns (markdownlint `MD013`, tables and code blocks exempt).

## Static analysis

[`config/.clang-tidy`][cfg-clang-tidy] enables `bugprone-*`, `clang-analyzer-*`, `cppcoreguidelines-*`,
`modernize-*`, `performance-*`, `portability-*` and `readability-*`, turns off the checks that fight register-level
code (each with its reason in the file), and sets the naming rules above.

## Using the configs in a repository

1. Copy both files into the repository's `_config/` unchanged. Do not add root copies or symlinks
   ([ADR-0011](../adr/0011-repository-root-layout.md)); every tool is given the path:
   `clang-format --style=file:_config/.clang-format`, `clang-tidy --config-file=_config/.clang-tidy`. Editors that
   find the files only by name (clangd, CLion) use a local copy listed in `.gitignore`.
2. Point the lint workflow at them:

   ```yaml
   uses: kokeb-labs/ci-tools/.github/workflows/ru-cpp-lint.yml@v1
   with:
     clang_version: "20"
     clang_format_config: "_config/.clang-format"
     clang_tidy_config: "_config/.clang-tidy"
   ```

   The shared workflow links the files into its own checkout; the repository carries no link.
3. Fix findings in new and changed code. Existing findings are fixed in their own PRs, not mixed into features.
4. Suppress a finding only with `// NOLINT(<check>): <reason>` or `// NOLINTNEXTLINE(<check>): <reason>`. A bare
   `NOLINT` is not allowed.

A rule that is wrong for every repository is changed here, in both configs and on this page together.

## Comments

- Public API is documented with Doxygen (`///` or `/** */`): what it does, parameters with units, the `Error` or
  `Status` values it returns, and whether it does I/O. See [docs.md](docs.md#doxygen).
- Comments say why. Datasheet references name the section or table (`SBASB22 Table 7-12`).
- No commented-out code, no `TODO` without an issue link, no author or date banners, no tool attribution lines.

[cfg-clang-format]: https://github.com/kokeb-labs/handbook/blob/main/config/.clang-format
[cfg-clang-tidy]: https://github.com/kokeb-labs/handbook/blob/main/config/.clang-tidy
