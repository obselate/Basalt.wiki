[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Tasks.TaskManager`

**Declared access** `internal`

Manages isolated Ring-3 task address spaces, demand-paged capability handle tables, and two-phase deadlock-free teardown.

## Internal members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `TrampolineReturnRip` | `ulong` | `get` | Exact return instruction pointer immediately after the sealed trampoline system-call instruction. |

| Field | Type | Description |
| --- | --- | --- |
| `MaxTasks` | `int` | Dynamic boot-proportional capacity of concurrent tasks. |
| `MaxCloseRegistrations` | `int` | Dynamic boot-proportional capacity of concurrent task close registrations. |
| `MaxWorklistRegs` | `int` | Maximum number of child task close registrations queued in a single stack worklist batch. |
| `MaxHandlesPerTask` | `int` | Maximum number of capability handle slots per task (2^20 = 1,048,576). |
| `UserCodeVirtAddr` | `ulong` | Fixed Ring-3 virtual address where raw Stage 2 payload code is mapped RX. |
| `TrampolineVirtAddr` | `ulong` | Fixed Ring-3 virtual address of the sealed capability syscall trampoline page. |
| `FlagTeardownInProgress` | `uint` | Teardown flag bit indicating two-phase teardown is currently executing for [`TaskControlBlock.TeardownGeneration`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskControlBlock). |
| `FlagTeardownFailed` | `uint` | Teardown flag bit recording that a hardware IOMMU invalidation timed out during teardown. |
| `FlagFreezeInProgress` | `uint` | Teardown flag bit indicating a FreezeOnFault drain and snapshot sequence is in progress. |
| `FlagAdoptedChildFailed` | `uint` | Teardown flag bit recording that a stopping supervisor unwound with an unobserved child hardware timeout. |
| `TaskLock` | `TicketSpinLock` | Rank-1 IRQ-safe ticket spinlock protecting task, thread, and capability handle tables. |
| `TotalDroppedFaultRecords` | `ulong` | Cumulative count of FaultRecords dropped due to full, closed, or mismatched fault ring endpoints. |

[Initialize](#initialize) / [NextFrozenTokenLocked](#nextfrozentokenlocked) / [CountActiveThreadFramesLocked](#countactivethreadframeslocked) / [GetActiveThreadXsaveFramePhysLocked](#getactivethreadxsaveframephyslocked) / [GetActiveThreadQuotaGroupIdLocked](#getactivethreadquotagroupidlocked) / [HasActiveThreadXsaveFrameLocked](#hasactivethreadxsaveframelocked) / [GetTaskSlot](#gettaskslot) / [TryGetHandleSlotLocked](#trygethandleslotlocked) / [GetTaskById](#gettaskbyid) / [IsTaskAliveLocked](#istaskalivelocked) / [CreateEmptyTask](#createemptytask) / [CreateTaskInternalLocked](#createtaskinternallocked) / [TryAttenuateHandleRights](#tryattenuatehandlerights) / [TryInsertHandle](#tryinserthandle) / [TryInsertHandleLocked](#tryinserthandlelocked) / [TryInsertHandleWithTargetGenLocked](#tryinserthandlewithtargetgenlocked) / [TryResolveAnyHandleLocked](#tryresolveanyhandlelocked) / [TryResolveHandleLocked](#tryresolvehandlelocked) / [ClearSlotForLinearMoveLocked](#clearslotforlinearmovelocked) / [HasLiveManageHandleLocked](#haslivemanagehandlelocked) / [HasUncompletedCloseRegistrationLocked](#hasuncompletedcloseregistrationlocked) / [IsAncestorOrSelfLocked](#isancestororselflocked) / [AuditCloseRegistrationsLocked](#auditcloseregistrationslocked) / [TryEnterCallerRevoke](#tryentercallerrevoke) / [RecordStoppingCallerHardwareError](#recordstoppingcallerhardwareerror) / [ExitCallerRevoke](#exitcallerrevoke) / [CompleteRegisteredTaskClose](#completeregisteredtaskclose) / [FinalizeCallerCloseBatch](#finalizecallerclosebatch) / [ReleaseKilledTombstoneLocked](#releasekilledtombstonelocked) / [QueueManagedTaskCloseLocked](#queuemanagedtaskcloselocked) / [OnQueuedThreadHandleClosedLocked](#onqueuedthreadhandleclosedlocked) / [InvalidateHandleSlotLocked](#invalidatehandleslotlocked) / [InvalidateHandleSlotLocked (2)](#invalidatehandleslotlocked-2) / [IsThreadSatisfiedForWaitLocked](#isthreadsatisfiedforwaitlocked) / [MarkThreadBlockedLocked](#markthreadblockedlocked) / [DeliverWaitWakeup](#deliverwaitwakeup) / [DestroyTask](#destroytask) / [StopOrFreezeTask](#stoporfreezetask)

### Initialize

```csharp
internal static void Initialize()
```

Resets all task, thread, channel, and VMO tables prior to starting Ring-3 execution.

### NextFrozenTokenLocked

```csharp
internal static ulong NextFrozenTokenLocked()
```

Returns the next unique inspector token for a frozen task while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

**Returns** Monotonically incremented non-zero frozen inspector token.

### CountActiveThreadFramesLocked

```csharp
internal static ulong CountActiveThreadFramesLocked()
```

Returns the count of active thread XSAVE physical frames while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

**Returns** Count of 4 KB frames currently allocated to live thread XSAVE areas.

### GetActiveThreadXsaveFramePhysLocked

```csharp
internal static ulong GetActiveThreadXsaveFramePhysLocked(int slotIndex)
```

Returns the XSAVE frame physical address for thread slot `slotIndex` if active while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `slotIndex` | Zero-based thread slot index. |

**Returns** 4 KB physical address or 0 when inactive.

### GetActiveThreadQuotaGroupIdLocked

```csharp
internal static uint GetActiveThreadQuotaGroupIdLocked(int slotIndex)
```

Returns the charged quota group identifier for active thread slot `slotIndex` while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `slotIndex` | Zero-based thread slot index. |

**Returns** One-based quota group identifier, or 0 when inactive or unconstrained.

### HasActiveThreadXsaveFrameLocked

```csharp
internal static bool HasActiveThreadXsaveFrameLocked(int slotIndex)
```

Reports whether active thread slot `slotIndex` still owns an allocated 4 KB XSAVE physical frame while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `slotIndex` | Zero-based thread slot index. |

**Returns** True when the thread is active and owns a non-zero XSAVE frame.

### GetTaskSlot

```csharp
internal static TaskControlBlock* GetTaskSlot(int index)
```

Returns a pointer to the task control block at zero-based slot `index`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based slot index (0 to [`TaskManager.MaxTasks`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager) - 1). |

**Returns** Pointer to the [`TaskControlBlock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskControlBlock) slot.

