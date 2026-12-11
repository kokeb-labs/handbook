# Checklist: new product HAL or board

Copy this list into the tracking issue for a new HAL (`hal-<name>` in `kokeb-labs`) or a new board of an existing
HAL. [hal.md](../standards/hal.md) is the contract; [ADR-0022](../adr/0022-product-hals-on-kb-core.md) the decision.

```markdown
### Repository (new HAL only)
- [ ] Copied from `hal-template` once it exists (a starting copy, never a dependency), else from the newest HAL; namespaces, targets and paths renamed to `<name>`
- [ ] Registered in `org/` of `kokeb-labs/.github`; private until a product ships; settings and rulesets applied by an owner
- [ ] kb-core pinned to a release or rc tag; each port and each `lib-<domain>` pinned the same way
- [ ] `CODEOWNERS`, `AGENTS.md`, `CLAUDE.md`, `.claude/skills/verify/`; org clang configs in `_config/` unchanged
- [ ] Targets `<name>_hal_api` (kb vocabulary only) and `<name>_hal_service`; the service target refused in a ship build by a header `#error` and a configure-time link check

### Board
- [ ] `firmware/boards/<board>/`: the board tree (devicetree), the binding per domain, the entry per image, `deviations.yml`
- [ ] `kb,evidence` on every safety fact; `kb,stop-critical` and `kb,safe-level` on every stop line; `kb,owner-context` on every bus
- [ ] `kb dt check` clean, or every finding accepted by a recorded deviation
- [ ] Only `firmware/boards/<board>/` creates ports and handlers or calls `native()`; no `#if` on a board anywhere else

### Model
- [ ] Context table: each thread's domain, safety flag, core, priority and period; one safety context per domain, owning no bus
- [ ] Part table `constexpr` and `static_assert`ed; only platform parts fatal
- [ ] Every bus and every manager has one owner context; managers created by their domain's composition and passed by reference; no singletons
- [ ] Each owner context's `Step()` written out in order: stage 2, periodic work, ring drains, one runner step, publishes
- [ ] Mutators return `kb::Outcome` (`Done` only in the owner, verified); values are `kb::Reading<T>`; parts report presence
- [ ] Owner code calls its handlers through `OwnerHeld`; no lock, `Guarded` or request-to-self in owner code
- [ ] Hot path templated on concepts end to end; `*Ref` values only at cold boundaries
- [ ] Stage-1 cuts with no bus, lock or queue; stage 2 confirms only with proof; nothing energises without an `Authority` epoch
- [ ] Watchdog kicked only on a clean liveness verdict; a silent peer reported
- [ ] No heap after start-up; no SDK or RTOS header outside `firmware/boards/`

### CI, tests and docs
- [ ] Include checker with the HAL's zone file, ownership check, allocation check, `kb dt check`, `kb dt gen --check`; GCC and Clang with warnings as errors
- [ ] Host model: real managers over chip models with fault injection; every mandatory scenario of hal.md "Tests" passes
- [ ] Each image builds for its MCU with `CONFIG_FREERTOS_HZ=1000` (FreeRTOS)
- [ ] HAL page set with the board card, the context and part tables, the stop lines and their stages, `docs/contract.md`
- [ ] Bench list in the tracking issue: identity of every fitted part, stop timings (stage 1 latency, stage 2 duration), watchdog and heartbeat injection; dated evidence in `tests/bench/`
```
