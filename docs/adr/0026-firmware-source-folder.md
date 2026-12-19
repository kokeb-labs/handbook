# ADR-0026: One `firmware/` source folder in every HAL and application repository

- Status: Accepted
- Date: 2026-12-11
- Amends: [ADR-0011](0011-repository-root-layout.md) (the root list for HAL and product kinds),
  [ADR-0025](0025-hal-repository-root.md) (the HAL's root), KB-REPO-010 and KB-REPO-011

The owner accepted the proposal (`design/folder-layout-proposal.md`, 2026-12-11) in chat on the date above.

## Context

ADR-0025 gave a HAL a root of eight folders, three of them source (`api/`, `lib/`, `boards/`). A product repository
had `app/`, `images/`, `variants/` and `deps/` at its root, and KB-REPO-011 still listed an older shape (`main/`,
`platform/`, `hal/`). Applied to hal-nefas, hal-vortex, app-nefas and app-vortex, that left three source folders in a
HAL, and in an application three more plus a `deps/` folder, all among `tests/`, `tools/`, `docs/`, `cmake/` and
`_config/`. A reader could not tell at a glance what is compiled into an image. A HAL test or an application had to
name three paths, and the HAL's private `lib/` was exported `PUBLIC`, so `"managers/valve_bank.hpp"` reached anything
that linked the compose target.

The study of an earlier controller project's layout found one answer to "where is the code?" (`firmware/`) and a HAL with
one code folder, and also what to avoid: leftover folders and aliases after a move, an `api/` that was not
header-only, tests outside the package they test, and one root `CMakeLists.txt` that carried every feature flag.
The owner asked for one folder name, `firmware/`, in both kinds of repository.

## Decision

1. **`firmware/` holds every line compiled into an image, or into the PC model of the board. Nothing else at the
   root is compiled into an image.** The rule that tells a reader where a file goes: compiled into the product (or
   its host stand-in)? Then `firmware/`. Otherwise a test, tool, document, build helper or tool configuration:
   `tests/`, `tools/`, `docs/`, `cmake/`, `_config/`. Inside `firmware/`, first-party folders have plain words
   (`api`, `lib`, `boards`, `app`, `images`, `variants`); a pinned repository keeps its repository name and is never
   edited there. Anything a generator writes sits in a folder called `generated/`, byte-exact, never hand-edited.
2. **HAL repository.** The root holds `firmware/`, `examples/`, `tests/`, `docs/`, `cmake/`, `_config/` and `tools/`
   when it has any, plus `CMakeLists.txt`, `CMakePresets.json` and the files KB-REPO-001 requires. `firmware/` holds
   `CMakeLists.txt`, `api/`, `lib/`, `boards/` and `kb-core/` (a submodule), each with the contents ADR-0025 gave it. `api/<name>/hal/`,
   `api/<name>/hal_service/` and the include spellings applications use do not change.
3. **Application (product) repository.** The root holds `firmware/`, `tests/`, `tools/`, `docs/`, `cmake/` and
   `_config/`, plus `CMakeLists.txt`, `CMakePresets.json` and the common files. `firmware/` holds `CMakeLists.txt`,
   `app/`, `images/<image>/`, `variants/<variant>/`, and the HAL as a submodule named after its repository,
   `firmware/<hal-repo>/` (later a BSP repository by the same rule). The product does not pin kb-core. There is no
   `deps/` folder, and none of `main/`, `platform/` or `hal/`. An image's entry (what `platform/` held) is
   `firmware/images/<image>/`; `sdkconfig.defaults` and `partitions.csv` go to `firmware/variants/<variant>/`.
   `version_lock.txt`, where a product keeps one, stays at the root (KB-CI-014 is unchanged).
4. **CMake.** `firmware/CMakeLists.txt` holds the targets and lists sources by name. It expects the kb-core targets to
   exist and reads nothing outside `firmware/` except `cmake/`, so it is the same file whether the HAL's own root, a
   test or an application calls it. An application calls `add_subdirectory(<hal-repo>/firmware)`, never the HAL's
   root. One board is in any build (`<NAME>_BOARD`, default `host`).
5. **Target naming.** Each HAL target keeps the product namespace (`kb::` belongs to kb-core): `<name>::hal_api`,
   `<name>::hal_service`, `<name>::hal_host`, and the umbrella `<name>::hal`, which an application's images link. It
   brings the API, the managers, the compositions and the selected board. **Every target exports exactly one include
   root** (`firmware/api` for the API and the umbrella; `firmware/boards/host` for the host board), and **`firmware/lib/`
   is never `PUBLIC` or `INTERFACE`**: it is added `PRIVATE` to the HAL's own library targets and its tests, so a
   consumer cannot include a manager header. Application code's include root is its own `firmware/`.
6. **Layering by path.** `firmware/api/**` includes only itself, `kb/utils` and the standard library;
   `firmware/lib/**` adds kb-core's runtime, handlers and interfaces; `firmware/boards/**` adds port and vendor
   headers (the only place that creates port objects or calls `native()`); `tests/**` may reach any of `firmware/`.
   The include-boundary check scans `firmware/` for a HAL, and `firmware/app/` and `firmware/images/` for an
   application, and refuses any include into a pinned HAL's `firmware/lib/`.
7. **Generated code.** Vendor-generated output (CubeMX) stays byte-exact under the BSP repository's
   `variants/<variant>/generated/`; in a HAL or an application a committed generated folder is
   `firmware/boards/<board>/generated/` or `firmware/variants/<variant>/generated/`, beside its input.
8. **One kb-core per image, chosen by the HAL** (owner decision, 2026-12-11). kb-core is a submodule at
   `firmware/kb-core` in the HAL, pinned to a release or rc tag, replacing the sibling checkout. An application uses
   it only through the HAL's exported targets and never pins its own. A bump is a HAL pull request (kb-core pin, tests
   green); the application then bumps its HAL pin in its own pull request, and its pin check follows the HAL.
   Libraries (kb-boot, drivers) keep their own kb-core pin and layouts (ADR-0011, KB-REPO-009).
