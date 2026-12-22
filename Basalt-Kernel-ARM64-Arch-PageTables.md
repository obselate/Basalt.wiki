[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.PageTables`

**Declared access** `internal`

Manages 4-level ARM64 VMSAv8-64 4 KB granule translation tables with dual TTBR0/TTBR1 isolation and W^X auditing.

## Internal members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `KptiEnabled` | `bool` | `get` | Always false on ARM64 because hardware split TTBR0_EL1 and TTBR1_EL1 tables already isolate EL0 from EL1. |
| `KptiPml4Physical` | `ulong` | `get` | Always 0 on ARM64 because separate software KPTI template tables are not needed. |
| `TaskRootFrameCount` | `ulong` | `get` | Number of 4 KB root frames allocated per task address space on ARM64 (always 1). |

| Field | Type | Description |
| --- | --- | --- |
| `HigherHalfBase` | `ulong` | Base virtual address of the kernel higher-half direct physical map (TTBR1_EL1 L0\[256\]). |
| `ExpectedPeMachine` | `ushort` | Expected PE32+ COFF machine identifier for ARM64 executables (IMAGE_FILE_MACHINE_ARM64). |
| `NullGuardEnd` | `ulong` | Exclusive end of the permanently unmapped Ring-3 null-dereference guard region (64 KB). |
| `UserVirtMin` | `ulong` | Lowest valid Ring-3 virtual address immediately above the 64 KB null guard. |
| `UserVirtMax` | `ulong` | Exclusive upper bound of Ring-3 virtual space in TTBR0_EL1 L0\[0..255\]. |
| `DescValid` | `ulong` | Descriptor valid bit (bit 0). |
| `DescTableOrPage` | `ulong` | Table (L0..L2) or Page (L3) discriminator bit (bit 1). |
| `AttrNormalWb` | `ulong` | Descriptor AttrIndx 0: Normal Inner/Outer Write-Back Read/Write-Allocate (MAIR byte 0 = 0xFF). |
| `AttrDeviceMmio` | `ulong` | Descriptor AttrIndx 1: Device-nGnRnE strongly ordered MMIO (MAIR byte 1 = 0x00). |
| `AttrNormalNc` | `ulong` | Descriptor AttrIndx 2: Normal Non-Cacheable / Write-Combining (MAIR byte 2 = 0x44). |
| `PteApUser` | `ulong` | Access Permission bit AP\[1\] enabling EL0 access (bit 6). |
| `PteApReadOnly` | `ulong` | Access Permission bit AP\[2\] selecting read-only access (bit 7). |
| `PteShInner` | `ulong` | Shareability field Inner Shareable (SH = 0b11, bits \[9:8\]). |
| `PteAf` | `ulong` | Access Flag bit (AF = 1, bit 10). |
| `PteNg` | `ulong` | Non-Global bit marking EL0 task-private TLB entries (nG = 1, bit 11). |
| `PtePxn` | `ulong` | Privileged Execute-Never bit forbidding EL1 instruction fetch (PXN = 1, bit 53). |
| `PteUxn` | `ulong` | Unprivileged Execute-Never bit forbidding EL0 instruction fetch (UXN = 1, bit 54). |
| `MairEl1Value` | `ulong` | MAIR_EL1 attribute table: Idx0=0xFF (Normal WB), Idx1=0x00 (Device-nGnRnE), Idx2=0x44 (Normal NC/WC). |
| `AddrMask` | `ulong` | Physical 4 KB frame address mask inside a 64-bit VMSAv8-64 descriptor (bits \[47:12\]). |
| `Page4K` | `ulong` | Standard 4 KB page size in bytes. |
| `Page2M` | `ulong` | Huge 2 MB block size in bytes. |
| `IsActive` | `bool` | Indicates whether the higher-half VMSAv8-64 kernel tables are active. |
| `Pml4Physical` | `ulong` | Physical address of the root kernel L0 translation table loaded in TTBR1_EL1. |
| `KernelTableFrameCount` | `ulong` | Exact count of 4 KB frames allocated for the root kernel page-table hierarchy. |
| `UserTablePruneThreshold` | `uint` | Threshold of per-task user page-table frames above which empty tables are reclaimed on unmap. |

[AuditKptiTemplate](#auditkptitemplate) / [AuditKptiUserRoot](#auditkptiuserroot) / [ResetForBoot](#resetforboot) / [AllocZeroTablePhys](#alloczerotablephys) / [Map2M](#map2m) / [Split2MAndSet4K](#split2mandset4k) / [MapKernelMmio4K](#mapkernelmmio4k) / [MapKernelMmio2M](#mapkernelmmio2m) / [MapEarlyBootMmio4K](#mapearlybootmmio4k) / [ReleaseLowerHalfIdentityMap](#releaselowerhalfidentitymap) / [AuditWxRecursive](#auditwxrecursive) / [AuditTaskUserWx](#audittaskuserwx) / [AuditSupervisorBoundary](#auditsupervisorboundary) / [CountUserTableFrames](#countusertableframes) / [CreateTaskPml4](#createtaskpml4) / [MapUser4K](#mapuser4k) / [MapUserMmio4K](#mapusermmio4k) / [MapUserWc4K](#mapuserwc4k) / [MapUserWc2M](#mapuserwc2m) / [UnmapUser2M](#unmapuser2m) / [UnmapUser4K](#unmapuser4k) / [UnlinkEmptyUserTablesInRange](#unlinkemptyusertablesinrange) / [TryLookupUserPte](#trylookupuserpte) / [IsUserExecutableAddress](#isuserexecutableaddress) / [IsUserWritableAddress](#isuserwritableaddress) / [DestroyTaskPml4](#destroytaskpml4) / [DestroyTrampolineOnlyPml4](#destroytrampolineonlypml4) / [IsLeafUserWritableData](#isleafuserwritabledata) / [IsLeafUserExecutable](#isleafuserexecutable) / [IsIntermediateTableEntry](#isintermediatetableentry) / [PicoStackAlignMask](#picostackalignmask)

### AuditKptiTemplate

```csharp
internal static ulong AuditKptiTemplate()
```

Returns 0 on ARM64 because software KPTI templates are not used.

**Returns** Zero.

### AuditKptiUserRoot

```csharp
internal static ulong AuditKptiUserRoot(ulong taskRootPhys)
```

Returns 0 on ARM64 because TTBR0_EL1 and TTBR1_EL1 are isolated in hardware.

| Parameter | Description |
| --- | --- |
| `taskRootPhys` | Unused task root physical address. |

**Returns** Zero.

### ResetForBoot

```csharp
internal static void ResetForBoot()
```

Resets root paging state before building a fresh kernel L0 hierarchy.

### AllocZeroTablePhys

```csharp
internal static ulong AllocZeroTablePhys(bool isKernelTable)
```

Allocates a zeroed 4 KB page-table frame and tracks it when owned by the kernel hierarchy.

| Parameter | Description |
| --- | --- |
| `isKernelTable` | True if the frame belongs to the root kernel translation hierarchy. |

**Returns** Physical address of the newly zeroed 4 KB frame.

### Map2M

```csharp
internal static void Map2M(ulong rootPhys, ulong virt, ulong phys, ulong attrs)
```

Maps a 2 MB block descriptor at `virt` to `phys` with `attrs`.

| Parameter | Description |
| --- | --- |
| `rootPhys` | Physical address of the L0 root table. |
| `virt` | 2 MB-aligned virtual address. |
| `phys` | 2 MB-aligned physical address. |
| `attrs` | VMSAv8-64 block attribute bits (without low type bits \[1:0\]). |

### Split2MAndSet4K

```csharp
internal static void Split2MAndSet4K(
    ulong rootPhys,
    ulong virt,
    ulong phys,
    ulong attrs
)
```

Splits an existing 2 MB block mapping if present and installs a 4 KB page descriptor at `virt`.

| Parameter | Description |
| --- | --- |
| `rootPhys` | Physical address of the L0 root table. |
| `virt` | 4 KB-aligned virtual address. |
| `phys` | 4 KB-aligned physical address. |
| `attrs` | VMSAv8-64 page attribute bits (without low type bits \[1:0\]). |

### MapKernelMmio4K

```csharp
internal static void MapKernelMmio4K(ulong physAddr)
```

Maps a 4 KB hardware MMIO page as Device-nGnRnE kernel RW+PXN+UXN inside the higher-half direct map.

| Parameter | Description |
| --- | --- |
| `physAddr` | Physical address within the 4 KB MMIO page. |

### MapKernelMmio2M

```csharp
internal static void MapKernelMmio2M(ulong physAddr2M)
```

Maps a 2 MB hardware MMIO region as Device-nGnRnE kernel RW+PXN+UXN inside the higher-half direct map.

| Parameter | Description |
| --- | --- |
| `physAddr2M` | 2 MB-aligned physical base address. |

### MapEarlyBootMmio4K

```csharp
internal static void MapEarlyBootMmio4K(ulong physAddr)
```

Maps a 4 KB hardware MMIO page into both identity (early boot) and higher-half maps as Device-nGnRnE.

| Parameter | Description |
| --- | --- |
| `physAddr` | Physical address within the 4 KB MMIO page. |

### ReleaseLowerHalfIdentityMap

```csharp
internal static ulong ReleaseLowerHalfIdentityMap()
```

Clears and reclaims all lower-half boot identity-map L0\[0..255\] entries after pivoting into higher half.

**Returns** Number of 4 KB page-table frames returned to [`PhysicalAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator).