### TryGetHandleSlotLocked

```csharp
internal static CapabilitySlot* TryGetHandleSlotLocked(
    TaskControlBlock* task,
    uint slotIndex
)
```

Returns a pointer to the backing [`CapabilitySlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-CapabilitySlot) at `slotIndex` in `task` while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `task` | Task owning the handle table. |
| `slotIndex` | Zero-based slot index. |

**Returns** Pointer to the allocated capability slot, or null if out of range or unallocated.

### GetTaskById

```csharp
internal static TaskControlBlock* GetTaskById(uint taskId)
```

Looks up an active task control block by its one-based task identifier.

| Parameter | Description |
| --- | --- |
| `taskId` | One-based task identifier. |

**Returns** Pointer to the matching [`TaskControlBlock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskControlBlock), or null if invalid or inactive.

### IsTaskAliveLocked

```csharp
internal static bool IsTaskAliveLocked(TaskControlBlock* task)
```

Reports whether `task` is live (Ready or Running) and eligible to execute syscalls while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `task` | Task control block to test. |

**Returns** True when `task` is non-null and in [`TaskState.Ready`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskState) or [`TaskState.Running`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskState) state.

### CreateEmptyTask

```csharp
internal static TaskControlBlock* CreateEmptyTask(TaskFlags flags)
```

Creates an empty isolated Ring-3 task with its own PML4 and sealed syscall trampoline, ready for PE32+ VMO loading.

| Parameter | Description |
| --- | --- |
| `flags` | Fault and isolation policy flags for the new task. |

**Returns** Pointer to the newly initialized [`TaskControlBlock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskControlBlock), or null on failure.

### CreateTaskInternalLocked

```csharp
internal static TaskControlBlock* CreateTaskInternalLocked(TaskFlags flags)
```

Allocates a task slot, PML4, and sealed syscall trampoline page while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `flags` | Fault and isolation policy flags. |

**Returns** Pointer to the initialized [`TaskControlBlock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskControlBlock), or null on failure.

