# Kokeb Labs engineering standard

The rules every Kokeb Labs repository follows: how each layer is shaped, what it may depend on, how errors, threads
and time work, how code is named and formatted, and how repositories are governed, documented and released.

This handbook is the single source of the standard; there is no other copy. `kokeb-labs/.github` keeps only a
pointer here and the org files its tooling reads. Repository docs, templates, CI configuration and agents link here
instead of restating it. When a repository and this standard disagree, the standard wins, and the repository gets
an issue; when kb-core's deliberate, uniform choice and a page disagree, the page follows kb-core by a decision
record ([ADR-0023](../adr/0023-standard-follows-kb-core.md)), unless a MISRA-backed rule says otherwise.

The standard lives at <https://kokeb-labs.github.io/handbook/standards/>, source in
<https://github.com/kokeb-labs/handbook/tree/main/docs/standards>.

## How to read it

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** and **MAY** mean what
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) says they mean. A MUST is checked in review or CI. A SHOULD
can be broken for a reason that the PR states.

Each rule applies to new code at once. Existing code converges through the order of work in the
[decision records](../adr/index.md#where-the-decisions-came-from): a repository that does not meet a rule yet is
tracked by an issue, not exempted.

## Contents

### Layer contracts

| Page | Covers |
| --- | --- |
| [Layers](layers.md) | The stack, what each layer promises and depends on, allowed and forbidden includes, the three kinds of "specific", the cost of each hop on a hot path |
| [Driver](driver.md) | `driver-<chip>`: port, `Result<T>`, `Error`, lifecycle, config, memory, build, `driver.yml`, tests |
| [Library](library.md) | kb-core's parts, how kb-core builds, MCU ports, shared domain libraries (`lib-<domain>`) and other standalone libraries |
| [Handler](handler.md) | kb-core handler bindings: `HandlerCore`, owner and guarded access, start-up plan, health, errors |
| [Product HAL](hal.md) | `hal-<name>`: owner contexts, parts and presence, results, the two-stage safe stop, board trees |
| [Product](product.md) | Product applications on a HAL's mission API |
| [Gateware](gateware.md) | FPGA and CPLD designs: layout, how to develop, validate and scale; proposed |
| [Software](software.md) | Host applications and robotics tools: layout, required files, the gate |

### Cross-layer rules

| Page | Covers |
| --- | --- |
| [Errors](errors.md) | `kb::Status`, `kb::Result<T>` and the mapping at each layer boundary |
| [Threading and timing](threading-and-timing.md) | Owner contexts, locks, one clock, waits that last at least the time asked; the 1 kHz FreeRTOS tick |
| [C++20 profile](cpp20-profile.md) | Which C++20 features we use, use with rules or forbid, as guidelines KB-CPP20-001 to 058 with their enforcement; what MD-CPP-001 covers |
| [Naming and style](naming-and-style.md) | Names, units, namespaces, include roots, and the org [`.clang-format`][cfg-clang-format] and [`.clang-tidy`][cfg-clang-tidy] |

### Process

| Page | Covers |
| --- | --- |
| [Repository governance](repo-governance.md) | Branches, PRs, DCO, labels, CODEOWNERS, rulesets, required checks, security, trademarks, new repositories |
| [Release](release.md) | SemVer 0.x, release candidates, release trains, `prepare-release`, changelog rules, bottom-up release order |
| [Documentation](docs.md) | The page set, the Contract page, Doxygen settings, README sections |
| [Agents](agents.md) | How coding agents work in Kokeb Labs repositories: `AGENTS.md`, skills, definition of done |

### Records and checklists

| Page | Covers |
| --- | --- |
| [Architecture decision records](../adr/index.md) | Why the rules are what they are, one decision per record |
| [New driver](../checklists/new-driver.md) | Copyable checklist for a new `driver-<chip>` |
| [New handler](../checklists/new-handler.md) | Copyable checklist for a new handler in kb-core |
| [New HAL or board](../checklists/new-board-hal.md) | Copyable checklist for a new product HAL or a new board of one |
| [Release](../checklists/release.md) | Copyable checklist for one repository's release |

## Using the standard in a repository

- Link the standard from the repository's `CONTRIBUTING.md` (or rely on the org default) and from its `AGENTS.md`.
- Copy [`config/.clang-format`][cfg-clang-format] and [`config/.clang-tidy`][cfg-clang-tidy] into
  `_config/` unchanged. A repository MUST NOT carry local edits to them; propose the change here. All other tool
  configuration lives in `_config/` too, and the root follows [ADR-0011](../adr/0011-repository-root-layout.md).
- When a PR deviates from a MUST, say so in the PR description, name the rule, and link the issue that tracks the
  fix. A reviewer can refuse the deviation.
- Start new repositories from the templates and the checklists; the checklists are the standard condensed into
  steps.

## Changing the standard

The standard changes by pull request to `kokeb-labs/handbook`, like code.

1. A change that alters a decision gets a new ADR in [`adr/`](../adr/index.md) (or supersedes an existing one) in
   the same PR.
2. The PR updates every page the change touches, including the checklists and the configs.
3. Once it merges, open issues in the repositories that no longer comply.

Editorial fixes (wording, links, examples that do not change a rule) need no ADR.

## Fixed decisions

These are not reopened without a superseding ADR:

| Decision | Record |
| --- | --- |
| Drivers keep their own `<chip>::Error` and `Result<T>`; handlers map them to `kb::Status` / `kb::Result<T>` | [ADR-0001](../adr/0001-error-model.md), [ADR-0023](../adr/0023-standard-follows-kb-core.md) |
| One lifecycle: I/O-free constructor, `EnsureInitialized()` the one start, with a chip-ID check | [ADR-0002](../adr/0002-lifecycle.md), [ADR-0023](../adr/0023-standard-follows-kb-core.md) |
| Drivers are templates on a CRTP port; contracts above them are concepts; no virtual functions in kb-core | [ADR-0003](../adr/0003-crtp-ports.md), [ADR-0023](../adr/0023-standard-follows-kb-core.md) |
| No heap after start-up; none at all in drivers | [ADR-0004](../adr/0004-no-heap.md) |
| Product HALs own their managers on kb-core's runtime: one owner per bus, presence per part, two-stage safe stop, compile-time hot paths; shared domain code in `lib-<domain>` | [ADR-0022](../adr/0022-product-hals-on-kb-core.md) |
| FreeRTOS runs at 1 kHz everywhere | [ADR-0006](../adr/0006-freertos-1khz-tick.md) |
| Drivers pinned in kb-core to release tags; tested sets released as trains | [ADR-0007](../adr/0007-submodule-pinning-and-tags.md) |
| One naming scheme, enforced by `clang-tidy` | [ADR-0008](../adr/0008-naming.md) |
| MIT for firmware and tooling; CERN-OHL-P-2.0 for hardware designs | [ADR-0009](../adr/0009-licensing.md) |
| C++20 in every repository | [ADR-0010](../adr/0010-cpp20.md) |
| The root holds only required and first-read files; tool configuration in `_config/`, no symlinks; one root `CMakeLists.txt` for CMake and ESP-IDF; platform code only in `examples/<platform>/` | [ADR-0011](../adr/0011-repository-root-layout.md) |
| Drivers carry no brand: `driver-<chip>`, `namespace <chip>`, `<chip>::<chip>` | [ADR-0012](../adr/0012-unbranded-drivers.md) |
| kb-core is one monorepo of parts with one version; MCU ports are separate projects | [ADR-0013](../adr/0013-kb-core-monorepo.md), [ADR-0023](../adr/0023-standard-follows-kb-core.md) |
| Chip-, MCU- and product-specific code each have one place; shared code never tests a platform macro | [ADR-0014](../adr/0014-three-kinds-of-specific.md) |
| Governance for one maintainer open to contributors: squash, linear, signed, DCO | [ADR-0015](../adr/0015-solo-maintainer-governance.md) |
| Handlers, names, errors and threads follow kb-core: `HandlerCore` behind owner or guarded access, snake_case files with include guards, kb-core's `kb::Status` | [ADR-0023](../adr/0023-standard-follows-kb-core.md) |

[cfg-clang-format]: https://github.com/kokeb-labs/handbook/blob/main/config/.clang-format
[cfg-clang-tidy]: https://github.com/kokeb-labs/handbook/blob/main/config/.clang-tidy
