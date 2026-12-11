# ADR-0027: One organisation per audience, and when a new one is created

- Status: Proposed
- Date: 2026-12-11
- Amends: KB-REPO-012 (where a product repository lives)

## Context

Kokeb Labs has three organisations (`kokeb-labs`, `kokeb-labs-drivers`, `kokeb-labs-boards`) and a fourth
(`kokeb-labs-hil`) that stays separate because it has its own product line, customers and admins. All four sit
inside the `kokeb-labs` enterprise (personal accounts, one seat). The rule that put a repository in one of them
was written for firmware: drivers to `-drivers`, boards to `-boards`, everything else to `kokeb-labs`
(`org/README.md`), and KB-REPO-012 sent a product repository to "its product's organisation", which does not exist
for any product yet.

The owner's robotics repositories (a SOLIDWORKS-to-simulation exporter, a simulation preparation studio, robot
assets, a ballbot pipeline) fit none of those: they are software for people who build robots, not parts, firmware
or a product. Putting them in `kokeb-labs` would bury the platform's own repositories under unrelated work and give
a robotics reader a front page about C++ drivers. A rule is needed that says where a repository goes without a
meeting, and when a new organisation is worth its cost: each one needs its own Actions allow-list, rulesets,
labels, profile, Pages site and `repos.json` entry, and a move changes URLs and loses organisation secrets and
team grants.

## Decision

1. **An organisation is an audience.** The question is "who would look for this repository?". Four audiences:

   | Audience | Organisation | Holds |
   | --- | --- | --- |
   | Platform: people who build on the stack | `kokeb-labs` | kb-core, handbook, ci-tools, templates, tooling, docs portal, `hsp-core`, every product HAL `hal-<name>`, private records (`design-records`, `standards-private`), and **applications** until a product line needs its own organisation |
   | Parts: people who pick a chip, a port, a board | `kokeb-labs-drivers`, `kokeb-labs-boards` | chip drivers, MCU ports, `bsp-*` beside the other BSPs; boards, KiCad libraries, circuit blocks |
   | Products: customers and a product team | one organisation per product line, when it needs one (`kokeb-labs-hil` is the first) | that line's applications, its customer-facing docs and releases |
   | Robotics: people who design, simulate and train robots | one new organisation, name decided by the owner | CAD-to-simulation tools, simulation and training pipelines, robot assets and models, robot software that is not a Kokeb product |

2. **What stays where.** HALs and `hsp-core` stay in `kokeb-labs`. A `bsp-*` repository goes with the other BSPs.
   An application stays in `kokeb-labs` (private until it ships) until its product line needs its own
   organisation. A desktop or phone application gets its own organisation when the first one exists, not before.
3. **When to create an organisation.** All of these hold:
   - a distinct audience that would not look in an existing organisation;
   - at least two repositories ready to move in, or one with its own admins, customers or billing;
   - a different release rhythm, licence or visibility policy from the organisation it would otherwise join;
   - the enterprise exists and the owner has said yes to the name.

   Otherwise the repository stays where it is. Creating an organisation is the owner's decision, in the enterprise,
   and its first pull request adds the entry to `org/repos.json` (the owner runs `kokeb_org.py --apply`).
4. **KB-REPO-012 is amended**: a product repository lives in `kokeb-labs` until its product line has an
   organisation, then in that organisation, and pins its HAL as before.
5. **Moves are transfers, not copies.** A repository keeps its history across a transfer; the move is a recorded
   owner decision per repository. History that carries a personal address or attribution trailers is cleaned by
   the fresh-start republish plan, not by the transfer.

6. **Names say what a repository is.** Lower-case, hyphenated, no personal or brand prefix: `driver-<chip>`,
   `hal-<name>`, `bsp-<name>`, `port-<family>`, `lib-<domain>`, and now `app-<name>` for an application and
   `robot-<name>` for a robot's design (CAD, models, electronics, its own software). `robot-assets` is the shared
   collection of robot models. `app-` is a name, not a kind: an application that runs on a target is kind `firmware`
   (`app-nefas`), one that runs on a PC or phone is kind `software` (`app-sw2sim`); `.kokeb/handbook.yml` says which.

## Consequences

- Placement needs no meeting: the audience decides, and the table is the checklist in
  `standards/checklists/new-organization.md`.
- The robotics repositories get a home whose front page is about robotics. `kokeb-labs` stays about the platform.
- The enterprise-wide policies (Actions allow-list, rulesets, security configuration) apply to the new
  organisation from its creation, so its repositories meet the same baseline as the others.
- Each new organisation costs one `repos.json` entry, an Actions allow-list line and a profile, nothing recurring.

## Alternatives rejected

| Option | Why not |
| --- | --- |
| Robotics repositories in `kokeb-labs` | Mixes two audiences; the platform's repositories become hard to find |
| One organisation per repository kind (a software organisation, a firmware organisation) | A kind says how a repository is built, not who reads it; a reader would look in two places |
| Keep the robotics repositories under the personal account | Outside the enterprise: no rulesets on private repositories, no shared policies, no governed history |
| An organisation per desktop or phone app now | There is none yet; the rule creates it with the first one |

## Open questions for the owner

- The name of the robotics organisation and its profile text.
- Whether hardware-only robot repositories (a robot's CAD and electronics) join it or go to `kokeb-labs-boards`.

## Update 2026-12-11

`kokeb-labs-robotics` now exists inside the enterprise, with private repositories until their licences are settled. The boards organisation was renamed from `kokeb-labs-open-boards` to `kokeb-labs-boards`; GitHub redirects the old name for git traffic, but workflow references must use the new one.
