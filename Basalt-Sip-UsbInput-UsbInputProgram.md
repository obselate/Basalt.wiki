[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.UsbInput](https://github.com/obselate/Basalt/wiki/Basalt-Sip-UsbInput)

# `Basalt.Sip.UsbInput.UsbInputProgram`

**Declared access** `public`

Ring-3 G# USB xHCI HID input service SIP serving "HID.IN" over zero-copy session rings and tickless WaitSetWait MSI-X dispatch.

## Public members

### Main

```csharp
public static void Main(ulong ctrlEp, ulong reserved)
```

Primary SIP entry point receiving the Supervisor control endpoint in slot 0.

| Parameter | Description |
| --- | --- |
| `ctrlEp` | Bootstrap control channel endpoint connected to Supervisor IoServiceHost. |
| `reserved` | Unused secondary entry argument. |

### SubmitBulkOnController

```csharp
public static bool SubmitBulkOnController(
    int ctrlIndex,
    uint slotId,
    uint dci,
    bool isIn,
    ulong bufIova,
    uint byteLen
)
```

Submits a synchronous Bulk-OUT or Bulk-IN transfer on the specified active xHCI controller.

| Parameter | Description |
| --- | --- |
| `ctrlIndex` | Zero-based index of the owning xHCI controller. |
| `slotId` | xHCI device Slot ID. |
| `dci` | Device Context Index (Bulk-OUT or Bulk-IN). |
| `isIn` | True for Bulk-IN, false for Bulk-OUT. |
| `bufIova` | IOMMU-mapped DMA IOVA of the transfer buffer. |
| `byteLen` | Transfer byte length. |

**Returns** True when the bulk transfer completed cleanly.

### SubmitNetTxOnController

```csharp
public static bool SubmitNetTxOnController(
    int ctrlIndex,
    uint slotId,
    uint dci,
    ulong bufIova,
    uint byteLen,
    uint maxPkt
)
```

Submits a synchronous USB Ethernet Bulk-OUT frame transfer on the specified active xHCI controller.

| Parameter | Description |
| --- | --- |
| `ctrlIndex` | Zero-based index of the owning xHCI controller. |
| `slotId` | xHCI device Slot ID. |
| `dci` | Bulk-OUT Device Context Index. |
| `bufIova` | IOMMU-mapped DMA IOVA of the TX frame buffer. |
| `byteLen` | Transfer byte length. |
| `maxPkt` | Bulk-OUT endpoint maximum packet size in bytes. |

**Returns** True when the Bulk-OUT transfer completed cleanly.

### WaitOnControllerMs

```csharp
public static void WaitOnControllerMs(int ctrlIndex, ulong ms)
```

Waits &lt;paramref name="ms"/&gt; milliseconds using tickless WaitSetWait on the specified active xHCI controller.

| Parameter | Description |
| --- | --- |
| `ctrlIndex` | Zero-based index of the owning xHCI controller. |
| `ms` | Duration in milliseconds. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `BlockRingBase` | `ulong` | Base virtual address for mapped per-client 4 KB BLK.USB session rings (4 KB stride). |
| `ClientRingBase` | `ulong` | Base virtual address for mapped per-client 4 KB HID.IN session rings (4 KB stride). |
| `CtrlRingBarSizesOffset` | `ulong` | Byte offset inside the 4 KB control session ring storing per-controller BAR 0 sizes (4 x 8 bytes). |
| `CtrlRingVaddr` | `ulong` | Virtual mapping base for the 4 KB Supervisor control session ring. |
| `MaxClients` | `int` | Maximum concurrent client sessions connected to HID.IN. |
| `MaxControllers` | `int` | Maximum concurrent PCIe xHCI host controllers driven by this service. |
| `WaitArrayVaddr` | `ulong` | Virtual mapping base for the 4 KB WaitSetWait handle array VMO. |
| `_blkActive` | `uint[]` | Active flag per BLK.USB client session slot. |
| `_blkEp` | `ulong[]` | Client channel endpoint handles per BLK.USB slot. |
| `_blkIsAdmin` | `byte[]` | Admin inspection authorization flag per BLK.USB slot. |
| `_blkRingVmo` | `ulong[]` | Client 4 KB session ring VMO grants per BLK.USB slot. |
| `_clientActive` | `uint[]` | Active flag per HID.IN client session slot. |
| `_clientEp` | `ulong[]` | Client channel endpoint handles per HID.IN slot. |
| `_clientRingVmo` | `ulong[]` | Client 4 KB session ring VMO grants per HID.IN slot. |
| `_ctrlCount` | `int` | Number of active xHCI host controller instances initialized in &lt;see cref="_ctrls"/&gt;. |
| `_ctrls` | `XhciController[]` | Active xHCI host controller instances (up to four concurrent controllers). |
| `_exclusiveEventSlot` | `int` | Client slot holding exclusive blocking HidOpAwaitEvents ownership (such as UI.COMP), or -1 when shared. |
| `_waitMinButtons` | `ulong[]` | Minimum mouse left-button press count required to complete a parked HidOpAwaitInput request. |
| `_waitMinKeys` | `ulong[]` | Minimum keyboard press count required to complete a parked HidOpAwaitInput request. |
| `_waitPending` | `uint[]` | Non-zero when a client slot has a parked HidOpAwaitInput (1) or HidOpAwaitEvents (2) request waiting for hardware HID interrupts. |
| `_waitReqId` | `ulong[]` | Parked RPC request correlation identifier per client slot. |

[AcceptBlockClientSession](#acceptblockclientsession) / [AcceptClientSession](#acceptclientsession) / [CloseAllClients](#closeallclients) / [CloseBlockClientSlot](#closeblockclientslot) / [CloseClientSlot](#closeclientslot) / [CompleteSatisfiedWaiters](#completesatisfiedwaiters) / [ProcessBlockClientRequests](#processblockclientrequests) / [ProcessClientRequests](#processclientrequests) / [SendAwaitResponse](#sendawaitresponse) / [SendEventsResponse](#sendeventsresponse) / [SignalFailureAndCleanup](#signalfailureandcleanup)

### AcceptBlockClientSession

```csharp
private static int AcceptBlockClientSession(ulong ctrlEp, bool isAdmin)
```

Accepts a linearly transferred BLK.USB client session endpoint and 4 KB ring VMO grant from Supervisor.

| Parameter | Description |
| --- | --- |
| `ctrlEp` | Supervisor control channel endpoint. |
| `isAdmin` | True when Supervisor authorized read-only admin disk layout inspection on this session. |

**Returns** RpcOk on success, or an explicit error code.

### AcceptClientSession

```csharp
private static int AcceptClientSession(ulong ctrlEp)
```

Accepts a linearly transferred client session endpoint and 4 KB ring VMO grant from Supervisor.

| Parameter | Description |
| --- | --- |
| `ctrlEp` | Supervisor control channel endpoint. |

**Returns** RpcOk on success, or an explicit error code.

### CloseAllClients

```csharp
private static void CloseAllClients()
```

Closes all active client session slots.

### CloseBlockClientSlot

```csharp
private static void CloseBlockClientSlot(int slot)
```

Closes one BLK.USB client session slot and unmaps its session ring VMO grant.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based BLK.USB client session slot index. |

### CloseClientSlot

```csharp
private static void CloseClientSlot(int slot)
```

Closes one client session slot and unmaps its session ring VMO grant.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based client session slot index. |

### CompleteSatisfiedWaiters

```csharp
private static void CompleteSatisfiedWaiters()
```

Completes any parked HidOpAwaitInput or HidOpAwaitEvents requests whose thresholds or events are now satisfied.

### ProcessBlockClientRequests

```csharp
private static bool ProcessBlockClientRequests(int slot)
```

Processes all queued BLK.USB RPC requests for block client &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based BLK.USB client session slot index. |

**Returns** True when at least one request was popped.

### ProcessClientRequests

```csharp
private static bool ProcessClientRequests(int slot)
```

Processes all queued HID.IN RPC requests for client &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based client session slot index. |

**Returns** True when at least one request was popped.

### SendAwaitResponse

```csharp
private static void SendAwaitResponse(int slot, ulong reqId)
```

Pushes the packed ASCII keystrokes, cursor coordinates, and event counters for a completed HidOpAwaitInput request.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based client session slot index. |
| `reqId` | Correlation identifier of the HidOpAwaitInput request. |

### SendEventsResponse

```csharp
private static void SendEventsResponse(int slot, ulong reqId)
```

Pops up to two keyboard events plus latest cursor and button state and sends a HidOpAwaitEvents response.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based HID.IN client session slot index. |
| `reqId` | Correlation identifier of the HidOpAwaitEvents request. |

### SignalFailureAndCleanup

```csharp
private static void SignalFailureAndCleanup(
    ulong ctrlEp,
    ulong ctrlRingVmo,
    ulong waitVmo,
    ulong code
)
```

Writes a diagnostic startup failure code to the control ring, signals Supervisor, and releases bootstrap VMOs.

| Parameter | Description |
| --- | --- |
| `ctrlEp` | Supervisor control endpoint handle. |
| `ctrlRingVmo` | Supervisor control ring VMO grant. |
| `waitVmo` | Optional wait-array VMO handle. |
| `code` | Non-zero failure diagnostic code. |
