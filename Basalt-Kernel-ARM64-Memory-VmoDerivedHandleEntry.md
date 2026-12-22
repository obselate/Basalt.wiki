[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Memory.VmoDerivedHandleEntry`

**Declared access** `internal`

Records a derived VMO capability handle slot for authoritative revocation.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Active` | `uint` | Non-zero when this derived handle entry is active. |
| `TaskId` | `uint` | Task identifier holding the derived handle slot. |
| `SlotIndex` | `uint` | Zero-based handle slot index inside the holding task. |
| `Pad` | `uint` | Explicit alignment padding. |
