# Errors

One error model for the whole stack: drivers keep their own small `Error` enum, every layer above a driver speaks
`kb::Status`, and the original code travels along as `Detail()`. Decisions: [ADR-0001](../adr/0001-error-model.md),
[ADR-0023](../adr/0023-standard-follows-kb-core.md).

## `kb::Status` and `kb::Result<T>`

`kb/utils/status.hpp` and `kb/utils/result.hpp` in kb-core's `utils` part, which every other part already depends
on. Drivers do not include them.

| Value | Name | Meaning |
| --- | --- | --- |
| 0 | `Ok` | The call did what was asked; the only success |
| 1 | `InvalidArgument` | An argument is outside what the call accepts; nothing was done |
| 2 | `OutOfRange` | A value or index does not fit the destination |
| 3 | `Timeout` | The bounded wait ended before the event |
| 4 | `Busy` | The resource is held by someone else; try again |
| 5 | `NotReady` | The object is not started, or not yet able to serve the call |
| 6 | `NoDevice` | Nothing answered at the address (an I2C address NACK, a missing chip, a floating bus) |
| 7 | `Nack` | The device refused a data byte |
| 8 | `BusError` | The bus failed: arbitration lost, a stuck line, a framing or parity error |
| 9 | `Overflow` | Data arrived faster than it was consumed, or a result does not fit |
| 10 | `Full` | A fixed-capacity container or queue has no free slot |
| 11 | `Empty` | A container or queue has nothing to take |
| 12 | `Unsupported` | The port, backend or chip does not provide this operation |
| 13 | `AlreadyStarted` | A start was asked of an object that is already started |
| 14 | `CrcMismatch` | A received checksum does not match the data |
| 15 | `Fault` | A failure no other value describes; `Detail()` holds the original code |
| 16 | `NotPermitted` | The caller holds no valid permission for this effect (an authority epoch); added with the runtime, kb-core ADR-0037 |
| 17 | `DeviceIdMismatch` | A device answered with a valid reply, but its identity is not the expected part (wrong variant, address strap or chip, another applet, counterfeit); `Detail()` holds the identity read |

```cpp
kb::Result<uint16_t> r = kb::handlers::pcal9555::ReadInputs(io, kb::Milliseconds{5U});
if (r.IsOk()) {
  Use(r.Value());
} else {
  Report(r.Error(), r.Detail());  // Error() is the kb::Status, Detail() the driver's code
}
```

Rules:

- `Result<T>` has `Success(value)`, `Failure(status, detail)`, `IsOk()`, `Value()`, `ValueOr()`, `Error()` and
  `Detail()`. A default `Result` is a `NotReady` failure and `Failure(Ok)` becomes `Fault`, so nothing reads as a
  success by accident.
- New values are added only by changing kb-core's header and this page together. Values are never renumbered.
- `Detail()` is diagnostic. Code MUST NOT branch on it; it branches on `Error()`.
- A `Result` that is ignored is a warning (`[[nodiscard]]`), which CI turns into an error.
- `ToString()` returns a static name for every value and `"Unknown"` otherwise.

## Which layer returns what

| Layer | Returns | Maps from | Where the mapping lives |
| --- | --- | --- | --- |
| Driver | `<chip>::Result<T>` with `<chip>::Error` | port hook `bool` results | the driver |
| Port (`kb::iface` contract) | `kb::Result<T>` or `kb::Status`, the vendor code in `Detail()` | the SDK's codes | the port's boundary files |
| Handler | `kb::Result<T>` | `<chip>::Error` | one `ToStatus(<chip>::Error)` per binding |
| HAL manager | `kb::Outcome` for mutators, `kb::Reading<T>` for values, presence for parts | handler results and health | the manager |
| Product | its own fault catalogue (protocol codes, fault IDs) | `kb::Status` plus the HAL's `Part` | one table in the product |

Each mapping happens once, at the boundary. A layer MUST NOT re-map a `Status` it received from below; it passes
it up, possibly with its own detail.

## Driver `Error` to `kb::Status`

