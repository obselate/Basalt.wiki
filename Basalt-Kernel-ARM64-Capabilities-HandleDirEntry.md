[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Capabilities.HandleDirEntry`

**Declared access** `internal`

Represents one 16-byte directory entry inside a demand-paged 4 KB L1 handle directory (256 entries per directory page).

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `LeafPhys` | `ulong` | 4 KB-aligned physical address of the backing 256-slot [`CapabilitySlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-CapabilitySlot) leaf page, or 0 when unallocated. |
| `LiveCount` | `uint` | Number of currently occupied capability slots inside this leaf page (0 to 256). |
| `FloorGeneration` | `uint` | Monotonic minimum generation counter preserved across leaf reclamation to prevent ABA handle aliasing. |
