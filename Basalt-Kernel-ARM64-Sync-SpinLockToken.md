[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Sync.SpinLockToken`

**Declared access** `internal`

Captures saved interrupt flags and prior lock rank state in a single 64-bit register value.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Packed` | `ulong` | Packed bitfield storing saved interrupt flags in bits 16..63, outermost-restore bit 8, and prior held lock rank mask in bits 0..7. |
