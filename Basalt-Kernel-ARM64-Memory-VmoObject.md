[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Memory.VmoObject`

**Declared access** `internal`

Represents the kernel state of one Virtual Memory Object up to 32 GB RAM (3-depth radix) or 64 GB physical MMIO with inline plus demand-paged mapping and derived chains.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Active` | `uint` | Non-zero when this VMO descriptor is active. |
| `OwnerTaskId` | `uint` | Task identifier that created and owns this VMO. |
| `ByteSize` | `ulong` | Total page-rounded byte length of the VMO. |
| `PageCount` | `uint` | Number of backing 4 KB pages (up to 8,388,608 RAM or 16,777,216 MMIO). |
| `Revoked` | `uint` | Non-zero once authoritative revocation has been invoked on this VMO. |
| `TopRadixSlots` | `uint` | Count of leading entries populated in [`VmoObject.FrameListPages`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoObject) (inline frames for depth 0, L0 pages for depth 1, L1 directory pages for depth 2). |
| `InternalOwned` | `uint` | Non-zero when this VMO is kernel-internal (PE sections or thread stacks) without a Ring-3 root handle. |
| `ObjectGeneration` | `uint` | Monotonically incremented generation counter preventing stale RingVmoId aliasing across VMO reuse. |
| `UnconfirmedDma` | `uint` | Non-zero when any IOMMU DMA invalidation referencing this VMO timed out and backing frames must be quarantined on teardown. |
| `ActiveMappingCount` | `uint` | Count of active virtual mappings referencing this VMO across inline and overflow blocks. |
| `ActiveDerivedCount` | `uint` | Count of active derived capability handles referencing this VMO across inline and overflow blocks. |
| `MetadataPageCount` | `uint` | Exact count of 4 KB metadata pages owned by this VMO (radix L0/L1 pages plus mapping and derived overflow blocks). |
| `DmaBindCount` | `ushort` | Count of active hardware IOMMU DMA bindings referencing this VMO. |
| `RadixDepth` | `byte` | Radix tree depth for RAM VMOs (0 for inline up to 32 pages, 1 for up to 64 MB, 2 for up to 32 GB). |
| `IsWriteCombining` | `byte` | Non-zero when this physical MMIO VMO maps using PAT PA4 Write-Combining rather than UC. |
| `MmioPhysBase` | `ulong` | Non-zero 4 KB-aligned physical base address for non-RAM physical MMIO VMOs (such as UEFI GOP), or 0 for RAM VMOs. |
| `MappingOverflowHeadPhys` | `ulong` | Physical head pointer of the demand-paged [`VmoMappingBlock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoMappingBlock) overflow chain, or 0 when empty. |
| `DerivedOverflowHeadPhys` | `ulong` | Physical head pointer of the demand-paged [`VmoDerivedBlock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoDerivedBlock) overflow chain, or 0 when empty. |
| `ChargedQuotaGroupId` | `uint` | One-based hierarchical quota group permanently charged for this VMO's backing and radix frames until destruction, or 0 if unconstrained. |
| `QuotaPad` | `uint` | Explicit alignment padding. |
| `ChargedFrameCount` | `ulong` | Exact count of backing plus radix metadata 4 KB frames charged to [`VmoObject.ChargedQuotaGroupId`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoObject). |
| `FrameListPages` | `VmoObject.<FrameListPages>e__FixedBuffer` | Top-level radix slots: inline backing frame addresses (depth 0), L0 frame-list pages (depth 1), or L1 directory pages (depth 2). |
| `InlineMappings` | `VmoObject.<InlineMappings>e__FixedBuffer` | Four inline 32-byte [`VmoMappingEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoMappingEntry) slots avoiding overflow allocation for typical VMOs. |
| `InlineDerived` | `VmoObject.<InlineDerived>e__FixedBuffer` | Four inline 16-byte [`VmoDerivedHandleEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoDerivedHandleEntry) slots avoiding overflow allocation for typical VMOs. |
