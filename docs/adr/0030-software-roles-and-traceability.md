# ADR-0030: Software roles and end-to-end traceability

- Status: Proposed
- Date: 2026-12-13
- Relates to: [ADR-0028](0028-software-repository-kind.md)

## Context

The `software` repository kind deliberately covers host applications, libraries and tools without encoding a
language or packaging system. Robotics makes the lifecycle differences inside that kind visible: a desktop app,
native add-on, cloud integration, workbench, shared library and interchange specification have different hosts,
release channels and validation boundaries. Making each one a repository kind would multiply layouts and checker
profiles even though they need the same source, test, documentation and CI shell.

The same products also form a connected system. A source adapter produces an interchange package, a shared library
validates and exports it, an application refines it, and robot assets and hardware bridges consume it. A green test
in one repository does not by itself show which requirement, interface version, fixture, host or downstream release
was exercised. The system needs traceability proportionate to risk without claiming certification or validation
that was not performed.

## Decision

1. `app`, `addon`, `integration`, `workbench`, `library` and `spec` are **software roles**, not repository kinds.
   Every such repository remains `kind: software` and declares one primary role in its README and
   `.kokeb/handbook.yml` metadata when the checker supports it. A repository may describe secondary capabilities,
   but one primary role determines its release channel and host-validation plan.
2. A connected product keeps stable requirement IDs, interface and schema version records, a verification matrix,
   dependency and consumer maps, provenance and risk records, and change-impact notes. Evidence links requirements
   through interfaces and implementation to tests, validation runs, releases and downstream consumers.
3. Evidence says exactly where it came from. Automated, simulated, mocked, proprietary-host, target-runtime and
   physical-hardware results are separate labels. A missing host application, credential, runtime or robot is an
   explicit `not run` result, never inferred from a unit test.
4. A release records the source commit, inputs and dependency locks, supported interface ranges, test and
   conformance results, known losses and anomalies, checksums, notices, SBOM and build provenance where the release
   tooling supports them. Repositories publish only evidence generated from the released commit.
5. This process is inspired by high-assurance design controls. It does not establish medical-device, functional-
   safety or other regulated compliance, certification, approval or suitability for a safety function.

## Consequences

- Repository layout and automated handbook rules remain coherent under the existing `software` kind.
- Integration catalogs can compare independently versioned products without pretending their host checks are equal.
- Cross-repository changes require more disciplined requirement IDs, compatibility ranges and impact records.
- Proprietary-host and hardware validation remain owner-operated evidence and can block a release without blocking
  ordinary pull-request tests.

## Alternatives rejected

| Option | Why not |
| --- | --- |
| Add one repository kind per software role | The roles share a layout and gate; multiplying kinds adds checker drift without improving evidence |
| Treat a passing adapter unit test as host validation | A mock cannot establish installation, extraction or UI behavior in a proprietary host |
| Apply safety-process terminology without a status boundary | It invites unsupported compliance and certification claims |
