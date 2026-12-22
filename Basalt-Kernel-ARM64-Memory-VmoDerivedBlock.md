[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Memory.VmoDerivedBlock`

**Declared access** `internal`

Represents one demand-paged 4 KB overflow block storing up to 255 [`VmoDerivedHandleEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoDerivedHandleEntry) records for a VMO.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `NextBlockPhys` | `ulong` | 4 KB physical address of the next overflow block in the chain, or 0 at tail. |
| `LiveCount` | `uint` | Number of currently active [`VmoDerivedHandleEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoDerivedHandleEntry) records in this block (0 to 255). |
| `ChargedQuotaGroupId` | `uint` | One-based hierarchical quota group charged for this 4 KB overflow block, or 0 if unconstrained. |
| `Entries` | `VmoDerivedBlock.<Entries>e__FixedBuffer` | Raw byte backing store for 255 16-byte [`VmoDerivedHandleEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoDerivedHandleEntry) records. |