### TryAttenuateHandleRights

```csharp
internal static bool TryAttenuateHandleRights(
    TaskControlBlock* task,
    ulong handle,
    ObjectKind expectedKind,
    RightsMask newRights,
    out ulong outAttenuatedHandle
)
```

Atomically attenuates a capability slot's rights in-place to a strict subset of its current rights and returns the repacked handle.

| Parameter | Description |
| --- | --- |
| `task` | Owning task holding `handle`. |
| `handle` | Existing packed 64-bit capability handle. |
| `expectedKind` | Expected object kind. |
| `newRights` | Subset rights bitmask to install. |
| `outAttenuatedHandle` | Receives the repacked 64-bit handle reflecting `newRights`. |

**Returns** True when the handle resolved and rights were attenuated in-place.

### TryInsertHandle

```csharp
internal static bool TryInsertHandle(
    TaskControlBlock* task,
    ObjectKind kind,
    RightsMask rights,
    uint objectId,
    byte isDerivedGrant,
    out ulong handle,
    out uint slotIndex
)
```

Acquires [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager) and inserts a new capability handle into `task`.

| Parameter | Description |
| --- | --- |
| `task` | Target task whose handle table receives the slot. |
| `kind` | Kernel object type bound to the handle. |
| `rights` | Permission bitmask authorized by the handle. |
| `objectId` | Kernel object identifier. |
| `isDerivedGrant` | Non-zero if the handle was derived via attenuation. |
| `handle` | Receives the packed 64-bit capability handle. |
| `slotIndex` | Receives the zero-based handle table slot index. |

**Returns** True if a free handle slot was allocated.

### TryInsertHandleLocked

```csharp
internal static bool TryInsertHandleLocked(
    TaskControlBlock* task,
    ObjectKind kind,
    RightsMask rights,
    uint objectId,
    byte isDerivedGrant,
    out ulong handle,
    out uint slotIndex
)
```

Allocates a free capability slot in `task` while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager), capturing target generation automatically.

| Parameter | Description |
| --- | --- |
| `task` | Target task whose handle table receives the slot. |
| `kind` | Kernel object type bound to the handle. |
| `rights` | Permission bitmask authorized by the handle. |
| `objectId` | Kernel object identifier. |
| `isDerivedGrant` | Non-zero if the handle was derived via attenuation. |
| `handle` | Receives the packed 64-bit capability handle. |
| `slotIndex` | Receives the zero-based handle table slot index. |

**Returns** True if a free handle slot was allocated.

### TryInsertHandleWithTargetGenLocked

```csharp
internal static bool TryInsertHandleWithTargetGenLocked(
    TaskControlBlock* task,
    ObjectKind kind,
    RightsMask rights,
    uint objectId,
    uint targetGeneration,
    byte isDerivedGrant,
    bool incrementThreadRef,
    out ulong handle,
    out uint slotIndex
)
```

Allocates a free capability slot with an explicit `targetGeneration` while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `task` | Target task receiving the capability slot. |
| `kind` | Kernel object kind. |
| `rights` | Effective rights bitmask. |
| `objectId` | Kernel object identifier. |
| `targetGeneration` | Target object generation counter. |
| `isDerivedGrant` | Non-zero for attenuated derived grants. |
| `incrementThreadRef` | True to increment thread HandleRefCount for new thread handles, false for linear moves. |
| `handle` | Receives the packed 64-bit capability handle. |
| `slotIndex` | Receives the allocated zero-based slot index. |

**Returns** True when a free handle slot was populated.

### TryResolveAnyHandleLocked

```csharp
internal static bool TryResolveAnyHandleLocked(
    TaskControlBlock* task,
    ulong handle,
    out CapabilitySlot* outSlot
)
```

Validates a packed 64-bit handle of any object kind against `task` while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `task` | Task presenting the capability handle. |
| `handle` | Packed 64-bit capability handle. |
| `outSlot` | Receives the validated [`CapabilitySlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-CapabilitySlot) pointer. |

**Returns** True if slot index, kind, generation, and rights match an occupied slot.

### TryResolveHandleLocked

```csharp
internal static bool TryResolveHandleLocked(
    TaskControlBlock* task,
    ulong handle,
    ObjectKind expectedKind,
    out CapabilitySlot* outSlot
)
```

Validates a packed 64-bit handle against `task` while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `task` | Task presenting the capability handle. |
| `handle` | Packed 64-bit capability handle. |
| `expectedKind` | Expected object kind for the operation. |
| `outSlot` | Receives the validated [`CapabilitySlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-CapabilitySlot) pointer. |

