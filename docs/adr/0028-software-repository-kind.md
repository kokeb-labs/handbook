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
   - `robot` (KB-REPO-029): the design of one robot or of a robot family. A family repository (`robot-eskista`:
     EB1, EB2, ...) holds `robots/<id>/` with `cad/`, `models/` (URDF, MJCF, USD, glTF for the web), `electronics/`,
     `bom/`, its own `docs/` and a `manifest.yaml`, beside `common/` (parts shared by variants), `vendor/`, `src/`
     (software that runs on the robot or drives it), `docs/` (the family's documentation site), `tests/`, `tools/`
     and `_config/`. A single-robot repository has the four design folders at the root. It is the **source of truth**
     for its models. Hardware files are CERN-OHL-P-2.0, software MIT (ADR-0009).
   - `assets` (KB-REPO-030): the **published** collection others pin as a submodule (`robot-assets`), generated
     from the robot repositories by a tool, never edited by hand. Each `robots/<id>/manifest.yaml` names the source
     repository and commit and lists every file with its SHA-256, so a consumer can verify what it pinned and trace
     it to the CAD it came from. A file over 50 MB is refused.
   - **Large files (KB-REPO-031).** CAD and model binaries over 1 MiB are Git LFS objects, declared in
     `.gitattributes`. CI checks out with LFS off, and the docs build uses the small GLBs, so quota is spent only
     where files are needed. Vendor material sits in `vendor/<name>/` with a `SOURCE.yaml` (origin, licence,
     `redistributable`, SHA-256); a repository holding material that is not redistributable stays private.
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
