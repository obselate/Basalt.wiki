[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Ipc.ChannelStore`

**Declared access** `internal`

Implements dual-target IPC channels, RingSignal doorbells, atomic linear HandleTransfer, WaitSetWait, and FaultRecord delivery.

## Internal members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `HasActiveWaiters` | `bool` | `get` | Gets a value indicating whether at least one thread is currently registered in the wait-set table. |
| `HasTimedWaiters` | `bool` | `get` | Gets a value indicating whether at least one active wait registration carries a finite TSC timeout deadline. |

| Field | Type | Description |
| --- | --- | --- |
| `MaxChannels` | `int` | Dynamic boot-proportional power-of-two capacity of concurrent bidirectional IPC channels. |
| `MaxEndpoints` | `int` | Total number of channel endpoints (two per channel). |
| `MaxTransferInbox` | `int` | Maximum number of transferred capability handles queued per endpoint inbox. |
| `MaxWaitHandles` | `int` | Maximum number of handles accepted by one WaitSetWait invocation. |
| `MaxWaiters` | `int` | Dynamic boot-proportional capacity of concurrent blocked threads matching ThreadManager.MaxThreads. |
| `MinRingCapacity` | `uint` | Minimum allowed power-of-two ring slot capacity for ChannelCreate. |
| `MaxRingCapacity` | `uint` | Maximum allowed power-of-two ring slot capacity for ChannelCreate. |
| `FaultRingSlotsOffset` | `ulong` | Byte offset inside a fault channel ring VMO where the first 48-byte FaultRecord slot begins. |
| `FaultRingSlotStride` | `ulong` | Stride in bytes of each FaultRecord slot inside a fault channel ring VMO. |
| `FrozenSnapshotSlotsOffset` | `ulong` | Byte offset inside a 4 KB fault channel ring VMO where 16 frozen register snapshots begin. |
| `FrozenSnapshotSlotStride` | `ulong` | Stride in bytes of each [`FrozenTaskSnapshot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-FrozenTaskSnapshot) slot inside a 4 KB fault channel ring VMO. |