**Returns** True if slot index, kind, generation, and rights match exactly.

### ClearSlotForLinearMoveLocked

```csharp
internal static void ClearSlotForLinearMoveLocked(
    TaskControlBlock* task,
    uint slotIndex,
    bool skipHandleQuotaRefund
)
```

Clears a capability slot during a linear HandleTransfer move without closing the transferred kernel object.

| Parameter | Description |
| --- | --- |
| `task` | Sending task whose slot is revoked atomically. |
| `slotIndex` | Zero-based slot index to clear. |
| `skipHandleQuotaRefund` | True when the handle quota count was already refunded before destination insertion. |

### HasLiveManageHandleLocked

```csharp
internal static bool HasLiveManageHandleLocked(
    uint targetTaskId,
    uint targetGeneration
)
```

Reports whether any live task holds a Manage capability handle targeting `targetTaskId` and `targetGeneration`.

| Parameter | Description |
| --- | --- |
| `targetTaskId` | One-based target task identifier. |
| `targetGeneration` | Expected target task object generation. |

**Returns** True when a live owner Manage handle exists for the task.

### HasUncompletedCloseRegistrationLocked

```csharp
internal static bool HasUncompletedCloseRegistrationLocked(
    uint targetTaskId,
    uint targetGeneration
)
```

Reports whether any uncompleted close registration currently targets `targetTaskId` and `targetGeneration` while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `targetTaskId` | One-based target task identifier. |
| `targetGeneration` | Expected target task object generation. |

**Returns** True when an active uncompleted close registration exists for that task generation.

### IsAncestorOrSelfLocked

```csharp
internal static bool IsAncestorOrSelfLocked(uint candidateAncestorId, uint taskId)
```

Reports whether `candidateAncestorId` equals `taskId` or lies on its parent-ownership ancestor chain while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `candidateAncestorId` | One-based task identifier being checked as a potential cycle ancestor. |
| `taskId` | One-based receiving task identifier. |

**Returns** True when transferring management of `candidateAncestorId` to `taskId` would create an ownership cycle.

### AuditCloseRegistrationsLocked

```csharp
internal static ulong AuditCloseRegistrationsLocked()
```

Audits active close registrations for dangling owner tasks or uncollected kernel registrations while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

**Returns** Count of close registration integrity violations detected.

### TryEnterCallerRevoke

```csharp
internal static bool TryEnterCallerRevoke(TaskControlBlock* caller)
```

Validates that `caller` is eligible to execute a CapRevoke syscall.

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking CapRevoke. |

**Returns** True when the caller is active and not frozen or stopping.

### RecordStoppingCallerHardwareError

```csharp
internal static void RecordStoppingCallerHardwareError(TaskControlBlock* caller)
```

Records an unobserved hardware timeout on a stopping supervisor task so its outer closer propagates [`KernelStatus.HardwareError`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus).

| Parameter | Description |
| --- | --- |
| `caller` | Supervisor task unwinding in [`TaskState.Stopping`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskState). |

### ExitCallerRevoke

```csharp
internal static void ExitCallerRevoke(
    TaskControlBlock* caller,
    KernelStatus status
)
```

Completes a caller CapRevoke invocation, recording hardware timeout propagation if the caller entered [`TaskState.Stopping`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskState).

| Parameter | Description |
| --- | --- |
| `caller` | Task completing CapRevoke. |
| `status` | Status computed by CapRevoke. |

### CompleteRegisteredTaskClose

```csharp
internal static bool CompleteRegisteredTaskClose(
    uint regIndex,
    TaskControlBlock* closerTask,
    bool leaveCompletedForBatch
)
```

Completes or joins one previously registered task close without dropping ownership if `closerTask` stops.

