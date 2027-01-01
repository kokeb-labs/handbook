# Changelog

All notable changes to the handbook are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and releases follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html): a new or tightened rule is a minor release, a removed or
loosened rule is a major release.

## [Unreleased]

### Changed

- Agents page: products (common loader, release list, brand kit), firmware tests under Linux and of the factory image in
  the emulator, secrets and known weaknesses. Nothing is loosened.
- KB-GIT-001 (DCO) is loosened for the organisation's own people: a pull request author whom GitHub reports as an
  owner or member, or a listed maintainer, needs no `Signed-off-by:` on their own commits. Outside contributors
  still sign off every commit, and so does anyone else whose commit is in a member's pull request. ci-tools 1.33.0
  and the `.github` CI check it this way. As a loosened rule this belongs in the next major release.

### Added

- What is a driver requirement (Evidence page): one promise of the driver's software that a user relies on; not a
  board or product duty, and not one per function or test. Four questions, where the rest goes, and how entries are
  merged. It explains ADR-0032 and adds no rule or gate.
- ADR-0033, accepted as the default for now: the repositories of a product with its own board. It has a kind `product`,
  the homes of board, board support package and application, a class for small plain C firmware, and one common loader.
  It also says when the homes are looked at again, what keeps a later move to another organisation easy, and which
  tools and templates name an organisation today. No rule or gate changes yet.
- Draft, proposed: ADR-0032 asks for requirements traced to host tests from level high (before: safety only), with
  `// Implements:` tags for safety requirements only. Report only while it is a pilot; no rule or gate changes.
- Draft, proposed: ADR-0030 keeps app, add-on, integration, workbench, library and specification as lifecycle roles
  within the existing `software` kind, and adds traceability and validation-evidence rules KB-REPO-032 to 034.
- Draft, proposed: ADR-0029 (a driver for an instrument controlled from a PC is a `software` repository named
  `driver-<vendor>-<model>` in the drivers organisation; the `driver` rules stay with the kind `driver`). No rule
  changes.
- Draft, proposed: ADR-0027 (one organisation per audience, when to create one; amends KB-REPO-012) and ADR-0028
  (kinds `software`, `robot`, `assets`; names `app-`, `robot-`), rules KB-REPO-028 to 031 (031: CAD and model
  binaries are Git LFS objects) (layouts, proposed, enforced from 2027-03-01) and the page Standards > Software.
- Driver failure context: base error codes `NoDevice` (10), `InvalidReply` (11) and `OutOfRange` (12), with 13 to 15
  reserved; the 16-byte `ErrorContext` with `Evidence`, read through `LastErrorContext()`; `docs/decode.json` per
  release. KB-CPP-047 now covers 0 to 12; KB-CPP-133 is new (proposed, enforced from 2027-03-01). The errors page
  maps the new codes and states each base code's meaning; a failed probe is no longer called `Bus`.
- The C++20 profile: 58 guidelines KB-CPP20-001 to 058 (`rules/cpp20.yml`; 4 mandatory, 36 required, 18
  advisory) that extend MISRA C++:2023 to the C++20 we write, and the page Standards > C++20 profile, which sorts
  59 features into use (17), use with rules (24) and forbid (18), with each guideline's MISRA numbers and
  enforcement. Required and mandatory guidelines are `proposed` and enforced from 2027-03-01.
- `checks/source_checks.py`: the C++20 profile checks `cpp20-profile/forbidden-features` (coroutines, modules,
  range views, `<format>`, C++23 features, feature-test macros, `[[fallthrough]]`, `char8_t`, and in drivers
  `<=>`, `<source_location>`, `variant`, `any`, `function`), `cmake-extensions` (every CMakeLists.txt that builds a
  target sets `CMAKE_CXX_EXTENSIONS OFF`, which the ci-tools check only enforced by rejecting `ON`),
  `nodiscard-error`, `inline-requires` and `kconfig-leaf`, each with seeded breaks in the self-test.
