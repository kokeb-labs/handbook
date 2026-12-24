# ADR-0031: A repository kind `gateware` for FPGA and CPLD designs

- Status: Proposed
- Date: 2026-12-24
- Relates to: [ADR-0011](0011-repository-root-layout.md), [ADR-0027](0027-organisation-map.md),
  [ADR-0028](0028-software-repository-kind.md)

## Context

The first programmable-logic design, a CPLD that supervises the supplies and outputs of a controller board, fits no
kind. `firmware` asks for `firmware/`, CMake, a HAL and C++ rules. `software` never runs on a target. A gateware fault
can switch a supply or an actuator, and its tools are different: simulation, proofs, synthesis, and a vendor tool with
a licence.

Everything below was used once, on that one design. It has not run on a board yet.

## Decision

1. **A new kind `gateware`**, repositories named `gateware-<board>` in `kokeb-labs-platform`: one repository per
   programmable chip on a board, or per family of boards that share the image.
2. **Layout (KB-REPO-035).** The root holds `src/` (`rtl/`, `constraints/`, one folder per vendor tool), `tests/`,
   `docs/`, `tools/`, `_config/` and the files KB-REPO-001 requires.
3. **Rules in their own area, `KB-HDL`**, on the page [Gateware](../standards/gateware.md): the behaviour is written
   before the logic, numbers have one source, the netlist decides the pins, and a check counts only after it has
   caught a fault that was put in on purpose.
4. **Open tools in CI, the vendor tool on the owner's machine.** The gate needs no licence. What only the vendor tool
   or a board can show is listed as not done until it is.
5. **Portable source.** Verilog-2005 or SystemVerilog that the open tools read; a vendor primitive only in the top
   file.
6. **No template and no shared workflow yet.** They come with the second gateware repository, when it is clear what
   the two have in common.

## Consequences

- `profiles.yml`, `how-rules-work.md`, the ci-tools `KINDS` list and `org/repos.json` gain one kind.
- The board repository keeps the netlist and the electrical requirements; the gateware repository holds a copy of the
  chip's connections with the commit it came from, and a check that compares them.
- The rules may change after the first board and the second design.

## Alternatives rejected

| Option | Why not |
| --- | --- |
| Keep gateware inside the board repository | A board revision and an image have different releases, reviewers and checks |
| Declare it `firmware` | The layout, CMake, HAL and C++ rules do not fit; the checker warns on `src/` |
| A template repository first | One design does not show what is common |