| Parameter | Description |
| --- | --- |
| `regIndex` | Zero-based index in [`TaskManager._closeRegsPhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager). |
| `closerTask` | Optional supervisor task executing the close. |
| `leaveCompletedForBatch` | True to keep the completed registration until batch finalization under [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager). |

**Returns** True when hardware IOMMU invalidations across the target task and its descendants succeeded, or false on timeout.

### FinalizeCallerCloseBatch

```csharp
internal static bool FinalizeCallerCloseBatch(
    TaskControlBlock* caller,
    uint* regIndices,
    int regCount
)
```

Collects hardware status and releases a caller's close registration batch, or preserves it for adoption if `caller` is stopping.

| Parameter | Description |
| --- | --- |
| `caller` | Supervisor task that queued `regIndices`. |
| `regIndices` | Buffer of close registration indices queued by `caller`. |
| `regCount` | Number of entries in `regIndices`. |

**Returns** True when all completed registrations in the batch succeeded, or false if any experienced a hardware timeout.

### ReleaseKilledTombstoneLocked

```csharp
internal static void ReleaseKilledTombstoneLocked(
    TaskControlBlock* task,
    uint expectedGeneration
)
```

Finalizes a [`TaskState.Killed`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskState) tombstone slot back to [`TaskState.Free`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskState) once its owner Manage handle closes.

| Parameter | Description |
| --- | --- |
| `task` | Task control block in [`TaskState.Killed`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskState) state. |
| `expectedGeneration` | Expected object generation, or 0 to match any live generation. |

### QueueManagedTaskCloseLocked

```csharp
internal static void QueueManagedTaskCloseLocked(
    uint childId,
    uint childGen,
    TaskControlBlock* ownerTask,
    uint* regIndices,
    ref int regCount,
    int maxRegs
)
```

Releases a completed [`TaskState.Killed`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskState) tombstone immediately or records an owned close registration for post-lock completion.

| Parameter | Description |
| --- | --- |
| `childId` | One-based target task identifier. |
| `childGen` | Expected target task object generation, or 0 to match any generation. |
| `ownerTask` | Optional supervisor task taking ownership of the pending close. |
| `regIndices` | Buffer receiving allocated close registration indices. |
| `regCount` | Running count of queued close registrations. |
| `maxRegs` | Capacity of `regIndices`. |

### OnQueuedThreadHandleClosedLocked

```csharp
internal static void OnQueuedThreadHandleClosedLocked(
    uint threadId,
    uint targetGeneration
)
```

Notifies [`ThreadManager`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadManager) when an unread queued thread handle is closed during channel inbox cleanup.

| Parameter | Description |
| --- | --- |
| `threadId` | One-based thread identifier. |
| `targetGeneration` | Expected thread object generation. |

### InvalidateHandleSlotLocked

```csharp
internal static bool InvalidateHandleSlotLocked(
    TaskControlBlock* task,
    uint slotIndex
)
```

Clears a capability slot, closes owned channel endpoints or reaps thread refs, and bumps generation while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `task` | Task owning the handle table. |
| `slotIndex` | Zero-based slot index to invalidate. |

**Returns** True when all hardware IOMMU operations triggered by closure succeeded, or false on timeout.

### InvalidateHandleSlotLocked (2)

```csharp
internal static bool InvalidateHandleSlotLocked(
    TaskControlBlock* task,
    uint slotIndex,
    TaskControlBlock* closeOwnerTask,
    uint* orphanRegIndices,
    ref int orphanRegCount,
    int maxOrphans
)
```

Clears a capability slot, closes owned endpoints, and registers any unread managed Task closes while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager) and [`VmoStore.VmoLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoStore).

| Parameter | Description |
| --- | --- |
| `task` | Task owning the handle table. |
| `slotIndex` | Zero-based slot index to invalidate. |
| `closeOwnerTask` | Optional supervisor task taking ownership of queued child task closes. |
| `orphanRegIndices` | Optional buffer receiving close registration indices for unread managed child tasks. |
| `orphanRegCount` | Running count of registered unread child tasks. |
| `maxOrphans` | Capacity of `orphanRegIndices`. |

**Returns** True when all hardware IOMMU operations triggered by closure succeeded, or false on timeout.

### IsThreadSatisfiedForWaitLocked

```csharp
internal static bool IsThreadSatisfiedForWaitLocked(
    uint threadId,
    uint targetGeneration
)
```

Checks whether a thread object satisfies a WaitSetWait predicate matching `targetGeneration` while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `threadId` | One-based thread identifier. |
| `targetGeneration` | Expected thread object generation captured at handle insertion. |

**Returns** True if the thread exited, froze, or was reaped/reused under a newer generation.

### MarkThreadBlockedLocked

```csharp
internal static void MarkThreadBlockedLocked(uint threadId, ulong nowTsc)
```

