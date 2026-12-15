# Software repositories

What a repository of kind `software` contains: a host application, library or toolset in any language that runs on a
PC, a server or a phone and never on a target microcontroller ([ADR-0028](../adr/0028-software-repository-kind.md)).
Robotics tools, simulators and desktop or phone applications are of this kind. Which organisation holds it is
decided by [ADR-0027](../adr/0027-organisation-map.md).

## Layout

```text
<repo>/
├── src/                  everything shipped: one folder per package, project or app
│   └── <name>/
├── tests/   docs/   examples/   tools/   packaging/   _config/
├── .github/CODEOWNERS   .github/workflows/   .kokeb/handbook.yml
└── README.md   LICENSE   CHANGELOG.md   AGENTS.md   (+ a manifest the language insists on)
```

- `packaging/` holds the installer and release scripts, never a built binary. `tools/` is for developers and CI.
- A manifest or lock file the language needs at the root (`pyproject.toml`, a solution file, `package.json`) is
  allowed and listed in `AGENTS.md` with the tool that insists on it (KB-REPO-005).
- Test data and meshes that are inputs live under `tests/data/` or `examples/`; a large binary is never committed
  (use a release asset or a data repository).

## What every software repository declares

`.kokeb/handbook.yml` with `kind: software`, a `CODEOWNERS` file, and an `AGENTS.md` that says how to build, test
and release. The README has what it is, how to install it, one runnable example and its status.

### Software roles

Every software repository has one primary lifecycle role. Roles refine the existing `software` kind; they do not
create new layouts or handbook profiles.

| Role | Product boundary | Release and validation boundary |
| --- | --- | --- |
| `app` | User-facing desktop, web, mobile or server product | Application installer, package or deployment |
| `addon` | Extension installed into a named host | Host version and marketplace or installer |
| `integration` | Connector across a service or API boundary | API contract, authentication model and deployment |
| `workbench` | Host-specific workspace or tool collection | Host package manager and supported host versions |
| `library` | Reusable runtime or headless implementation | Language package and public API compatibility |
| `spec` | Versioned schema, protocol or interchange contract | Specification version, bindings and conformance suite |

The README states the primary role, host or runtime, release channel, supported interface ranges and known losses.
An add-on, integration or workbench keeps the host-dependent boundary thin enough to test its mapping and business
logic without the host. Host-free tests do not count as host validation.

## Product traceability

A connected product keeps these records in version control, using formats that its local checks can validate:

- stable product and interface requirement IDs with source, rationale and owner;
- interface or schema versions and explicit compatibility ranges;
- implementation and test links for every requirement, plus a verification matrix that records result and evidence;
- dependency and downstream-consumer maps, including pinned robot assets and source provenance;
- risks, known losses and anomalies with impact, mitigation and status;
- change-impact notes for interface, requirement, dependency or product-boundary changes; and
- release evidence that identifies the exact commit, inputs, generated artifacts and applicable checks.

Traceability is bidirectional: a requirement reaches an implementation and a test, while a test, interface and
release artifact point back to the requirements they verify. Cross-repository evidence uses immutable commit, tag,
release or artifact identifiers rather than a branch URL.

### Validation status

Evidence labels its environment as one of `automated`, `simulated`, `mocked`, `host`, `target-runtime` or `hardware`.
It records the version, platform, date, input or fixture, result and durable evidence link. `Host not available`,
`credentials not configured`, `runtime load not run` and `hardware not run` are valid, explicit outcomes. They are
never converted into a pass because schema, mock or syntax checks succeeded.

This traceability model borrows useful controls from high-assurance development. Unless a product has a separate,
approved compliance plan, it makes no claim of medical-device or safety-standard compliance, certification,
regulatory approval, clinical safety or physical-hardware validation.

## Release evidence

A release records the source commit and tag, toolchain and dependency locks, supported interface ranges, test and
conformance summaries, validation-status matrix, known losses and anomalies, release notes and checksums. Where the
tooling supports them, it also includes an SBOM, notices and signed build provenance. Evidence is regenerated from
the release commit; copied or hand-edited results from another revision are not release evidence.

## The gate

One required job, `gate`, fails the pull request when any of these fails: the handbook check, format and lint per
language, the unit tests, the strict docs build, the figure and no-Mermaid check, the installer or package build,
and a scan for secrets and oversized tracked binaries. A step that needs a licensed tool runs on the owner's
machine in a separate workflow that is not required.

## Documentation

A docs site built with `kokeb-docs`; diagrams are committed light and dark SVG in the Kokeb brand, readable at
phone width.

## Host-side drivers

A driver for a board, instrument or device that a PC controls (a Python package over a vendor library, say) is
kind `software`, named `driver-<vendor>-<model>`, and lives in `kokeb-labs-drivers`
([ADR-0029](../adr/0029-host-side-instrument-drivers.md)). It follows this page's layout and gate, not the C++ driver
layout: no `driver.yml`, no `inc/`, no CMake. It reaches the device through an interface a test can replace, so CI
needs neither the device nor the vendor's library, and its README says whether anything was verified on hardware.

## Robot repositories

`robot-<name>` ([ADR-0028](../adr/0028-software-repository-kind.md), KB-REPO-029): the design of a robot or a robot
family, and the source of truth for its models.

```text
robot-<family>/
├── robots/<id>/          one folder per robot (eb1, eb2, ...)
│   ├── cad/   models/   electronics/   bom/   docs/
│   └── manifest.yaml     what this robot is, its parts, its files
├── common/               parts shared by variants
├── vendor/<name>/        third-party material, each with a SOURCE.yaml
├── src/   docs/   tests/   tools/   _config/   .gitattributes
└── README.md   LICENSE   CHANGELOG.md   AGENTS.md
```

A repository for a single robot has `cad/`, `models/`, `electronics/` and `bom/` at the root. `cad/` holds the source
CAD, `models/` what simulators read (URDF, MJCF, USD) and the web GLB, `src/` software that runs on the robot or
drives it. Hardware files are CERN-OHL-P-2.0; software is MIT.

## Assets repositories

`robot-assets` (KB-REPO-030) is the published collection others pin as a submodule, generated from the robot
repositories by a tool: `robots/<id>/` each with a `manifest.yaml` that names the source repository and commit and
lists every file with its SHA-256, an index file at the root, `docs/`, `tools/`. A tracked file over 50 MB is refused.

## Large files

CAD and model files over 1 MiB (STL, STEP, SLDPRT, SLDASM, 3MF, GLB, USD and so on) are Git LFS objects, declared in
`.gitattributes` (KB-REPO-031). CI checks out with LFS off unless a job needs the files; the docs site is built from
the small GLBs, so the storage and bandwidth quota is spent where it is needed. Third-party material lives in
`vendor/<name>/` with a `SOURCE.yaml` (origin, licence, `redistributable`, SHA-256); a repository that holds material
that is not redistributable stays private.

## Showing a 3D model

The docs site builds a decimated GLB from the source mesh in CI and shows it with one viewer that loads on a click,
with a poster image in the Kokeb brand as the fallback. The source CAD and full-resolution meshes stay out of the
site, so the page keeps its size budget and reads on a phone.
