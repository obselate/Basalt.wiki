[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Tasks.TaskQuotaStore`

**Declared access** `internal`

Manages inescapable, reference-counted hierarchical subtree resource quotas across tasks, threads, VMOs, page tables, handle tables, and IOMMU SLPTs.

## Internal members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `ActiveGroupCount` | `uint` | `get` | Gets the current count of active hierarchical quota groups. |

| Field | Type | Description |
| --- | --- | --- |
| `MaxHierarchyDepth` | `int` | Maximum allowed nesting depth of distinct child quota groups. |
| `MaxGroups` | `int` | Dynamic boot-proportional capacity of concurrent quota groups. |

[EnsureInitialized](#ensureinitialized) / [Reset](#reset) / [TryGetGroupLocked](#trygetgrouplocked) / [TryBindChildGroupLocked](#trybindchildgrouplocked) / [AddReferenceLocked](#addreferencelocked) / [ReleaseReferenceLocked](#releasereferencelocked) / [TryChargeFramesLocked](#trychargeframeslocked) / [RefundFramesLocked](#refundframeslocked) / [RecordQuarantinedFramesLocked](#recordquarantinedframeslocked) / [TryChargeHandlesLocked](#trychargehandleslocked) / [RefundHandlesLocked](#refundhandleslocked) / [TryChargeThreadsLocked](#trychargethreadslocked) / [RefundThreadsLocked](#refundthreadslocked) / [AuditLocked](#auditlocked)

### EnsureInitialized

```csharp
internal static void EnsureInitialized()
```

Ensures boot-proportional quota group and audit scratch arenas are carved for the active [`PhysicalAllocator.InitEpoch`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator).

### Reset

```csharp
internal static void Reset()
```

Clears all quota groups to the free state during kernel or host test initialization.

### TryGetGroupLocked

```csharp
internal static TaskQuotaGroup* TryGetGroupLocked(uint groupId)
```

Returns a pointer to the quota group slot for one-based `groupId`, or null when invalid or inactive.

| Parameter | Description |
| --- | --- |
| `groupId` | One-based quota group identifier. |

**Returns** Pointer to the active [`TaskQuotaGroup`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskQuotaGroup), or null.

### TryBindChildGroupLocked

```csharp
internal static bool TryBindChildGroupLocked(
    uint parentGroupId,
    bool requestNewGroup,
    ulong maxFrames,
    uint maxHandles,
    uint maxThreads,
    out uint outGroupId
)
```

Binds a newly created child task to its parent's shared quota group or allocates a nested attenuated sub-group under [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `parentGroupId` | Parent task's quota group identifier, or 0 if unconstrained. |
| `requestNewGroup` | True when `TaskFlags.ResourceQuota` requests an explicit nested budget. |
| `maxFrames` | Requested 4 KB physical frame ceiling when `requestNewGroup` is true. |
| `maxHandles` | Requested live handle ceiling (0 for unlimited) when `requestNewGroup` is true. |
| `maxThreads` | Requested live thread ceiling (0 for unlimited) when `requestNewGroup` is true. |
| `outGroupId` | Receives the bound quota group identifier (0 if unconstrained). |

**Returns** True when the child task was bound to its quota group cleanly.

### AddReferenceLocked

```csharp
internal static bool AddReferenceLocked(uint groupId)
```

Increments the live reference count of `groupId` under [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `groupId` | One-based quota group identifier, or 0 for unconstrained. |

**Returns** True when unconstrained or when the reference count was incremented.

### ReleaseReferenceLocked

```csharp
internal static void ReleaseReferenceLocked(uint groupId)
```

Decrements the live reference count of `groupId`, reclaiming empty groups and cascading up ancestors iteratively.

| Parameter | Description |
| --- | --- |
| `groupId` | One-based quota group identifier, or 0 for unconstrained. |

### TryChargeFramesLocked

```csharp
internal static bool TryChargeFramesLocked(uint groupId, ulong count)
```

Atomically charges `count` 4 KB physical frames across `groupId` and all enclosing ancestor groups.

| Parameter | Description |
| --- | --- |
| `groupId` | One-based quota group identifier, or 0 for unconstrained. |
| `count` | Number of 4 KB physical frames to charge. |

**Returns** True when every group along the ancestor chain had headroom and was charged.

### RefundFramesLocked

```csharp
internal static void RefundFramesLocked(uint groupId, ulong count)
```

Refunds `count` freed 4 KB physical frames across `groupId` and all enclosing ancestor groups.

| Parameter | Description |
| --- | --- |
| `groupId` | One-based quota group identifier, or 0 for unconstrained. |
| `count` | Number of 4 KB physical frames returned to the physical allocator. |

### RecordQuarantinedFramesLocked

```csharp
internal static void RecordQuarantinedFramesLocked(uint groupId, ulong count)
```

Records `count` already-charged frames as permanently quarantined on `groupId` so they stay accounted without refund.

| Parameter | Description |
| --- | --- |
| `groupId` | One-based owning quota group identifier, or 0 for unconstrained. |
| `count` | Number of 4 KB frames withheld from physical allocator reuse. |

### TryChargeHandlesLocked

```csharp
internal static bool TryChargeHandlesLocked(uint groupId, uint count)
```

Atomically charges `count` live capability handles across `groupId` and all enclosing ancestor groups.

| Parameter | Description |
| --- | --- |
| `groupId` | One-based quota group identifier, or 0 for unconstrained. |
| `count` | Number of capability handles to charge. |

**Returns** True when every group along the ancestor chain had handle headroom and was charged.

### RefundHandlesLocked

```csharp
internal static void RefundHandlesLocked(uint groupId, uint count)
```

Refunds `count` closed capability handles across `groupId` and all enclosing ancestor groups.

| Parameter | Description |
| --- | --- |
| `groupId` | One-based quota group identifier, or 0 for unconstrained. |
| `count` | Number of capability handles closed. |

### TryChargeThreadsLocked

```csharp
internal static bool TryChargeThreadsLocked(uint groupId, uint count)
```

Atomically charges `count` live threads across `groupId` and all enclosing ancestor groups.

| Parameter | Description |
| --- | --- |
| `groupId` | One-based quota group identifier, or 0 for unconstrained. |
| `count` | Number of live threads to charge. |

**Returns** True when every group along the ancestor chain had thread headroom and was charged.

### RefundThreadsLocked

```csharp
internal static void RefundThreadsLocked(uint groupId, uint count)
```

Refunds `count` reaped threads across `groupId` and all enclosing ancestor groups.

| Parameter | Description |
| --- | --- |
| `groupId` | One-based quota group identifier, or 0 for unconstrained. |
| `count` | Number of reaped threads. |

### AuditLocked

```csharp
internal static ulong AuditLocked()
```

Performs a complete double-entry audit of every quota group against live tasks, threads, VMOs, overflow blocks, and IOMMU SLPTs while TaskLock, VmoLock, and AllocLock are held.

**Returns** Zero when every quota group matches live kernel allocations with no limit violations, or the violation count.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_groupsPhys` | `ulong` | Physical base address of the permanently carved [`TaskQuotaGroup`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskQuotaGroup) array. |
| `_auditScratchPhys` | `ulong` | Physical base address of the permanently carved [`TaskQuotaAuditSlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskQuotaAuditSlot) scratch array. |
| `_allocatedEpoch` | `ulong` | PhysicalAllocator initialization epoch for which quota arenas were carved. |
| `_activeGroupCount` | `uint` | Count of currently active quota groups maintained under [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager). |

### PropagateAuditTotals

```csharp
private static void PropagateAuditTotals(
    TaskQuotaAuditSlot* scratch,
    uint groupId,
    ulong frames,
    uint handles,
    uint threads,
    ref ulong violations
)
```

Accumulates recomputed live frames, handles, and threads into `groupId` and all enclosing ancestor scratch slots.

| Parameter | Description |
| --- | --- |
| `scratch` | Audit scratch slot array. |
| `groupId` | Starting one-based quota group identifier. |
| `frames` | Direct 4 KB physical frame count to propagate. |
| `handles` | Direct live capability handle count to propagate. |
| `threads` | Direct live thread count to propagate. |
| `violations` | Violation counter incremented if an invalid or cyclic group chain is encountered. |