The driver base set has fixed values ([driver.md](driver.md#errors-and-result)), so every binding starts from the
same table:

| `<chip>::Error` | `kb::Status` |
| --- | --- |
| `Ok` | `Ok` |
| `NotInitialized` | `NotReady` |
| `InvalidArgument` | `InvalidArgument` |
| `Bus` | `BusError` |
| `Timeout` | `Timeout` |
| `DeviceIdMismatch` | `DeviceIdMismatch` |
| `Crc` | `CrcMismatch` |
| `Busy` | `Busy` |
| `DeviceFault` | `Fault` |
| `Unsupported` | `Unsupported` |
| `NoDevice` | `NoDevice` |
| `InvalidReply` | `BusError` |
| `OutOfRange` | `OutOfRange` |
| chip-specific (16 and up) | chosen per value by the binding, documented on the handler page |

`InvalidReply` maps to `BusError` because something answered but the frame was not a valid reply: the link, not
the part's identity, is in doubt. The driver's `ErrorContext` ([driver.md](driver.md#failure-context)) keeps the
evidence, so nothing is lost in the mapping.

A device ID mismatch is its own condition, kept apart from `NoDevice` and `Fault`:

- Every binding maps the driver's `DeviceIdMismatch` to `kb::Status::DeviceIdMismatch`.
- An identity a floating bus produces (all ones, all zeros) is not a mismatch: nothing real answered, so it is
  `NoDevice`, and a driver reports it that way ([KB-CPP-116](../rules/cpp.md#kb-cpp-116)).
- In a HAL, `DeviceIdMismatch` makes the part's presence `Faulted` with cause `DeviceIdMismatch` (it answered, but
  must never be used); `NoDevice` makes it `Absent`. Both are probed again with back-off, so a noisy misread
  recovers and a wrong part stays `Faulted`.

Reason: on a mismatch the bus and the chip demonstrably work and the wrong part is fitted. Folding it into
`NoDevice` hides an assembly or configuration error; folding it into `Fault` hides that the part itself is fine.
kb-core adds the value as `kb::Status::DeviceIdMismatch = 17` and every binding maps to it (owner decision
2026-12-03).

```cpp
// kb-core/components/lib/handlers/inc/kb/handlers/bindings/zp100.hpp
[[nodiscard]] constexpr kb::Status ToStatus(::zp100::Error error) noexcept {
  kb::Status s = kb::Status::Fault;
  switch (error) {
  case ::zp100::Error::Ok:
    s = kb::Status::Ok;
    break;
  case ::zp100::Error::NotInitialized:
    s = kb::Status::NotReady;
    break;
  case ::zp100::Error::Bus:
    s = kb::Status::BusError;
    break;
  // ... every enumerator
  default:
    break;
  }
  return s;
}
```

The switch MUST list every enumerator and end with `default: break;` before the fallback return (MISRA C++
Rule 9.4.2 requires the default for a scoped enumeration, which can hold a value that is no enumerator). The build
enables `-Wswitch-enum`, so a new driver value that the binding does not map yet is still a warning
([KB-CPP-053](../rules/cpp.md#kb-cpp-053)). One exit, through a result variable, as in the rest of kb-core.

### Common chip-specific codes

Chip-specific values are the driver's own, but two meanings come up in most drivers. When a driver needs one, it
uses this name, so a reader and a binding know what it means without opening the driver
([KB-CPP-047](../rules/cpp.md#kb-cpp-047)):

| `<chip>::Error` | Meaning | `kb::Status` |
| --- | --- | --- |
| `Pin` | A `GpioSet` or `GpioRead` hook failed | `BusError` |
| `NotReady` | The chip answered but is not ready, or the value is not a measurement yet ([KB-CPP-124](../rules/cpp.md#kb-cpp-124), [KB-CPP-127](../rules/cpp.md#kb-cpp-127)) | `NotReady` |

The base codes keep their meaning:

- `Bus`: a transfer the port reported as failed.
- `NoDevice`: nothing answered. That is an address NACK, silence where a reply was due, or a reply only a stuck,
  floating or looped-back line produces, ruled out by an anchor ([KB-CPP-116](../rules/cpp.md#kb-cpp-116)).
- `InvalidReply`: something answered, but the frame breaks the protocol's structure, or reads that must agree did
  not.
- `DeviceIdMismatch`: a valid, stable reply from another part.
- `Crc`: a checksum or reply-tag mismatch, checked after the line pattern, so a stuck line is `NoDevice`, not `Crc`.
- `OutOfRange`: a valid value outside the datasheet's range, or a reserved "no data" code. It is never clamped.
- `Timeout`: a wait that expired.
- `Busy`: a command the chip refused while busy.

## HAL managers

- A mutator returns `kb::Outcome`: `Done{status}` when the owner verified the effect in the call,
  `Pending{ticket}` when it is stored or forwarded, `Refused{status}` when nothing was done
  ([hal.md](hal.md#results)). `Refused(Ok)` becomes `Fault`.
- An exactly-once request is confirmed by its `kb::Completion`: `Pending`, `Done{status}` or `Lost` (the record was
  reused or the owner restarted; the effect is unknown). The caller's deadline is its own clock.
- A value is a `kb::Reading<T>`; its `Quality` (`NotYet`, `Ok`, `Stale`, `Failed`, `OutOfRange`, `NotFitted`)
  says whether it may be used.
- A part that cannot be used reports it through presence (`PresenceEntry`: presence, cause, detail, root), not
  through a last-error field. Presence is derived from handler health, never by touching a bus.

## Products

A product translates `kb::Status` plus the HAL's `Part` into its own fault catalogue in one table (for example a
protocol emergency code and a fault ID). Product code MUST NOT inspect `Detail()` or driver `Error` values. Fault
catalogues are product-specific and never live in kb-core.

## What is not allowed

- Returning `bool` from a call that can fail for more than one reason.
- Logging an error and returning `Ok`, or returning `Done` for an effect the caller did not verify.
- An SDK error type (`esp_err_t`, `HAL_StatusTypeDef`) above the port.
- A second error enum for a layer that already has one (`ManagerError`, `HalError`, `CommError`).
- Exceptions. Every repository builds with `-fno-exceptions`.
