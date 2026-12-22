[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Capabilities.TaskHandleTable`

**Declared access** `internal`

Represents a demand-paged 2-level capability handle table scaling from 256 direct slots up to 1,048,576 (2^20) handles per task.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Leaf0Phys` | `ulong` | Direct fast-path 4 KB physical page holding capability slots 0 through 255 for the entire task lifetime. |
| `DirPhys` | `TaskHandleTable.<DirPhys>e__FixedBuffer` | Physical addresses of up to 16 lazily allocated 4 KB L1 directory pages covering 65,536 slots each. |
| `DirFloorGen` | `TaskHandleTable.<DirFloorGen>e__FixedBuffer` | Monotonic floor generation preserved per L1 directory whenever an empty directory page is reclaimed. |
| `DirLiveLeaves` | `TaskHandleTable.<DirLiveLeaves>e__FixedBuffer` | Count of currently allocated non-zero leaf pages inside each L1 directory. |
| `Leaf0LiveCount` | `uint` | Number of occupied capability slots in [`TaskHandleTable.Leaf0Phys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-TaskHandleTable) (0 to 256). |
| `OwnedPageCount` | `uint` | Exact count of 4 KB physical frames currently owned by this table ([`TaskHandleTable.Leaf0Phys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-TaskHandleTable) plus all active L1 dirs and leaves). |
| `HighestAllocatedSlotExclusive` | `uint` | Exclusive upper bound of allocated slot indices enabling O(allocated) iteration. |
| `TablePad` | `uint` | Explicit 8-byte alignment padding. |