- Checks `strict-dialect`, `library-hardening` and the planned `codeql` family in the registry;
  `header-self-contained` is implemented by the driver template's header checks.

### Changed

- KB-REPO-011 allows a root `release/` folder in product repositories (release notes, the signed-release manifest
  template, checksums of published artefacts; never build outputs or keys); ADR-0026 amendment 2026-12-11.
- One `firmware/` source folder in every HAL and application repository (ADR-0026, amends KB-REPO-010 and KB-REPO-011,
  still proposed, warn until 2027-03-01, and the root lists of ADR-0011 and ADR-0025). A HAL's `api/`, `lib/` and
  `boards/` move under `firmware/`; an application's `app/`, `images/`, `variants/` and its HAL submodule (no `deps/`)
  do too, and `platform/` becomes `firmware/images/`. One include root per CMake target, umbrella `<name>::hal`, and
  `firmware/lib/` never exported to a consumer. kb-core is a submodule inside the HAL (`firmware/kb-core`), one per
  image, chosen by the HAL; applications do not pin it. Rules that named `boards/<board>/` and `platform/` name the new
  paths; no rule id changes.
- A HAL's root has eight folders (ADR-0025, amends KB-REPO-010; still proposed, warns until 2027-03-01): `api/` (now
  also `api/<name>/hal_service/`), `lib/` (`managers/`, `compose/`), `boards/` (also `host/`, `bindings/`, `common/`,
  one `kb-image.yml` per board), `examples/`, `tests/` (`host/<area>/`, `target/`, `bench/`, `ship_refusal/`),
  `docs/`, `cmake/` and `_config/`. HALs drop `version_lock.txt`; KB-CI-014 applies to products only.
- The handbook is the single source of the engineering standard: the standards pages, decision records and
  checklists that `kokeb-labs/.github` carried are merged here, and `.github` keeps a pointer. The pages follow
  kb-core as built: product HALs on kb-core's runtime (ADR-0022, superseding ADR-0005), handlers, contracts,
  names, errors and threads as kb-core has them (ADR-0023, amending ADR-0001 to 0004, 0008, 0013 and 0014), and no
  virtual functions anywhere, with run-time choice by a type-erased `*Ref` at a cold boundary (ADR-0024,
  superseding ADR-0016).
- Standards > Errors lists kb-core's 18 `kb::Status` values. `DeviceIdMismatch` (17) is its own status: a driver's
  `DeviceIdMismatch` maps to it, a floating-bus identity is `NoDevice`, and in a HAL a mismatch makes the part
  `Faulted` while `NoDevice` makes it `Absent`.
- KB-CPP-019: the include guard is the header's path below its include root, with the repository's name in front
  unless the path starts with it (`KB_HANDLERS_BINDINGS_PCAL9555_HPP` in kb-core). For a driver's flat `inc/` the
  name is unchanged. `checks/source_checks.py` checks the new form and also scans `components/`, so kb-core's
  part headers are checked; the self-test covers both layouts.
- `config/.clang-tidy` equals the copy kb-core carries: `modernize-use-ranges` is off (a `std::ranges` fill returns
  an iterator the call discards, against MISRA C++ Rule 0.1.2) and `CONFIG_*` Kconfig macros are allowed;
  `config/.clang-tidy-safety` is regenerated.
