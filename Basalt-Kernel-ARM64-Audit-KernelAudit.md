[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Audit.KernelAudit`

**Declared access** `internal`

Verifies global kernel invariants across physical RAM, PML4 hierarchies, CPUs, threads, VMOs, and task capability tables.

## Internal members

### VerifyStorageLayouts

```csharp
internal static bool VerifyStorageLayouts()
```

Verifies that every static .bss backing store is large enough for its struct layout and element count.

**Returns** True when every storage struct fits its element array with zero overflow.

### VerifyAll

```csharp
internal static AuditReport VerifyAll()
```

Runs a complete atomic double-entry conservation, uniqueness, and security invariant check under the strict lock hierarchy.

**Returns** An [`AuditReport`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Audit-AuditReport) detailing exact frame counts and any detected violations.

## Private members

[MarkUniqueOwnedFrame](#markuniqueownedframe) / [WalkTableUniqueFrames](#walktableuniqueframes) / [VerifyAllLocked](#verifyalllocked) / [AuditSingleVmoMapping](#auditsinglevmomapping) / [AuditSingleVmoDerived](#auditsinglevmoderived) / [AuditHandleLeafSlots](#audithandleleafslots)

### MarkUniqueOwnedFrame

```csharp
private static void MarkUniqueOwnedFrame(
    ulong phys,
    ulong* seenWords,
    ulong* freeWords,
    int usedWords,
    ref ulong violations
)
```

Records `phys` as an owned 4 KB physical frame and flags any overlap with the free bitmap or prior owners.

| Parameter | Description |
| --- | --- |
| `phys` | 4 KB-aligned physical address to claim. |
| `seenWords` | Pointer to [`PhysicalAllocator.SeenBitmapPhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator) words. |
| `freeWords` | Pointer to [`PhysicalAllocator.FreeBitmapPhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator) words. |
| `usedWords` | Number of bitmap words cleared for this audit pass. |
| `violations` | Violation counter incremented if alignment, range, free-bit, or uniqueness fails. |

### WalkTableUniqueFrames

```csharp
private static ulong WalkTableUniqueFrames(
    ulong tablePhys,
    int level,
    bool userHalfOnly,
    ulong* seenWords,
    ulong* freeWords,
    int usedWords,
    ref ulong violations
)
```

Recursively walks a page-table tree, marking every owned 4 KB page-table frame unique and returning the table frame count.

| Parameter | Description |
| --- | --- |
| `tablePhys` | Physical address of the current table. |
| `level` | Hierarchy level (4 for PML4, 3 for PDPT, 2 for PD, 1 for PT). |
| `userHalfOnly` | True when walking a task PML4 to visit only PML4\[0..255\]. |
| `seenWords` | Pointer to [`PhysicalAllocator.SeenBitmapPhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator) words. |
| `freeWords` | Pointer to [`PhysicalAllocator.FreeBitmapPhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator) words. |
| `usedWords` | Number of bitmap words active in this pass. |
| `violations` | Violation counter incremented on duplicate or free-bit collision. |

**Returns** Exact number of 4 KB page-table frames visited.

### VerifyAllLocked

```csharp
private static AuditReport VerifyAllLocked()
```

Computes the full audit snapshot while TaskLock, VmoLock, and AllocLock are all held.

**Returns** Populated [`AuditReport`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Audit-AuditReport).

### AuditSingleVmoMapping

```csharp
private static void AuditSingleVmoMapping(
    VmoObject* vmo,
    VmoMappingEntry* mapping,
    ref ulong violations
)
```

Validates one active VMO virtual mapping record against the owning task's PML4 page tables.

| Parameter | Description |
| --- | --- |
| `vmo` | Active VMO descriptor. |
| `mapping` | Mapping record to inspect. |
| `violations` | Running integrity violation counter incremented on mismatch. |

### AuditSingleVmoDerived

```csharp
private static void AuditSingleVmoDerived(
    uint vmoId,
    VmoDerivedHandleEntry* derived,
    ref ulong violations
)
```

Validates one active derived VMO capability handle record against the holding task's handle table.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO descriptor identifier. |
| `derived` | Derived handle record to inspect. |
| `violations` | Running integrity violation counter incremented on mismatch. |

### AuditHandleLeafSlots

```csharp
private static void AuditHandleLeafSlots(
    TaskControlBlock* task,
    CapabilitySlot* slots,
    uint baseSlotIndex,
    ref ulong violations
)
```

Validates all 256 capability slots inside one allocated leaf page for `task`.

| Parameter | Description |
| --- | --- |
| `task` | Task owning the handle leaf. |
| `slots` | Pointer to the 256 [`CapabilitySlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-CapabilitySlot) entries in the leaf. |
| `baseSlotIndex` | Global zero-based slot index of `slots`\[0\]. |
| `violations` | Running integrity violation counter incremented on any inconsistency. |
