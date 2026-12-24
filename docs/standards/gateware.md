# Gateware

What a repository of kind `gateware` contains: the design of an FPGA or CPLD on one board or board family
([ADR-0031](../adr/0031-gateware-repository-kind.md)). **Proposed.** The page describes what the first design did and
what it learned. That design has not run on a board yet.

## Layout

```text
gateware-<board>/
├── src/
│   ├── rtl/              one module per file; vendor primitives only in the top file
│   ├── constraints/      the pin table and the constraint file made from it
│   └── <vendor tool>/    the build script, no generated project files
├── tests/                simulation, proofs, deliberate faults
├── docs/requirements/    the rules and the time constants, as data
├── docs/   tools/   _config/   .github/   .kokeb/handbook.yml
└── README.md   LICENSE   CHANGELOG.md   AGENTS.md
```

## Develop

1. **Write the behaviour first.** Numbered rules with a source each, a fault table, and a page of open points. A
   choice that the board's documents do not settle gets a proposal, a reason and an owner, so that nothing waits for
   it.
2. **Read the netlist, not the pin list.** On the first design the ball map, the interface document and the netlist
   disagreed in several places. The netlist decides; each difference goes back to the board repository.
3. **One source for numbers.** Time constants live in one data file with their source and their limits. A script
   writes the header and the table, and checks each limit at both ends of the oscillator's tolerance.
4. **One clock, if speed allows.** Slow things use enables. A slow bus clock is sampled as data. Every input passes
   two flip-flops. A script checks this on the netlist after elaboration, where nothing can hide.
5. **Off is the default.** Registers reset to the safe level, outputs that move energy are flip-flops, and one module
   alone drives them.
6. **Ask what each fault path does not see.** A heartbeat on its own wire says nothing about a data link that delivers
   only corrupted frames.

## Validate

| Step | What it is good for | What it found on the first design |
| --- | --- | --- |
| Second reader: rules against the netlist | what the author misread | a fault that could never be cleared |
| Simulation on a model of the board | sequences, times, registers | a button that was low since power-up |
| Proofs (k-induction) per module and over the core | "never", over every input sequence | a dock limit that could change in the clock its supply came on |
| Deliberate faults | whether the tests would notice | tests that passed with the rule broken |
| Second reader: logic against the rules | what simulation and author share | short power dips taken for a short circuit |
| Size and speed with open tools | early warning | nothing yet |
| Vendor tool | the real pins, timing and image | not run yet |
| Board | everything the model assumes | not run yet |

- **The model of the board is the weak point.** It repeats the author's assumptions. Take each delay from the part's
  data sheet: the most serious fault of the first design was hidden by a detector that was 20 ms slow on the board and
  fast in the model.
- **A test counts after it has failed once.** A safety rule is `verified` only when a fault put in on purpose makes a
  named check fail.
- **Make proofs close.** State invariants for the helper counters, prove small modules, then the wiring. Pin a current
  solver: a distribution's old version did not finish proofs that take seconds with a new one.
- **Say what was not done.** "Not built with the vendor tool" and "not verified on hardware" stay in the README until
  a log says otherwise.

## Scale

- The second gateware repository copies from the first. What both keep the same becomes a template and a shared
  workflow.
- Modules that are the same in both (synchroniser, filter, SPI port, heartbeat monitor) become a library when a third
  user appears, with their proofs.
- Keep the whole check set under a few minutes: run tests in parallel, scale the slow clock in simulation, and run a
  few tests again at the real clock.
- The register map is a contract with the firmware. It moves to a shared contract file when firmware for it exists.

## The gate

One required job, `gate`: generated files up to date, pins, traceability, lint and structure, simulation, proofs,
deliberate faults, size. The vendor build is run by the owner and its report is linked in the release.