- Rules follow kb-core (ADR-0022, 0023, 0024): contracts are concepts and nothing declares a virtual function
  (KB-ARCH-011 rewritten; a `*Ref` only at a cold boundary); MCU code lives in separate port projects
  (KB-ARCH-009, KB-ARCH-012, KB-HW-001 to 005, KB-CPP-016, KB-REPO-009); handlers are one binding header over
  `HandlerCore` with typed `Op`s, a lock-free `HealthRecord` and owner or guarded access (KB-ARCH-018, 019,
  KB-CPP-061, 062, 064, 066, 067, new KB-CPP-132); errors use kb-core's `kb::Status`, with `DeviceIdMismatch`
  mapped to its own value and a floating-bus identity to `NoDevice` (KB-CPP-052, 054, KB-TST-012); time and
  threads are `kb::rtos::Now()`, `SleepFor()`, `Mutex` and `Thread` (KB-CPP-076, 078, 080, 084, 085,
  KB-ARCH-031 to 034); product HALs are `hal-<name>` in kokeb-labs and own their managers: only platform parts are
  fatal and every other part has a presence (KB-ARCH-024, no longer fail-closed), managers report `Outcome` and
  presence (KB-CPP-091, 092), and new rules KB-ARCH-045 to 049 cover the three homes of shared code, one owner per
  bus and manager, the two-stage safe stop, compile-time hot paths and the mission and service targets (proposed,
  enforced from 2027-03-01). Layout, naming, include, CI and governance rules lose kb-hal-common, `Base*`,
  `bsp_bind/` and the board facade (KB-ARCH-001 to 005, 008, 010, 016, 017, 021, 022, 025 to 029, 037, 039,
  KB-CPP-013 to 015, 018, 025, 027, 059, 073, 074, 086, 097, KB-REPO-007, 010, 012, 020, 027, KB-CI-013, 014,
  KB-GIT-030, KB-AGT-022, KB-BLD-020, KB-HW-007, 015, 019, KB-TST-013, 014). Retired, IDs kept: KB-ARCH-020
  (replaced by KB-ARCH-045), KB-ARCH-023 (by KB-ARCH-024), KB-CPP-017 (by KB-ARCH-009), KB-CPP-063 (by
  KB-CPP-132), KB-CPP-065 (by KB-ARCH-019), KB-CPP-069, KB-CPP-070, KB-CPP-071 (by KB-ARCH-011), KB-CPP-093 (by
  KB-CPP-067), KB-CPP-094 (by KB-ARCH-026).
- Repository governance and the driver migration checklist create chip drivers in the `kokeb-labs-drivers`
  organisation (`gh repo create kokeb-labs-drivers/driver-<chip> --template kokeb-labs/driver-template`); libraries
  stay in `kokeb-labs`.
- The MISRA matrix names CodeQL (`by: codeql`, a new verification method) for the 168 guidelines whose
  queries the ci-tools tool validation proves: 73 decided by it (decidable, translation-unit scope, every query
  passing with no recorded anomaly), 95 partial, each citing its requirement and anomaly ids. Nothing was removed:
  the review and commercial-checker steps stay. Rule 8.2.3's clang-tidy check is partial (it misses a cast below
  the first pointer level), so the rule gains a review step.
- KB-CPP-053: a mapping switch lists every enumerator and ends with `default: break;` before its fallback (MISRA
  C++ Rule 9.4.2 requires the default for a scoped enumeration); `-Wswitch-enum` keeps a new enumerator a warning.
  The matrix's review text of Rule 9.4.2 and Standards > Errors say the same; the old "no default" reading was
  wrong.
- New deviation record MD-CPP-009 (Rule 19.0.3): the one `#include "../src/<name>.ipp"` that ends an umbrella
  header.
- MD-CPP-001 now names exactly what it covers: the features the C++20 profile allows, under its guidelines. A
  forbidden or deprecated feature, or anything from C++23 or later, is a violation of Rule 4.1.1 even where a
  toolchain's dialect accepts it. Its mitigation adds the strict-dialect build and the profile's source checks.
- The MISRA matrix's verification of Rules 0.1.2, 4.1.1, 4.1.2, 6.2.1, 7.0.4, 8.7.1, 9.4.2, 9.5.1 and 21.6.1 names
  the profile's checks and flags. KB-CPP-001 also names `cpp20-profile/cmake-extensions` and `strict-dialect`.
- `config/.clang-tidy`: `bugprone-dangling-handle` watches `std::span`; `modernize-use-std-format` and
  `modernize-use-std-print` are off, so the tool never suggests what the profile forbids. The safety profile is
  regenerated.
- Rule ids may carry digits in the area (`KB-CPP20-001`).

