# ADR-0033: Repositories of a product with its own board

- Status: Proposed. The owner decides
- Date: 2026-12-31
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

1. **A new kind `product`**: requirements and risks, case, labels, documents, test procedures, release list. No firmware.
   Its layout is the one that the product generator makes. The rule for the layout follows after two
   more products have used it.
2. **Names and homes.** Product `<name>` in the organisation of its product line. `board-<name>` in
   `kokeb-labs-boards`, `bsp-<name>` with the other board support packages, `app-<name>` in `kokeb-labs-platform`.
   ADR-0027 gets this line; the rest of its table stays.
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
   through the published header and the memory map. The rule text changes when this record is accepted.

## Consequences

- `.kokeb/handbook.yml` can name the kind of every repository of a product.
- The product contract gets a first section that says for which class it holds.
- One template to maintain for board support packages, with two variants.
- Until this record is accepted, the generator makes the set as described and marks nothing as conforming to it.

## Alternatives rejected

| Option | Why not |
| --- | --- |
| One repository for everything | A public board and private firmware could not have different readers; a board revision would tag the firmware |
| Require kb-core for every controller | A small unit with one task would carry a framework larger than its application |
| Loader code in the port of the application | A loader is frozen in the field and runs before clocks and interrupts of an application exist. It must not follow each change of the port |
| A separate template for each product type | The types differ in first needs and questions, not in layout. One generator with a list of types covers them |

## Questions for the owner

- Is `kokeb-labs-platform` the home of all applications, or only of those without a product line of their own?
- Is the class *small* limited by memory size, or by the absence of an RTOS? The proposal uses the second.
