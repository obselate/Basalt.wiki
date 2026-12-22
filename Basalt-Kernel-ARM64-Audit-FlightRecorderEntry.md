[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Audit.FlightRecorderEntry`

**Declared access** `internal`

Fixed 32-byte structured boot and fault timeline record stored inside the 4 KB Ring-0 flight recorder ring.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `CycleStamp` | `ulong` | Monotonic processor cycle counter value when the event was recorded. |
| `StageTag` | `uint` | 4-byte ASCII stage identifier tag. |
| `GateTag` | `uint` | 4-byte ASCII gate or milestone identifier tag. |
| `Value0` | `ulong` | Primary 64-bit diagnostic value or status word. |
| `Value1` | `ulong` | Secondary 64-bit diagnostic value or detail word. |