- 22 rules from testing the migrated drivers on hardware, all `proposed` and enforced from 2027-03-01: replies
  proven before they are decoded (KB-ARCH-042), pipelined exchanges inside one call (KB-ARCH-043), idempotent,
  bounded and counted retries (KB-ARCH-044), line patterns that are never data (KB-CPP-116), an active identity
  check (KB-CPP-117), resync after a failed transfer (KB-CPP-118), one latch for clear-on-read flags (KB-CPP-119),
  setters that update the copy after success (KB-CPP-120) and change only what they name (KB-CPP-121), whole
  writes of control registers (KB-CPP-122), bus requirements as `constexpr` (KB-CPP-123), a bounded wait for ready
  (KB-CPP-124), the variant confirmed first (KB-CPP-125), operating ranges without silent clamps (KB-CPP-126),
  non-measurements as errors (KB-CPP-127), conversions from the actual setting (KB-CPP-128), single-shot raw
  access and the last raw reply (KB-CPP-129), I2C NACK-by-design, no empty probe and repeated START (KB-CPP-130),
  load diagnostics only on loaded channels (KB-CPP-131), hardware findings as model faults with an independent
  model (KB-TST-030), control outputs inactive before enable (KB-HW-018) and port conformance for the shared-bus
  faults (KB-HW-019). The driver contract gains Bus requirements, Replies, retries and resynchronisation, State,
  shadows and latches, Start-up, and Values and diagnostics.
- `checks/source_checks.py`: the source checks `include-guards`, `bus-requirements` and `raw-access`, with a
  `selftest` that handbook CI runs and a `guard` command that prints the guard a header needs. Standard library
  only, so a repository's CI can run it as it is.
- The safety-level clang-tidy profile, `config/.clang-tidy-safety`, generated by `checks/misra_matrix.py gen` from
  `config/.clang-tidy` and the MISRA matrix and checked for staleness in CI; `misra_matrix.py tidy` lists which
  checks are on at every level and which at the safety level only.

- The MISRA C++:2023 (TC1:2026) compliance matrix, `compliance/misra-cpp-2023.yml`: all 179 guidelines with
  MISRA's category, decidability and scope, our own summary, whether it applies, the category we enforce (seven
  raised above MISRA's) and how each is verified. Eight project-wide deviations in
  `compliance/misra-cpp-2023-deviations.yml`, starting with C++20 itself (MD-CPP-001). `checks/misra_matrix.py`
  validates both on every pull request and keeps the counts on the Coding standards page current.

### Changed

- KB-CPP-019 now requires `#ifndef` include guards instead of `#pragma once` (owner decision, MISRA C++:2023 Rule
  19.2.1), named `<NAME>_<FILE_STEM>_<EXT>` (`ADS7952_TYPES_HPP`), with no reserved names and no `#pragma` of any
  kind; checked by `include-guards`. The MISRA matrix entries for Rules 19.2.1 and 19.6.1 are now decided by that
  check, and their open findings are closed.
- KB-CPP-047 fixes the names and meanings of the common chip-specific codes `NoDevice`, `Pin` and `NotReady`;
  KB-CPP-058 adds "clear or report faults latched before the start"; KB-CPP-038 adds "status bits by meaning".
- `config/.clang-tidy` turns on the cheap checks the MISRA matrix relies on: `hicpp-signed-bitwise` (with
  `IgnorePositiveIntegerLiterals`), `readability-uppercase-literal-suffix` (L, LL, UL, ULL), `misc-no-recursion`,
  `misc-static-assert`, `misc-definitions-in-headers` (`.ipp` is a header), `misc-unconventional-assign-operator`,
  `hicpp-no-assembler`, `hicpp-multiway-paths-covered`, `fuchsia-virtual-inheritance`, `cert-*`, and no longer
  turns off `cppcoreguidelines-pro-type-union-access`, `cppcoreguidelines-pro-type-vararg` (the `Log` hook takes a
  plain string; the driver contract said it was printf-shaped) or `portability-avoid-pragma-once`.

