[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Memory.PhysicalAllocator`

**Declared access** `internal`

Manages physical 4 KB, contiguous multi-page, and 2 MB frames with boot-proportional dynamic bitmaps, per-core zeroed magazines, and IRQ-safe locking.

## Internal members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `FreeFrameCount` | `ulong` | `get` | Gets the exact total count of free 4 KB physical frames across both the global bitmap and all per-core magazines. |
| `MagazineCpuCount` | `uint` | `get` | Gets the number of logical processors backed by per-core [`FrameMagazine`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-FrameMagazine) storage. |

| Field | Type | Description |
| --- | --- | --- |
| `Page4K` | `ulong` | Standard 4 KB page size in bytes. |
| `Page2M` | `ulong` | Huge 2 MB page size in bytes. |
| `MaxSupportedPhysBytes` | `ulong` | Maximum direct-mapped physical memory ceiling supported by 48-bit canonical higher-half addressing (64 TB). |
| `MinUsablePhys` | `ulong` | Lowest physical address eligible for dynamic allocation (2 MB). |
| `MagazineCapacity` | `int` | Maximum number of pre-zeroed 4 KB frames cached per CPU core magazine. |
| `AllocLock` | `TicketSpinLock` | Rank-4 IRQ-safe ticket spinlock protecting the physical frame bitmap and global counters. |
| `FreeBitmapPhys` | `ulong` | Physical base address of the boot-proportional free frame bitmap. |
| `SeenBitmapPhys` | `ulong` | Physical base address of the boot-proportional audit uniqueness bitmap. |
| `QuarantinedBitmapPhys` | `ulong` | Physical base address of the boot-proportional IOMMU quarantined frame bitmap. |
| `BitmapWordCount` | `int` | Number of 64-bit words in each dynamic bitmap (always an 8-word multiple covering discovered RAM). |
| `MaxManagedFrames` | `ulong` | Maximum number of 4 KB physical frames tracked by the active dynamic bitmaps. |
| `InitEpoch` | `ulong` | Monotonic initialization epoch bumped on every [`PhysicalAllocator.BindDynamicBitmaps`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator#binddynamicbitmaps) so subsystems carve permanent arenas once per boot or test arena reset. |
| `RootEmergencyReserveFrames` | `ulong` | Count of free 4 KB frames reserved exclusively for root tasks and kernel infrastructure. |
| `BitmapFreeFrameCount` | `ulong` | Exact count of free 4 KB frames currently marked free in the global bitmap (updated strictly under [`PhysicalAllocator.AllocLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator)). |
| `TotalFrameCount` | `ulong` | Total count of usable 4 KB frames registered at initialization excluding permanently carved boot arenas. |
| `MaxPhysicalAddress` | `ulong` | Highest observed physical byte address across firmware regions. |

