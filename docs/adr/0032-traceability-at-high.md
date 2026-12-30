# ADR-0032: Requirements traced to tests from level high

- Status: Proposed
- Date: 2026-12-30
- Relates to: [ADR-0030](0030-software-roles-and-traceability.md), [Evidence](../evidence.md)

## Context

The handbook asked for requirement traceability only at level safety. No component is at that level, so no component
had it. Drivers are at level high and are what product teams build on. Their promises are written on the contract page
and their tests are thorough, but nothing shows which test proves which promise, or that every promise has a test.
Tracing the first driver found promises that no unit test checked.

## Decision

1. From level **high**, a component keeps `docs/requirements.yml`, and each requirement names its source and has a test.
2. A test names its requirements in one comment line, `// Verifies: REQ-<component>-NNN`. Code carries
   `// Implements:` for **safety requirements** only.
3. A requirement has a version. A tag for an older version is a finding.
4. Only a person approves requirements. Everything else, the matrix included, is generated.
5. Results come only from the CI test run. Hardware is a separate column, "not run" until a bench record exists.
6. The check starts as **report only**, on one pilot driver. A later decision makes it a gate and adds a rule ID.

## Consequences

- A driver gains one hand-written file and one comment line per test.
- The contract page's promises can be generated from the same file, so the two cannot disagree.
- A complete matrix is not a certification, and it does not show that the list of requirements is complete.

## Alternatives rejected

| Option | Why not |
| --- | --- |
| Keep traceability at safety only | No component would have it, and the evidence is missing where products need it |
| A requirements tool such as StrictDoc or Doorstop | More to install and learn than one YAML file and one checker, for the same matrix |
| `Implements:` for every requirement | Most requirements of a small driver are met by the whole class; the tag would add noise and prove nothing |
| Results committed to the repository | They would be out of date with the next commit, and could be edited by hand |
