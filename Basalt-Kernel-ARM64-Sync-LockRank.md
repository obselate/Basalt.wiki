[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Sync.LockRank`

**Declared access** `internal`

Defines the strict monotonic lock acquisition rank hierarchy enforcing deadlock-free lock ordering.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `TaskShard` | `LockRank` | Outermost sharded lock protecting canonical minId-to-maxId task and endpoint pairs. |
| `TaskTable` | `LockRank` | Second-rank lock protecting global task, thread, and capability handle tables. |
| `Scheduler` | `LockRank` | Third-rank lock protecting per-CPU scheduler runqueues. |
| `VmoTable` | `LockRank` | Fourth-rank lock protecting VMO descriptors, mappings, derived handles, and user page tables. |
| `PhysicalAllocator` | `LockRank` | Fifth-rank lock protecting physical frame bitmap allocations and frees. |
| `FrameMagazine` | `LockRank` | Sixth-rank lock protecting per-core zeroed 4 KB frame magazines on fast paths and during low-memory remote drains. |
| `IommuHardware` | `LockRank` | Seventh-rank leaf lock protecting hardware IOMMU MMIO queues, context writes, and fault records. |
| `SerialTelemetry` | `LockRank` | Innermost lock serializing diagnostic COM1, PL011, and @EVENT line output. |