Marks `threadId` Blocked atomically while holding TaskLock prior to unwinding into the scheduler.

| Parameter | Description |
| --- | --- |
| `threadId` | One-based thread identifier. |
| `nowTsc` | Optional monotonic cycle counter reading when entering Blocked state. |

### DeliverWaitWakeup

```csharp
internal static uint DeliverWaitWakeup(
    uint threadId,
    uint targetCpuId,
    KernelStatus status,
    ulong signaledIndex,
    ulong nowTsc,
    bool isHardwareIrqWake
)
```

Wakes a blocked thread with `status` and `signaledIndex` and re-enqueues it on `targetCpuId`.

| Parameter | Description |
| --- | --- |
| `threadId` | One-based identifier of the blocked thread. |
| `targetCpuId` | Preferred logical processor index. |
| `status` | WaitSetWait return status written into RAX. |
| `signaledIndex` | Signaled handle index written into RDX. |
| `nowTsc` | Optional monotonic cycle counter reading at wakeup delivery. |
| `isHardwareIrqWake` | True when the wakeup was satisfied by a hardware IOMMU-mediated IrqEvent interrupt. |

**Returns** The woken thread's [`ThreadControlBlock.ObjectGeneration`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadControlBlock) when transitioned to Ready, or 0 if not woken.

### DestroyTask

```csharp
internal static bool DestroyTask(TaskControlBlock* task, uint expectedGeneration)
```

Destroys `task` via the two-phase deadlock-free stop and reclaim sequence or joins an overlapping teardown.

| Parameter | Description |
| --- | --- |
| `task` | Task control block to tear down. |
| `expectedGeneration` | Expected task object generation, or 0 to match the current instance. |

**Returns** True when every hardware IOMMU invalidation across this task and its destroyed descendants succeeded, or false if any timed out.

### StopOrFreezeTask

```csharp
internal static bool StopOrFreezeTask(
    TaskControlBlock* task,
    uint expectedGeneration,
    bool freeze,
    TrapFrame* faultFrame,
    uint faultingThreadId,
    in FaultRecord faultRecord,
    bool isFaultOrigin,
    int regIndex,
    TaskControlBlock* closerTask,
    bool leaveCompletedForBatch
)
```

