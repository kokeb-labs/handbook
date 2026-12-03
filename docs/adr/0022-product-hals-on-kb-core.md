# ADR-0022: Product HALs own their managers on kb-core's runtime

- Status: Accepted
- Date: 2026-12-03
- Supersedes: [ADR-0005](0005-kb-hal-common.md)

## Context

ADR-0005 answered drift between board HALs with a shared `kb-hal-common` repository: virtual `ManagerBase` and
`FacadeBase`, six common managers, one `PlatformBind` interface, a mutex in every manager and a fail-closed start
that stops at the first failing manager. None of it was adopted, and four facts have since moved past it:

- kb-core has no virtual functions anywhere (kb-core ADR-0006): contracts are concepts, run-time choice is a
  type-erased `*Ref`. A virtual manager base has nothing to sit on.
- kb-core handlers are single-threaded and reached through an owner task or a guarded facade (kb-core ADR-0009,
  ADR-0010). A mutex per manager on top of that is a second locking story.
- Boards are described in devicetree (kb-core ADR-0034, ADR-0035), not in a bind interface and a pin table.
- An independent review of the first product HAL found three blockers and eleven major defects, nearly all in the
  machinery between managers and handlers: a safe stop that a full queue could refuse, a mailbox that reported work
  that never ran, parts never probed again, several threads writing one manager, frozen values that looked fresh,
  and cross-core objects that only worked in one image. The older firmware added one more: a start that stopped
  everything when one optional part failed, where continuing was the safe choice.

Three product HALs (a two-image dual-core part, an SMP dual-core part and a single-core part) need the same
answers. The owner decided (2026-12-02 and 2026-12-03): each HAL owns its managers, there are no base-class kits,
mechanism that products share goes into kb-core by ADR, product-agnostic domain code may live in shared libraries,
only platform parts are fatal, and the hot path stays as fast as the CRTP drivers below it.

## Decision

1. **Each HAL owns its managers**, its part table and its compositions. There is no shared HAL base repository and
   no base class a HAL must inherit. HAL repositories are `hal-<name>` in `kokeb-labs`.
2. **Shared code has three homes.** Mechanism with no domain meaning goes into kb-core by a kb-core ADR (the
   product-HAL runtime is kb-core ADR-0037). Product-agnostic domain code that two HALs share goes into a
   `lib-<domain>` repository, created on the second use, depending on kb-core only, shipping concepts, templates
   and host models, never base classes. Everything that names a board, a product role or a context stays in the
   HAL.
3. **One owner per bus and per manager.** Every bus and every manager has one owner context (one thread). Other
   contexts reach it only through kb-core's channels: a snapshot cell, a request ring, the safe line or an
   authority revoke. A caller outside the owner never receives `Done` for an effect it did not cause.
4. **Start-up is data.** Only platform parts are fatal. Every other part has a presence, is probed again after a
   failure, and the application refuses a mode whose parts are missing.
5. **Safe stop has two stages.** Stage 1 revokes authority and cuts register-level stop lines from any context,
   with no bus, lock or queue. Stage 2 drives bus-backed outputs to safe in the owner context, retried until a
   read-back with proof confirms it. Nothing energises without a valid authority.
6. **Board facts come from devicetree**; each safety fact carries its evidence.
7. **Hot paths bind at compile time.** Inside an owner context the chain from the control loop through manager,
   handler and driver to the port is templates on concepts, so it inlines like the CRTP driver. Type-erased
   `*Ref` values, locks and queues sit only at cold boundaries.
8. **Two API targets.** A HAL exposes a mission API target to the application and a service target for bring-up
   and the bench; a ship build refuses the service target.

## Consequences

- One tested implementation of the mechanism that held the review's blockers, in kb-core; a HAL is tables,
  managers and compositions.
- There are no common NVS, LED, GPIO or ADC managers. A HAL writes the few lines it needs over kb-core handlers, or
  a `lib-<domain>` provides them once two HALs share them.
- `hal.md`, `layers.md`, `product.md`, `errors.md`, `threading-and-timing.md`, `naming-and-style.md`, the HAL
  checklist and the pages that named `kb-hal-common` change in the same PR. `kb-hal-common` is not created.
- A start no longer fails closed. Actuator safety comes from hardware pulls, the stage-1 cut and authority, which
  hold whether or not a part started; the application decides which modes it can enter.
- The runtime's exact types follow kb-core ADR-0037; this record fixes the rules a HAL follows, not the headers.

## Alternatives rejected

| Option | Why not |
| --- | --- |
| Keep `kb-hal-common` with virtual bases | Never adopted; kb-core has no virtual functions; base classes tie every HAL's release to one repository |
| Each HAL writes its own runtime | Three copies of the code that held the review's blockers |
| A shared kit repository of manager bases | Ruled out by the owner; domain code is shared as templates in a `lib-<domain>`, not as bases to inherit |
| Fail-closed start (stop everything at the first failure) | Stops a product where continuing in a reduced mode is the safe choice; safety must not depend on start order |
| A mutex in every manager | A second locking model over kb-core's owner and guarded facades; priority inversion on real-time paths |