[GetEndpointPtr](#getendpointptr) / [GetPeerEndpointId](#getpeerendpointid) / [Reset](#reset) / [CreateChannel](#createchannel) / [CreateChannelLocked](#createchannellocked) / [CreateCrossTaskChannel](#createcrosstaskchannel) / [Signal](#signal) / [Signal (2)](#signal-2) / [TryFastRingSignalLocked](#tryfastringsignallocked) / [PollSingleChannelLocked](#pollsinglechannellocked) / [TransferHandle](#transferhandle) / [ReceiveTransferredHandleLocked](#receivetransferredhandlelocked) / [IsWaitSlotActiveOnEndpoint](#iswaitslotactiveonendpoint) / [FindActiveWaitSlotForTask](#findactivewaitslotfortask) / [IsWaitSlotActiveForThread](#iswaitslotactiveforthread) / [SendLinearHandleMoveLocked](#sendlinearhandlemovelocked) / [TryFastSendLinearHandleMoveLocked](#tryfastsendlinearhandlemovelocked) / [TrySatisfySingleWaitImmediate](#trysatisfysinglewaitimmediate) / [BeginWait](#beginwait) / [WakeSatisfiedWaitersLocked](#wakesatisfiedwaiterslocked) / [WakeSatisfiedWaitersLocked (2)](#wakesatisfiedwaiterslocked-2) / [PeekEarliestTimedDeadline](#peekearliesttimeddeadline) / [WakeExpiredWaitersAndGetEarliestDeadline](#wakeexpiredwaitersandgetearliestdeadline) / [HasDirectWaiterOnIrqLocked](#hasdirectwaiteronirqlocked) / [NotifyThreadExited](#notifythreadexited) / [CancelThreadWaitLocked](#cancelthreadwaitlocked) / [GetFaultSnapshotBaseOffset](#getfaultsnapshotbaseoffset) / [GetRequiredFaultRingBytes](#getrequiredfaultringbytes) / [ValidateFaultEndpointLocked](#validatefaultendpointlocked) / [ValidateBootstrapEndpointLocked](#validatebootstrapendpointlocked) / [CommitBootstrapEndpointMoveLocked](#commitbootstrapendpointmovelocked) / [PostFaultRecord](#postfaultrecord) / [PostFaultRecord (2)](#postfaultrecord-2) / [PostFaultRecord (3)](#postfaultrecord-3) / [TryGetEndpointIdLocked](#trygetendpointidlocked) / [OnEndpointHandleClosedLocked](#onendpointhandleclosedlocked) / [OnEndpointHandleClosedLocked (2)](#onendpointhandleclosedlocked-2) / [IsEndpointHeldByLocked](#isendpointheldbylocked) / [AuditEndpointsLocked](#auditendpointslocked)

### GetEndpointPtr

```csharp
internal static ChannelEndpoint* GetEndpointPtr(uint endpointId)
```

Returns a pointer to the endpoint descriptor for one-based `endpointId`.

| Parameter | Description |
| --- | --- |
| `endpointId` | One-based endpoint identifier (1 to [`ChannelStore.MaxEndpoints`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-ChannelStore)). |

**Returns** Pointer to the [`ChannelEndpoint`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-ChannelEndpoint) slot.

### GetPeerEndpointId

```csharp
internal static uint GetPeerEndpointId(uint endpointId)
```

Returns the one-based peer endpoint identifier opposite `endpointId`.

| Parameter | Description |
| --- | --- |
| `endpointId` | One-based endpoint identifier. |

**Returns** One-based peer endpoint identifier.

### Reset

```csharp
internal static void Reset()
```

Zeroes all channel endpoint and thread wait-slot tables.

### CreateChannel

```csharp
internal static KernelStatus CreateChannel(
    TaskControlBlock* caller,
    ulong ringVmoHandle,
    uint capacityPow2,
    out ulong endpointA,
    out ulong endpointB
)
```

Creates a bidirectional IPC channel bound to `ringVmoHandle` and returns both endpoints (Call 4).

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking ChannelCreate. |
| `ringVmoHandle` | Capability handle to a shared VMO with Read, Write, and Map rights. |
| `capacityPow2` | Power-of-two ring slot capacity in \[4, 65536\]. |
| `endpointA` | Receives the packed capability handle for endpoint A. |
| `endpointB` | Receives the packed capability handle for endpoint B. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### CreateChannelLocked

```csharp
internal static KernelStatus CreateChannelLocked(
    TaskControlBlock* caller,
    ulong ringVmoHandle,
    uint capacityPow2,
    out ulong endpointA,
    out ulong endpointB
)
```

Creates a bidirectional IPC channel bound to `ringVmoHandle` while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking ChannelCreate. |
| `ringVmoHandle` | Capability handle to a shared VMO with Read, Write, and Map rights. |
| `capacityPow2` | Power-of-two ring slot capacity in \[4, 65536\]. |
| `endpointA` | Receives the packed capability handle for endpoint A. |
| `endpointB` | Receives the packed capability handle for endpoint B. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### CreateCrossTaskChannel

```csharp
internal static KernelStatus CreateCrossTaskChannel(
    TaskControlBlock* taskA,
    TaskControlBlock* taskB,
    ulong ringVmoHandleInA,
    uint capacityPow2,
    out ulong endpointA,
    out ulong endpointB
)
```

Creates a bidirectional IPC channel with endpoint A placed in `taskA` and endpoint B in `taskB`.

| Parameter | Description |
| --- | --- |
| `taskA` | First task owning `ringVmoHandleInA` and receiving endpoint A. |
| `taskB` | Second task receiving endpoint B. |
| `ringVmoHandleInA` | Ring VMO capability handle in `taskA`. |
| `capacityPow2` | Power-of-two ring slot capacity in \[4, 65536\]. |
| `endpointA` | Receives endpoint A capability handle in `taskA`. |
| `endpointB` | Receives endpoint B capability handle in `taskB`. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### Signal

```csharp
internal static KernelStatus Signal(
    TaskControlBlock* caller,
    ulong endpointHandle,
    ulong nowTsc
)
```

Signals the peer endpoint of `endpointHandle` and wakes matching blocked waiters (Call 5).

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking RingSignal. |
| `endpointHandle` | Capability handle to the sender's channel endpoint. |
| `nowTsc` | Current monotonic TSC reading. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### Signal (2)

```csharp
internal static KernelStatus Signal(
    TaskControlBlock* caller,
    ulong endpointHandle,
    ulong nowTsc,
    out uint handoffThreadId,
    out uint handoffThreadGen
)
```

Signals the peer endpoint of `endpointHandle`, wakes matching blocked waiters, and reports any sole woken peer eligible for bounded direct handoff (Call 5).

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking RingSignal. |
| `endpointHandle` | Capability handle to the sender's channel endpoint. |
| `nowTsc` | Current monotonic TSC reading. |
| `handoffThreadId` | Receives the one-based thread identifier of the sole woken peer, or 0 when zero or multiple waiters woke. |
| `handoffThreadGen` | Receives the object generation of `handoffThreadId`, or 0. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### TryFastRingSignalLocked

```csharp
internal static bool TryFastRingSignalLocked(
    TaskControlBlock* caller,
    ulong endpointHandle,
    out KernelStatus status
)
```

Signals the peer endpoint without waking waiters when zero threads are blocked on that peer endpoint, returning false only if the peer has active waiters while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking RingSignal. |
| `endpointHandle` | Sender channel endpoint handle. |
| `status` | Receives the resulting [`KernelStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) when returning true. |

**Returns** True when handled completely without waiter wakeups, or false when peer waiters require full dispatch.

### PollSingleChannelLocked

```csharp
internal static KernelStatus PollSingleChannelLocked(
    TaskControlBlock* caller,
    ulong endpointHandle
)
```

Evaluates a non-blocking single-channel poll while holding TaskLock without blocking or waking threads.

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking WaitSetWait poll. |
| `endpointHandle` | Inline channel endpoint capability handle. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) when signaled or inbox non-empty, [`KernelStatus.PeerClosed`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus), [`KernelStatus.TimedOut`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus), or an error code.

### TransferHandle

```csharp
internal static KernelStatus TransferHandle(
    TaskControlBlock* caller,
    ulong endpointHandle,
    ulong handleToMove,
    ulong nowTsc,
    out ulong outToken
)
```

Executes an atomic linear capability move (when `handleToMove` is non-zero) or dequeues a received handle (when zero) (Call 6).

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking HandleTransfer. |
| `endpointHandle` | Channel endpoint used for send or receive. |
| `handleToMove` | Capability handle to move linearly to the peer task, or 0 to dequeue the next received handle. |
| `nowTsc` | Current monotonic TSC value. |
| `outToken` | Receives the destination slot index on send, or the packed 64-bit capability handle on receive. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### ReceiveTransferredHandleLocked

```csharp
internal static KernelStatus ReceiveTransferredHandleLocked(
    TaskControlBlock* caller,
    ulong endpointHandle,
    out ulong outHandle
)
```

Dequeues the oldest transferred capability handle from `endpointHandle` while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `caller` | Receiving task. |
| `endpointHandle` | Receiver's channel endpoint handle. |
| `outHandle` | Receives the packed 64-bit handle already populated in `caller`, or 0 on error or revocation. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus), [`KernelStatus.Revoked`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) if the head entry was revoked before receipt, [`KernelStatus.TimedOut`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) when empty with live peer, [`KernelStatus.PeerClosed`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) when empty with closed peer, or an error code.

### IsWaitSlotActiveOnEndpoint

```csharp
internal static bool IsWaitSlotActiveOnEndpoint(uint threadId, uint endpointId)
```

Reports whether `threadId` currently holds an active single-channel wait registration on `endpointId`.

| Parameter | Description |
| --- | --- |
| `threadId` | One-based thread identifier. |
| `endpointId` | Expected one-based channel endpoint identifier. |

**Returns** True when the thread is actively registered in WaitSetWait on `endpointId`.

### FindActiveWaitSlotForTask

```csharp
internal static bool FindActiveWaitSlotForTask(
    uint ownerTaskId,
    uint expectedHandleCount,
    WaitMode expectedMode,
    out uint waiterThreadId
)
```

Locates an active wait registration owned by `ownerTaskId` matching `expectedHandleCount` and `expectedMode`.

| Parameter | Description |
| --- | --- |
| `ownerTaskId` | One-based task identifier owning the blocked thread. |
| `expectedHandleCount` | Expected number of wait handles registered in the wait slot. |
| `expectedMode` | Expected [`WaitMode`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-WaitMode). |
| `waiterThreadId` | Receives the one-based identifier of the matching blocked thread, or 0. |

**Returns** True when a matching active wait registration exists.

### IsWaitSlotActiveForThread

```csharp
internal static bool IsWaitSlotActiveForThread(uint threadId)
```

Reports whether `threadId` currently holds any active [`WaitSlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-WaitSlot) registration.

| Parameter | Description |
| --- | --- |
| `threadId` | One-based thread identifier. |

**Returns** True when the thread is actively registered in a blocking WaitSetWait.

### SendLinearHandleMoveLocked

```csharp
internal static KernelStatus SendLinearHandleMoveLocked(
    TaskControlBlock* caller,
    ulong endpointHandle,
    ulong handleToMove,
    ulong nowTsc,
    out ulong outSlotToken
)
```

Atomically moves `handleToMove` from `caller` into the peer endpoint's owning task while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `caller` | Sending task. |
| `endpointHandle` | Sender's channel endpoint handle. |
| `handleToMove` | Capability handle to move linearly. |
| `nowTsc` | Current monotonic TSC value. |
| `outSlotToken` | Receives the receiver capability slot index populated by the atomic move. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### TryFastSendLinearHandleMoveLocked

```csharp
internal static bool TryFastSendLinearHandleMoveLocked(
    TaskControlBlock* caller,
    ulong endpointHandle,
    ulong handleToMove,
    out KernelStatus status,
    out ulong outSlotToken
)
```

Executes Call 6 linear handle transfer on the fast path while holding TaskLock, deferring to full dispatch only when peer or moved-object waiters require wakeup.

| Parameter | Description |
| --- | --- |
| `caller` | Sending task. |
| `endpointHandle` | Sender's channel endpoint handle. |
| `handleToMove` | Capability handle to move linearly. |
| `status` | Receives the resulting [`KernelStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) when returning true. |
| `outSlotToken` | Receives the receiver capability slot index on success. |

**Returns** True when handled completely without waiter wakeups, or false when full dispatch is required.

### TrySatisfySingleWaitImmediate

```csharp
internal static bool TrySatisfySingleWaitImmediate(
    TaskControlBlock* caller,
    ulong waitVmoHandle,
    ulong inlineHandle,
    uint count,
    WaitMode mode,
    out KernelStatus immediateStatus
)
```

Checks whether a single-channel blocking wait is already satisfied under TaskLock so the caller can skip saving extended register state.

| Parameter | Description |
| --- | --- |
| `caller` | Calling Ring-3 task. |
| `waitVmoHandle` | Wait array VMO handle (must be 0 for inline single-channel fast check). |
| `inlineHandle` | Inline channel endpoint handle. |
| `count` | Handle count (must be 1 for fast check). |
| `mode` | Wait mode (must be [`WaitMode.WaitAny`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-WaitMode)). |
| `immediateStatus` | Receives the immediate [`KernelStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) when returning true. |

**Returns** True when the wait completed immediately without blocking, or false when the caller must save state and call [`ChannelStore.BeginWait`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-ChannelStore#beginwait).

### BeginWait

```csharp
internal static void BeginWait(
    TaskControlBlock* caller,
    uint callerThreadId,
    uint callerCpuId,
    ulong waitVmoHandle,
    ulong offsetOrInlineHandle,
    uint count,
    WaitMode mode,
    ulong timeoutTscDelta,
    ulong nowTsc,
    out KernelStatus immediateStatus,
    out ulong signaledIndex,
    out bool shouldBlock
)
```

Evaluates WaitSetWait immediately or registers `callerThreadId` as blocked (Call 9).

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking WaitSetWait. |
| `callerThreadId` | One-based thread identifier of the caller. |
| `callerCpuId` | Logical processor identifier currently executing the caller. |
| `waitVmoHandle` | VMO handle holding an array of 64-bit wait handles, or 0 for inline single-handle / timer sleep mode. |
| `offsetOrInlineHandle` | Byte offset inside `waitVmoHandle`, or the single capability handle when `waitVmoHandle` is 0 and `count` is 1. |
| `count` | Number of handles to wait on (0 to 16). |
| `mode` | WaitAny or WaitAll evaluation policy. |
| `timeoutTscDelta` | 0 for non-blocking poll, [`TicklessPolicy.NoDeadline`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sched-TicklessPolicy) for infinite wait, or relative TSC tick delta. |
| `nowTsc` | Current monotonic TSC value. |
| `immediateStatus` | Receives the result status when `shouldBlock` is false. |
| `signaledIndex` | Receives the satisfied handle index when `shouldBlock` is false. |
| `shouldBlock` | Receives true when the caller thread must transition to Blocked state. |

### WakeSatisfiedWaitersLocked

```csharp
internal static ulong WakeSatisfiedWaitersLocked(ulong nowTsc)
```

Scans only active blocked waiters via bitmask TZCNT while holding TaskLock, waking any whose predicate or deadline is now satisfied.

| Parameter | Description |
| --- | --- |
| `nowTsc` | Current monotonic TSC value. |

**Returns** Earliest remaining active deadline across all still-blocked waiters, or [`TicklessPolicy.NoDeadline`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sched-TicklessPolicy).

### WakeSatisfiedWaitersLocked (2)

```csharp
internal static ulong WakeSatisfiedWaitersLocked(
    ulong nowTsc,
    out uint wokenCount,
    out uint lastWokenThreadId,
    out uint lastWokenGen
)
```

Scans active blocked waiters while holding TaskLock, waking satisfied or timed-out entries and reporting non-timeout wakeup counts.

| Parameter | Description |
| --- | --- |
| `nowTsc` | Current monotonic TSC value. |
| `wokenCount` | Receives the count of waiters woken by satisfied predicates with [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus). |
| `lastWokenThreadId` | Receives the one-based thread identifier of the most recently woken satisfied waiter, or 0. |
| `lastWokenGen` | Receives the object generation of `lastWokenThreadId`, or 0. |

**Returns** Earliest remaining active deadline across all still-blocked waiters, or [`TicklessPolicy.NoDeadline`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sched-TicklessPolicy).

### PeekEarliestTimedDeadline

```csharp
internal static ulong PeekEarliestTimedDeadline()
```

Returns the lock-free cached earliest active timed-wait deadline without acquiring TaskLock.

**Returns** Earliest active timed-wait deadline, or [`TicklessPolicy.NoDeadline`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sched-TicklessPolicy) if none are armed.

### WakeExpiredWaitersAndGetEarliestDeadline

```csharp
internal static ulong WakeExpiredWaitersAndGetEarliestDeadline(ulong nowTsc)
```

Wakes any expired timed waiters and returns the earliest remaining wait deadline using an O(1) lock-free cached-deadline fast path.

| Parameter | Description |
| --- | --- |
| `nowTsc` | Current monotonic TSC value. |

**Returns** Earliest active wait deadline, or [`TicklessPolicy.NoDeadline`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sched-TicklessPolicy) if none are armed.

### HasDirectWaiterOnIrqLocked

```csharp
internal static bool HasDirectWaiterOnIrqLocked(uint irqEventId)
```

Reports whether any active WaitSlot directly monitors IRQ event `irqEventId` while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `irqEventId` | One-based IRQ event identifier. |

**Returns** True when at least one blocked thread holds a direct WaitSlot entry for `irqEventId`.

### NotifyThreadExited

```csharp
internal static void NotifyThreadExited(uint threadId, ulong nowTsc)
```

Notifies all blocked waiters that `threadId` has exited or frozen.

| Parameter | Description |
| --- | --- |
| `threadId` | One-based identifier of the thread that terminated. |
| `nowTsc` | Current monotonic TSC value. |

### CancelThreadWaitLocked

```csharp
internal static void CancelThreadWaitLocked(uint threadId)
```

Clears any active WaitSetWait registration owned by `threadId` while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `threadId` | One-based thread identifier. |

### GetFaultSnapshotBaseOffset

```csharp
internal static ulong GetFaultSnapshotBaseOffset(uint capacityPow2)
```

Computes the 64-byte-aligned byte offset where [`FrozenTaskSnapshot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-FrozenTaskSnapshot) slots begin for a fault ring of `capacityPow2` records.

| Parameter | Description |
| --- | --- |
| `capacityPow2` | Power-of-two fault record slot count. |

**Returns** Non-overlapping byte offset for snapshot slot 0.

### GetRequiredFaultRingBytes

```csharp
internal static ulong GetRequiredFaultRingBytes(uint capacityPow2)
```

Computes the minimum backing VMO byte length required for a fault channel with `capacityPow2` slots.

| Parameter | Description |
| --- | --- |
| `capacityPow2` | Power-of-two fault record slot count. |

**Returns** Minimum required VMO byte size guaranteeing zero overlap between fault records and frozen snapshots.

### ValidateFaultEndpointLocked

```csharp
internal static KernelStatus ValidateFaultEndpointLocked(
    TaskControlBlock* caller,
    ulong endpointHandle,
    out uint endpointId,
    out uint endpointGen
)
```

Validates a supervisor fault channel endpoint handle and its backing VMO capacity while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `caller` | Parent task invoking TaskCreate. |
| `endpointHandle` | Channel capability handle to bind as fault destination. |
| `endpointId` | Receives the validated one-based endpoint identifier. |
| `endpointGen` | Receives the endpoint generation binding the destination to this endpoint lifetime. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### ValidateBootstrapEndpointLocked

```csharp
internal static KernelStatus ValidateBootstrapEndpointLocked(
    TaskControlBlock* caller,
    ulong bootstrapHandle,
    uint forbiddenFaultEpId,
    out uint outSlotIndex,
    out uint outEndpointId
)
```

Validates a channel endpoint handle in `caller` for atomic first-capability handoff during TaskCreate while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `caller` | Parent task invoking TaskCreate with [`TaskFlags.BootstrapChannel`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-TaskFlags). |
| `bootstrapHandle` | Channel endpoint handle to move into child slot 0. |
| `forbiddenFaultEpId` | Optional fault endpoint identifier that must not alias the moved bootstrap endpoint. |
| `outSlotIndex` | Receives the validated slot index inside `caller`. |
| `outEndpointId` | Receives the validated one-based endpoint identifier. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) when transferable, or an explicit negative error code.

### CommitBootstrapEndpointMoveLocked

```csharp
internal static void CommitBootstrapEndpointMoveLocked(
    TaskControlBlock* parent,
    uint parentSlotIndex,
    uint endpointId,
    TaskControlBlock* child,
    out ulong outChildHandle
)
```

Atomically moves a pre-validated channel endpoint from `parent` into slot 0 of `child` while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `parent` | Parent task relinquishing the endpoint. |
| `parentSlotIndex` | Validated capability slot index in `parent`. |
| `endpointId` | Validated one-based endpoint identifier. |
| `child` | Newly created child task with empty handle slots. |
| `outChildHandle` | Receives the child-local packed 64-bit capability handle installed at slot 0. |

### PostFaultRecord

```csharp
internal static bool PostFaultRecord(
    uint faultEndpointId,
    in FaultRecord fault,
    ulong nowTsc
)
```

Writes a 40-byte [`FaultRecord`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-FaultRecord) into a supervisor fault channel ring VMO and wakes the waiting supervisor.

| Parameter | Description |
| --- | --- |
| `faultEndpointId` | One-based channel endpoint identifier held by the supervisor task. |
| `fault` | Captured Ring-3 fault metadata. |
| `nowTsc` | Current monotonic TSC value. |

**Returns** True if the record was written and the supervisor endpoint signaled.

### PostFaultRecord (2)

```csharp
internal static bool PostFaultRecord(
    uint faultEndpointId,
    in FaultRecord fault,
    FrozenRegisterState* frozenFrame,
    uint faultingThreadId,
    uint frozenThreadCount,
    ulong nowTsc
)
```

Writes a [`FaultRecord`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-FaultRecord) and optional [`FrozenTaskSnapshot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-FrozenTaskSnapshot) into a supervisor fault ring VMO and wakes waiters.

| Parameter | Description |
| --- | --- |
| `faultEndpointId` | One-based channel endpoint identifier held by the supervisor task. |
| `fault` | Captured Ring-3 fault metadata. |
| `frozenFrame` | Optional faulting [`FrozenRegisterState`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-FrozenRegisterState) written when [`FaultRecord.FrozenStateHandle`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-FaultRecord) is non-zero. |
| `faultingThreadId` | One-based faulting thread identifier when frozen, or 0. |
| `frozenThreadCount` | Total synchronously halted thread count when frozen, or 0. |
| `nowTsc` | Current monotonic TSC value. |

**Returns** True if the record was written and the supervisor endpoint signaled.

### PostFaultRecord (3)

```csharp
internal static bool PostFaultRecord(
    uint faultEndpointId,
    uint expectedEndpointGen,
    in FaultRecord fault,
    FrozenRegisterState* frozenFrame,
    uint faultingThreadId,
    uint frozenThreadCount,
    ulong nowTsc
)
```

Writes a [`FaultRecord`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-FaultRecord) and optional [`FrozenTaskSnapshot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-FrozenTaskSnapshot) with endpoint generation binding and overflow tracking.

| Parameter | Description |
| --- | --- |
| `faultEndpointId` | One-based channel endpoint identifier held by the supervisor task. |
| `expectedEndpointGen` | Expected endpoint generation captured at TaskCreate, or 0 to match any live generation. |
| `fault` | Captured Ring-3 fault metadata. |
| `frozenFrame` | Optional faulting [`FrozenRegisterState`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-FrozenRegisterState), or null for asynchronous IOMMU DMA freezes. |
| `faultingThreadId` | One-based faulting thread identifier when CPU-frozen, or 0 for DMA freezes. |
| `frozenThreadCount` | Total synchronously halted thread count when frozen, or 0. |
| `nowTsc` | Current monotonic TSC value. |

**Returns** True if the record was written and the supervisor endpoint signaled.

### TryGetEndpointIdLocked

```csharp
internal static bool TryGetEndpointIdLocked(
    TaskControlBlock* task,
    ulong endpointHandle,
    out uint endpointId
)
```

Resolves the one-based endpoint identifier behind a channel handle while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `task` | Task owning the handle. |
| `endpointHandle` | Packed 64-bit channel handle. |
| `endpointId` | Receives the one-based endpoint identifier on success. |

**Returns** True when the handle resolves to a live endpoint.

### OnEndpointHandleClosedLocked

```csharp
internal static bool OnEndpointHandleClosedLocked(uint endpointId, ulong nowTsc)
```

Marks an endpoint closed, revokes any undelivered queued handles in its holder, and bumps endpoint generation while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `endpointId` | One-based endpoint identifier being closed. |
| `nowTsc` | Current monotonic TSC value. |

**Returns** True when all hardware IOMMU teardowns triggered by inbox cleanup succeeded, or false on timeout.

### OnEndpointHandleClosedLocked (2)

```csharp
internal static bool OnEndpointHandleClosedLocked(
    uint endpointId,
    ulong nowTsc,
    TaskControlBlock* closeOwnerTask,
    uint* orphanRegIndices,
    ref int orphanRegCount,
    int maxOrphans
)
```

Iteratively closes an endpoint and any nested unread channel endpoints while registering all reachable unread managed Task closes.

| Parameter | Description |
| --- | --- |
| `endpointId` | One-based root endpoint identifier being closed. |
| `nowTsc` | Current monotonic TSC value. |
| `closeOwnerTask` | Optional supervisor task taking ownership of queued child task closes. |
| `orphanRegIndices` | Optional buffer receiving close registration indices for unread managed child tasks. |
| `orphanRegCount` | Running count of registered unread child tasks. |
| `maxOrphans` | Capacity of `orphanRegIndices`. |

**Returns** True when all hardware IOMMU teardowns triggered by inbox cleanup succeeded, or false on timeout.

### IsEndpointHeldByLocked

```csharp
internal static bool IsEndpointHeldByLocked(
    uint endpointId,
    uint taskId,
    uint slotIndex
)
```

Verifies that an active endpoint is held by the exact task and capability slot recorded in [`TaskControlBlock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskControlBlock).

| Parameter | Description |
| --- | --- |
| `endpointId` | One-based endpoint identifier. |
| `taskId` | Expected holding task identifier. |
| `slotIndex` | Expected holding handle slot index. |

**Returns** True when the endpoint is live and back-references the exact slot.

### AuditEndpointsLocked

```csharp
internal static ulong AuditEndpointsLocked()
```

Audits every active channel endpoint against task handle tables and VMO liveness while holding TaskLock and VmoLock.

**Returns** Count of endpoint or cross-reference integrity violations detected.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_activeWaiterMaskWords` | `int` | Number of 64-bit words in the dynamic active waiter bitmask ([`ChannelStore.MaxWaiters`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-ChannelStore) / 64). |
| `_activeWaiterCount` | `uint` | Count of currently active blocked wait slots enabling lock-free idle fast-path skipping. |
| `_earliestTimedDeadlineTsc` | `ulong` | Cached earliest absolute TSC deadline across all active timed waiters, or [`TicklessPolicy.NoDeadline`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sched-TicklessPolicy). |
| `_nextFreeChannelPair` | `uint` | Roving cursor locating the next free bidirectional channel pair slot under TaskLock. |
| `_activeWaiterMaskPhys` | `ulong` | Physical base address of the permanently carved active waiter bitmask words. |
| `_endpointsPhys` | `ulong` | Physical base address of the permanently carved [`ChannelEndpoint`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-ChannelEndpoint) array. |
| `_waitersPhys` | `ulong` | Physical base address of the permanently carved [`WaitSlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-WaitSlot) array. |
| `_allocatedEpoch` | `ulong` | PhysicalAllocator initialization epoch for which dynamic IPC tables were carved. |

[EnsureInitialized](#ensureinitialized) / [GetWaitSlotPtr](#getwaitslotptr) / [GetWaiterMaskWords](#getwaitermaskwords) / [DeactivateWaitSlotLocked](#deactivatewaitslotlocked) / [AllocateChannelPairLocked](#allocatechannelpairlocked) / [SignalLocked](#signallocked) / [TryPeekTransferPeerTaskIdLocked](#trypeektransferpeertaskidlocked) / [CancelTaskObjectWaitsLocked](#canceltaskobjectwaitslocked) / [SendLinearHandleMoveCoreLocked](#sendlinearhandlemovecorelocked) / [TryEvaluateWaitSetLocked](#tryevaluatewaitsetlocked)

### EnsureInitialized

```csharp
private static void EnsureInitialized()
```

Ensures boot-proportional channel endpoint, wait-slot, and waiter-mask tables are carved for the current [`PhysicalAllocator.InitEpoch`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator).

### GetWaitSlotPtr

```csharp
private static WaitSlot* GetWaitSlotPtr(uint threadId)
```

Returns a pointer to the wait registration slot for one-based `threadId`.

| Parameter | Description |
| --- | --- |
| `threadId` | One-based thread identifier (1 to [`ChannelStore.MaxWaiters`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-ChannelStore)). |

**Returns** Pointer to the [`WaitSlot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-WaitSlot) entry.

### GetWaiterMaskWords

```csharp
private static ulong* GetWaiterMaskWords()
```

Returns a pointer to the dynamic active waiter bitmask words.

**Returns** Pointer to [`ChannelStore._activeWaiterMaskWords`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-ChannelStore) 64-bit words.

### DeactivateWaitSlotLocked

```csharp
private static void DeactivateWaitSlotLocked(WaitSlot* ws)
```

Deactivates `ws` if currently active, decrements watched endpoint waiter counts, and updates active bitmask and count.

| Parameter | Description |
| --- | --- |
| `ws` | Wait slot pointer to deactivate. |

### AllocateChannelPairLocked

```csharp
private static KernelStatus AllocateChannelPairLocked(
    TaskControlBlock* taskA,
    TaskControlBlock* taskB,
    uint vmoId,
    uint capacityPow2,
    out ulong endpointA,
    out ulong endpointB
)
```

Allocates one channel pair bound to `vmoId` and inserts handles into `taskA` and `taskB`.

| Parameter | Description |
| --- | --- |
| `taskA` | Task receiving endpoint A. |
| `taskB` | Task receiving endpoint B. |
| `vmoId` | Validated active ring VMO identifier. |
| `capacityPow2` | Validated power-of-two ring capacity. |
| `endpointA` | Receives endpoint A handle. |
| `endpointB` | Receives endpoint B handle. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or [`KernelStatus.OutOfMemory`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus).

### SignalLocked

```csharp
private static KernelStatus SignalLocked(
    TaskControlBlock* caller,
    ulong endpointHandle,
    ulong nowTsc,
    out uint handoffThreadId,
    out uint handoffThreadGen
)
```

Sets the peer doorbell flag, wakes satisfied waiters, and reports any sole woken peer while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking RingSignal. |
| `endpointHandle` | Sender channel endpoint handle. |
| `nowTsc` | Current monotonic TSC value. |
| `handoffThreadId` | Receives the sole woken peer thread identifier, or 0. |
| `handoffThreadGen` | Receives the sole woken peer object generation, or 0. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### TryPeekTransferPeerTaskIdLocked

```csharp
private static bool TryPeekTransferPeerTaskIdLocked(
    TaskControlBlock* caller,
    ulong endpointHandle,
    out uint peerTaskId
)
```

Inspects `endpointHandle` while holding TaskLock to identify the peer endpoint's owning task for canonical shard ordering.

| Parameter | Description |
| --- | --- |
| `caller` | Sending task. |
| `endpointHandle` | Sender's channel endpoint handle. |
| `peerTaskId` | Receives the peer task identifier when the channel and peer endpoint are live. |

**Returns** True when a live peer task identifier was resolved.

### CancelTaskObjectWaitsLocked

```csharp
private static void CancelTaskObjectWaitsLocked(
    uint ownerTaskId,
    ObjectKind kind,
    uint movedObjectId
)
```

Wakes any blocked thread in `ownerTaskId` waiting on a transferred channel or IRQ event with [`KernelStatus.InvalidHandle`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus).

| Parameter | Description |
| --- | --- |
| `ownerTaskId` | Task that just transferred ownership of the object away. |
| `kind` | Transferred object kind (Channel or IrqEvent). |
| `movedObjectId` | One-based object identifier transferred away. |

### SendLinearHandleMoveCoreLocked

```csharp
private static KernelStatus SendLinearHandleMoveCoreLocked(
    TaskControlBlock* caller,
    ulong endpointHandle,
    ulong handleToMove,
    ulong nowTsc,
    bool fastNoWake,
    out ulong outSlotToken,
    out bool deferredToSlow
)
```

Core implementation of Call 6 linear handle transfer shared between fast-path and slow-path dispatch while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `caller` | Sending task. |
| `endpointHandle` | Sender's channel endpoint handle. |
| `handleToMove` | Capability handle to move linearly. |
| `nowTsc` | Current monotonic TSC value. |
| `fastNoWake` | True to defer before mutation when waiters must be woken or cancelled. |
| `outSlotToken` | Receives the receiver capability slot index populated by the atomic move. |
| `deferredToSlow` | Receives true when `fastNoWake` deferred to slow-path dispatch without mutating state. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### TryEvaluateWaitSetLocked

```csharp
private static bool TryEvaluateWaitSetLocked(
    byte* kinds,
    uint* objIds,
    uint* targetGens,
    uint count,
    WaitMode mode,
    out KernelStatus status,
    out ulong signaledIndex
)
```

Evaluates whether a wait set is immediately satisfied or peer-closed and consumes channel signals on satisfaction.

| Parameter | Description |
| --- | --- |
| `kinds` | Array of resolved object kinds. |
| `objIds` | Array of resolved kernel object identifiers. |
| `targetGens` | Array of expected object generation counters. |
| `count` | Number of wait objects (1 to 16). |
| `mode` | WaitAny or WaitAll policy. |
| `status` | Receives Ok or PeerClosed when returning true. |
| `signaledIndex` | Receives the satisfied or closed handle index when returning true. |

**Returns** True when the wait set can complete immediately without blocking.