### AuditWxRecursive

```csharp
internal static ulong AuditWxRecursive(
    ulong tablePhys,
    int level,
    out ulong leafCount
)
```

Walks a VMSAv8-64 translation hierarchy and counts any W^X violations (writable and executable simultaneously).

| Parameter | Description |
| --- | --- |
| `tablePhys` | Physical address of the table to inspect. |
| `level` | Hierarchy level (4 = L0, 3 = L1, 2 = L2, 1 = L3). |
| `leafCount` | Receives the total count of active leaf block and page mappings. |

**Returns** Number of W^X violations detected (must be zero).

### AuditTaskUserWx

```csharp
internal static ulong AuditTaskUserWx(ulong taskRootPhys)
```

Audits only L0\[0..255\] user entries of a task's TTBR0_EL1 table for W^X and PXN=1 invariants.

| Parameter | Description |
| --- | --- |
| `taskRootPhys` | Physical address of the task L0 table. |

**Returns** Number of W^X or supervisor-execute violations detected.

### AuditSupervisorBoundary

```csharp
internal static ulong AuditSupervisorBoundary(ulong rootPhys)
```

Verifies supervisor boundary isolation across kernel higher-half L0\[256..511\] or task TTBR0 L0\[256..511\].

| Parameter | Description |
| --- | --- |
| `rootPhys` | Physical address of the L0 table to audit. |