[ReadMagazineFrameCount](#readmagazineframecount) / [GetMagazineForCpu](#getmagazineforcpu) / [EnsureMagazinesForCpus](#ensuremagazinesforcpus) / [PhysToVirt](#phystovirt) / [GetFreeBitmapWords](#getfreebitmapwords) / [GetSeenBitmapWords](#getseenbitmapwords) / [GetQuarantinedBitmapWords](#getquarantinedbitmapwords) / [ComputeBitmapWordCount](#computebitmapwordcount) / [ComputeScaledThreadCapacity](#computescaledthreadcapacity) / [HasUnprivilegedHeadroom](#hasunprivilegedheadroom) / [DrainAllMagazinesToBitmapLocked](#drainallmagazinestobitmaplocked) / [DrainAllMagazinesToBitmap](#drainallmagazinestobitmap) / [BindDynamicBitmaps](#binddynamicbitmaps) / [FinalizeEmergencyReserve](#finalizeemergencyreserve) / [ResetEmpty](#resetempty) / [InitializeFromRange](#initializefromrange) / [MarkRangeFree](#markrangefree) / [MarkRangeReserved](#markrangereserved) / [CarvePermanentArenaBytes](#carvepermanentarenabytes) / [CountBitmapFreeFramesLocked](#countbitmapfreeframeslocked) / [AuditAndCountFreeFramesLocked](#auditandcountfreeframeslocked) / [CountBitmapFreeFrames](#countbitmapfreeframes) / [AllocZeroFrame4K](#alloczeroframe4k) / [AllocZeroContiguous4K](#alloczerocontiguous4k) / [FreeFrame4K](#freeframe4k) / [AllocZeroFrame2M](#alloczeroframe2m) / [FreeFrame2M](#freeframe2m)

### ReadMagazineFrameCount

```csharp
internal static ulong ReadMagazineFrameCount()
```

Reads the atomic count of pre-zeroed 4 KB frames currently buffered across all per-core magazines.

**Returns** Total count of 4 KB frames held in per-core magazines.

### GetMagazineForCpu

```csharp
internal static FrameMagazine* GetMagazineForCpu(uint cpuId)
```

Returns a pointer to the [`FrameMagazine`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-FrameMagazine) belonging to `cpuId`, or null if not provisioned.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical processor identifier. |

**Returns** Pointer to the per-core [`FrameMagazine`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-FrameMagazine), or null when `cpuId` has no magazine.

### EnsureMagazinesForCpus

```csharp
internal static bool EnsureMagazinesForCpus(uint totalCpuCount)
```

Permanently carves per-core [`FrameMagazine`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-FrameMagazine) storage for all `totalCpuCount` discovered processors.

| Parameter | Description |
| --- | --- |
| `totalCpuCount` | Total logical processors (1 to [`CpuMask.MaxCpus`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuMask)). |

**Returns** True when magazine storage is active for all requested processors.

### PhysToVirt

```csharp
internal static ulong PhysToVirt(ulong phys)
```

Translates a physical address to its active virtual address through [`KernelPlatform`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Platform-KernelPlatform).

| Parameter | Description |
| --- | --- |
| `phys` | The physical byte address. |

**Returns** The accessible virtual byte address.

### GetFreeBitmapWords

```csharp
internal static ulong* GetFreeBitmapWords()
```

Returns the accessible virtual pointer to the active free-frame bitmap words.

**Returns** Pointer to [`PhysicalAllocator.BitmapWordCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator) 64-bit words, or null if uninitialized.

### GetSeenBitmapWords

```csharp
internal static ulong* GetSeenBitmapWords()
```

Returns the accessible virtual pointer to the active audit uniqueness bitmap words.

**Returns** Pointer to [`PhysicalAllocator.BitmapWordCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator) 64-bit words, or null if uninitialized.

### GetQuarantinedBitmapWords

```csharp
internal static ulong* GetQuarantinedBitmapWords()
```

Returns the accessible virtual pointer to the active IOMMU quarantine bitmap words.

**Returns** Pointer to [`PhysicalAllocator.BitmapWordCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator) 64-bit words, or null if uninitialized.

### ComputeBitmapWordCount

```csharp
internal static int ComputeBitmapWordCount(ulong maxRamPhys)
```

Computes the required 8-word-aligned bitmap word count covering `maxRamPhys` bytes.

| Parameter | Description |
| --- | --- |
| `maxRamPhys` | Highest usable RAM physical byte address. |

**Returns** Word count aligned up to a multiple of 8 and clamped to [`PhysicalAllocator.MaxSupportedPhysBytes`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator).

### ComputeScaledThreadCapacity

```csharp
internal static int ComputeScaledThreadCapacity()
```

Computes the boot-proportional power-of-two thread and waiter pool capacity for the active RAM size.

**Returns** Power-of-two thread capacity in the inclusive range 512 to 32,768.

### HasUnprivilegedHeadroom

```csharp
internal static bool HasUnprivilegedHeadroom(ulong requiredFrames)
```

Reports whether an unprivileged non-root allocation of `requiredFrames` preserves [`PhysicalAllocator.RootEmergencyReserveFrames`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator).

| Parameter | Description |
| --- | --- |
| `requiredFrames` | Number of 4 KB frames requested by a non-root task. |

**Returns** True when sufficient free frames remain above the root emergency reserve.

### DrainAllMagazinesToBitmapLocked

```csharp
internal static ulong DrainAllMagazinesToBitmapLocked()
```

Drains all per-core magazines back into the global free bitmap while holding [`PhysicalAllocator.AllocLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator) to defeat idle-core hoarding OOM.

**Returns** Exact number of 4 KB frames reclaimed from per-core magazines.

### DrainAllMagazinesToBitmap

```csharp
internal static ulong DrainAllMagazinesToBitmap()
```

Acquires [`PhysicalAllocator.AllocLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator) and drains every per-core magazine back into the global free bitmap.

**Returns** Exact number of 4 KB frames reclaimed across all cores.

### BindDynamicBitmaps

```csharp
internal static void BindDynamicBitmaps(
    ulong freePhys,
    ulong seenPhys,
    ulong quarantinedPhys,
    int wordCount,
    ulong initialMaxPhysicalAddress
)
```

Binds boot-proportional physical backing pages for the free, seen, and quarantined bitmaps and clears all entries.

| Parameter | Description |
| --- | --- |
| `freePhys` | 4 KB-aligned physical address of the free-frame bitmap. |
| `seenPhys` | 4 KB-aligned physical address of the audit seen-frame bitmap. |
| `quarantinedPhys` | 4 KB-aligned physical address of the IOMMU quarantine bitmap. |
| `wordCount` | Number of 64-bit words per bitmap (multiple of 8). |
| `initialMaxPhysicalAddress` | Initial upper bound for [`PhysicalAllocator.MaxPhysicalAddress`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator). |

### FinalizeEmergencyReserve

```csharp
internal static void FinalizeEmergencyReserve()
```

Computes and locks in [`PhysicalAllocator.RootEmergencyReserveFrames`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator) proportionally to [`PhysicalAllocator.TotalFrameCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator).

### ResetEmpty

```csharp
internal static void ResetEmpty(ulong initialMaxPhysicalAddress)
```

Clears the active free bitmap, drains magazine metadata, and resets frame accounting counters and roving search cursors.

| Parameter | Description |
| --- | --- |
| `initialMaxPhysicalAddress` | Initial upper bound for [`PhysicalAllocator.MaxPhysicalAddress`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator). |

### InitializeFromRange

```csharp
internal static void InitializeFromRange(ulong startPhys, ulong endPhys)
```

Initializes the allocator and its dynamic bitmaps directly from a contiguous physical range for deterministic testing.

| Parameter | Description |
| --- | --- |
| `startPhys` | Inclusive start physical address. |
| `endPhys` | Exclusive end physical address. |

### MarkRangeFree

```csharp
internal static void MarkRangeFree(ulong startPhys, ulong endPhys)
```

Marks a physical byte range as usable and free, updating both free and total frame counts.

| Parameter | Description |
| --- | --- |
| `startPhys` | Inclusive start physical address. |
| `endPhys` | Exclusive end physical address. |

### MarkRangeReserved

```csharp
internal static void MarkRangeReserved(ulong startPhys, ulong endPhys)
```

Marks a physical byte range as permanently reserved, draining magazines if needed and removing any previously free bits.

| Parameter | Description |
| --- | --- |
| `startPhys` | Inclusive start physical address. |
| `endPhys` | Exclusive end physical address. |

### CarvePermanentArenaBytes

```csharp
internal static ulong CarvePermanentArenaBytes(ulong byteSize)
```

Permanently carves a contiguous zeroed kernel arena of at least `byteSize` bytes, removing its frames from both free and total counts.

| Parameter | Description |
| --- | --- |
| `byteSize` | Minimum byte size required for the permanent kernel table arena. |

**Returns** 4 KB-aligned physical base address of the carved arena, or 0 if unavailable.

### CountBitmapFreeFramesLocked

```csharp
internal static ulong CountBitmapFreeFramesLocked()
```

Computes the exact population count of all free bits in the global bitmap while holding [`PhysicalAllocator.AllocLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator).

**Returns** The total number of free 4 KB frames represented in the bitmap.

### AuditAndCountFreeFramesLocked

```csharp
internal static ulong AuditAndCountFreeFramesLocked(
    ulong* seenWords,
    ulong* freeWords,
    int usedWords,
    ref ulong violations
)
```

Audits the global bitmap and every per-core magazine in place while holding [`PhysicalAllocator.AllocLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator), verifying alignment, bounds, zeroing, bitmap disjointness, and uniqueness.

| Parameter | Description |
| --- | --- |
| `seenWords` | Cleared uniqueness audit bitmap words updated with every magazine frame. |
| `freeWords` | Global free-frame bitmap words. |
| `usedWords` | Active word count of `seenWords` and `freeWords`. |
| `violations` | Integrity violation counter incremented on any mismatch, overlap, or non-zero magazine page. |

**Returns** Exact total count of free 4 KB frames across both the global bitmap and all per-core magazines.

### CountBitmapFreeFrames

```csharp
internal static ulong CountBitmapFreeFrames()
```

Acquires [`PhysicalAllocator.AllocLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator) and returns the exact population count of all free bits in the global bitmap.

**Returns** The total number of free 4 KB frames represented in the bitmap.

### AllocZeroFrame4K

```csharp
internal static ulong AllocZeroFrame4K()
```

Allocates a pre-zeroed 4 KB physical frame from the local per-core magazine, refilling from the global bitmap or draining remote magazines on miss.

**Returns** The 4 KB-aligned physical address, or 0 if out of memory.

### AllocZeroContiguous4K

```csharp
internal static ulong AllocZeroContiguous4K(uint frameCount)
```

Allocates and zero-fills a physically contiguous run of 1 to 64 4 KB frames across any bitmap word boundary, draining remote magazines on OOM.

| Parameter | Description |
| --- | --- |
| `frameCount` | Number of contiguous 4 KB frames requested (1 to 64). |

**Returns** Base physical address of the contiguous run, or 0 if unavailable.

### FreeFrame4K

```csharp
internal static void FreeFrame4K(ulong phys)
```

Zeroes and caches a previously allocated 4 KB physical frame in the local per-core magazine, spilling half to the global bitmap on overflow.

| Parameter | Description |
| --- | --- |
| `phys` | The 4 KB-aligned physical address to release. |

### AllocZeroFrame2M

```csharp
internal static ulong AllocZeroFrame2M()
```

Allocates and zero-fills a 2 MB-aligned contiguous physical block (512 frames), draining remote magazines on miss.

**Returns** The 2 MB-aligned physical address, or 0 if no contiguous 2 MB block is available.

### FreeFrame2M

```csharp
internal static void FreeFrame2M(ulong phys)
```

Returns a 2 MB-aligned contiguous block to the free bitmap safely without double-counting.

| Parameter | Description |
| --- | --- |
| `phys` | The 2 MB-aligned physical address to release. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `MagazineSpillBatch` | `int` | Number of frames spilled back to the global bitmap when a per-core magazine overflows. |
| `MinSearchWord` | `int` | First 64-bit bitmap word covering addresses at or above [`PhysicalAllocator.MinUsablePhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator). |
| `_nextSearchWord` | `int` | Roving bitmap word cursor avoiding repeated scans from word 0 on every 4 KB allocation. |
| `_nextSearchWord2M` | `int` | Roving 8-word-aligned bitmap cursor avoiding repeated scans from word 0 on every 2 MB allocation. |
| `_magazineFrameCount` | `uint` | Atomic total count of pre-zeroed 4 KB frames currently buffered across all per-core magazines. |
| `_apMagazinesPhys` | `ulong` | Physical base address of the permanently carved AP [`FrameMagazine`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-FrameMagazine) array (slots 1..N-1). |
| `_magazineCpuCount` | `uint` | Number of logical processors with active per-core [`FrameMagazine`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-FrameMagazine) slots (at least 1 for BSP). |
| `_bspMagazineStorage` | `BspMagazineAlignedStorage` | Static 64-byte-aligned BSP [`FrameMagazine`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-FrameMagazine) backing store active from early boot. |

### GetBspMagazinePtr

```csharp
private static FrameMagazine* GetBspMagazinePtr()
```

Returns the 64-byte-aligned pointer to the BSP (CPU 0) [`FrameMagazine`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-FrameMagazine).

**Returns** Pointer to CPU 0's [`FrameMagazine`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-FrameMagazine).

### ClearAllMagazinesLocked

```csharp
private static void ClearAllMagazinesLocked(bool resetApArena)
```

Clears all active per-core magazines while holding [`PhysicalAllocator.AllocLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator).

| Parameter | Description |
| --- | --- |
| `resetApArena` | True when [`PhysicalAllocator.BindDynamicBitmaps`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator#binddynamicbitmaps) is discarding previous AP magazine storage. |

### ReturnFrameToBitmapLocked

```csharp
private static void ReturnFrameToBitmapLocked(ulong* words, ulong phys)
```

Returns one validated physical frame bit into `words` while holding [`PhysicalAllocator.AllocLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator).

| Parameter | Description |
| --- | --- |
| `words` | Pointer to the global free-frame bitmap words. |
| `phys` | 4 KB-aligned physical address to return to the bitmap. |

### TryAllocBitmapFrame4KLocked

```csharp
private static ulong TryAllocBitmapFrame4KLocked(ulong* words)
```

Scans the global free bitmap using the roving cursor to claim one 4 KB frame while holding [`PhysicalAllocator.AllocLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator).

| Parameter | Description |
| --- | --- |
| `words` | Pointer to the global free-frame bitmap words. |

**Returns** 4 KB-aligned physical address, or 0 if the bitmap has no free frames.