Executes unified two-phase multicore task freeze, teardown initiation, or synchronous overlapping close join without spinning under [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `task` | Target task control block, or null when resolved from `regIndex`. |
| `expectedGeneration` | Expected task object generation preventing ABA reuse races, or 0 to skip check. |
| `freeze` | True to freeze all threads and preserve inspection state, or false to stop and reclaim all resources. |
| `faultFrame` | Optional faulting thread [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-TrapFrame) saved when freezing. |
| `faultingThreadId` | Optional one-based identifier of the faulting thread to notify waiters. |
| `faultRecord` | Optional fault record published to the supervisor fault channel. |
| `isFaultOrigin` | True when invoked from CPU or IOMMU fault containment rather than explicit close or destroy. |
| `regIndex` | Optional zero-based index into [`TaskManager._closeRegsPhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager), or -1 for direct invocation. |
| `closerTask` | Optional supervisor task executing a close syscall, enabling ownership transfer if it enters [`TaskState.Stopping`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskState). |
| `leaveCompletedForBatch` | True to retain completed close registrations until batch finalization under [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager). |

**Returns** True when all hardware IOMMU invalidations performed during freeze or teardown succeeded, or false on timeout.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_tasksPhys` | `ulong` | Physical base address of the permanently carved [`TaskControlBlock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskControlBlock) array. |
| `_closeRegsPhys` | `ulong` | Physical base address of the permanently carved [`CloseRegistration`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-CloseRegistration) array. |
| `_allocatedEpoch` | `ulong` | PhysicalAllocator initialization epoch for which task and close-registration arenas were carved. |
| `_nextFreeTaskSlot` | `int` | Roving allocation hint locating the next free task slot under [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager). |
| `_nextFrozenToken` | `ulong` | Monotonic counter generating unique inspector tokens for frozen tasks under [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager). |
| `_activeCloseRegCount` | `uint` | Count of active entries in the close registration table maintained under [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager). |

[EnsureInitialized](#ensureinitialized) / [ClearSlotBookkeepingLocked](#clearslotbookkeepinglocked) / [GetCloseRegistrationPtr](#getcloseregistrationptr) / [ReleaseCloseRegistrationLocked](#releasecloseregistrationlocked) / [AllocateCloseRegistrationLocked](#allocatecloseregistrationlocked) / [CompleteTargetRegistrationsLocked](#completetargetregistrationslocked) / [StopSingleRegisteredChild](#stopsingleregisteredchild) / [DestroyTaskReclaimLocked](#destroytaskreclaimlocked)

### EnsureInitialized

```csharp
private static void EnsureInitialized()
```

Ensures boot-proportional task and close-registration tables are carved for the active [`PhysicalAllocator.InitEpoch`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator).

### ClearSlotBookkeepingLocked

```csharp
private static void ClearSlotBookkeepingLocked(
    TaskControlBlock* task,
    uint slotIndex,
    bool skipHandleQuotaRefund
)
```

Updates slot handle counts, target Manage reference counts, generation, and free-slot hint for a cleared capability slot while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `task` | Task owning the capability table. |
| `slotIndex` | Zero-based slot index to clear. |
| `skipHandleQuotaRefund` | True when the caller already refunded the handle count during an atomic linear move. |

### GetCloseRegistrationPtr

```csharp
private static CloseRegistration* GetCloseRegistrationPtr(int index)
```

Returns a pointer to the close registration entry at zero-based `index`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based registration index (0 to [`TaskManager.MaxCloseRegistrations`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager) - 1). |

**Returns** Pointer to the [`CloseRegistration`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-CloseRegistration) entry.

### ReleaseCloseRegistrationLocked

```csharp
private static void ReleaseCloseRegistrationLocked(CloseRegistration* reg)
```

Clears an active [`CloseRegistration`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-CloseRegistration) entry and decrements [`TaskManager._activeCloseRegCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager) while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `reg` | Pointer to the close registration to clear. |

### AllocateCloseRegistrationLocked

```csharp
private static int AllocateCloseRegistrationLocked(
    uint targetTaskId,
    uint targetGeneration,
    TaskControlBlock* ownerTask
)
```

Allocates a close registration entry pinned to `targetTaskId` and `targetGeneration` while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `targetTaskId` | One-based target task identifier. |
| `targetGeneration` | Expected target task object generation. |
| `ownerTask` | Optional closing supervisor task owning this registration until completion. |

**Returns** Zero-based registration index, or -1 if the registration table is full.

### CompleteTargetRegistrationsLocked

```csharp
private static void CompleteTargetRegistrationsLocked(
    uint targetTaskId,
    uint targetGeneration,
    bool allSynced
)
```

Marks every active close registration targeting `targetTaskId` and `targetGeneration` completed with `allSynced` while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `targetTaskId` | One-based target task identifier. |
| `targetGeneration` | Completed target task object generation. |
| `allSynced` | True when all hardware IOMMU operations across the task and descendants succeeded. |

### StopSingleRegisteredChild

```csharp
private static bool StopSingleRegisteredChild(
    uint regIndex,
    TaskControlBlock* closerTask,
    bool leaveCompletedForBatch,
    uint* workRegs,
    ref int workTail
)
```

Executes one non-recursive child task teardown step, appending any nested child registrations to `workRegs`.

| Parameter | Description |
| --- | --- |
| `regIndex` | Zero-based close registration index for the child task. |
| `closerTask` | Optional supervisor task owning this close batch. |
| `leaveCompletedForBatch` | True to retain completed registration entries for outer batch cleanup. |
| `workRegs` | Flat iterative worklist buffer shared across the entire teardown subtree. |
| `workTail` | Running count of entries in `workRegs`. |

**Returns** True when all hardware IOMMU operations for this child succeeded, or false on timeout.

### DestroyTaskReclaimLocked

```csharp
private static bool DestroyTaskReclaimLocked(
    TaskControlBlock* task,
    TaskControlBlock* closerTask,
    uint* childRegIndices,
    ref int childRegCount
)
```

Reclaims all threads, VMOs, handles, page tables, and private frames for a quiescent task while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager).

| Parameter | Description |
| --- | --- |
| `task` | Quiescent task control block with zero remote active cores. |
| `closerTask` | Optional supervisor task taking ownership of adopted and queued child task closes. |
| `childRegIndices` | Output worklist receiving close registration indices of owned child tasks to stop after releasing locks. |
| `childRegCount` | Running count of queued child task close registrations. |

**Returns** True when every hardware IOMMU invalidation during reclamation succeeded, or false if any timed out.