**Returns** Number of supervisor boundary violations detected (must be zero).

### CountUserTableFrames

```csharp
internal static ulong CountUserTableFrames(ulong taskRootPhys)
```

Counts all 4 KB translation table frames owned by a task's L0\[0..255\] hierarchy including the root L0 frame.

| Parameter | Description |
| --- | --- |
| `taskRootPhys` | Physical address of the task L0 root table. |

**Returns** Total count of 4 KB frames in the task's user hierarchy.

### CreateTaskPml4

```csharp
internal static ulong CreateTaskPml4()
```

Creates a fresh zeroed task EL0 root translation table for TTBR0_EL1 while TTBR1_EL1 remains permanently kernel-owned.

**Returns** Physical address of the new task L0 root table, or 0 on out-of-memory.

### MapUser4K

```csharp
internal static bool MapUser4K(
    ulong taskRootPhys,
    ulong userVirt,
    ulong phys,
    bool writable,
    bool executable,
    bool flushLocalTlb,
    ulong* mutationEpoch,
    uint* userTableFrameCount,
    uint quotaGroupId
)
```

Maps one 4 KB normal-memory user page into `taskRootPhys` enforcing strict W^X and I-cache coherency.

| Parameter | Description |
| --- | --- |
| `taskRootPhys` | Physical address of the task L0 root table. |
| `userVirt` | 4 KB-aligned Ring-3 virtual address. |
| `phys` | 4 KB-aligned backing physical frame address. |
| `writable` | True for RW+UXN+PXN mapping. |
| `executable` | True for RO+ExecEL0+PXN mapping (mutually exclusive with `writable`). |
| `flushLocalTlb` | True to broadcast TLB invalidation for `userVirt`. |
| `mutationEpoch` | Optional per-task epoch counter incremented on mutation. |
| `userTableFrameCount` | Optional per-task page-table frame counter incremented on table allocation. |
| `quotaGroupId` | Optional one-based hierarchical quota group charged when allocating intermediate user page-table frames. |

