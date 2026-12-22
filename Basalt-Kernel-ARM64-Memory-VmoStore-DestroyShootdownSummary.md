[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Memory.VmoStore.DestroyShootdownSummary`

**Declared access** `private` in [`Basalt.Kernel.Memory.VmoStore`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoStore)

Captures single-mapping range metadata during VMO teardown so small single-mapped VMOs avoid full CR3 flushes.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `MappingCount` | `uint` | Number of active mapping entries unmapped during teardown. |
| `SingleVaddr` | `ulong` | Starting Ring-3 virtual address of the first unmapped entry. |
| `SinglePageCount` | `uint` | Page count of the first unmapped entry. |
| `SingleTask` | `TaskControlBlock*` | Task control block owning the first unmapped entry. |
| `LocalMatchedPreEpoch` | `bool` | True when the executing CPU's context tag matched [`DestroyShootdownSummary.SingleTask`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoStore-DestroyShootdownSummary) prior to unmapping. |
