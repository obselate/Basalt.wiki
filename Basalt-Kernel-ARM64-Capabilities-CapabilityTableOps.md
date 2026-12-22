[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Capabilities.CapabilityTableOps`

**Declared access** `internal`

Provides shared dual-target 2-level demand-paged capability table allocation, O(1) resolution, immediate reclamation, and ABA-safe generation tracking.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `SlotsPerLeaf` | `int` | Number of 16-byte [`CapabilitySlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-CapabilitySlot) entries packed into one 4 KB leaf page. |
| `LeavesPerDir` | `int` | Number of 16-byte [`HandleDirEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-HandleDirEntry) entries packed into one 4 KB L1 directory page. |
| `MaxDirs` | `int` | Maximum number of L1 directories per task handle table. |
| `MaxHandlesPerTask` | `int` | Maximum number of capability handle slots addressable per task (2^20 = 1,048,576). |

[InitializeTable](#initializetable) / [DestroyTable](#destroytable) / [TryGetSlotPtr](#trygetslotptr) / [TryInsertSlot](#tryinsertslot) / [TryResolveAnySlot](#tryresolveanyslot) / [TryResolveInFlightSlot](#tryresolveinflightslot) / [TryResolveSlot](#tryresolveslot) / [ClearSlotAndBumpGeneration](#clearslotandbumpgeneration) / [TryFindNextOccupiedSlot](#tryfindnextoccupiedslot)

### InitializeTable

```csharp
internal static bool InitializeTable(
    TaskHandleTable* table,
    bool allowEmergencyReserve
)
```

Initializes `table` for a newly created task by allocating its direct 256-slot Leaf0 page.

| Parameter | Description |
| --- | --- |
| `table` | Target task handle table header. |
| `allowEmergencyReserve` | True for root tasks permitted to consume the emergency frame reserve. |

**Returns** True when Leaf0 was allocated and initialized.

### DestroyTable

```csharp
internal static void DestroyTable(TaskHandleTable* table)
```

Frees every 4 KB physical page owned by `table` and zeroes the header.

| Parameter | Description |
| --- | --- |
| `table` | Task handle table to destroy. |

### TryGetSlotPtr

```csharp
internal static CapabilitySlot* TryGetSlotPtr(
    TaskHandleTable* table,
    uint slotIndex
)
```

Returns a pointer to the allocated [`CapabilitySlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-CapabilitySlot) at `slotIndex`, or null if the leaf is not allocated.

| Parameter | Description |
| --- | --- |
| `table` | Task handle table header. |
| `slotIndex` | Zero-based slot index (0 to [`CapabilityTableOps.MaxHandlesPerTask`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-CapabilityTableOps) - 1). |

**Returns** Pointer to the slot when backed by an active leaf page, or null otherwise.

### TryInsertSlot

```csharp
internal static bool TryInsertSlot(
    TaskHandleTable* table,
    ref uint firstFreeSlot,
    bool allowEmergencyReserve,
    ObjectKind kind,
    RightsMask rights,
    uint objectId,
    uint targetGeneration,
    byte isDerivedGrant,
    out ulong handle,
    out uint slotIndex,
    uint quotaGroupId
)
```

Allocates the lowest unused capability slot starting from `firstFreeSlot`, lazily paging L1 directories and leaves as needed.

| Parameter | Description |
| --- | --- |
| `table` | Task handle table header. |
| `firstFreeSlot` | Maintained lower-bound hint of the first unoccupied capability slot. |
| `allowEmergencyReserve` | True for root tasks permitted to consume the emergency frame reserve. |
| `kind` | Kernel object kind bound to the slot. |
| `rights` | Effective rights bitmask for the handle. |
| `objectId` | Kernel object identifier. |
| `targetGeneration` | Expected object generation counter for task or thread targets, or 0 otherwise. |
| `isDerivedGrant` | Non-zero when the handle was derived via attenuation. |
| `handle` | Receives the packed 64-bit capability handle. |
| `slotIndex` | Receives the allocated zero-based slot index. |
| `quotaGroupId` | Optional one-based hierarchical quota group charged for lazily allocated directory and leaf frames. |

**Returns** True when a free slot was found and populated.

### TryResolveAnySlot

```csharp
internal static bool TryResolveAnySlot(
    TaskHandleTable* table,
    ulong handle,
    out CapabilitySlot* outSlot
)
```

Validates a packed 64-bit capability handle of any non-None object kind against `table`.

| Parameter | Description |
| --- | --- |
| `table` | Task handle table header. |
| `handle` | Packed 64-bit handle presented by Ring 3. |
| `outSlot` | Receives the matching [`CapabilitySlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-CapabilitySlot) pointer. |

**Returns** True when slot index, kind, generation, and rights match an occupied slot.

### TryResolveInFlightSlot

```csharp
internal static bool TryResolveInFlightSlot(
    TaskHandleTable* table,
    ulong handle,
    out CapabilitySlot* outSlot
)
```

Validates a packed 64-bit capability handle queued in a transfer inbox regardless of its in-flight seal flag.

| Parameter | Description |
| --- | --- |
| `table` | Task handle table header. |
| `handle` | Packed 64-bit handle stored in an endpoint transfer ring. |
| `outSlot` | Receives the matching [`CapabilitySlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-CapabilitySlot) pointer. |

**Returns** True when slot index, kind, generation, and rights match an occupied slot.

### TryResolveSlot

```csharp
internal static bool TryResolveSlot(
    TaskHandleTable* table,
    ulong handle,
    ObjectKind expectedKind,
    out CapabilitySlot* outSlot
)
```

Validates a packed 64-bit capability handle expecting a specific [`ObjectKind`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-ObjectKind).

| Parameter | Description |
| --- | --- |
| `table` | Task handle table header. |
| `handle` | Packed 64-bit handle presented by Ring 3. |
| `expectedKind` | Required object kind. |
| `outSlot` | Receives the matching [`CapabilitySlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-CapabilitySlot) pointer. |

**Returns** True when slot index, expected kind, generation, and rights match.

### ClearSlotAndBumpGeneration

```csharp
internal static void ClearSlotAndBumpGeneration(
    TaskHandleTable* table,
    uint slotIndex,
    uint quotaGroupId
)
```

Clears a capability slot, bumps its generation monotonically, and immediately reclaims empty non-zero leaves and L1 directories while preserving ABA floor generations.

| Parameter | Description |
| --- | --- |
| `table` | Task handle table header. |
| `slotIndex` | Zero-based slot index to clear. |
| `quotaGroupId` | Optional one-based hierarchical quota group refunded when empty leaf or directory frames are reclaimed. |

### TryFindNextOccupiedSlot

```csharp
internal static bool TryFindNextOccupiedSlot(
    TaskHandleTable* table,
    uint startSlot,
    out uint foundSlot
)
```

Finds the lowest occupied slot index at or above `startSlot` skipping unallocated directories and leaves in O(1).

| Parameter | Description |
| --- | --- |
| `table` | Task handle table header. |
| `startSlot` | Inclusive starting slot index. |
| `foundSlot` | Receives the located occupied slot index. |

**Returns** True when an occupied slot was found.