**Returns** True when the page was mapped cleanly.

### MapUserMmio4K

```csharp
internal static bool MapUserMmio4K(
    ulong taskRootPhys,
    ulong userVirt,
    ulong phys,
    bool writable,
    bool flushLocalTlb,
    ulong* mutationEpoch,
    uint* userTableFrameCount,
    uint quotaGroupId
)
```

Maps one 4 KB Device-nGnRnE MMIO page into `taskRootPhys` (always PXN=1, UXN=1).

| Parameter | Description |
| --- | --- |
| `taskRootPhys` | Physical address of the task L0 root table. |
| `userVirt` | 4 KB-aligned Ring-3 virtual address. |
| `phys` | 4 KB-aligned physical MMIO address. |
| `writable` | True for user-writable MMIO, or false for read-only MMIO. |
| `flushLocalTlb` | True to invalidate TLB for `userVirt`. |
| `mutationEpoch` | Optional per-task epoch counter incremented on mutation. |
| `userTableFrameCount` | Optional per-task page-table frame counter incremented on table allocation. |
| `quotaGroupId` | Optional one-based hierarchical quota group charged when allocating intermediate user page-table frames. |

**Returns** True when mapped cleanly.

### MapUserWc4K

```csharp
internal static bool MapUserWc4K(
    ulong taskRootPhys,
    ulong userVirt,
    ulong phys,
    bool writable,
    bool flushLocalTlb,
    ulong* mutationEpoch,
    uint* userTableFrameCount,
    uint quotaGroupId
)
```

Maps one 4 KB Normal Non-Cacheable (Write-Combining) page into `taskRootPhys` (always PXN=1, UXN=1).

| Parameter | Description |
| --- | --- |
| `taskRootPhys` | Physical address of the task L0 root table. |
| `userVirt` | 4 KB-aligned Ring-3 virtual address. |
| `phys` | 4 KB-aligned physical framebuffer/BAR address. |
| `writable` | True for user-writable access, or false for read-only. |
| `flushLocalTlb` | True to invalidate TLB for `userVirt`. |
| `mutationEpoch` | Optional per-task epoch counter incremented on mutation. |
| `userTableFrameCount` | Optional per-task page-table frame counter incremented on table allocation. |
| `quotaGroupId` | Optional one-based hierarchical quota group charged when allocating intermediate user page-table frames. |

**Returns** True when mapped cleanly.

### MapUserWc2M

```csharp
internal static bool MapUserWc2M(
    ulong taskRootPhys,
    ulong userVirt,
    ulong phys,
    bool writable,
    bool flushLocalTlb,
    ulong* mutationEpoch,
    uint* userTableFrameCount,
    uint quotaGroupId
)
```

Maps one 2 MB Normal Non-Cacheable (Write-Combining) block into `taskRootPhys` (always PXN=1, UXN=1).

| Parameter | Description |
| --- | --- |
| `taskRootPhys` | Physical address of the task L0 root table. |
| `userVirt` | 2 MB-aligned Ring-3 virtual address. |
| `phys` | 2 MB-aligned physical BAR/framebuffer address. |
| `writable` | True for user-writable access, or false for read-only. |
| `flushLocalTlb` | True to invalidate TLB for `userVirt`. |
| `mutationEpoch` | Optional per-task epoch counter incremented on mutation. |
| `userTableFrameCount` | Optional per-task page-table frame counter incremented on table allocation. |
| `quotaGroupId` | Optional one-based hierarchical quota group charged when allocating intermediate user page-table frames. |