9. **Enforcement is unchanged.** KB-REPO-010 and KB-REPO-011 stay `proposed`, warn until 2027-03-01 and then fail CI;
   their text, `standards/hal.md#repository` and `standards/product.md#layout` change, their ids do not. The
   `repo-layout` check implements drivers and templates only; the HAL and product lists are written into it with the
   first repository that uses them.

### Rename table

| Old | New |
| --- | --- |
| HAL `api/`, `lib/`, `boards/` | `firmware/api/`, `firmware/lib/`, `firmware/boards/` |
| HAL `examples/`, `tests/`, `docs/`, `cmake/`, `_config/` | unchanged, at the root |
| Product `app/` (or `main/`) | `firmware/app/` |
| Product `images/`, `variants/` | `firmware/images/`, `firmware/variants/` |
| Product `platform/` | `firmware/images/<image>/` |
| Product `deps/<repo>` and `hal/` | `firmware/<hal-repo>` (for example `firmware/hal-nefas`); kb-core moves into the HAL as `firmware/kb-core` |
| Product `sdkconfig.defaults`, `partitions.csv` | `firmware/variants/<variant>/` |
| `<name>_hal_api` alias spelling | `<name>::hal_api` (the target names stay); new umbrella `<name>::hal` |

## Consequences

- The root of a HAL or an application shows one source folder, then support. A test names one path; an application
  is given the HAL's `firmware/` only, so the HAL's tests and documents stay out of its build.
- Moves are one `git mv` commit per repository with no content change, so `git log --follow` keeps history; build
  files and documents follow in the next commit. Order: hal-nefas (pilot), app-nefas (re-pinned to the HAL commit in
  the same pull request, with its CI `paths:`, pin and submodule paths), hal-vortex, app-vortex, hal-plexus, then the
  templates and the ci-tools `repo-layout` check. Until a repository has moved, its old layout is the one in force.
- Include text does not change for applications. Private include directories change: `"managers/x.hpp"` resolves
  from `firmware/lib/`, and no longer from outside the HAL (the old `PUBLIC` leak closes).
- The Doxygen `INPUT`, the layering checks, the pin checks and the CI path filters name the new roots.
- The rules that named `boards/<board>/` and a product's `platform/` now name `firmware/boards/<board>/` and
  `firmware/images/`; no rule id changes.

## Alternatives rejected

| Option | Why not |
| --- | --- |
| `src/` as the one folder | In drivers and kb-core `src/` means private, so `src/api/` reads as private public API; and an application would still want `firmware/`, giving two words for one idea |
| Keep ADR-0025 and add a CMake file listing the three folders | Solves the build, not the reading; a test still names three paths |
| A monorepo with the HAL inside the application repository | Breaks the decision that each HAL is its own repository |
| Keep `deps/` in applications | A second name for "pinned repository" and a second place a reader must look; the repository name is the clearest folder name |

## Amendment 2026-12-11

An application's root may also hold `release/`: release notes, the signed-release manifest template and the checksums
of published artefacts. It is documents and data about a release, not compiled code, so it belongs beside `docs/` and
not in `firmware/`. It never holds a build output or a key. KB-REPO-011 and the product page name it. Status unchanged.
