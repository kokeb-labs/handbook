# ADR-0033: Repositories of a product with its own board

- Status: Accepted, as the default for now
- Date: 2026-12-31
- Decided by: the owner
- Relates to: [ADR-0022](0022-product-hals-on-kb-core.md), [ADR-0027](0027-organisation-map.md),
  [ADR-0028](0028-software-repository-kind.md), KB-REPO-012, KB-REPO-025, KB-ARCH-009,
  [product contract](../standards/product.md)

## Context

Several small products were made with four repositories each: product, board, board support package and application.
The handbook does not describe this set. Three points do not fit the present text.

- The product contract describes a repository that holds the application, on a product HAL. In practice the product
  repository holds requirements, risks, case, documents and the release list, and no firmware.
- Small controllers got plain C firmware without kb-core and without an RTOS. The contract asks for both parts of the
  stack. The board support packages are hand-written, so `bsp-template`, which wraps a vendor tool, does not fit.
- The organisation map sends applications to `kokeb-labs` or to the product line. They now live in
  `kokeb-labs-platform`, which the map does not name.

Each of the products also needed a loader. One boot framework for all of them exists.

## Decision

The owner accepted this record as the default for now. It says where a repository starts, not where it must stay. The
platform organisation is not the only possible home, and a product line may later get an organisation of its own.

1. **A new kind `product`**: requirements and risks, case, labels, documents, test procedures, release list. No
   firmware. Its layout is the one that the product generator makes. The rule for the layout follows after two
   more products have used it.
2. **Names and homes.** Product `<name>` in the organisation of its product line. `board-<name>` in
   `kokeb-labs-boards`, `bsp-<name>` with the other board support packages, `app-<name>` in `kokeb-labs-platform`.
   ADR-0027 gets this line; the rest of its table stays. These homes are defaults: a product line that gets its own
   organisation may take its boards, packages and applications with it.
3. **Two classes of firmware.** *Stack*: the product contract as it is. *Small*: plain C on a small controller, a main
   loop without an RTOS, and one page that states why. A small product follows the rules on safety state, faults, update
   and tests, and is excused from the rules that name kb-core, the HAL API and the layout of `firmware/`.
4. **A light board support package** for the class *small*: `include/`, `src/`, `ld/`, `netlist/`, `tools/gen_pins.py`,
   `tools/check_pins.py`, `tests/`. Pins come from the netlist of the board. It becomes a second variant of
   `bsp-template`, not a new template. Existing packages are not changed.
5. **One loader.** Every product with an update uses the common boot framework. A product repository has the memory map
   and keys as configuration, never a second loader.
6. **Register code of the loader.** KB-ARCH-009 gets one more permitted home: `ports/<family>/` in the boot framework
   repository, for start-up, flash, watchdog, reset cause and link of the loader. That code is part of the loader binary
   only. No application, board support package or HAL includes it or links to it; an application meets the loader
   through the published header and the memory map. The rule text follows in its own change.

## When this is looked at again

The homes in point 2 are looked at again when one of these happens:

- a product line gets its own organisation, or meets the conditions for one in ADR-0027;
- a product line becomes a company of its own, or gets other owners, administrators or customers;
- a product line needs a licence, visibility or release rhythm that its present organisation does not have;
- a repository of a product becomes public while the others stay private.

A new record then says what moves. The kinds, the firmware classes and the common loader do not depend on the homes.

## What keeps a move easy

These four points hold for every new tool, template and repository from now on:

1. **No organisation name in the code of a tool, template or build file.** The name comes from the location table, an
   argument or a variable. A default value is read from the table.
2. **One table of repository locations.** It is `org/repos.json` in the `.github` repository, which already lists the
   repositories of each organisation. A move changes the table once; the tools read it.
3. **Links that survive a transfer.** Repositories move by transfer, as ADR-0027 says, and the old name is never used
   again, because a new repository with that name ends the redirect. Documents link to the repository on GitHub, or to
   a documentation address that does not contain the organisation. Addresses on `github.io` do not follow a transfer,
   and references to reusable workflows are changed by hand.
4. **Release records name repository and commit.** Each entry has the repository as it was called on the day of the
   release and the full commit. A record is not rewritten after a move: the commit still identifies the content.

## Consequences

- `.kokeb/handbook.yml` can name the kind of every repository of a product.
- The product contract gets a first section that says for which class it holds.
- One template to maintain for board support packages, with two variants.
- The product generator makes the set as described. Its homes are the defaults of point 2.
- The texts of KB-ARCH-009, KB-REPO-012, KB-REPO-025, the product contract and the table of ADR-0027 still have to
  follow. Until then this record does not change what a gate checks.
- A move costs a transfer, one change of the location table, the workflow references and the documentation address.

## Follow-up: where this is broken today

Found on 2026-12-31 by a search for organisation names in the tools, templates and build files. Nothing here is fixed by
this record. Names in release records and in change logs are correct and stay.

| Place | What is fixed in it today | What it needs |
| --- | --- | --- |
| Product generator (private) | A table in the code with the organisations of board, package and application | Read the location table; keep the arguments |
| `board-template`: `tools/setup.py`, `tools/scaffold/` | Default organisation; links to the boards organisation in the README and agent files | Default from the table; the organisation as a placeholder |
| `driver-template`: `tools/scaffold.py`, `tools/preflight.sh` | Default organisations, organisation of the template, addresses of the handbook and scripts | Read the location table; one variable for the shared organisation |
| `driver-template`, `board-template`: `_config/mkdocs.yml` | Address of the site and of the repository | Set by the scaffold or by the docs workflow |
| `ci-tools`: `tools/docs-migrate.py`, `tools/catalog/catalog.py`, `ru-build.yml` | Organisation as a fallback, group of the catalogue, address of the build scripts | An argument or workflow input, default from the table |
| Workflows of all templates and products | `uses: kokeb-labs/ci-tools/...` | GitHub allows no variable here. A script that rewrites the references from the table |
| Library pack and controller template (private) | The source repository compared by its full name; default organisation | Compare with the table, or by commit only |
| Submodules and package sources | Full address with the organisation | Works after a transfer through the redirect; change it at the next update |
| Rule KB-DOC-005 on the documentation address, and the links in templates | `kokeb-labs.github.io/<repo>/` | A documentation address of our own, once there is a domain |
| `org/repos.json` | No entry yet for one organisation and several newer repositories | Complete it before the tools read it |

## Alternatives rejected

| Option | Why not |
| --- | --- |
| One repository for everything | A public board and private firmware could not have different readers; a board revision would tag the firmware |
| Require kb-core for every controller | A small unit with one task would carry a framework larger than its application |
| Loader code in the port of the application | A loader is frozen in the field and runs before clocks and interrupts of an application exist. It must not follow each change of the port |
| A separate template for each product type | The types differ in first needs and questions, not in layout. One generator with a list of types covers them |

## Questions

- Answered: `kokeb-labs-platform` is the home of applications by default for now, and not the only place for them.
- Open: is the class *small* limited by memory size, or by the absence of an RTOS? The record uses the second until
  the owner says otherwise.
