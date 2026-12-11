# ADR-0028: Repository kinds `software`, `robot` and `assets` for host applications and robotics

- Status: Proposed
- Date: 2026-12-11
- Relates to: [ADR-0011](0011-repository-root-layout.md), [ADR-0026](0026-firmware-source-folder.md), [ADR-0027](0027-organisation-map.md)

## Context

The handbook has seven kinds. `driver`, `library`, `hal` and `firmware` are C++ that runs on a microcontroller or
its PC model, with layouts fixed by ADR-0011 and ADR-0026. `tooling` is "scripts, CLIs and CI tooling that never run
on a target" and `docs` and `template` are what they say. A robotics repository such as the SOLIDWORKS exporter is
none of these: it is a host application in Python and C# (a CAD add-in, an exporter, a simulator front end) with
its own installer and release, and no microcontroller. Declared as `tooling` it would carry no layout, no required
files beyond KB-REPO-001 and no CI gate; declared as `firmware` it would be asked for `firmware/` and a HAL.

## Decision

1. **A new kind `software`**: an application, library or toolset that runs on a PC, a server or a phone, in any
   language, and never on a target microcontroller. A repository that ships a program an end user installs or
   runs is `software`; a script a repository's own CI calls stays `tooling`.
2. **Layout (KB-REPO-028).** The root holds `src/` (everything shipped: one folder per package, project or app),
   `tests/`, `docs/`, `examples/`, `tools/` (scripts for developers and CI), `packaging/` (installer, release
   scripts, no binaries), `_config/` (tool configuration), `.github/`, `.kokeb/` and the files KB-REPO-001
   requires, plus `AGENTS.md`. A manifest the language insists on (`pyproject.toml`, a solution file,
   `package.json`) and its lock file may sit at the root and are listed in `AGENTS.md` (KB-REPO-005). A
   language-specific folder (`solidworks/`, `app/`) is not a root folder: it is `src/<name>/`.
3. **Required files.** `README.md` (what it is, install, one runnable example, status), `LICENSE`, `CHANGELOG.md`,
   `.github/CODEOWNERS`, `.kokeb/handbook.yml` (`kind: software`), `AGENTS.md`, and a `docs/` site that builds with
   `kokeb-docs`. Diagrams are committed SVG in the Kokeb brand with a light and a dark variant; Mermaid is not used.
4. **CI gate.** One required job, `gate`, which fails when any of these fails: the handbook check, format and lint
   of every language in `src/` (`ruff` for Python, `dotnet format` for C#), the unit tests, the docs build in
   strict mode, the figure and no-Mermaid check, a build of the installer or package where there is one, and a
   scan for secrets and tracked binaries over a size limit. A job that needs a licensed tool (the CAD host) is
   a separate, non-required workflow run on the owner's machine.
5. **Applicable rules.** Only rules whose `applies` names `software` or `all` apply to it. The C++ target rules
   (`KB-CPP-*`, driver layout, MISRA) do not. Level is `standard` unless the owner sets another.
6. **Enforcement.** `handbook-check` implements the layout and the declaration for the kind. KB-REPO-028 is
   `proposed` and warns until 2027-03-01, like the other layout rules.

7. **Two more kinds for what is not software.**
   - `robot` (KB-REPO-029): one robot's design. Root: `cad/`, `models/` (URDF, MJCF, USD, glTF for the web),
     `electronics/`, `bom/`, `src/` (software that runs on the robot or drives it), `docs/`, `tests/`, `tools/`,
     `_config/`. At least `cad/` or `models/`. Hardware files are CERN-OHL-P-2.0, software MIT (ADR-0009).
   - `assets` (KB-REPO-030): a versioned collection others pin as a submodule (`robot-assets`). Root: `robots/<id>/`
     each with a `manifest.yaml`, an index file at the root, `docs/`, `tools/`, `_config/`, `.gitattributes`.
     Large binaries go through Git LFS or a release asset, never plain history; a file over 50 MB is refused.
8. **Seeing the model.** A repository that holds a 3D model shows it in its docs site: a decimated GLB made in CI from
   the source mesh (never the source mesh itself), shown by one lazy-loaded viewer with a static SVG or PNG poster
   in the Kokeb brand as the fallback, so the page stays inside the Lighthouse budget and reads on a phone. The
   source CAD and full-resolution meshes never ship in the site.

## Consequences

- A robotics repository has a defined target to converge on, and an audit can list what is missing.
- Existing repositories change by one `git mv` commit plus the new files; no content rewrite is forced.
- `profiles.yml`, `how-rules-work.md`, the ci-tools `KINDS` list and `rules.json` gain one kind.

## Alternatives rejected

| Option | Why not |
| --- | --- |
| Declare robotics repositories `tooling` | No layout or gate; "never runs on a target" says nothing about end-user applications |
| One kind per language (`python`, `dotnet`, `web`) | The standard is about repository shape and gates, not language; language checks are a list inside the gate |
| Reuse `firmware/` as the source folder | `firmware/` means compiled into an image (ADR-0026); software is not |
