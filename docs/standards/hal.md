# Product HAL contract

What a product HAL provides and how it is built on kb-core. Decision: [ADR-0022](../adr/0022-product-hals-on-kb-core.md).
The mechanism is kb-core's `kb::runtime` (kb-core ADR-0037, with the exact types); this page is the contract a HAL
follows.

## What lives where

| Code | Where | Namespace |
| --- | --- | --- |
| Vocabulary the application sees: `Reading`, `Quality`, `Outcome`, `Completion`, `Presence`, `PartSet` | kb-core `kb::utils` | `kb` |
| Mechanism: part table, start runner, presence hub, snapshot cells, request rings, safe line, safe worker, stop lines, authority | kb-core `kb::runtime` | `kb::runtime` |
| Chip access: one handler per chip | kb-core `kb::handlers` ([handler.md](handler.md)) | `kb::handlers::<chip>` |
| Product-agnostic domain code two HALs share (a valve bank, a pressure stream, an axis) | `lib-<domain>`, created on the second use ([library.md](library.md#shared-domain-libraries)) | `kb::<domain>` |
| Managers, part table, compositions, board bindings, mission and service API | the HAL, `hal-<name>` in `kokeb-labs` | `<name>`; the application API in `<name>::hal` |
| Modes, policy, control laws, required parts per mode, fault grading | the product application ([product.md](product.md)) | `<name>::app` |

A HAL never inherits a base class from another repository and never copies kb-core code: what it would copy is
used from kb-core, or moved there by a kb-core ADR.

## The model

| Word | Meaning |
| --- | --- |
| Domain | Code that shares one address space and one presence table: one image, or one core role of an SMP image |
| Owner context | One thread; the only caller of its managers' mutators and the only user of its buses |
| Safety context | One per domain, highest priority, owns no bus: stage-1 cuts, liveness verdict, watchdog, presence hub |
| Part | Anything with a presence: a chip, a platform resource, a provider |
| Cell | Plain words that one context writes and others copy; the only way state crosses contexts |

A call travels like this; results come back as `Done` from the owner, or as a ticket confirmed later:

```text
 application              firmware/api/ only; same context: direct call; other context: cell, ring or safe line
   ▼
 manager (HAL)            one owner context; adds meaning: roles, polarity, laws, authority
   ▼ owner pass, no lock
 handler (kb-core)        start plan, health, error mapping
   ▼ CRTP
 driver                   chip registers
   ▼ template on the concrete port
 port                     SDK, DMA
```

## Rules

### Ownership

- Every bus, pin group, timer and DMA stream MUST have one owner context, declared in the devicetree
  (`kb,owner-context`) and in the HAL's context table. Reason: two writers on one bus or one manager was a review
  blocker class.
- A manager MUST be created by its domain's composition and passed by reference. No singletons, no
  `GetInstance()`. Reason: hidden construction order and hidden callers.
- Only the owner context calls a manager's mutators. Other contexts use a snapshot reader, a latest-wins intent
  cell, a request ring (commands that must run exactly once), a safe-line trip or an authority revoke.
- Owner code reaches its handlers through the owner pass (`OwnerHeld`, the owner's `ServiceKey`), never through
  `Guarded` or a request to itself ([handler.md](handler.md#access)). Reason: no lock and no queue on a path the
  context already owns.

### Results

- A mutator returns `kb::Outcome`: `Done` only when the owner verified the effect in the call; `Pending{ticket}`
  when it is stored or forwarded (confirmed from the observation's `applied_seq` or the ring's completion);
  `Refused{status}` when nothing was done. Code outside the owner MUST NOT return `Done`.
- A reading is a `kb::Reading<T>`: value, quality, `sample_seq`, `sampled_at_us`. A failed read is a failed
  sample; a value is never re-stamped. Readers age values by sequence on their own clock.

### Start-up and presence

- The part table is `constexpr` and checked with `static_assert`. Only platform parts are fatal (clocks and
  timebase, the channel region, watchdog arm, settings storage where needed, register-level stop lines); every
  other part has a presence: `NotFitted`, `Probing`, `Ok`, `Degraded`, `Absent`, `Faulted` or `Blocked`.
  `NoDevice` from the part's start makes it `Absent`; `DeviceIdMismatch` makes it `Faulted` with cause
  `DeviceIdMismatch`, because a wrong part answered and must never be used
  ([errors.md](errors.md#driver-error-to-kbstatus)).
- Start-up never blocks a context: the runner makes at most one probe step per owner step. Every attempt starts
  from scratch (the handler's restart); parts are probed again with back-off for as long as they are missing.
- Accessors never start anything. The application reads `Missing(required)` and refuses a mode whose parts are
  missing.

### Real-time steps

- A real-time step does at most one bus transaction per bus (a write and its read-back count as one). Multi-chip
  work stores targets and returns `Pending`.
- Each owner context's `Step()` runs in this order, written out in the composition, not hidden in a helper: stage
  2 of the safe stop, the periodic work, ring drains, one runner step, publishes; the thread's liveness beat
  follows. A host test proves stage 2 runs with every ring full.

### Safe stop

- Stage 1: revoke authority and cut every register-level stop line, from any context or an interrupt, with no
  bus, lock or queue. Another domain MAY cut a line marked `kb,stop-shared`, only to its safe level, with one
  set/reset write.
- Stage 2: each owner context drives its bus-backed targets to safe, one transaction per step, until each is
  confirmed with proof read in the same transaction (identity, status or enable bit, a fresh measurement). Zero
  without proof is `Unconfirmed`. A late target is flagged overdue and still worked.
- Nothing energises without a valid `Authority` epoch. Only the owner grants, only on an explicit request after a
  revoke.
- The safety context kicks the watchdog only on a clean liveness verdict. A silent peer domain is reported; the HAL
  trips its own safe line only when the local application context is also stale.

### Hot paths

- Inside an owner context the loop, manager, handler, driver and port bind at compile time (templates on
  concepts). `*Ref` values, locks and queues only at cold boundaries. The cost of each hop is in
  [layers.md](layers.md#hot-paths).

### Board description

- Board facts come from the devicetree (kb-core ADR-0034, ADR-0035); every safety fact carries `kb,evidence`.
  Stop-critical lines carry `kb,stop-critical` and `kb,safe-level`. A `KB-DT-SAF-*` finding is fixed or accepted
  by a hardware deviation in `firmware/boards/<board>/deviations.yml`.
- New board revisions SHOULD put stop-critical lines on MCU GPIOs with hardware pull-downs; a line behind a bus
  expander needs a recorded deviation.
- Only `firmware/boards/<board>/` creates port objects and handlers and may call `native()`.

## Repository

```text
hal-<name>/
├── firmware/             every line compiled into an image or into the PC model: add_subdirectory(firmware)
│   ├── CMakeLists.txt    the targets; sources listed by name, no globbing
│   ├── api/              public, header-only: all an application or bench tool may include
│   │   └── <name>/
│   │       ├── hal/          mission API: concepts, *Ref values, observations; kb vocabulary only  <name>_hal_api
│   │       └── hal_service/  bring-up and bench access; refused in a ship build                    <name>_hal_service
│   ├── lib/              private
│   │   ├── managers/     one per product function; owner context named in each header
│   │   └── compose/      part and context tables, one composition per domain, shared region, requires.yaml
│   ├── kb-core/          the kb-core submodule: the one kb-core of every image built from this HAL
│   └── boards/
│       ├── <board>/      binding, entry per image, board tree, kb-image.yml, deviations.yml
│       ├── host/         the PC board: chip models with fault injection                        <name>_hal_host
│       ├── bindings/     product-only devicetree bindings
│       └── common/       code every board of the HAL shares, when there is any
├── examples/             applications that link only <name>::hal_api
├── tests/
│   ├── host/<area>/      one folder and CMakeLists per area
│   ├── target/           on-target test images
│   ├── bench/            identity and stop-timing runs, dated evidence
│   └── ship_refusal/     configure test: a ship build refuses the service target
├── docs/   cmake/   _config/   tools/ (when it has any)
└── CMakeLists.txt   CMakePresets.json   README.md   LICENSE   CHANGELOG.md   AGENTS.md
```

- **One question, one answer.** Is it compiled into the product, or into the PC model of the board? Then it is in
  `firmware/`. Anything else at the root is a test, a tool, a document, a build helper or tool configuration. A
  generator's output sits in a folder called `generated/`, byte-exact and never hand-edited; a HAL has none today
  (CubeMX output stays in the BSP repository, devicetree output goes to the build tree), and if a board ever commits
  one it is `firmware/boards/<board>/generated/`.
- The root `CMakeLists.txt` holds the options, the kb-core pin and the tests, and calls `add_subdirectory(firmware)`.
  `firmware/CMakeLists.txt` is the same file whether the HAL's own root, a HAL test or an application calls it; it
  adds `kb-core` first and reads nothing outside `firmware/` except `cmake/`.
- The service target is refused twice in a ship build: a header `#error` (the ship define is on the API target, so it
  reaches every consumer) and a configure-time link check.
- **One kb-core per image, chosen by the HAL.** kb-core is a submodule at `firmware/kb-core`, pinned to a release
  or rc tag, and an application uses it only through the HAL's exported targets (`<name>::hal` and the `kb::`
  targets the HAL re-exports), never by pinning its own copy. A kb-core bump is a HAL pull request; the application
  then bumps its HAL pin in its own pull request. Libraries (kb-boot, drivers) keep their own kb-core pin.
- A HAL has no `version_lock.txt`: `cmake/kb_core_pin.cmake` and each board's `kb-image.yml` carry the pins.
  Decisions: [ADR-0025](../adr/0025-hal-repository-root.md), [ADR-0026](../adr/0026-firmware-source-folder.md).

### Targets and include roots

| Target | Include root it exports | Who links it |
| --- | --- | --- |
| `<name>::hal_api` | `firmware/api` | everything that uses the HAL |
| `<name>::hal_service` | through `hal_api` | the bench application; refused in a ship build |
| `<name>::hal` | `firmware/api` only (the umbrella: API, managers, compositions and the board `<NAME>_BOARD` selects) | an application's images |
| `<name>::hal_host` | `firmware/boards/host` | host tests and an application's host build |

- **One include root per target**, and `firmware/lib/` is added only to the HAL's own library targets and its tests
  (`target_include_directories(... PRIVATE)`), never `PUBLIC` or `INTERFACE`. `"managers/x.hpp"` therefore resolves
  inside the HAL and nowhere else. Include spellings for applications (`<name>/hal/...`, `<name>/hal_service/...`)
  never change.
- `<NAME>_BOARD` (default `host`) selects the one `firmware/boards/<board>/CMakeLists.txt` that is added: a host build
  never sees vendor code, and a target build never links the PC model.
- Layers are decided by path prefix, so one check scans one tree: `firmware/api/**` includes only itself, `kb/utils`
  and the standard library; `firmware/lib/**` adds kb-core's runtime, handlers and interfaces; `firmware/boards/**` adds
  port and vendor headers; `tests/**` may reach any of `firmware/`.
- A new HAL starts as a copy of `hal-template` once it exists, a starting copy and never a dependency.

## Adding without touching what exists

| To add | Change only | Never |
| --- | --- | --- |
| A board for an existing HAL | `firmware/boards/<board>/` and its tree; the part table only if the parts change | Edit managers for one board, or `#if` on a board |
| A part or manager | one manager, its part rows, its four `PartTargets` cases, its owner context's `Step()`, its tests | A registry that every manager edits |
| A HAL | a new `hal-<name>` from the template | Edit kb-core or another HAL for it |
| Shared domain code | a `lib-<domain>` when a second HAL needs it, then a pin in both HALs | Make one HAL depend on another |
| Runtime mechanism | a kb-core ADR and a kb-core release, then the HAL's `firmware/kb-core` bump | Write it in the HAL first and copy it |

## Checks

| Check | Fails on |
| --- | --- |
| Include boundary | the application including anything but `firmware/api/`, `kb/utils`, `kb/rtos`; an SDK header outside `firmware/boards/`; `firmware/lib/` reached from outside the HAL and its tests |
| Ownership | a manager reference outside its composition; a lock or `Guarded` in owner-context code |
| Allocation | heap use after start-up |
| Tables | an invalid part table (`static_assert`) |
| Board | `kb dt check` findings without a deviation |

## Tests

Every HAL runs, on the host, with real managers over chip models: each part failing and recovering (with bus
calls on re-probe), a stuck-zero read-back giving `Unconfirmed`, stage 2 retried past its deadline, no energise
after a stop until re-grant, a stop with every ring full, a ring slot reused after a caller gave up, a frozen
producer going `Stale` then `Failed`, a silent peer, and a starved context withholding the watchdog kick. Every
watchdog and heartbeat path is also injected on the bench before release. The HAL page set is in
[docs.md](docs.md).