**Returns** True when mapped cleanly.

### UnmapUser2M

```csharp
internal static bool UnmapUser2M(
    ulong taskRootPhys,
    ulong userVirt,
    bool flushLocalTlb,
    ulong* mutationEpoch
)
```

Unmaps a 2 MB user block entry at `userVirt`.

| Parameter | Description |
| --- | --- |
| `taskRootPhys` | Physical address of the task L0 root table. |
| `userVirt` | 2 MB-aligned Ring-3 virtual address. |
| `flushLocalTlb` | True to invalidate TLB. |
| `mutationEpoch` | Optional per-task epoch counter incremented on mutation. |

**Returns** True when a 2 MB block entry was present and cleared.

### UnmapUser4K

```csharp
internal static bool UnmapUser4K(
    ulong taskRootPhys,
    ulong userVirt,
    bool flushLocalTlb,
    ulong* mutationEpoch
)
```

Unmaps a 4 KB user leaf entry at `userVirt`.

| Parameter | Description |
| --- | --- |
| `taskRootPhys` | Physical address of the task L0 root table. |
| `userVirt` | 4 KB-aligned Ring-3 virtual address. |
| `flushLocalTlb` | True to invalidate TLB. |
| `mutationEpoch` | Optional per-task epoch counter incremented on mutation. |

**Returns** True when a 4 KB entry was present and cleared.

### UnlinkEmptyUserTablesInRange

```csharp
internal static uint UnlinkEmptyUserTablesInRange(
    ulong taskRootPhys,
    ulong startVirt,
    ulong pageCount,
    uint* userTableFrameCount,
    ulong* outFreedFrames,
    uint maxFreedFrames
)
```

Unlinks empty L3/L2/L1 tables across \[`startVirt`, `startVirt` + `pageCount` \* 4 KB) into `outFreedFrames`.

| Parameter | Description |
| --- | --- |
| `taskRootPhys` | Physical address of the task L0 root table. |
| `startVirt` | Starting Ring-3 virtual address. |
| `pageCount` | Number of 4 KB pages unmapped. |
| `userTableFrameCount` | Optional per-task table frame counter decremented per unlinked frame. |
| `outFreedFrames` | Caller buffer receiving unlinked table physical addresses. |
| `maxFreedFrames` | Maximum capacity of `outFreedFrames`. |

**Returns** Number of unlinked table frames written to `outFreedFrames`.

### TryLookupUserPte

```csharp
internal static bool TryLookupUserPte(
    ulong taskRootPhys,
    ulong userVirt,
    out ulong pteValue
)
```

Looks up a mapped Ring-3 leaf descriptor (4 KB page or 2 MB block) for `userVirt`.

| Parameter | Description |
| --- | --- |
| `taskRootPhys` | Physical address of the task L0 root table. |
| `userVirt` | Ring-3 virtual address to translate. |
| `pteValue` | Receives the resolved leaf descriptor (synthesized to page-aligned physical frame for 2 MB blocks). |

**Returns** True when a valid EL0 leaf mapping exists.

### IsUserExecutableAddress

```csharp
internal static bool IsUserExecutableAddress(ulong taskRootPhys, ulong userVirt)
```

Reports whether `userVirt` is mapped user-executable (AP\[1\]=1, UXN=0, PXN=1).

| Parameter | Description |
| --- | --- |
| `taskRootPhys` | Physical address of the task L0 root table. |
| `userVirt` | Ring-3 virtual address. |

**Returns** True when executable from EL0.

### IsUserWritableAddress

```csharp
internal static bool IsUserWritableAddress(ulong taskRootPhys, ulong userVirt)
```

Reports whether `userVirt` is mapped user-writable data (AP\[1\]=1, AP\[2\]=0, UXN=1).

