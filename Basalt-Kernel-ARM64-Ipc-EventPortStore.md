[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Ipc.EventPortStore`

**Declared access** `internal`

Implements O(1) Event Port multiplexing over standard Channel endpoints and ring VMOs via frozen Call 9.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `RingHeaderBytes` | `ulong` | Byte offset inside an Event Port ring VMO where packet slot 0 begins. |
| `PacketStride` | `ulong` | Byte stride of one [`EventPortPacket`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-EventPortPacket) slot inside an Event Port ring VMO. |
| `MaxPortBindings` | `int` | Maximum number of live port bindings carved for the active boot epoch. |

[GetRequiredRingBytes](#getrequiredringbytes) / [Reset](#reset) / [HasEndpointBindings](#hasendpointbindings) / [HasPortBindings](#hasportbindings) / [HasIrqBindings](#hasirqbindings) / [DispatchPortControl](#dispatchportcontrol) / [NotifyEndpointEventLocked](#notifyendpointeventlocked) / [NotifyEndpointEventVmoHeldLocked](#notifyendpointeventvmoheldlocked) / [NotifyIrqEventLocked](#notifyirqeventlocked) / [NotifyThreadExitedLocked](#notifythreadexitedlocked) / [NotifyThreadExitedVmoHeldLocked](#notifythreadexitedvmoheldlocked) / [OnEndpointClosedVmoHeldLocked](#onendpointclosedvmoheldlocked) / [OnEndpointTransferredLocked](#onendpointtransferredlocked) / [OnIrqEventClosedLocked](#onirqeventclosedlocked) / [OnIrqEventTransferredLocked](#onirqeventtransferredlocked) / [OnThreadHandleClosedForTaskLocked](#onthreadhandleclosedfortasklocked) / [AuditBindingsLocked](#auditbindingslocked)

### GetRequiredRingBytes

```csharp
internal static ulong GetRequiredRingBytes(uint capacityPow2)
```

Computes the minimum backing VMO byte length required for an Event Port ring of `capacityPow2` packets.

| Parameter | Description |
| --- | --- |
| `capacityPow2` | Power-of-two packet slot count in \[4, 65536\]. |

**Returns** Required VMO byte length, or 0xFFFFFFFFFFFFFFFF on invalid capacity.

### Reset

```csharp
internal static void Reset()
```

Zeroes all binding pools and intrusive head lists and rebuilds the O(1) free stack.

### HasEndpointBindings

```csharp
internal static bool HasEndpointBindings(uint epId)
```

Reports whether any Event Port binding currently watches channel endpoint `epId`.

| Parameter | Description |
| --- | --- |
| `epId` | One-based channel endpoint identifier. |

**Returns** True when at least one active binding watches `epId`.

### HasPortBindings

```csharp
internal static bool HasPortBindings(uint epId)
```

Reports whether channel endpoint `epId` currently owns any Event Port bindings as a destination port.

| Parameter | Description |
| --- | --- |
| `epId` | One-based channel endpoint identifier. |

**Returns** True when at least one active binding targets `epId`.

### HasIrqBindings

```csharp
internal static bool HasIrqBindings(uint irqId)
```

Reports whether any Event Port binding currently watches IRQ event `irqId`.

| Parameter | Description |
| --- | --- |
| `irqId` | One-based IRQ event identifier. |

**Returns** True when at least one active binding watches `irqId`.

### DispatchPortControl

```csharp
internal static KernelStatus DispatchPortControl(
    TaskControlBlock* caller,
    ulong portEpHandle,
    ulong watchedHandle,
    ulong eventMaskArg,
    WaitMode mode,
    ulong userKey,
    ulong reservedArg5,
    ulong nowTsc
)
```

Handles Call 9 [`WaitMode.PortBind`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-WaitMode) and [`WaitMode.PortUnbind`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-WaitMode) control operations.

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking Call 9. |
| `portEpHandle` | Channel capability handle serving as the destination Event Port. |
| `watchedHandle` | Watched Channel, IrqEvent, or Thread handle (or 0 to unbind all on [`WaitMode.PortUnbind`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-WaitMode)). |
| `eventMaskArg` | Requested [`PortEvents`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-PortEvents) mask (0 selects kind defaults on bind, must be 0 on unbind). |
| `mode` | Control mode ([`WaitMode.PortBind`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-WaitMode) or [`WaitMode.PortUnbind`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-WaitMode)). |
| `userKey` | Caller correlation key emitted in packets (must be 0 on unbind). |
| `reservedArg5` | Reserved ABI word that must be 0. |
| `nowTsc` | Current monotonic TSC timestamp for immediate waiter wakeups. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### NotifyEndpointEventLocked

```csharp
internal static void NotifyEndpointEventLocked(
    uint epId,
    PortEvents events,
    bool clearSignalIfDelivered
)
```

Notifies every Event Port watching channel endpoint `epId` while holding TaskLock (acquiring VmoLock only if bindings exist).

| Parameter | Description |
| --- | --- |
| `epId` | One-based watched channel endpoint identifier. |
| `events` | Triggered event flags. |
| `clearSignalIfDelivered` | True to clear [`ChannelEndpoint.SignalPending`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-ChannelEndpoint) when delivered and no WaitSlot monitors `epId`. |

### NotifyEndpointEventVmoHeldLocked

```csharp
internal static bool NotifyEndpointEventVmoHeldLocked(
    uint epId,
    PortEvents events
)
```

Notifies every Event Port watching channel endpoint `epId` while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `epId` | One-based watched channel endpoint identifier. |
| `events` | Triggered event flags. |

**Returns** True when at least one notification packet or overflow update was delivered.

### NotifyIrqEventLocked

```csharp
internal static void NotifyIrqEventLocked(uint irqEventId, out bool delivered)
```

Notifies every Event Port watching IRQ event `irqEventId` while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `irqEventId` | One-based IRQ event identifier. |
| `delivered` | Receives true if at least one Event Port accepted the notification. |

### NotifyThreadExitedLocked

```csharp
internal static void NotifyThreadExitedLocked(uint threadId, uint threadGen)
```

Notifies and auto-unbinds Event Ports watching thread `threadId` while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `threadId` | One-based thread identifier. |
| `threadGen` | Exited or frozen thread generation, or 0 to match any generation. |

### NotifyThreadExitedVmoHeldLocked

```csharp
internal static void NotifyThreadExitedVmoHeldLocked(
    uint threadId,
    uint threadGen
)
```

Notifies and auto-unbinds Event Ports watching thread `threadId` while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `threadId` | One-based thread identifier. |
| `threadGen` | Exited or frozen thread generation, or 0 to match any generation. |

### OnEndpointClosedVmoHeldLocked

```csharp
internal static void OnEndpointClosedVmoHeldLocked(uint epId)
```

Unlinks port bindings owned by `epId`, notifies revoked watchers of `epId`, and notifies peer [`PortEvents.PeerClosed`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-PortEvents) watchers.

| Parameter | Description |
| --- | --- |
| `epId` | One-based channel endpoint identifier that just closed. |

### OnEndpointTransferredLocked

```csharp
internal static void OnEndpointTransferredLocked(uint ownerTaskId, uint epId)
```

Unlinks destination-port bindings on `epId` and notifies/unlinks watched bindings owned by `ownerTaskId` during linear handle transfer.

| Parameter | Description |
| --- | --- |
| `ownerTaskId` | Task transferring endpoint `epId` away. |
| `epId` | One-based channel endpoint identifier being moved. |

### OnIrqEventClosedLocked

```csharp
internal static void OnIrqEventClosedLocked(uint irqEventId)
```

Notifies [`PortEvents.PeerClosed`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-PortEvents) (when VmoLock can be acquired safely or is already held) and unlinks all bindings watching `irqEventId`.

| Parameter | Description |
| --- | --- |
| `irqEventId` | One-based IRQ event identifier being disabled. |

### OnIrqEventTransferredLocked

```csharp
internal static void OnIrqEventTransferredLocked(
    uint ownerTaskId,
    uint irqEventId
)
```

Notifies [`PortEvents.HandleMoved`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-PortEvents) and unlinks bindings owned by `ownerTaskId` watching transferred IRQ event `irqEventId`.

| Parameter | Description |
| --- | --- |
| `ownerTaskId` | Task transferring the IRQ event away. |
| `irqEventId` | One-based IRQ event identifier being moved. |

### OnThreadHandleClosedForTaskLocked

```csharp
internal static void OnThreadHandleClosedForTaskLocked(
    uint ownerTaskId,
    uint threadId,
    uint targetGen
)
```

Unlinks any binding created by `ownerTaskId` watching thread `threadId` when its handle closes.

| Parameter | Description |
| --- | --- |
| `ownerTaskId` | Task closing the thread handle. |
| `threadId` | One-based thread identifier. |
| `targetGen` | Expected thread object generation captured in the handle slot. |

### AuditBindingsLocked

```csharp
internal static ulong AuditBindingsLocked()
```

Audits intrusive Event Port list consistency, live owner tasks, and port endpoint generations while holding TaskLock.

**Returns** Count of integrity violations detected.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_bindingsPhys` | `ulong` | Physical base address of the permanently carved [`PortBinding`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-PortBinding) pool. |
| `_epObjHeadsPhys` | `ulong` | Physical base address of per-endpoint watched-object binding list heads. |
| `_epPortHeadsPhys` | `ulong` | Physical base address of per-endpoint destination-port binding list heads. |
| `_irqObjHeadsPhys` | `ulong` | Physical base address of per-IrqEvent watched-object binding list heads. |
| `_threadObjHeadsPhys` | `ulong` | Physical base address of per-Thread watched-object binding list heads. |
| `_endpointCap` | `int` | Allocated channel endpoint capacity mirrored by head arrays. |
| `_irqCap` | `int` | Allocated IRQ event capacity mirrored by [`EventPortStore._irqObjHeadsPhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-EventPortStore). |
| `_threadCap` | `int` | Allocated thread capacity mirrored by [`EventPortStore._threadObjHeadsPhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-EventPortStore). |
| `_freeHead` | `uint` | One-based head of the intrusive free [`PortBinding`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-PortBinding) stack, or 0 when exhausted. |
| `_activeBindingCount` | `uint` | Count of currently active [`PortBinding`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-PortBinding) entries for O(1) audits and checks. |
| `_allocatedEpoch` | `ulong` | PhysicalAllocator initialization epoch for which Event Port tables were carved. |

[EnsureInitialized](#ensureinitialized) / [GetBindingPtr](#getbindingptr) / [ZeroUintArray](#zerouintarray) / [TryGetObjectHeadPtr](#trygetobjectheadptr) / [TryGetPortHeadPtr](#trygetportheadptr) / [UnbindLocked](#unbindlocked) / [BindVmoHeldLocked](#bindvmoheldlocked) / [NotifyAndUnlinkIrqClosedVmoHeldLocked](#notifyandunlinkirqclosedvmoheldlocked) / [PushPacketVmoHeldLocked](#pushpacketvmoheldlocked) / [FindBindingLocked](#findbindinglocked) / [AllocAndLinkBindingLocked](#allocandlinkbindinglocked) / [UnlinkAllForPortLocked](#unlinkallforportlocked) / [UnlinkAndFreeBindingLocked](#unlinkandfreebindinglocked) / [AuditObjectHeadArrayLocked](#auditobjectheadarraylocked)

### EnsureInitialized

```csharp
private static void EnsureInitialized()
```

Ensures boot-proportional Event Port tables are carved for the current [`PhysicalAllocator.InitEpoch`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator).

### GetBindingPtr

```csharp
private static PortBinding* GetBindingPtr(uint bindingId)
```

Returns a pointer to the binding descriptor for one-based `bindingId`.

| Parameter | Description |
| --- | --- |
| `bindingId` | One-based binding identifier (1 to [`EventPortStore.MaxPortBindings`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-EventPortStore)). |

**Returns** Pointer to the [`PortBinding`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-PortBinding) entry.

### ZeroUintArray

```csharp
private static void ZeroUintArray(ulong phys, int count)
```

Zeroes a contiguous uint32 head array in permanent kernel memory.

| Parameter | Description |
| --- | --- |
| `phys` | Physical base address of the array. |
| `count` | Number of uint32 elements to clear. |

### TryGetObjectHeadPtr

```csharp
private static uint* TryGetObjectHeadPtr(ObjectKind kind, uint objectId)
```

Returns the pointer to the object-list head slot for a watched object, or null if out of range.

| Parameter | Description |
| --- | --- |
| `kind` | Watched kernel object kind. |
| `objectId` | One-based watched object identifier. |

**Returns** Pointer to the list head slot, or null when unsupported or out of bounds.

### TryGetPortHeadPtr

```csharp
private static uint* TryGetPortHeadPtr(uint portEpId)
```

Returns the pointer to the destination-port binding list head slot for `portEpId`.

| Parameter | Description |
| --- | --- |
| `portEpId` | One-based port channel endpoint identifier. |

**Returns** Pointer to the port head slot, or null if out of range.

### UnbindLocked

```csharp
private static KernelStatus UnbindLocked(
    TaskControlBlock* caller,
    uint portEpId,
    ulong watchedHandle
)
```

Unbinds one watched handle or every binding targeting `portEpId` while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `caller` | Task owning the port endpoint. |
| `portEpId` | One-based destination port endpoint identifier. |
| `watchedHandle` | Handle to unbind, or 0 to unbind all handles on `portEpId`. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) when completed (idempotent when unbound), or an explicit error code.

### BindVmoHeldLocked

```csharp
private static KernelStatus BindVmoHeldLocked(
    TaskControlBlock* caller,
    uint portEpId,
    ChannelEndpoint* portEp,
    ulong watchedHandle,
    PortEvents requestedMask,
    ulong userKey,
    out bool pushedAny
)
```

Binds or updates a watched handle on `portEpId` and emits immediate readiness packets while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `caller` | Task creating the binding. |
| `portEpId` | One-based port endpoint identifier. |
| `portEp` | Active port endpoint descriptor. |
| `watchedHandle` | Target Channel, IrqEvent, or Thread handle. |
| `requestedMask` | Requested [`PortEvents`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-PortEvents) mask, or 0 for default kind events. |
| `userKey` | Caller correlation key. |
| `pushedAny` | Receives true if an initial readiness packet was queued onto the port ring. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### NotifyAndUnlinkIrqClosedVmoHeldLocked

```csharp
private static void NotifyAndUnlinkIrqClosedVmoHeldLocked(uint* objHead)
```

Notifies [`PortEvents.PeerClosed`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-PortEvents) and unlinks every binding on `objHead` while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `objHead` | Pointer to the IRQ event binding list head. |

### PushPacketVmoHeldLocked

```csharp
private static bool PushPacketVmoHeldLocked(PortBinding* b, PortEvents events)
```

Writes one [`EventPortPacket`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-EventPortPacket) into the destination port's ring VMO via SMAP-clean VmoStore helpers with O(1) duplicate coalescing.

| Parameter | Description |
| --- | --- |
| `b` | Active binding whose port receives the notification. |
| `events` | Triggered event flags. |

**Returns** True when the packet was written, coalesced, or recorded as an overflow.

### FindBindingLocked

```csharp
private static uint FindBindingLocked(
    uint portEpId,
    ObjectKind kind,
    uint objectId
)
```

Searches the destination port binding list for an existing entry matching `kind` and `objectId`.

| Parameter | Description |
| --- | --- |
| `portEpId` | One-based destination port endpoint identifier. |
| `kind` | Watched object kind. |
| `objectId` | One-based watched object identifier. |

**Returns** One-based binding identifier, or 0 if not bound.

### AllocAndLinkBindingLocked

```csharp
private static uint AllocAndLinkBindingLocked(
    uint ownerTaskId,
    uint portEpId,
    uint portEpGen,
    ObjectKind kind,
    uint objectId,
    uint targetGen,
    PortEvents eventMask,
    ulong userKey
)
```

Pops one binding slot from the free stack and links it into both the watched-object list and the port list.

| Parameter | Description |
| --- | --- |
| `ownerTaskId` | One-based task identifier owning the binding. |
| `portEpId` | One-based port endpoint identifier. |
| `portEpGen` | Port endpoint generation. |
| `kind` | Watched object kind. |
| `objectId` | One-based watched object identifier. |
| `targetGen` | Watched object generation. |
| `eventMask` | Effective [`PortEvents`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-PortEvents) mask. |
| `userKey` | Caller correlation key. |

**Returns** One-based binding identifier, or 0 if the pool is exhausted.

### UnlinkAllForPortLocked

```csharp
private static void UnlinkAllForPortLocked(uint portEpId)
```

Unlinks every binding targeting destination port `portEpId`.

| Parameter | Description |
| --- | --- |
| `portEpId` | One-based destination port endpoint identifier. |

### UnlinkAndFreeBindingLocked

```csharp
private static void UnlinkAndFreeBindingLocked(uint bindingId)
```

Removes `bindingId` from both intrusive lists and returns it to the free stack.

| Parameter | Description |
| --- | --- |
| `bindingId` | One-based binding identifier. |

### AuditObjectHeadArrayLocked

```csharp
private static ulong AuditObjectHeadArrayLocked(
    ObjectKind kind,
    int cap,
    ref ulong violations
)
```

Walks one watched-object head array validating doubly linked list integrity and ownership.

| Parameter | Description |
| --- | --- |
| `kind` | Object kind associated with the head array. |
| `cap` | Maximum one-based object identifier. |
| `violations` | Running violation accumulator. |

**Returns** Count of active bindings visited across this array.
