[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.PageTables`

**Declared access** `internal`

Manages 4-level x86_64 PML4 page tables, higher-half supervisor isolation, full PML4\[0..255\] user spaces, and W^X auditing.

## Internal members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `TaskRootFrameCount` | `ulong` | `get` | Number of 4 KB root frames allocated per task address space (2 contiguous frames with KPTI, 1 otherwise). |

| Field | Type | Description |
| --- | --- | --- |
| `HigherHalfBase` | `ulong` | Base virtual address of the kernel higher-half direct physical map. |
| `ExpectedPeMachine` | `ushort` | Expected PE32+ COFF machine identifier for x86_64 executables (IMAGE_FILE_MACHINE_AMD64). |
| `NullGuardEnd` | `ulong` | Exclusive end of the permanently unmapped Ring-3 null-dereference guard region (64 KB). |
| `UserVirtMin` | `ulong` | Lowest valid Ring-3 virtual address immediately above the 64 KB null guard. |
| `UserVirtMax` | `ulong` | Exclusive upper bound of canonical Ring-3 virtual space. |
| `PtePresent` | `ulong` | PTE Present bit (bit 0). |
| `PteWrite` | `ulong` | PTE Read/Write bit (bit 1). |
| `PteUser` | `ulong` | PTE User/Supervisor bit (bit 2). |
| `PtePwt` | `ulong` | PTE Page Write-Through bit for MMIO mappings (bit 3). |
| `PtePcd` | `ulong` | PTE Page Cache-Disable bit for strong uncacheable MMIO mappings (bit 4). |
| `PtePs` | `ulong` | PDE/PDPTE Page Size bit indicating a huge leaf mapping (bit 7). |
| `PtePat4K` | `ulong` | 4 KB leaf PTE Page Attribute Table selector bit selecting PA4 Write-Combining when PCD=0 and PWT=0 (bit 7). |
| `PtePat2M` | `ulong` | 2 MB huge PDE Page Attribute Table selector bit selecting PA4 Write-Combining when PCD=0 and PWT=0 (bit 12). |
| `MsrPat` | `uint` | IA32_PAT MSR address configuring x86_64 memory cache types. |
| `PatMsrValue` | `ulong` | IA32_PAT value keeping PA0=WB, PA1=WT, PA2=UC-, PA3=UC, and setting PA4=WC (0x01) for write-combining framebuffers. |
| `PteGlobal` | `ulong` | PTE Global bit retaining supervisor TLB entries across non-global CR3 switches when CR4.PGE is enabled (bit 8). |
| `PteNx` | `ulong` | PTE No-Execute bit (bit 63). |
| `AddrMask` | `ulong` | Physical 4 KB frame address mask inside a 64-bit page-table entry. |
| `Page4K` | `ulong` | Standard 4 KB page size in bytes. |
| `Page2M` | `ulong` | Huge 2 MB page size in bytes. |
| `IsActive` | `bool` | Indicates whether the kernel PML4 and higher-half direct map are loaded in CR3. |
| `Pml4Physical` | `ulong` | Physical address of the root kernel PML4 table. |
| `KptiEnabled` | `bool` | Indicates whether conditional Kernel Page Table Isolation (KPTI) paired user roots are active. |
| `KptiPml4Physical` | `ulong` | Physical address of the minimal higher-half KPTI template PML4 copied into every task's user PML4, or 0 when KPTI is inactive. |
| `KernelTableFrameCount` | `ulong` | Exact count of 4 KB frames allocated for the root kernel and KPTI template page-table hierarchies. |
| `UserTablePruneThreshold` | `uint` | Threshold of per-task user page-table frames above which empty tables are reclaimed on unmap. |

[ResetForBoot](#resetforboot) / [GetTaskUserPml4Physical](#gettaskuserpml4physical) / [InitializeKptiTemplate](#initializekptitemplate) / [MapKptiPage4K](#mapkptipage4k) / [MapKptiHigherHalfRange4K](#mapkptihigherhalfrange4k) / [SetKernelPageGlobal4K](#setkernelpageglobal4k) / [SetKernelRangeGlobal4K](#setkernelrangeglobal4k) / [EnableGlobalOnKernelHigherHalf](#enableglobalonkernelhigherhalf) / [AuditKptiTemplate](#auditkptitemplate) / [AuditKptiUserRoot](#auditkptiuserroot) / [AllocZeroTablePhys](#alloczerotablephys) / [InitializeHostRootPml4](#initializehostrootpml4) / [Map2M](#map2m) / [Split2MAndSet4K](#split2mandset4k) / [MapKernelMmio4K](#mapkernelmmio4k) / [MapKernelMmio2M](#mapkernelmmio2m) / [ReleaseLowerHalfIdentityMap](#releaselowerhalfidentitymap) / [AuditWxRecursive](#auditwxrecursive) / [AuditTaskUserWx](#audittaskuserwx) / [AuditSupervisorBoundary](#auditsupervisorboundary) / [CountUserTableFrames](#countusertableframes) / [CreateTaskPml4](#createtaskpml4) / [MapUser4K](#mapuser4k) / [MapUserMmio4K](#mapusermmio4k) / [MapUserWc4K](#mapuserwc4k) / [MapUserWc2M](#mapuserwc2m) / [UnmapUser2M](#unmapuser2m) / [UnmapUser4K](#unmapuser4k) / [UnlinkEmptyUserTablesInRange](#unlinkemptyusertablesinrange) / [TryLookupUserPte](#trylookupuserpte) / [IsUserExecutableAddress](#isuserexecutableaddress) / [IsUserWritableAddress](#isuserwritableaddress) / [DestroyTaskPml4](#destroytaskpml4) / [DestroyTrampolineOnlyPml4](#destroytrampolineonlypml4) / [IsLeafUserWritableData](#isleafuserwritabledata) / [IsLeafUserExecutable](#isleafuserexecutable) / [IsIntermediateTableEntry](#isintermediatetableentry) / [PicoStackAlignMask](#picostackalignmask)

### ResetForBoot

```csharp
internal static void ResetForBoot()
```

Resets root paging state before building a fresh kernel PML4.

### GetTaskUserPml4Physical

```csharp
internal static ulong GetTaskUserPml4Physical(ulong taskPml4Phys)
```

Returns the physical address of the Ring-3 user PML4 root paired with `taskPml4Phys`.

| Parameter | Description |
| --- | --- |
| `taskPml4Phys` | Physical address of the task's kernel-side PML4 root. |

**Returns** `taskPml4Phys` + 4 KB when KPTI is active, or `taskPml4Phys` otherwise.

### InitializeKptiTemplate

```csharp
internal static bool InitializeKptiTemplate()
```

Allocates the minimal higher-half KPTI template PML4 and enables paired user-root isolation.

**Returns** True when the KPTI template root was allocated cleanly.

### MapKptiPage4K

```csharp
internal static bool MapKptiPage4K(
    ulong higherHalfVirt,
    ulong physAddr,
    ulong flags
)
```

Maps a single 4 KB supervisor-only page into the minimal higher-half KPTI template PML4.

| Parameter | Description |
| --- | --- |
| `higherHalfVirt` | 4 KB-aligned higher-half virtual address (&gt;= [`PageTables.HigherHalfBase`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-PageTables)). |
| `physAddr` | 4 KB-aligned backing physical address. |
| `flags` | Supervisor leaf protection flags (must not include [`PageTables.PteUser`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-PageTables) or W+X). |

**Returns** True when the page was mapped into the KPTI template.

### MapKptiHigherHalfRange4K

```csharp
internal static bool MapKptiHigherHalfRange4K(
    ulong higherHalfStart,
    ulong byteLen,
    ulong flags
)
```

Maps a contiguous higher-half direct-mapped byte range into the minimal KPTI template PML4 at 4 KB granularity.

| Parameter | Description |
| --- | --- |
| `higherHalfStart` | Starting higher-half virtual address. |
| `byteLen` | Byte length of the range. |
| `flags` | Supervisor leaf protection flags. |

**Returns** True when every 4 KB page covering the range was mapped cleanly.

### SetKernelPageGlobal4K

```csharp
internal static void SetKernelPageGlobal4K(ulong higherHalfVirt)
```

Marks an existing 4 KB higher-half kernel leaf mapping with [`PageTables.PteGlobal`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-PageTables) in [`PageTables.Pml4Physical`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-PageTables).

| Parameter | Description |
| --- | --- |
| `higherHalfVirt` | 4 KB-aligned higher-half virtual address. |

### SetKernelRangeGlobal4K

```csharp
internal static void SetKernelRangeGlobal4K(ulong higherHalfStart, ulong byteLen)
```

Marks a higher-half byte range in [`PageTables.Pml4Physical`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-PageTables) with [`PageTables.PteGlobal`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-PageTables) at 4 KB granularity.

| Parameter | Description |
| --- | --- |
| `higherHalfStart` | Starting higher-half virtual address. |
| `byteLen` | Range length in bytes. |

### EnableGlobalOnKernelHigherHalf

```csharp
internal static void EnableGlobalOnKernelHigherHalf()
```

Sets [`PageTables.PteGlobal`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-PageTables) across all higher-half kernel leaf mappings in [`PageTables.Pml4Physical`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-PageTables) when KPTI is inactive.

### AuditKptiTemplate

```csharp
internal static ulong AuditKptiTemplate()
```

Audits the minimal higher-half KPTI template PML4 for cleared lower half, zero huge direct-map pages, U=0, and W^X.

**Returns** Count of KPTI template isolation violations.

### AuditKptiUserRoot

```csharp
internal static ulong AuditKptiUserRoot(ulong taskPml4Phys)
```

Audits a task's paired KPTI user PML4 root for exact lower-half parity and strict higher-half template confinement.

| Parameter | Description |
| --- | --- |
| `taskPml4Phys` | Physical address of the task's kernel-side PML4 root. |

**Returns** Count of KPTI user-root parity or higher-half leakage violations.

### AllocZeroTablePhys

```csharp
internal static ulong AllocZeroTablePhys(bool isKernelTable)
```

Allocates a zeroed 4 KB page-table frame and updates [`PageTables.KernelTableFrameCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-PageTables) for kernel tables.