| Parameter | Description |
| --- | --- |
| `taskRootPhys` | Physical address of the task L0 root table. |
| `userVirt` | Ring-3 virtual address. |

**Returns** True when writable data from EL0.

### DestroyTaskPml4

```csharp
internal static void DestroyTaskPml4(ulong taskRootPhys)
```

Frees every L0\[0..255\] table frame and the root L0 frame of a terminated user task.

| Parameter | Description |
| --- | --- |
| `taskRootPhys` | Physical address of the task L0 root table. |

### DestroyTrampolineOnlyPml4

```csharp
internal static void DestroyTrampolineOnlyPml4(
    ulong taskRootPhys,
    ulong trampVirt
)
```

Frees a trampoline-only task L0 hierarchy in O(1).

| Parameter | Description |
| --- | --- |
| `taskRootPhys` | Physical address of the task L0 root table. |
| `trampVirt` | 4 KB-aligned virtual address of the sole trampoline mapping. |

### IsLeafUserWritableData

```csharp
internal static bool IsLeafUserWritableData(ulong leafPte)
```

Reports whether a resolved user leaf descriptor permits EL0 writes and forbids execution (W^X data).

| Parameter | Description |
| --- | --- |
| `leafPte` | Resolved user leaf descriptor. |

**Returns** True when AP\[2\]=0 (writable) and UXN=1 (non-executable).

### IsLeafUserExecutable

```csharp
internal static bool IsLeafUserExecutable(ulong leafPte)
```

Reports whether a resolved user leaf descriptor permits EL0 instruction execution.

| Parameter | Description |
| --- | --- |
| `leafPte` | Resolved user leaf descriptor. |

**Returns** True when UXN=0 and PXN=1.

### IsIntermediateTableEntry

```csharp
internal static bool IsIntermediateTableEntry(ulong entry, int level)
```

Reports whether a VMSAv8-64 descriptor at `level` references a child table frame.

| Parameter | Description |
| --- | --- |
| `entry` | Raw 64-bit descriptor. |
| `level` | Hierarchy level (4 = L0, 3 = L1, 2 = L2, 1 = L3). |

**Returns** True when `level` is above L3 and bits \[1:0\] are 0b11.

### PicoStackAlignMask

```csharp
internal static ulong PicoStackAlignMask(ulong configuredRsp)
```

Returns the required stack alignment mask for a Pico-process syscall reflection stack pointer on ARM64 (always 16-byte aligned).

| Parameter | Description |
| --- | --- |
| `configuredRsp` | Optional dedicated handler stack pointer from `PicoTrapFrame.HandlerRsp`. |

**Returns** 0xF enforcing 16-byte ARM64 SP_EL0 alignment.

## Private members

