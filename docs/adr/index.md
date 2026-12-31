# Architecture decision records

Why the Kokeb Labs standard is what it is. Each record is one decision in the Context / Decision / Consequences
form, numbered in the order it was accepted. A record is never edited to change its decision; a new record
supersedes it, and the old one gets a `Superseded by ADR-NNNN` status.

| ADR | Decision | Status |
| --- | --- | --- |
| [0001](0001-error-model.md) | Drivers keep `<chip>::Error` and `Result<T>`; handlers map to `kb::Status` | Accepted, amended by 0023 |
| [0002](0002-lifecycle.md) | One lifecycle: I/O-free constructor, `Initialize()`, `EnsureInitialized()` | Accepted, amended by 0021, 0022 and 0023 |
| [0003](0003-crtp-ports.md) | Drivers are templates on a CRTP port constrained by a concept | Accepted, amended by 0023 |
| [0004](0004-no-heap.md) | No heap in drivers; none after start-up anywhere | Accepted, amended by 0023 |
| [0005](0005-kb-hal-common.md) | A shared `kb-hal-common` repository; board HALs live with their products | Superseded by [0022](0022-product-hals-on-kb-core.md) |
| [0006](0006-freertos-1khz-tick.md) | FreeRTOS at 1 kHz everywhere; a delay waits at least the requested time | Accepted |
| [0007](0007-submodule-pinning-and-tags.md) | Drivers pinned in kb-core to release tags; `driver.yml`, `catalog/compat.yml` and release trains | Accepted |
| [0008](0008-naming.md) | One naming scheme, enforced by `clang-tidy` | Accepted; amended by 0022 and 0023 |
| [0009](0009-licensing.md) | MIT for firmware and tooling; CERN-OHL-P-2.0 for hardware designs | Accepted |
| [0010](0010-cpp20.md) | C++20 in every repository | Accepted |
| [0011](0011-repository-root-layout.md) | The root holds only required and first-read files; tool configuration in `_config/`; platform code only in `examples/<platform>/` | Accepted |
| [0012](0012-unbranded-drivers.md) | Drivers carry no brand: `driver-<chip>`, `namespace <chip>`, `<chip>::<chip>` | Accepted |
| [0013](0013-kb-core-monorepo.md) | kb-core is one monorepo with four targets and one version | Accepted; amended by 0023 |
| [0014](0014-three-kinds-of-specific.md) | Chip-, MCU- and product-specific code each have one place | Accepted; amended by 0023 |
| [0015](0015-solo-maintainer-governance.md) | Governance for one maintainer, open to contributors | Accepted |
| [0016](0016-virtual-functions.md) | Virtual functions only at the three run-time boundaries | Superseded by [0024](0024-virtual-functions-by-layer.md) |
| [0017](0017-target-library-subset.md) | Target code uses a named subset of the standard library | Accepted |
| [0018](0018-sdkconfig.md) | Commit `sdkconfig.defaults`, never the generated `sdkconfig` | Accepted |
| [0019](0019-datasheets.md) | Datasheets are referenced by exact revision, never committed | Accepted |
| [0020](0020-complexity-and-coverage.md) | Complexity limits and coverage floors per assurance level | Accepted |
| [0021](0021-one-start-up-entry-point.md) | EnsureInitialized() is the one start-up entry point | Accepted |
| [0022](0022-product-hals-on-kb-core.md) | Product HALs own their managers on kb-core's runtime; shared domain code in `lib-<domain>`; no HAL base repository | Accepted |
| [0023](0023-standard-follows-kb-core.md) | The standard follows kb-core's handler model, contracts, names, errors and threads | Accepted |
| [0024](0024-virtual-functions-by-layer.md) | Virtual functions by layer: none on chip and real-time paths, allowed above them | Accepted |
| [0025](0025-hal-repository-root.md) | A HAL's root has eight folders: public code in `api/`, private in `lib/`, per-board code in `boards/` | Accepted; amends KB-REPO-010; amended by 0026 |
| [0026](0026-firmware-source-folder.md) | One `firmware/` source folder in every HAL and application repository; one include root per CMake target | Accepted; amends KB-REPO-010, KB-REPO-011, 0011 and 0025 |
| [0027](0027-organisation-map.md) | One organisation per audience (platform, parts, products, robotics), repository names, and when a new organisation is created | Proposed; amends KB-REPO-012 |
| [0028](0028-software-repository-kind.md) | Repository kinds `software`, `robot` and `assets`, their layouts, and how a model is shown in the docs | Proposed; adds KB-REPO-028 to 030 |
| [0029](0029-host-side-instrument-drivers.md) | A driver for an instrument controlled from a PC is a `software` repository named `driver-*`, in the drivers organisation | Proposed; amends ADR-0027 |
| [0030](0030-software-roles-and-traceability.md) | Software roles and end-to-end traceability without unsupported validation or compliance claims | Proposed; adds KB-REPO-032 to 034 |
| [0032](0032-traceability-at-high.md) | Requirements traced to host tests from level high; `Implements:` tags for safety requirements only | Proposed; report only during the pilot |
| [0033](0033-product-repositories.md) | Repositories of a product with its own board, two classes of firmware, a light board support package | Accepted 2026-12-31 as the default for now; rule texts follow |

## Format

```markdown
# ADR-NNNN: <decision as a short sentence>

- Status: Proposed | Accepted | Superseded by ADR-NNNN
- Date: YYYY-MM-DD

## Context

What forced a decision: the problem, the constraints, the options considered.

## Decision

What we do, stated as rules.

## Consequences

What gets better, what gets worse, and what has to change in which repositories.

## Alternatives rejected

| Option | Why not |
| --- | --- |
```

This page is the one series of the standard's records. Records 0001 to 0015 were first written in
`kokeb-labs/.github`, 0016 to 0021 here, and 0022 and 0023 were drafted there and moved here when the handbook
became the single source (2026-12-03); `kokeb-labs/.github` keeps no copy. kb-core keeps its own series and cites
these as "handbook ADR-NNNN".

A new record is added in the same PR as the change to the standard it explains. It is proposed in a PR to
`kokeb-labs/handbook` and stays open for comment for at least seven days unless it fixes a defect.

## Where the decisions came from

Records 0001 to 0011 were accepted on 3 November 2026, after a read-only review of the code the standard grew
from (drivers, libraries, HALs and products) against one checklist: API shape, port, errors, start-up, config,
memory and threading, naming, build, tests and docs. The review found the repository shell, docs and CI already
uniform, and the C++ contracts not: 5 error models, 6 start-up styles, about 8 spellings of the same port hooks,
two handler families, drifting HALs and about 45 error types.

When the standard was set up for Kokeb Labs on 5 November 2026, those records were rewritten for the new org
(names, licence, the kb-core layout), and records 0012 to 0015 were added. From then on, the rule at the top of
this page applies.

The order of work:

1. **Write it down**: this standard, the org clang configs, `kokeb-labs/driver-template` and `ci-tools`.
2. **kb-core skeleton**: `utils` with `kb::Status`, `rtos`, `interfaces` with `ToStatus()`, each its own target,
   with the MCU gate and `catalog/compat.yml`.
3. **Drivers**, in parallel, each released as `driver-<chip>` with its `driver.yml`, and each landing with its
   kb-core handler.
4. **kb-core handlers** on one family, with shared adapter bases.
5. **kb-hal-common**: the shared managers, facade base, bind interface, lints and an example board HAL;
   `board-hal-template` after it. Not built: replaced by product HALs on kb-core's runtime
   ([ADR-0022](0022-product-hals-on-kb-core.md)).
6. **The first release train**, then the STM32 compile job and bind.
