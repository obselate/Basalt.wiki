[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Tasks.TaskQuotaAuditSlot`

**Declared access** `internal`

Holds double-entry recomputed totals for one [`TaskQuotaGroup`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskQuotaGroup) during [`KernelAudit`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Audit-KernelAudit) verification.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `ExpectedRefs` | `uint` | Recomputed direct live object and child-group reference count. |
| `ExpectedHandles` | `uint` | Recomputed subtree live capability handle count. |
| `ExpectedThreads` | `uint` | Recomputed subtree live thread count. |
| `Pad` | `uint` | Explicit alignment padding. |
| `ExpectedFrames` | `ulong` | Recomputed subtree 4 KB physical frame count including quarantined frames. |
| `ReservedPad` | `ulong` | Reserved alignment word. |