[TableVirt](#tablevirt) / [EnsureTableEntry](#ensuretableentry) / [FreeSubtreeRecursive](#freesubtreerecursive) / [AuditTaskUserWxSubtree](#audittaskuserwxsubtree) / [AuditKernelHalfNoUserAccess](#auditkernelhalfnouseraccess) / [CountSubtreeFrames](#countsubtreeframes) / [MapUserLeaf4K](#mapuserleaf4k) / [EnsureUserTable](#ensureusertable) / [IsTableEmpty](#istableempty)

### TableVirt

```csharp
private static ulong* TableVirt(ulong phys)
```

Translates a page-table physical frame address to a writable entry array pointer.

| Parameter | Description |
| --- | --- |
| `phys` | Physical address of the 4 KB page-table frame. |

**Returns** Pointer to the 512 64-bit entries of the table.

### EnsureTableEntry

```csharp
private static ulong EnsureTableEntry(
    ulong tablePhys,
    int index,
    bool isKernelTable
)
```

Ensures a table descriptor exists at `index` inside `tablePhys`.

| Parameter | Description |
| --- | --- |
| `tablePhys` | Physical address of the parent translation table. |
| `index` | Zero-based slot index (0..511). |
| `isKernelTable` | True when allocating frames for the root kernel hierarchy. |

**Returns** Physical address of the child translation table.

### FreeSubtreeRecursive

```csharp
private static ulong FreeSubtreeRecursive(
    ulong tablePhys,
    int level,
    bool isKernelTable
)
```

Recursively frees a lower-half translation table subtree.

| Parameter | Description |
| --- | --- |
| `tablePhys` | Physical address of the current table. |
| `level` | Hierarchy level (3 = L1, 2 = L2, 1 = L3). |
| `isKernelTable` | True to decrement [`PageTables.KernelTableFrameCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-PageTables) for each freed frame. |

**Returns** Total number of 4 KB frames freed.

### AuditTaskUserWxSubtree

```csharp
private static ulong AuditTaskUserWxSubtree(ulong tablePhys, int level)
```

Recursively checks user-half leaf descriptors for W^X, EL0 permission, and PXN=1 isolation.

| Parameter | Description |
| --- | --- |
| `tablePhys` | Physical address of the current table. |
| `level` | Hierarchy level (3 = L1, 2 = L2, 1 = L3). |

**Returns** Violation count.

### AuditKernelHalfNoUserAccess

```csharp
private static ulong AuditKernelHalfNoUserAccess(ulong tablePhys, int level)
```

Recursively verifies that no kernel higher-half leaf mapping sets AP\[1\] (EL0 access) or clears UXN.

| Parameter | Description |
| --- | --- |
| `tablePhys` | Physical address of the current table. |
| `level` | Hierarchy level (3 = L1, 2 = L2, 1 = L3). |

**Returns** Number of violations detected.

### CountSubtreeFrames

```csharp
private static ulong CountSubtreeFrames(ulong tablePhys, int level)
```

Recursively counts 4 KB table frames in a subtree.

| Parameter | Description |
| --- | --- |
| `tablePhys` | Physical address of the current table. |
| `level` | Hierarchy level (3 = L1, 2 = L2, 1 = L3). |

**Returns** Frame count.

### MapUserLeaf4K

```csharp
private static bool MapUserLeaf4K(
    ulong taskRootPhys,
    ulong userVirt,
    ulong phys,
    ulong attrs,
    bool flushLocalTlb,
    ulong* mutationEpoch,
    uint* userTableFrameCount,
    uint quotaGroupId
)
```

Core helper installing a 4 KB L3 user leaf descriptor with exact VMSAv8-64 attributes.

| Parameter | Description |
| --- | --- |
| `taskRootPhys` | Physical address of the task L0 root table. |
| `userVirt` | 4 KB-aligned Ring-3 virtual address. |
| `phys` | 4 KB-aligned physical address. |
| `attrs` | VMSAv8-64 L3 page attribute bits. |
| `flushLocalTlb` | True to invalidate TLB for `userVirt`. |
| `mutationEpoch` | Optional per-task epoch counter incremented on mutation. |
| `userTableFrameCount` | Optional per-task page-table frame counter incremented on table allocation. |
| `quotaGroupId` | Optional one-based hierarchical quota group charged when allocating intermediate user page-table frames. |

**Returns** True when installed cleanly.

### EnsureUserTable

```csharp
private static bool EnsureUserTable(
    ulong parentPhys,
    int idx,
    uint* userTableFrameCount,
    uint quotaGroupId,
    out ulong childPhys
)
```

Ensures a user-half intermediate table entry exists, allocating a fresh 4 KB frame on demand.

| Parameter | Description |
| --- | --- |
| `parentPhys` | Physical address of the parent table. |
| `idx` | Zero-based slot index. |
| `userTableFrameCount` | Optional counter incremented when a new table frame is allocated. |
| `quotaGroupId` | Optional one-based hierarchical quota group charged when allocating a new intermediate page-table frame. |
| `childPhys` | Receives the physical address of the child table. |

**Returns** True when the child table exists or was allocated.

### IsTableEmpty

```csharp
private static bool IsTableEmpty(ulong tablePhys)
```

Checks whether all 512 entries of a 4 KB translation table are zero.

| Parameter | Description |
| --- | --- |
| `tablePhys` | Physical address of the table. |

**Returns** True when every entry is zero.
