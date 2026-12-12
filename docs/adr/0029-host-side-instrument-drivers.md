# ADR-0029: A driver for an instrument controlled from a PC is a `software` repository named `driver-*`

- Status: Proposed
- Date: 2026-12-12
- Relates to: [ADR-0012](0012-unbranded-drivers.md), [ADR-0027](0027-organisation-map.md),
  [ADR-0028](0028-software-repository-kind.md)

## Context

`kokeb-labs-drivers` holds chip drivers: C++20 that runs on a microcontroller, kind `driver`, with `driver.yml`,
`inc/`, CMake and the target library subset ([ADR-0011](0011-repository-root-layout.md),
[ADR-0017](0017-target-library-subset.md)). ADR-0027 names such a repository `driver-<chip>` and says what the
organisation holds: "chip drivers, MCU ports, `bsp-*`". ADR-0028 added the kind `software` for programs that run on
a PC and never on a target.

A first repository fits neither text. `driver-mcc-usb-erb24` is a Python driver, command line and test backend for a
USB relay board that a PC controls through the vendor's library. Its reader is someone who picks a part to control, as
for any driver, but it has no microcontroller, no `inc/`, no CMake and no `driver.yml`, and none of the C++ rules
(MISRA, the target subset, no heap) mean anything for it. Declared as `driver` it would fail KB-REPO-006 and
KB-REPO-018 for files that cannot exist; named `app-*` or `lib-*` it would be hard to find; put in `kokeb-labs` it would
be away from the people who look for drivers.

## Decision

1. A driver for a board, instrument or device that is **controlled from a PC or a single-board computer** (in any
   language, through a vendor library or a protocol) is a **`software`** repository
   ([ADR-0028](0028-software-repository-kind.md), KB-REPO-028). `.kokeb/handbook.yml` says `kind: software`.
2. It is **named `driver-<vendor>-<model>`** (or `driver-<chip>` when there is one chip), as `driver-alicat-basis2`
   is. The name says what it is; the kind says how it is built. The brand rule of
   [ADR-0012](0012-unbranded-drivers.md) is about the organisation's own prefix, not the vendor and model, so
   a vendor name in the repository name is allowed. A trademark notice says the project is independent of the vendor.
3. It lives in **`kokeb-labs-drivers`**: the audience is the same, people who pick a part. The registry entry
   (`org/repos.json`) says `"kind": "software"`, so a reader of the registry can tell the two apart.
4. **The `driver` rules stay with the kind `driver`.** KB-REPO-006, KB-REPO-018 (`driver.yml`) and the C++ rules apply
   to kind `driver` only and do not change. A host-side driver follows the `software` layout and gate: `src/`,
   `tests/`, `docs/`, `.kokeb/handbook.yml`, `AGENTS.md`, a `gate` job.
5. **Hardware-free tests are the norm.** A host-side driver reaches its device through a small interface that a test
   can replace, so CI needs neither the device nor the vendor's native library, and the README states plainly whether
   anything was verified on hardware.
6. **Third-party terms.** A vendor library and its udev or driver files are dependencies, not part of the repository
   ([KB-REPO-019](../rules/repo.md#kb-repo-019)): the licence of each is recorded, and none is redistributed unless its
   licence allows it and it lives under `third_party/`.

## Consequences

- No new kind and no new rule: the checker already accepts `software` in the drivers organisation, and the repository
  passes it as `software`. The change is in words, so the next host-side driver does not need an argument.
- ADR-0027's table row "chip drivers, MCU ports, `bsp-*`" reads as "chip drivers (and host-side instrument drivers)";
  the rest of that ADR is unchanged.
- The `driver-template` is for target drivers. A host-side driver starts from the `software` layout and, for
  Python, from the pattern of an existing `software` repository.

## Alternatives rejected

| Option | Why not |
| --- | --- |
| Declare it `driver` | Its layout and C++ rules cannot be met; a waiver for each would say nothing |
| Name it `app-<name>` | It is a driver, not an application; people who look for drivers would not find it |
| Put it in `kokeb-labs` or the robotics organisation | The audience is the drivers' audience; the robotics organisation is for robot tools |
| A new kind `host-driver` | The standard is about shape and gates, not language ([ADR-0028](0028-software-repository-kind.md)); `software` already carries them |

## Open question for the owner

Whether the first such repository, `driver-mcc-usb-erb24`, keeps the vendor prefix `mcc` or becomes `driver-usb-erb24`.
Either passes the checker.
