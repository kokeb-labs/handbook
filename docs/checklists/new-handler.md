# Checklist: new handler

Copy this list into the kb-core PR that adds a binding. [handler.md](../standards/handler.md) is the contract. The
driver is released (or has an rc tag) and pinned in kb-core first.

```markdown
### Files and build
- [ ] Driver submodule at `components/drivers/driver-<chip>/`, pinned to a release or rc tag; row in `cmake/kb_drivers.cmake`; `catalog/compat.yml` regenerated
- [ ] One binding header `components/lib/handlers/inc/kb/handlers/bindings/<name>.hpp`, namespace `kb::handlers::<name>`, include guard `KB_HANDLERS_BINDINGS_<NAME>_HPP`
- [ ] `KB_ENABLE_<NAME>` builds it and links `<chip>::<chip>`; nothing in `handlers/common/` changed
- [ ] MCU-bound driver: row in `cmake/kb_mcu_gates.cmake`, matching its `driver.yml`
- [ ] Includes only the driver, `kb/interfaces/`, `kb/rtos/`, `kb/utils/`, `kb/handlers/common/`; no `#if` on an MCU, board or product; no virtual functions

### Binding
- [ ] `ToStatus(::<chip>::Error)`: every enumerator listed, ending with `default: break;` (KB-CPP-053), base set per errors.md
- [ ] `Port<Bus>` over the bus's CRTP hook base, constrained by the `kb::iface` concept
- [ ] `Config` (driver config, `HandlerConfig`, deadlines, address), `Snapshot`, `Op` / `Command` / `Reply` covering the driver's features
- [ ] `Handler<Bus>` on `HandlerCore`: `kStartupPlan` (each stage kind once, in order), `kRequiresOwner`, `kBus`, the binding hooks
- [ ] Constructor stores only: no I/O, no RTOS object, cannot fail; driver emplaced in place by the plan
- [ ] App calls templated on the access, working through both `OwnerAccess` and `Guarded`
- [ ] Actuator chip: a stop sequence and a read-back with `ReadBackProof`; the page's "Safe stop" section says which proof
- [ ] Board and product values only through `Config`

### Tests and docs
- [ ] Integration test in `tests/integration/<name>/` over the driver's chip model: no I/O in the constructor, failed start retried from the first stage, every bus failure mapped, `NotReady` before start, health thresholds, unproved stop read-back reported unconfirmed
- [ ] Handler page `docs/handlers/<name>.md`: what it gives, thread model, start-up, health, error mapping, safe stop, example
- [ ] kb-core `CHANGELOG.md` entry under `## [Unreleased]`
```
