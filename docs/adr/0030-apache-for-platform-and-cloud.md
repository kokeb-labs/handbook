# ADR-0030: Apache-2.0 for the platform and cloud; MIT for drivers and small libraries

- Status: Accepted; amends [ADR-0009](0009-licensing.md)
- Date: 2026-12-13
- Relates to: [ADR-0013](0013-kb-core-monorepo.md), [ADR-0015](0015-solo-maintainer-governance.md),
  [ADR-0027](0027-organisation-map.md)

## Context

[ADR-0009](0009-licensing.md) made every firmware, library, driver and tooling repository MIT. It was written for
drivers and small libraries, which are short, combined into many firmware images, and best kept under the shortest
permissive licence.

The platform repositories are different. Pulsar (the Linux platform, `kb-pulsar`), Nebula (the fleet cloud,
`kb-nebula`), Probe (the device agent, `kb-probe`) and kb-core (the RTOS and MCU runtime) are large bodies of code
that products are built on. Pulsar and Nebula already declare Apache-2.0 in their `LICENSE`, SPDX headers and
package manifests. For code of this size, Apache-2.0 gives users an explicit patent grant, ends that grant for anyone
who sues over patents in the work, and carries attribution through a `NOTICE` file. It stays permissive, so closed
products can still use the platform without releasing their own code.

## Decision

- **Platform and cloud are Apache-2.0**: `kb-pulsar`, `kb-nebula`, `kb-probe` and `kb-core`. Each carries the Apache
  License 2.0 text in `LICENSE`, a `NOTICE` naming Kokeb Labs as the copyright holder, and `Apache-2.0` in the README,
  package metadata and SPDX headers.
- **Drivers, small libraries and tooling stay MIT**, as [ADR-0009](0009-licensing.md) says.
- **Hardware designs stay CERN-OHL-P-2.0.**
- Code copied in from elsewhere must be compatible with the licence of the repository it goes into, and keeps its own
  licence and notice under `third_party/`.
- Contributions still come in under the repository's licence with a DCO sign-off and no CLA
  ([ADR-0015](0015-solo-maintainer-governance.md)). The licences still cover the work, not the Kokeb Labs name or
  logos.

## Consequences

- MIT drivers combine freely into Apache-2.0 kb-core and Pulsar images; a firmware image built on kb-core is
  distributed under Apache-2.0 and keeps the drivers' MIT notices.
- kb-core changes its `LICENSE` from MIT to Apache-2.0 and adds a `NOTICE` in its own change.
- The `org-standard-files` check accepts only MIT today; it needs to accept Apache-2.0 for the four platform
  repositories, or those repositories need a waiver until it does.
- A repository's README licence line, `LICENSE` and package manifests still name the same licence (KB-DOC-018).
