# ADR-0024: Virtual functions by layer: none on chip and real-time paths, allowed above them

- Status: Accepted
- Date: 2026-12-03
- Supersedes: [ADR-0016](0016-virtual-functions.md)

## Context

ADR-0016 allowed virtual functions in three places, each a boundary where the concrete type is chosen when the board
or product is built: kb-core's `Base*` peripheral interfaces, kb-hal-common's `ManagerBase` and `FacadeBase`, and
kb-core's `BaseThread` and `BaseThreadsManager`. None of the three exists any more:

- kb-core writes every contract as a C++20 concept in `kb::iface` and has no virtual function anywhere (kb-core
  ADR-0006). MCU ports satisfy the concepts and prove it with `static_assert`; there is no `Base*` class.
- `kb::rtos` threads are a CRTP base, `Thread<Derived, StackBytes>`; a registry of threads holds non-virtual control
  blocks, not pointers to a polymorphic base.
- kb-hal-common was never built. Product HALs own their managers with no base class to inherit
  ([ADR-0022](0022-product-hals-on-kb-core.md)).

What a virtual call costs depends on where it sits. On a path that touches a chip or runs in real time it blocks
inlining, puts an indirect call in the timing, and its vtable pointer is only valid in the image that linked it, so
an object with one cannot live in memory two separately linked images share. In the code above that (an application's
mode logic, a user interface, a protocol session, a service tool, a plug-in point chosen once at start-up) those costs
are small and rare, and a class hierarchy is sometimes the clearest design. A rule that bans `virtual` everywhere
forces awkward code where the cost does not matter; a rule that allows it everywhere lets it creep onto the paths
where it does. The owner's direction (2026-12-03): no hard ban; use the architecture that fits what is designed, keep
the chip-touching and real-time paths compile-time bound, and hold kb-core to the stronger aim.

## Decision

1. **Where `virtual` is not used (must).** Drivers and their ports, MCU ports, kb-core, shared domain libraries
   (`lib-<domain>`), templates, and in a product HAL every path that touches a chip or runs in an owner context's
   real-time step, an interrupt or the safe stop. Contracts there are concepts; shared behaviour that truly needs a
   base is a CRTP base listed with its reason in the owning repository's decision record (kb-core ADR-0006 keeps that
   register for kb-core).
2. **Where `virtual` may be used (when it is the clearest design).** Code above the real-time path: an application's
   logic, a HAL's application-facing side, protocol sessions, user interfaces, service and bring-up tools, and choices
   made once at start-up. Prefer a concept (and a type-erased `*Ref` for a run-time choice) when it is just as clear;
   pick a hierarchy when the design is one (many variants, behaviour that differs per variant, a plug-in point).
3. **Conditions wherever `virtual` is used** (each is checkable):
   - It is not called from a real-time step, an interrupt, the safe stop or a path that holds a bus.
   - No object with a vtable is placed in memory that two images share (a vtable pointer is per image).
   - Objects are static or member objects, never heap-allocated to make the hierarchy work.
   - The MISRA C++:2023 class-hierarchy rules apply: `override` or `final` on every override, a public virtual or
     protected non-virtual destructor in a base, no virtual call from a constructor or destructor, no `dynamic_cast`.
   - The repository lists the folders that may hold `virtual` in `.kokeb/handbook.yml`, so the
     `forbidden-patterns/virtual-outside-interfaces` check still rejects it everywhere else; kb-core, drivers, ports,
     shared libraries and templates list none.
4. **Run-time choice below the line is a type-erased `*Ref`**: a non-owning value holding a context pointer and a
   pointer to a constant table of functions, made from any type that satisfies the concept by one template and checked
   with `static_assert`. It is the one form of type erasure there; `std::function`, `void*` callbacks and hand-written
   function-pointer tables are not used for it, and it too sits only at a cold boundary.

## Consequences

- Chip-touching and real-time paths keep compile-time binding end to end; their timing does not depend on a vtable or
  an indirect call, and they stay inside the MISRA subset that has no class hierarchies.
- Application and tool code may use the design that reads best, with the costs named and the dangerous places
  (real-time, interrupts, shared memory, heap) closed by checkable conditions.
- A reviewer finds every virtual boundary from the folder list in `.kokeb/handbook.yml`.
- KB-ARCH-011 now covers only the layers in point 1; KB-ARCH-050 states point 2 and 3; KB-CPP-071 (`Base*`
  interfaces through non-virtual public functions) stays retired.

## Alternatives rejected

| Option | Why not |
| --- | --- |
| Keep ADR-0016's three boundaries | No code has them; a rule nobody follows cannot be checked and teaches the wrong shape |
| No virtual functions anywhere | Forces awkward code in application and tool layers where the cost does not matter; the owner asked for no hard ban |
| Allow `virtual` everywhere | Lets indirect calls and vtables creep onto chip and real-time paths and into shared memory |
| A concept plus an abstract `Base*` per contract in kb-core | Two forms of each contract to keep in step and a vtable per port on the hot path |