| Parameter | Description |
| --- | --- |
| `isKernelTable` | True if the frame belongs to the permanent kernel root hierarchy. |

**Returns** The allocated physical frame address, or 0 on out-of-memory.

### InitializeHostRootPml4

```csharp
internal static bool InitializeHostRootPml4()
```

Initializes an empty root kernel PML4 with supervisor-only mappings for host unit and fuzz tests.

**Returns** True if the root PML4 frame was allocated successfully.

### Map2M

```csharp
internal static void Map2M(ulong pml4Phys, ulong virt, ulong phys, ulong flags)
```

Installs a supervisor 2 MB huge-page mapping in the root kernel PML4.

| Parameter | Description |
| --- | --- |
| `pml4Phys` | Physical address of the root PML4. |
| `virt` | 2 MB-aligned virtual address. |
| `phys` | 2 MB-aligned physical address. |
| `flags` | PTE protection flags. |

### Split2MAndSet4K

```csharp
internal static void Split2MAndSet4K(
    ulong pml4Phys,
    ulong virt,
    ulong phys,
    ulong flags
)
```

Splits an enclosing 2 MB supervisor mapping if needed and assigns a 4 KB PTE in the kernel PML4.

| Parameter | Description |
| --- | --- |
| `pml4Phys` | Physical address of the root PML4. |
| `virt` | 4 KB-aligned virtual address. |
| `phys` | 4 KB-aligned physical address. |
| `flags` | PTE protection flags. |

