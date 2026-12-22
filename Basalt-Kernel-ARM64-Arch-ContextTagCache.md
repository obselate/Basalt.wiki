[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.ContextTagCache`

**Declared access** `internal`

Tracks per-core epoch-checked PCID (x86_64) and ASID (ARM64) allocations across up to 1,024 logical processors.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `SlotsPerCore` | `int` | Number of user context tags cached per logical processor (tags 1 to 128, reserving tag 0 for the kernel root). |
| `SlotIndexMask` | `uint` | Bitmask indexing directly into the power-of-two per-core slot table. |
| `KptiUserPcidBit` | `ushort` | PCID bit separating KPTI user-root tags (2049..2176) from kernel-root task tags (1..128) on x86_64. |
| `X64Cr3NoFlushBit` | `ulong` | CR3 bit 63 instructing x86_64 PCID hardware to preserve cached TLB translations for the loaded PCID. |
| `CapacityCpuCount` | `uint` | Logical CPU capacity currently backed by [`ContextTagCache._bspSlots`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-ContextTagCache) and [`ContextTagCache._apSlotsPhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-ContextTagCache). |

[ComputeTagForTask](#computetagfortask) / [ComputeKptiUserPcid](#computekptiuserpcid) / [Reset](#reset) / [EnsureCapacityForCpus](#ensurecapacityforcpus) / [PrepareDispatch](#preparedispatch) / [InvalidateAllForCpu](#invalidateallforcpu) / [InvalidateTaskAcrossMask](#invalidatetaskacrossmask) / [SlotMatches](#slotmatches) / [RestoreSlotEpoch](#restoreslotepoch) / [TryReadSlot](#tryreadslot)

### ComputeTagForTask

```csharp
internal static ushort ComputeTagForTask(uint taskId)
```

Computes the deterministic non-zero hardware context tag (1 to [`ContextTagCache.SlotsPerCore`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-ContextTagCache)) assigned to `taskId`.

| Parameter | Description |
| --- | --- |
| `taskId` | One-based task identifier. |

**Returns** Non-zero context tag in \[1..128\], or 0 when `taskId` is 0.

### ComputeKptiUserPcid

```csharp
internal static ushort ComputeKptiUserPcid(ushort kernelPcid)
```

Derives the paired KPTI user-root PCID from a kernel-root task PCID on x86_64.

| Parameter | Description |
| --- | --- |
| `kernelPcid` | Non-zero kernel-root task PCID in \[1..128\]. |

**Returns** Paired user-root PCID with [`ContextTagCache.KptiUserPcidBit`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-ContextTagCache) set, or 0 when `kernelPcid` is 0.

### Reset

```csharp
internal static void Reset(uint cpuCount)
```

Resets BSP and dynamic AP context-tag caches and clears hit/miss telemetry counters.

| Parameter | Description |
| --- | --- |
| `cpuCount` | Total logical processor count to size capacity for. |

### EnsureCapacityForCpus

```csharp
internal static bool EnsureCapacityForCpus(uint totalCpuCount)
```

Permanently carves per-CPU context-tag tables for APs up to `totalCpuCount`.

| Parameter | Description |
| --- | --- |
| `totalCpuCount` | Total logical processors discovered (1 to [`CpuMask.MaxCpus`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuMask)). |

**Returns** True when tag tables for all processors are ready.

### PrepareDispatch

```csharp
internal static bool PrepareDispatch(
    uint cpuId,
    uint taskId,
    uint taskGeneration,
    ulong pml4Physical,
    ulong mutationEpoch,
    out ushort tag
)
```

Validates or updates the per-core context-tag slot for an incoming task dispatch.

| Parameter | Description |
| --- | --- |
| `cpuId` | Executing logical processor identifier. |
| `taskId` | One-based task identifier. |
| `taskGeneration` | Task object generation counter. |
| `pml4Physical` | Physical address of the task root page table. |
| `mutationEpoch` | Current `Pml4MutationEpoch` captured under TaskLock. |
| `tag` | Receives the assigned non-zero hardware PCID or ASID tag in \[1..128\]. |

**Returns** True when the cached tag matches task identity, root table, and mutation epoch so a TLB flush may be skipped, or false when the caller must flush the tag.

### InvalidateAllForCpu

```csharp
internal static void InvalidateAllForCpu(uint cpuId)
```

Clears every cached context-tag epoch on logical processor `cpuId` so subsequent dispatches flush cleanly.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical processor identifier. |

### InvalidateTaskAcrossMask

```csharp
internal static void InvalidateTaskAcrossMask(
    CpuMask* everLoadedMask,
    uint taskId,
    uint onlineCpuCount
)
```

Invalidates the cached context-tag slot for `taskId` on every logical processor recorded in `everLoadedMask`.

| Parameter | Description |
| --- | --- |
| `everLoadedMask` | Multi-word bitmask of logical processors that have ever loaded this task's page tables. |
| `taskId` | One-based task identifier whose page tables were mutated or torn down. |
| `onlineCpuCount` | Count of online logical processors. |

### SlotMatches

```csharp
internal static bool SlotMatches(
    uint cpuId,
    uint taskId,
    uint taskGeneration,
    ulong pml4Physical,
    ulong expectedEpoch
)
```

Reports whether the cached slot on `cpuId` matches the task identity, root table, and `expectedEpoch`.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical processor identifier. |
| `taskId` | One-based task identifier. |
| `taskGeneration` | Task object generation counter. |
| `pml4Physical` | Physical address of the task root page table. |
| `expectedEpoch` | Expected pre-mutation `Pml4MutationEpoch` value. |

**Returns** True when the local slot is already coherent at `expectedEpoch`.

### RestoreSlotEpoch

```csharp
internal static void RestoreSlotEpoch(
    uint cpuId,
    uint taskId,
    uint taskGeneration,
    ulong pml4Physical,
    ulong newEpoch
)
```

Restores the cached slot epoch on `cpuId` after a synchronous local range shootdown completed with interrupts disabled.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical processor identifier. |
| `taskId` | One-based task identifier. |
| `taskGeneration` | Task object generation counter. |
| `pml4Physical` | Physical address of the task root page table. |
| `newEpoch` | Post-mutation `Pml4MutationEpoch` value now coherent on `cpuId`. |

### TryReadSlot

```csharp
internal static bool TryReadSlot(uint cpuId, ushort tag, out ContextTagSlot slot)
```

Reads the cached [`ContextTagSlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-ContextTagSlot) snapshot for (`cpuId`, `tag`) for deterministic host verification.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical processor identifier. |
| `tag` | One-based hardware context tag in \[1..128\]. |
| `slot` | Receives the slot contents when valid. |

**Returns** True when the requested slot exists.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_bspSlots` | `BspContextTagStorage` | Static per-slot table dedicated to logical processor 0. |
| `_apSlotsPhys` | `ulong` | Physical base address of the permanently carved AP context-tag array for CPUs 1..CapacityCpuCount-1. |
| `_allocatedEpoch` | `ulong` | PhysicalAllocator initialization epoch for which [`ContextTagCache._apSlotsPhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-ContextTagCache) was carved. |

### GetCoreTable

```csharp
private static ContextTagSlot* GetCoreTable(uint cpuId)
```

Returns a pointer to the 128-entry [`ContextTagSlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-ContextTagSlot) array for logical processor `cpuId`.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical processor identifier. |

**Returns** Pointer to slot 0 for `cpuId`, or null if out of range.
