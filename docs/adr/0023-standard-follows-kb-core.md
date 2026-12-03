# ADR-0023: The standard follows kb-core's handler model, contracts, names and errors

- Status: Accepted
- Date: 2026-12-03
- Amends: [ADR-0001](0001-error-model.md), [ADR-0002](0002-lifecycle.md), [ADR-0003](0003-crtp-ports.md),
  [ADR-0004](0004-no-heap.md), [ADR-0008](0008-naming.md), [ADR-0013](0013-kb-core-monorepo.md),
  [ADR-0014](0014-three-kinds-of-specific.md)

## Context

The pages on layers, libraries, handlers, errors, threads and naming were written before kb-core existed, from the
code kb-core replaced. kb-core then made its own decisions, each in a kb-core ADR and applied the same way in all
its code: contracts are concepts (kb-core ADR-0006), MCU ports are separate projects (ADR-0007), handlers are
single-threaded cores behind an owner or guarded facade (ADR-0009) with a declared start-up plan (ADR-0010). The
handbook moved headers to include guards (KB-CPP-019, MISRA C++:2023 Rule 19.2.1) and drivers to one start entry
point ([ADR-0021](0021-one-start-up-entry-point.md)). A newcomer reading the standard was told to write `Base*`
classes, `VisitDriver()`, a mutex per handler, PascalCase files with `#pragma once` and `Status::Bus`, none of which exists.

A standard that the reference code contradicts cannot be enforced. Where kb-core's choice is deliberate (an ADR, or
the same choice in every file), the standard follows it.

## Decision

| Area | The standard now says | kb-core source |
| --- | --- | --- |
| Contracts | C++20 concepts in `kb::iface`; no virtual functions in kb-core, and HALs add no base classes ([ADR-0022](0022-product-hals-on-kb-core.md), [ADR-0024](0024-virtual-functions-by-layer.md)); run-time choice by a type-erased `*Ref` | ADR-0006 |
| MCU code | Each family is a port (`components/ports/<mcu>/`, later `port-<family>`) that satisfies the concepts; kb-core compiles no MCU source and no file tests a platform macro | ADR-0001, ADR-0007 |
| Parts | `utils`, `rtos`, `dma`, `interfaces`, `handlers`, and `runtime` for HALs; one target and include root each | ADR-0001, ADR-0037 |
| Handlers | `HandlerCore` (single-threaded, no lock) per chip in one binding header; reached only through `OwnerAccess` (owner task) or `Guarded` (mutexes); a `ServiceKey` gates every mutating call; typed operations are `Command`/`Reply` with an `Op`; health is a lock-free `HealthRecord`; no `VisitDriver()`, no handler mutex of its own | ADR-0009 |
| Start-up | `EnsureInitialized()` is the one start; it runs a `constexpr` start-up plan; a failure destroys the driver and the next start begins at stage 1; owner tasks step it without blocking | ADR-0010, [ADR-0021](0021-one-start-up-entry-point.md) |
| Errors | `kb::Status` has kb-core's values (`BusError`, `NoDevice`, `NotReady`, ..., `DeviceIdMismatch`); `kb::Result<T>` has `IsOk()`, `Value()`, `Error()`, `Detail()`; headers `kb/utils/status.hpp`, `result.hpp` | `components/lib/utils` |
| Time and threads | `kb::Instant` from `kb::rtos::Now()`; `kb::rtos::SleepFor()` waits at least the time asked; `kb::rtos::Mutex`, `Thread<Derived, StackBytes>`, `Queue`, `EventFlags`, `CriticalSection{lock}` over a per-object `SpinLock`; core affinity in `ThreadConfig::core` | `components/lib/rtos`, ADR-0037 |
| Files and headers | snake_case `.hpp` named after the main concept; an `#ifndef` guard named from the include path; no `#pragma` | every header in `components/lib` |
| Driver lifecycle | no public `Initialize()`; `EnsureInitialized()` is the only start; `ApplyConfig()` | [ADR-0021](0021-one-start-up-entry-point.md), every driver |
| Tool configs | The handbook's `config/` equals the files kb-core and the drivers carry (adds `-modernize-use-ranges` and the `CONFIG_*` macro allowance) | `_config/` |

Where kb-core is not uniform, the standard says so and the owner decides; it does not pick silently.

Where kb-core contradicts a rule that a MISRA C++:2023 requirement backs, the rule stands and kb-core changes. The
one case found: kb-core's mapping switches list every enumerator with no `default:`, while
[KB-CPP-053](../rules/cpp.md#kb-cpp-053) requires `default: break;` because MISRA C++ Rule 9.4.2 requires it for a
scoped enumeration. Dropping a MISRA requirement would need a deviation record, which "the reference code does it"
is not a reason for.

Include guards are named from the include path, as every kb-core header already is
(`KB_HANDLERS_BINDINGS_PCAL9555_HPP`); for a driver's flat `inc/` the name is the same as before, so no driver
changes. `checks/source_checks.py` checks the new form, kb-core's `components/` included.

## Consequences

- One story from the standard to the code: the pages, checklists and configs change in the same PR.
- Repositories already following kb-core need no change; the standard's old shapes are gone, not deprecated.
- Future kb-core decisions that change a rule here need a standards ADR as well, in the same week, or the
  standard drifts again.
- These earlier rules are replaced by the rows above; the other rules of those records stand: ADR-0001's
  twelve-value `Status` and `ok()`, ADR-0002's public `Initialize()` and manager facade, ADR-0003's `Base*`
  run-time boundary, ADR-0004's `Status::NoMemory` (now `Full`), ADR-0008's `kb::hal` and `<board>` namespaces,
  ADR-0013's four parts and `interfaces/mcu/<family>/`, and ADR-0014's `interfaces/mcu/<family>/` location.

## Alternatives rejected

| Option | Why not |
| --- | --- |
| Change kb-core to match the old pages | Undoes kb-core ADRs that the owner accepted with reasons (no virtual functions, one locking story per bus) |
| Leave the pages and document exceptions | Every newcomer writes the wrong shape first; a rule the reference code breaks cannot be checked |
| Copy kb-core's docs into the standard | Two copies drift; the standard states the rules and links kb-core for the detail |