### MapKernelMmio4K

```csharp
internal static void MapKernelMmio4K(ulong physAddr)
```

Maps a 4 KB hardware MMIO page strongly uncacheable (RW+NX+PCD+PWT) in the higher-half kernel PML4.

| Parameter | Description |
| --- | --- |
| `physAddr` | Physical address of the MMIO register page. |

### MapKernelMmio2M

```csharp
internal static void MapKernelMmio2M(ulong physAddr2M)
```

Maps a 2 MB hardware MMIO window (such as PCIe ECAM) strongly uncacheable (RW+NX+PCD+PWT) in the higher-half kernel PML4.

| Parameter | Description |
| --- | --- |
| `physAddr2M` | 2 MB-aligned physical base address of the MMIO window. |

### ReleaseLowerHalfIdentityMap

```csharp
internal static ulong ReleaseLowerHalfIdentityMap()
```

Reclaims all temporary lower-half PML4\[0..255\] identity tables after the kernel completes higher-half entry.

**Returns** The number of temporary 4 KB page-table frames returned to [`PhysicalAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Memory-PhysicalAllocator).

### AuditWxRecursive

```csharp
internal static ulong AuditWxRecursive(
    ulong tablePhys,
    int level,
    out ulong leafCount
)
```

Recursively walks a page-table subtree and counts leaf mappings that violate W^X.

| Parameter | Description |
| --- | --- |
| `tablePhys` | Physical address of the current table. |
| `level` | Hierarchy level (4 for PML4, 3 for PDPT, 2 for PD, 1 for PT). |
| `leafCount` | Receives the total number of present leaf mappings visited. |

**Returns** The count of leaf entries that are both writable and executable.

### AuditTaskUserWx

```csharp
internal static ulong AuditTaskUserWx(ulong taskPml4Phys)
```

Audits W^X compliance strictly across Ring-3 user slots PML4\[0..255\] of a task address space.

| Parameter | Description |
| --- | --- |
| `taskPml4Phys` | Physical address of the task PML4. |

**Returns** The count of user leaf mappings violating W^X.

### AuditSupervisorBoundary

```csharp
internal static ulong AuditSupervisorBoundary(ulong pml4Phys)
```

Verifies higher-half supervisor isolation (U=0), cleared kernel lower half, task higher-half parity, and null-guard integrity.

| Parameter | Description |
| --- | --- |
| `pml4Phys` | Physical address of the PML4 to audit. |

**Returns** Total count of supervisor or null-guard boundary violations.

### CountUserTableFrames

```csharp
internal static ulong CountUserTableFrames(ulong taskPml4Phys)
```

Counts all 4 KB page-table frames owned by a task PML4 (the PML4 itself plus PML4\[0..255\] sub-tables).

| Parameter | Description |
| --- | --- |
| `taskPml4Phys` | Physical address of the task PML4. |

**Returns** Exact number of 4 KB page-table frames owned by the task.

### CreateTaskPml4

```csharp
internal static ulong CreateTaskPml4()
```

Allocates an isolated per-task PML4 (or paired 8 KB kernel and KPTI user roots when KPTI is active).

**Returns** Physical address of the new kernel-side task PML4, or 0 on allocation failure.

### MapUser4K

```csharp
internal static bool MapUser4K(
    ulong taskPml4Phys,
    ulong userVirt,
    ulong physFrame,
    bool writable,
    bool executable,
    bool flushLocalTlb,
    ulong* mutationEpoch,
    uint* userTableFrameCount,
    uint quotaGroupId
)
```

Maps a 4 KB physical frame into a Ring-3 task virtual address inside \[0x10000..0x7FFF_FFFF_FFFF\] with strict W^X enforcement.

| Parameter | Description |
| --- | --- |
| `taskPml4Phys` | Physical address of the target task PML4. |
| `userVirt` | 4 KB-aligned Ring-3 virtual address inside PML4\[0..255\] above the 64 KB null guard. |
| `physFrame` | 4 KB-aligned physical backing frame address. |
| `writable` | True to grant write permission. |
| `executable` | True to grant instruction execute permission (disallowed when `writable` is true). |
| `flushLocalTlb` | True to invalidate the local CPU TLB entry when replacing an existing present mapping. |
| `mutationEpoch` | Optional per-task epoch pointer bumped when an existing present PTE changes. |
| `userTableFrameCount` | Optional per-task counter tracking allocated intermediate user page-table frames. |
| `quotaGroupId` | Optional one-based hierarchical quota group charged when allocating intermediate user page-table frames. |

**Returns** True if the page was mapped successfully.

### MapUserMmio4K

```csharp
internal static bool MapUserMmio4K(
    ulong taskPml4Phys,
    ulong userVirt,
    ulong mmioPhys,
    bool writable,
    bool flushLocalTlb,
    ulong* mutationEpoch,
    uint* userTableFrameCount,
    uint quotaGroupId
)
```

Maps a 4 KB hardware MMIO BAR page into a Ring-3 task virtual address as strongly uncacheable NX with caller-controlled write permission.

| Parameter | Description |
| --- | --- |
| `taskPml4Phys` | Physical address of the target task PML4. |
| `userVirt` | 4 KB-aligned Ring-3 virtual address inside PML4\[0..255\] above the 64 KB null guard. |
| `mmioPhys` | 4 KB-aligned physical address of the PCIe MMIO BAR page. |
| `writable` | True to grant write permission, or false for read-only uncacheable MMIO access. |
| `flushLocalTlb` | True to invalidate the local CPU TLB entry when replacing an existing present mapping. |
| `mutationEpoch` | Optional per-task epoch pointer bumped when an existing present PTE changes. |
| `userTableFrameCount` | Optional per-task counter tracking allocated intermediate user page-table frames. |
| `quotaGroupId` | Optional one-based hierarchical quota group charged when allocating intermediate user page-table frames. |

**Returns** True if the uncacheable user MMIO page was mapped successfully.

### MapUserWc4K

```csharp
internal static bool MapUserWc4K(
    ulong taskPml4Phys,
    ulong userVirt,
    ulong mmioPhys,
    bool writable,
    bool flushLocalTlb,
    ulong* mutationEpoch,
    uint* userTableFrameCount,
    uint quotaGroupId
)
```

Maps a 4 KB physical framebuffer or prefetchable MMIO page into Ring 3 with PAT PA4 Write-Combining and NX.

| Parameter | Description |
| --- | --- |
| `taskPml4Phys` | Physical address of the target task PML4. |
| `userVirt` | 4 KB-aligned Ring-3 virtual address inside PML4\[0..255\] above the 64 KB null guard. |
| `mmioPhys` | 4 KB-aligned physical address of the framebuffer or MMIO page. |
| `writable` | True to grant write permission, or false for read-only write-combining access. |
| `flushLocalTlb` | True to invalidate the local CPU TLB entry when replacing an existing present mapping. |
| `mutationEpoch` | Optional per-task epoch pointer bumped when an existing present PTE changes. |
| `userTableFrameCount` | Optional per-task counter tracking allocated intermediate user page-table frames. |
| `quotaGroupId` | Optional one-based hierarchical quota group charged when allocating intermediate user page-table frames. |

**Returns** True if the write-combining user page was mapped successfully.

### MapUserWc2M

```csharp
internal static bool MapUserWc2M(
    ulong taskPml4Phys,
    ulong userVirt,
    ulong mmioPhys,
    bool writable,
    bool flushLocalTlb,
    ulong* mutationEpoch,
    uint* userTableFrameCount,
    uint quotaGroupId
)
```

Maps a 2 MB-aligned physical framebuffer or prefetchable MMIO huge page into Ring 3 with PAT PA4 Write-Combining and NX.

| Parameter | Description |
| --- | --- |
| `taskPml4Phys` | Physical address of the target task PML4. |
| `userVirt` | 2 MB-aligned Ring-3 virtual address inside PML4\[0..255\] above the 64 KB null guard. |
| `mmioPhys` | 2 MB-aligned physical address of the prefetchable MMIO BAR region. |
| `writable` | True to grant write permission, or false for read-only write-combining access. |
| `flushLocalTlb` | True to invalidate the local CPU TLB entry when replacing an existing present mapping. |
| `mutationEpoch` | Optional per-task epoch pointer bumped when an existing present PDE changes. |
| `userTableFrameCount` | Optional per-task counter tracking allocated intermediate user page-table frames. |
| `quotaGroupId` | Optional one-based hierarchical quota group charged when allocating intermediate user page-table frames. |

**Returns** True if the 2 MB write-combining huge page was mapped successfully.

### UnmapUser2M

```csharp
internal static bool UnmapUser2M(
    ulong taskPml4Phys,
    ulong userVirt,
    bool flushLocalTlb,
    ulong* mutationEpoch
)
```

Unmaps a 2 MB huge Ring-3 virtual mapping from a task address space when present.

| Parameter | Description |
| --- | --- |
| `taskPml4Phys` | Physical address of the target task PML4. |
| `userVirt` | 2 MB-aligned Ring-3 virtual address to clear. |
| `flushLocalTlb` | True to invoke local INVLPG when active in CR3. |
| `mutationEpoch` | Optional per-task epoch pointer bumped when a present 2 MB PDE is cleared. |

**Returns** True if a present 2 MB user PDE was cleared.

### UnmapUser4K

```csharp
internal static bool UnmapUser4K(
    ulong taskPml4Phys,
    ulong userVirt,
    bool flushLocalTlb,
    ulong* mutationEpoch,
    uint* userTableFrameCount
)
```

Unmaps a 4 KB Ring-3 virtual page from a task address space, prunes empty tables above the frame threshold, and optionally invalidates its local TLB entry.

| Parameter | Description |
| --- | --- |
| `taskPml4Phys` | Physical address of the target task PML4. |
| `userVirt` | 4 KB-aligned Ring-3 virtual address to clear. |
| `flushLocalTlb` | True to invoke local INVLPG when active in CR3. |
| `mutationEpoch` | Optional per-task epoch pointer bumped when a present PTE is cleared. |
| `userTableFrameCount` | Optional per-task counter guiding bounded empty page-table reclamation. |

**Returns** True if a present PTE was cleared.

### UnlinkEmptyUserTablesInRange

```csharp
internal static uint UnlinkEmptyUserTablesInRange(
    ulong taskPml4Phys,
    ulong startVirt,
    ulong pageCount,
    uint* userTableFrameCount,
    ulong* outFreedFrames,
    uint maxFreedFrames
)
```

Unlinks empty user PT, PD, and PDPT frames covering \[`startVirt`, `startVirt` + `pageCount` \* 4 KB) without freeing them so the caller can perform a TLB shootdown before physical frame release.

| Parameter | Description |
| --- | --- |
| `taskPml4Phys` | Physical address of the target task PML4. |
| `startVirt` | 4 KB-aligned starting Ring-3 virtual address. |
| `pageCount` | Number of 4 KB pages unmapped in this operation. |
| `userTableFrameCount` | Per-task counter of allocated intermediate user page-table frames. |
| `outFreedFrames` | Output buffer receiving unlinked 4 KB table frame physical addresses to free after shootdown. |
| `maxFreedFrames` | Maximum number of frame addresses that fit in `outFreedFrames`. |

**Returns** Number of unlinked table frame addresses written to `outFreedFrames`.

### TryLookupUserPte

```csharp
internal static bool TryLookupUserPte(
    ulong taskPml4Phys,
    ulong userVirt,
    out ulong pteValue
)
```

Looks up the leaf 4 KB page-table entry for a user-space virtual address in `taskPml4Phys`.

| Parameter | Description |
| --- | --- |
| `taskPml4Phys` | Physical address of the task PML4. |
| `userVirt` | Target Ring-3 virtual address. |
| `pteValue` | Receives the raw 64-bit leaf PTE value when present. |

**Returns** True if `userVirt` resolves to a present user-accessible 4 KB page.

### IsUserExecutableAddress

```csharp
internal static bool IsUserExecutableAddress(ulong taskPml4Phys, ulong userVirt)
```

Checks whether `userVirt` maps to a present user-executable page in `taskPml4Phys`.

| Parameter | Description |
| --- | --- |
| `taskPml4Phys` | Physical address of the task PML4. |
| `userVirt` | Target Ring-3 instruction pointer. |

**Returns** True when the address is mapped Present, User, and executable (NX=0).

### IsUserWritableAddress

```csharp
internal static bool IsUserWritableAddress(ulong taskPml4Phys, ulong userVirt)
```

Checks whether `userVirt` maps to a present user-writable non-executable page in `taskPml4Phys`.

| Parameter | Description |
| --- | --- |
| `taskPml4Phys` | Physical address of the task PML4. |
| `userVirt` | Target Ring-3 stack or data address. |

**Returns** True when the address is mapped Present, User, Writable, and non-executable.

### DestroyTaskPml4

```csharp
internal static void DestroyTaskPml4(ulong taskPml4Phys)
```

Frees every user-space page-table frame (PML4\[0..255\] sub-tables and the PML4 frame itself) of a task.

| Parameter | Description |
| --- | --- |
| `taskPml4Phys` | Physical address of the task PML4 to reclaim. |

### DestroyTrampolineOnlyPml4

```csharp
internal static void DestroyTrampolineOnlyPml4(
    ulong taskPml4Phys,
    ulong trampVirt
)
```

Frees a trampoline-only task PML4 hierarchy in O(1) without scanning all lower-half entries.

| Parameter | Description |
| --- | --- |
| `taskPml4Phys` | Physical address of the task PML4 to reclaim. |
| `trampVirt` | 4 KB-aligned virtual address of the sole trampoline mapping. |

### IsLeafUserWritableData

```csharp
internal static bool IsLeafUserWritableData(ulong leafPte)
```

Reports whether a resolved user leaf PTE permits Ring-3 writes and forbids execution (W^X writable data).

| Parameter | Description |
| --- | --- |
| `leafPte` | Resolved user leaf page-table entry. |

**Returns** True when the leaf entry is user-writable and non-executable.

### IsLeafUserExecutable

```csharp
internal static bool IsLeafUserExecutable(ulong leafPte)
```

Reports whether a resolved user leaf PTE permits Ring-3 instruction execution.

| Parameter | Description |
| --- | --- |
| `leafPte` | Resolved user leaf page-table entry. |

**Returns** True when the leaf entry has execution enabled.

### IsIntermediateTableEntry

```csharp
internal static bool IsIntermediateTableEntry(ulong entry, int level)
```

Reports whether a page-table entry at `level` points to a child page-table frame rather than being absent or a huge leaf mapping.

| Parameter | Description |
| --- | --- |
| `entry` | Raw 64-bit page-table entry. |
| `level` | Hierarchy level (4 = root, 3 = PDPT, 2 = PD, 1 = PT). |

**Returns** True when `entry` references a child page-table frame.

### PicoStackAlignMask

```csharp
internal static ulong PicoStackAlignMask(ulong configuredRsp)
```

Returns the required stack alignment mask for a Pico-process syscall reflection stack pointer on x86_64.

| Parameter | Description |
| --- | --- |
| `configuredRsp` | Optional dedicated handler stack pointer from `PicoTrapFrame.HandlerRsp`. |

**Returns** 0xF for a dedicated handler stack, or 7 for an in-place guest stack.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_kernelPml4Mask0` | `ulong` | Bitmask of populated higher-half kernel entries in PML4\[256..319\]. |
| `_kernelPml4Mask1` | `ulong` | Bitmask of populated higher-half kernel entries in PML4\[320..383\]. |
| `_kernelPml4Mask2` | `ulong` | Bitmask of populated higher-half kernel entries in PML4\[384..447\]. |
| `_kernelPml4Mask3` | `ulong` | Bitmask of populated higher-half kernel entries in PML4\[448..511\]. |
| `_kptiPml4Mask0` | `ulong` | Bitmask of populated minimal KPTI entries in PML4\[256..319\]. |
| `_kptiPml4Mask1` | `ulong` | Bitmask of populated minimal KPTI entries in PML4\[320..383\]. |
| `_kptiPml4Mask2` | `ulong` | Bitmask of populated minimal KPTI entries in PML4\[384..447\]. |
| `_kptiPml4Mask3` | `ulong` | Bitmask of populated minimal KPTI entries in PML4\[448..511\]. |

[TableVirt](#tablevirt) / [RecordKptiPml4Slot](#recordkptipml4slot) / [SyncKptiUserPml4Slot](#synckptiuserpml4slot) / [AuditKptiSubtreeRecursive](#auditkptisubtreerecursive) / [MarkSubtreeGlobalRecursive](#marksubtreeglobalrecursive) / [RecordKernelPml4Slot](#recordkernelpml4slot) / [CopyMaskedPml4Slots](#copymaskedpml4slots) / [BumpMutationEpoch](#bumpmutationepoch) / [IsTableEmpty](#istableempty) / [GetOrCreateTablePhys](#getorcreatetablephys) / [AuditNoUserRecursive](#auditnouserrecursive) / [AuditNullGuardUnmapped](#auditnullguardunmapped)

### TableVirt

```csharp
private static ulong* TableVirt(ulong phys)
```

Translates a page-table physical frame address to a writable entry array pointer.

| Parameter | Description |
| --- | --- |
| `phys` | Physical address of the 4 KB page-table frame. |

**Returns** Pointer to the 512 64-bit entries of the table.

### RecordKptiPml4Slot

```csharp
private static void RecordKptiPml4Slot(int pml4Index)
```

Records that higher-half KPTI template `pml4Index` (256..511) is populated.

| Parameter | Description |
| --- | --- |
| `pml4Index` | Zero-based PML4 slot index. |

### SyncKptiUserPml4Slot

```csharp
private static void SyncKptiUserPml4Slot(ulong taskPml4Phys, int pml4Idx)
```

Mirrors a modified user-half PML4 slot from the kernel-side task PML4 into its paired KPTI user PML4.

| Parameter | Description |
| --- | --- |
| `taskPml4Phys` | Physical address of the task's kernel-side PML4 root. |
| `pml4Idx` | Zero-based lower-half PML4 slot index (0..255). |

### AuditKptiSubtreeRecursive

```csharp
private static ulong AuditKptiSubtreeRecursive(ulong tablePhys, int level)
```

Recursively verifies that a KPTI template subtree exposes zero user bits, zero huge pages, and zero W+X leaves.

| Parameter | Description |
| --- | --- |
| `tablePhys` | Physical address of the current table. |
| `level` | Hierarchy level (3 for PDPT, 2 for PD, 1 for PT). |

**Returns** Count of KPTI isolation violations.

### MarkSubtreeGlobalRecursive

```csharp
private static void MarkSubtreeGlobalRecursive(ulong tablePhys, int level)
```

Recursively sets [`PageTables.PteGlobal`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-PageTables) on all supervisor leaf mappings under `tablePhys` when KPTI is inactive.

| Parameter | Description |
| --- | --- |
| `tablePhys` | Physical address of the current page-table level. |
| `level` | Hierarchy level (3 for PDPT, 2 for PD, 1 for PT). |

### RecordKernelPml4Slot

```csharp
private static void RecordKernelPml4Slot(int pml4Index)
```

Records that higher-half kernel `pml4Index` (256..511) is populated for O(1) task PML4 creation.

| Parameter | Description |
| --- | --- |
| `pml4Index` | Zero-based PML4 slot index. |

### CopyMaskedPml4Slots

```csharp
private static void CopyMaskedPml4Slots(
    ulong* dst,
    ulong* src,
    int baseSlot,
    ulong mask
)
```

Copies all active higher-half entries covered by `mask` from `src` to `dst`.

| Parameter | Description |
| --- | --- |
| `dst` | Destination task PML4 pointer. |
| `src` | Source root kernel PML4 pointer. |
| `baseSlot` | Starting PML4 slot index (256, 320, 384, or 448). |
| `mask` | Bitmask of populated slots within this 64-slot group. |

### BumpMutationEpoch

```csharp
private static void BumpMutationEpoch(ulong* mutationEpoch)
```

Increments a per-task PML4 mutation epoch pointer while preserving the non-zero invariant.

| Parameter | Description |
| --- | --- |
| `mutationEpoch` | Optional pointer to the task's `Pml4MutationEpoch` counter mutated under VmoLock. |

### IsTableEmpty

```csharp
private static bool IsTableEmpty(ulong* table)
```

Checks whether all 512 entries of a 4 KB page-table frame are non-present.

| Parameter | Description |
| --- | --- |
| `table` | Pointer to the 512-entry page table. |

**Returns** True when every entry in the table has its Present bit clear.

### GetOrCreateTablePhys

```csharp
private static ulong GetOrCreateTablePhys(
    ulong parentPhys,
    int index,
    ulong extraFlags,
    bool isKernelTable,
    uint* userTableFrameCount,
    uint quotaGroupId
)
```

Returns the physical address of an existing child page table or allocates a new zeroed table.

| Parameter | Description |
| --- | --- |
| `parentPhys` | Physical address of the parent table. |
| `index` | Zero-based entry index (0 to 511). |
| `extraFlags` | Additional permission flags such as [`PageTables.PteUser`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-PageTables). |
| `isKernelTable` | True when allocating for the root kernel table hierarchy. |
| `userTableFrameCount` | Optional per-task counter incremented when a new user page-table frame is allocated. |
| `quotaGroupId` | Optional one-based hierarchical quota group charged when allocating a user page-table frame. |

**Returns** The physical address of the child table, or 0 on allocation failure.

### AuditNoUserRecursive

```csharp
private static ulong AuditNoUserRecursive(ulong tablePhys, int level)
```

Recursively checks that no present entry in a supervisor subtree exposes the User (U=1) bit.

| Parameter | Description |
| --- | --- |
| `tablePhys` | Physical address of the supervisor subtree root. |
| `level` | Hierarchy level (3 for PDPT, 2 for PD, 1 for PT). |

**Returns** Count of entries erroneously marked user-accessible.

### AuditNullGuardUnmapped

```csharp
private static ulong AuditNullGuardUnmapped(ulong* pml4)
```

Checks that the 64 KB Ring-3 null-guard window \[0x0..0xFFFF\] has zero present mappings in a task PML4.

| Parameter | Description |
| --- | --- |
| `pml4` | Pointer to the task PML4 entry array. |

**Returns** Count of present entries violating the null-guard window.
