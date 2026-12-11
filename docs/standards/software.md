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
