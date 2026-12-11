# Product contract

What a product repository provides: the application firmware for one board, built on that board's product HAL.
HALs live in `kokeb-labs` as `hal-<name>` ([ADR-0022](../adr/0022-product-hals-on-kb-core.md)); a product
repository holds the application and pins its HAL. This page is the contract a product follows when it builds on
the stack.

## Layout

```text
<product>/
├── firmware/             every line compiled into an image or into the host build
│   ├── CMakeLists.txt    adds <hal-repo>/firmware (kb-core inside), then the application targets and the images
│   ├── app/              the application: modes, laws, protocols, faults                  namespace <name>::app
│   ├── images/<image>/   the entry per image (start-up, partitions, OTA, console): the only SDK use here
│   ├── variants/<variant>/   kb-image.yml, memory map, sdkconfig.defaults, partitions.csv; generated/ beside its input
│   └── <hal-repo>/       the HAL, a submodule pinned to a release or rc tag, never edited here
├── tests/   tools/   docs/   cmake/   _config/   release/
└── CMakeLists.txt   CMakePresets.json   README.md   LICENSE   CHANGELOG.md   AGENTS.md
```

- **One question, one answer.** Is it compiled into the product? Then it is in `firmware/`. Anything else at the root
  is a test, a tool, a document, a build helper or tool configuration. A generator's output sits in a folder called
  `generated/`, byte-exact and never hand-edited.
- `release/` holds release notes, the signed-release manifest template (`bundle.yml`) and the checksums of published
  artefacts. It never holds a build output or a key.
- A pinned repository keeps its repository name under `firmware/`; there is no `deps/` folder.
- **One kb-core per image, chosen by the HAL.** The product does not pin kb-core: it is a submodule inside the HAL
  (`firmware/<hal-repo>/firmware/kb-core`) and comes with the HAL pin. The application uses it through the HAL's
  exported targets. A kb-core bump is a HAL pull request; the product then bumps its HAL pin. The application
  consumes the HAL in one place, `firmware/CMakeLists.txt`, with `add_subdirectory(<hal-repo>/firmware)`: it gets the
  HAL's one source folder, not the HAL's tests or documents. Nothing includes into `firmware/<hal-repo>/firmware/lib/`.
- The include root for application code is `firmware/`, so `"app/..."` resolves and `tools/` or `docs/` cannot be
  reached by a quoted include.
- Where a file goes: the board's devicetree is in the HAL's `firmware/boards/<board>/`; the MCU-level tree and
  CubeMX output are in the BSP repository's `variants/<variant>/`; which images, which domains and the memory map of
  this product are in `firmware/variants/<variant>/`.
- `version_lock.txt`, where the product keeps one ([release.md](release.md)), stays at the root.
- Decision: [ADR-0026](../adr/0026-firmware-source-folder.md).

## Rules

### What the application uses

- The application MUST use only the HAL's mission API (`<name>::hal_api`, or the umbrella `<name>::hal`), `kb::utils`
  and `kb::rtos`.
  Reason: the HAL is the only way to hardware, so ownership and the safe stop cannot be bypassed.
- It MUST NOT include `kb/interfaces/`, `kb/handlers/`, `kb/runtime/`, drivers, ports or raw RTOS headers outside
  `firmware/images/` ([layers.md](layers.md#includes)). The HAL's include checker runs over the product too.
- A ship build MUST NOT link the HAL's service target; the HAL refuses it at compile and configure time.
- A board function the HAL's API does not offer yet (for example CAN) is added to the HAL first, then used.
- Control loops call the HAL's API templated on its concepts when they run in the owner context of the actuators
  they drive; a `*Ref` is for code that runs once or outside real-time steps ([layers.md](layers.md#hot-paths)).
- Product-specific code stays in the product or its HAL. A need that kb-core or a driver cannot meet is
  raised as an issue for a generic extension point, not patched into core
  ([layers.md](layers.md#product-specific-code)).

### `firmware/images/`

- Holds `app_main()`, partition and OTA handling, the console, and other start-up code that needs ESP-IDF.
- `app_main()` (or the image's entry) calls the HAL's entry for the image, then starts the application threads.
  It contains no application logic.

### Faults

- The product has one fault catalogue: every fault it can report, with its ID, its protocol code (for example a
  CANopen EMCY code), its severity and the reaction (stop, derate, warn).
- `kb::Status` plus the HAL's `Part` map onto the catalogue in one table ([errors.md](errors.md#products)). The
  catalogue is documented on the product's Operation page.
- A part that is not serving leaves its actuators in the hardware safe state (pull resistors, the stage-1 cut, no
  authority). The application reads `Missing(required)` per mode, MUST NOT enter a mode whose parts are missing,
  and reports each missing part through the fault catalogue.
- The application acts on an `Unconfirmed` safe-stop report (a stop that could not be proved); it never treats it
  as safe.

### Tasks and timing

- Application threads are `kb::rtos::Thread`s with their priority, period and core in one table per image,
  beside the HAL's context table ([threading-and-timing.md](threading-and-timing.md#threads)).
- The product runs FreeRTOS at 1 kHz.

### Configuration

- `sdkconfig.defaults` (in `firmware/variants/<variant>/`) only; no committed full `sdkconfig`.
- Product settings that change per unit (calibration, node ID) live in storage the HAL's API offers, with a
  documented layout and version. A change that moves or reformats NVS is listed under `### Breaking` in the
  changelog with the erase or migration step.

### Releases

- A product release is a firmware release: the tag builds the firmware and attaches `.bin`, `.elf`, `sha256` and
  the effective `sdkconfig`; a missing artifact fails the release ([release.md](release.md)).
- The firmware reports its own version, the release train it is built on, and the tag and SHA of every pinned
  submodule (the provenance header).
- `version_lock.txt` lists `REF_<repo>=vX.Y.Z@<sha>` for every submodule, and CI checks it against the pins.

### Tests and docs

- Application logic that does not need hardware (state machines, fault mapping, protocol encoding) has host
  tests, built against the HAL's host model and its fault scenarios.
- The product page set in [docs.md](docs.md); decisions specific to the product are ADRs in its own
  `docs/adr/`.