- New rule KB-ARCH-041 (proposed, enforced from 2026-12-01): extra read-back and verification in a driver are
  chosen per call with a `Verify` argument that defaults to `Verify::None`; the driver contract gains
  "Verification is opt-in".

- Migration checklist: four findings from the AT25040B migration (an active identity check, a confirmed idle
  status, WP parked after every call, the scaffold's full stop).
- The handbook is public: CI publishes the site from `main` to <https://kokeb-labs.github.io/handbook/>.

### Added

- Migration checklist: "Drivers that are already proven on hardware". Hardware evidence belongs to the old code at
  a commit, on a board, by a procedure; a rewrite records it in `docs/limitations.md`, turns each hardware quirk
  into a model fault and a test, checks the firmware's real calls, and claims "verified on hardware" only after the
  same bench procedure. Also a fuzz-target step, and the pilots' new findings (a lost-frame OTP burn found by
  fuzzing, the output-latch read-back, the plain-text `Log()` hook, Pages on private repositories).

- The handbook as data: rules in `rules/*.yml` with IDs, levels, scope and verification; the check registry; the
  repository kinds and assurance levels; `checks/handbook.py` to validate the rules and generate their pages and
  the coverage report.
- Pages on how rules work, assurance levels (standard, high, safety), deviations and waivers, coding standards
  (MISRA C++:2023, MISRA C:2025, CERT, C++ Core Guidelines), evidence for regulated products, and IEC 62304.
- The engineering standard, decision records 0001 to 0015 and checklists, moved from `kokeb-labs/.github`.
- 402 rules in 11 areas (architecture, C++, C, hardware and porting, build, testing, documentation, repository, Git,
  CI, agents), converted from the Kokeb engineering standard and the HardFOC development handbook, with conflicts
  resolved in favour of the Kokeb standard; 3 duplicates retired. 270 are `must` rules: 76 checked by a tool today,
  159 naming a planned check, 35 verified in review.
- 53 HardFOC-only rules in `hf-supplement/`, validated against the same registry.
- 134 checks in the registry: 15 implemented, the rest planned and listed on the coverage page.
- The generator escapes Markdown in rule text, so names like `<chip>` and `KB_` render as written.
- Decision records 0016 to 0020: virtual functions only at three run-time boundaries; the target library subset
  replaces "freestanding"; `sdkconfig.defaults` only, the effective `sdkconfig` attached to releases; datasheets
  referenced by revision and SHA-256, never committed; complexity limits and coverage floors per assurance level.
- Rules for complexity (KB-CPP-115), MC/DC at safety level (KB-TST-027), justified coverage gaps (KB-TST-028) and
  mutation testing (KB-TST-029); the coverage floor now says how coverage is measured.

- The complexity, coverage and sanitizer checks are implemented by ci-tools' `ru-host-quality` (v1.2.0); rules
  KB-CPP-115 (complexity), KB-TST-003 (sanitizers), KB-TST-004 (coverage floors) and KB-TST-027 (MC/DC at safety
  level) are active.

- Phase A checks are implemented: the handbook declaration and waivers, the driver root layout, `driver.yml`,
  banned code patterns (heap, exceptions and RTTI, virtual functions in drivers, `file(GLOB)`, C++20), the target
  library subset of headers and committed `sdkconfig` or PDFs (ci-tools `ru-handbook-check`); Doxygen failing on
  warnings (`ru-mkdocs-publish` with the repository's Doxyfile); and Cortex-M builds (`ru-cross-build`). Ten rules
  become active: KB-REPO-002, 003, 005, 016 and 018, KB-BLD-002, KB-CPP-012, KB-DOC-004 and 035, KB-TST-005.
  Must rules checked by a tool: 98 of 274.
- A parametric check can list `implemented_params`: only those parameters count as checked.

### Fixed

- The five conflicts found while loading the rules are settled, and the affected rules and pages agree. The
  switch-default "conflict" was not one: clang-tidy's check covers only non-enum switches.
