# ADR-0024: No virtual functions; run-time choice by a type-erased `*Ref` at a cold boundary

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

A rule that lists three boundaries no code has tells a newcomer to write the wrong shape, and the check that
enforces it accepts `virtual` in folders a repository declares. kb-core already declares none.

A real board still needs a run-time choice now and then: one contract met by two kinds of object (an MCU pin for one
chip, an expander pin for another), or an application API that must not name the HAL's template types. That choice
has to cost little and stay off the real-time path.

## Decision

1. **No virtual functions** in drivers, MCU ports, kb-core, product HALs, shared domain libraries (`lib-<domain>`)
   or templates. Contracts are concepts; shared behaviour that truly needs a base is a CRTP base listed with its
   reason in the owning repository's decision record (kb-core ADR-0006 keeps that register for kb-core).
2. **Run-time choice is a type-erased `*Ref`**: a non-owning value holding a context pointer and a pointer to a
   constant table of functions, made from any type that satisfies the concept by one template, and checked with
   `static_assert` against the same concept. It is the one form of type erasure; `std::function`, `void*`
   callbacks and hand-written function-pointer tables are not used for it.
3. **A `*Ref` sits only at a cold boundary**: the application-facing API of a HAL, a bring-up or service tool, a
   choice made once at start-up. Inside an owner context the chain from the control loop through manager, handler
   and driver to the port is templates on concepts, with no virtual call, no function pointer and no type erasure,
   so it inlines like the CRTP driver below it.
4. A repository lists no virtual-boundary folder in `.kokeb/handbook.yml`, so the
   `forbidden-patterns/virtual-outside-interfaces` check rejects `virtual` everywhere in it. A product that truly
   needs a virtual boundary proposes it in a new record; it is not a quiet exception.

## Consequences

- One mechanism per need: concepts for contracts, CRTP for shared behaviour, a `*Ref` for the rare run-time
  choice. A reviewer sees the one indirect call a `*Ref` costs in the code where it is made.
- Hot paths keep compile-time binding end to end; their timing does not depend on a vtable or an indirect call.
- The MISRA C++:2023 rules on virtual functions and class hierarchies do not arise in this code.
- Generic code is templated, so build times and header size are watched.
- KB-ARCH-011 says the same; KB-CPP-071 (`Base*` interfaces through non-virtual public functions) is retired; the
  rules that named `Base*` dispatch name concepts and `*Ref` values instead. The library, layers and HAL pages
  already describe this shape.

## Alternatives rejected

| Option | Why not |
| --- | --- |
| Keep ADR-0016's three boundaries | No code has them; a rule nobody follows cannot be checked and teaches the wrong shape |
| A concept plus a small abstract `Base*` per contract | Two forms of each contract to keep in step and a vtable per port; rejected by the owner for kb-core |
| `std::function` or a virtual adapter for run-time choice | Allocation or a vtable; the `*Ref` gives the same choice without either |
| Allow `virtual` in HALs only | HALs hold the hot paths that must inline; a base class ties every HAL to one release |
