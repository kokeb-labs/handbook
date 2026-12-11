# ADR-0025: A HAL's root has eight folders; code lives under `api/`, `lib/` and `boards/`

- Status: Accepted; the root folders amended by [ADR-0026](0026-firmware-source-folder.md)
- Date: 2026-12-05

## Context

KB-REPO-010 listed the HAL's root as `api/<name>/hal/`, `service/`, `managers/`, `compose/`, `boards/<board>/`,
`host/`, `tests/` and `_config/`, with `CMakePresets.json` and `version_lock.txt` as the only extras. Applied to the two
first HALs (hal-nefas, hal-vortex), that list gave seven code folders at the root, then `dts/` and a root
`kb-image.yml` beside them, and still left out what the plan adds (`examples/`, `cmake/`, `docs/`). A reader could not
tell at a glance which folder is the interface, which is private, and which is for one board.

The study that led to this record (`design/hal-root-structure.md`, 2026-12-05) found:

- The folders fall into three groups: what an application may include, how the HAL keeps its promises, and what
  differs per board. The list mixed them at one level.
- The bench API (`service/`) is also public API, only refused in a ship build; it belongs next to the mission API.
- The PC model of the hardware (`host/`) and the board devicetree bindings (`dts/`) are board-level things: the PC is
  one more board, and the bindings describe boards.
- kb-core and the drivers already use `lib/`/`inc/`/`src/`, `examples/`, `tests/`, `docs/`, `cmake/` and `_config/`
  at the root (ADR-0011), so a HAL with those names reads the same way.
- A HAL has several boards, so one root `kb-image.yml` can name only one of them. `version_lock.txt` repeated what
  `cmake/kb_core_pin.cmake` and each `kb-image.yml` already pin.

## Decision

1. **A HAL's root holds eight folders**: `api/`, `lib/`, `boards/`, `examples/`, `tests/`, `docs/`, `cmake/` and
   `_config/`; plus `CMakeLists.txt`, `CMakePresets.json` and the files every repository has (KB-REPO-001/002).
   `.github/`, `.kokeb/` and `.gitignore` stay as ADR-0011 allows. Nothing else is added at the root.
2. **`api/` is everything an application or bench tool may include**, header-only, and is the first folder a reader
   opens: `api/<name>/hal/` is the mission API (`<name>_hal_api`); `api/<name>/hal_service/` is the bench API
   (`<name>_hal_service`), refused in a ship build. The include spellings `<name>/hal/...` and `<name>/hal_service/...`
   do not change. The ship define moves to the API target, so the header `#error` reaches every consumer, and the
   configure-time link check stays.
3. **`lib/` is private**: `lib/managers/` (one per product function, owner context named in each header) and
   `lib/compose/` (part and context tables, one composition per domain, `requires.yaml`). An application never
   includes from `lib/`. The folder is named `lib/`, as in kb-core, not `src/`: it holds headers and sources of the
   HAL's own library.
4. **`boards/` holds everything that differs per board**: `boards/<board>/` (binding, entry per image, board tree,
   `deviations.yml`, and one `kb-image.yml` per board image), `boards/host/` (the PC board: device models with fault
   injection, target `<name>_hal_host`), `boards/bindings/` (product-only devicetree bindings) and, when needed,
   `boards/common/` (code every board of the HAL shares). Only `boards/<board>/` creates port objects and handlers and
   may call `native()` (unchanged).
5. **`tests/` has four named homes**: `tests/host/<area>/` (one folder and one `CMakeLists.txt` per area),
   `tests/target/` (on-target images), `tests/bench/` (procedures and dated evidence) and `tests/ship_refusal/`
   (the configure test that a ship build refuses the service target).
6. **`examples/` holds applications that link only the API target**; CI refuses a `kb/handlers`, `kb/port` or vendor
   header there.
7. **`version_lock.txt` is dropped for HALs.** A HAL pins kb-core, its ports and any `lib-<domain>` in
   `cmake/kb_core_pin.cmake`, repeated in each board's `kb-image.yml`, still to release or rc tags. KB-CI-014 now
   applies to products only.
8. **Paths and target names that applications depend on do not change**: `api/<name>/hal/`, `<name>_hal_api`,
   `<name>::hal_api`, `<name>_hal_service`, `<name>_hal_host`.
9. **Enforcement is unchanged**: KB-REPO-010 stays `proposed`, warns until 2027-03-01 and then fails CI. Its text and
   `standards/hal.md#repository` change; its id does not.

### Rename table

| Old (KB-REPO-010 before this record) | New |
| --- | --- |
| `api/<name>/hal/` | `api/<name>/hal/` (unchanged) |
| `service/<name>/hal_service/` | `api/<name>/hal_service/` |
| `managers/` | `lib/managers/` |
| `compose/` | `lib/compose/` |
| `boards/<board>/` | `boards/<board>/` (unchanged) |
| root `kb-image.yml` | `boards/<board>/kb-image.yml`, one per board |
| `host/` | `boards/host/` |
| `dts/bindings/` | `boards/bindings/` |
| `tests/host/*` (flat) | `tests/host/<area>/` |
| `tests/bench/` | `tests/bench/` (unchanged); not `docs/assurance/bench/` |
| (none) | `tests/target/`, `tests/ship_refusal/`, `examples/`, `cmake/`, `docs/`, `boards/common/` |
| `_config/` | `_config/` (unchanged) |
| `version_lock.txt` (root extra) | removed for HALs; pins in `cmake/kb_core_pin.cmake` and `kb-image.yml` |
| `CMakePresets.json` (root extra) | `CMakePresets.json` (unchanged) |

## Consequences

- The root of a HAL shows eight folders in a fixed order of reading: the interface first, then the private library,
  then the boards. The same shape serves hal-nefas, hal-vortex and the future `hal-template`.
- hal-nefas and hal-vortex move their folders once, with `git mv` so history follows, before further work packages
  start; vortex first, as it has no code to break. Include spellings for applications do not change; private include
  directories do (`"managers/x.hpp"` is resolved from `lib/`).
- The ship define on the API target means `api/` now also exposes the bench headers to a consumer that links the API
  target; the define, the link check and the examples include check guard that.
- The `repo-layout` check for `kind: hal` follows this list when it is written; until then nothing checks HALs and
  the rule only warns.
- A HAL without a root `version_lock.txt` has one pin source fewer to keep in step; the `version-lock` check no longer
  runs on HALs.
- KB-REPO-009 (kb-core) is unaffected. ADR-0011's list of source folders for "other kinds" is unaffected: HALs were
  never in it, and this record is the HAL's entry.

## Alternatives rejected

| Option | Why not |
| --- | --- |
| Keep the KB-REPO-010 list | Seven code folders at the root, with the public, private and per-board code at one level |
| `src/` for managers and compose | The folder holds headers and sources of one library, and kb-core already calls that folder `lib/` |
| Leave `service/` at the root | It is public API refused in a ship build; two places for headers an application may include |
| Keep a root `kb-image.yml` | A HAL has several boards; the file named only one |
| Keep `version_lock.txt` in HALs | A second copy of the pins that `cmake/kb_core_pin.cmake` and `kb-image.yml` hold |
| `docs/assurance/bench/` for bench evidence | The handbook already puts bench runs in `tests/bench/`, next to the tests that produce them |
