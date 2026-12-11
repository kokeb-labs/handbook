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

## The gate

One required job, `gate`, fails the pull request when any of these fails: the handbook check, format and lint per
language, the unit tests, the strict docs build, the figure and no-Mermaid check, the installer or package build,
and a scan for secrets and oversized tracked binaries. A step that needs a licensed tool runs on the owner's
machine in a separate workflow that is not required.

## Documentation

A docs site built with `kokeb-docs`; diagrams are committed light and dark SVG in the Kokeb brand, readable at
phone width.

## Robot repositories

`robot-<name>` ([ADR-0028](../adr/0028-software-repository-kind.md), KB-REPO-029): one robot's design.

```text
robot-<name>/
├── cad/   models/   electronics/   bom/   src/   docs/   tests/   tools/   _config/
└── README.md   LICENSE   CHANGELOG.md   AGENTS.md
```

`cad/` holds the source CAD and `models/` what simulators read (URDF, MJCF, USD) and the web GLB. `src/` is software
that runs on the robot or drives it. Hardware files are CERN-OHL-P-2.0; software is MIT.

## Assets repositories

`robot-assets` (KB-REPO-030) is a collection others pin as a submodule: `robots/<id>/` each with a `manifest.yaml`,
an index file at the root, `docs/`, `tools/`. Large binaries go through Git LFS or a release asset; a tracked file over
50 MB is refused.

## Showing a 3D model

The docs site builds a decimated GLB from the source mesh in CI and shows it with one viewer that loads on a click,
with a poster image in the Kokeb brand as the fallback. The source CAD and full-resolution meshes stay out of the
site, so the page keeps its size budget and reads on a phone.
