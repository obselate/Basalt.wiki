[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.UsbInput](https://github.com/obselate/Basalt/wiki/Basalt-Sip-UsbInput)

# `Basalt.Sip.UsbInput.XhciController`

**Declared access** `public`

Instance-based Ring-3 PCIe xHCI 1.2 host controller driver supporting multi-controller concurrent operation, USB 2.0/3.0 hubs, multi-device HID keyboards/mice, USB BOT mass storage, and interrupt-driven live hotplug/unplug.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Bar0VirtBase` | `ulong` | Mapped virtual base address of this controller's BAR 0 MMIO registers. |
| `ControllerIndex` | `int` | Zero-based controller index (0..3). |
| `DmaIovaBase` | `ulong` | Non-identity VT-d/AMD-Vi IOVA base for each controller's isolated DMA VMO. |
| `DmaVirtBase` | `ulong` | Mapped virtual base address of this controller's 512 KB DMA VMO. |
| `IrqHandle` | `ulong` | Bound MSI-X / MSI IRQ event handle for this controller. |
| `IsActive` | `bool` | True once this controller initialized cleanly and is running. |
| `LastInitError` | `ulong` | Last diagnostic failure code recorded during Initialize. |

[Constructor](#constructor) / [HasPortInLinkTraining](#hasportinlinktraining) / [Initialize](#initialize) / [PollController](#pollcontroller) / [ProcessInterruptEvents](#processinterruptevents) / [Shutdown](#shutdown) / [SleepMs](#sleepms) / [SubmitBulkTransfer](#submitbulktransfer) / [SubmitNetTxTransfer](#submitnettxtransfer)

### Constructor

```csharp
public XhciController(int ctrlIndex)
```

Initializes a new xHCI controller instance bound to slot index &lt;paramref name="ctrlIndex"/&gt;.

| Parameter | Description |
| --- | --- |
| `ctrlIndex` | Zero-based controller index (0..3). |

### HasPortInLinkTraining

```csharp
public bool HasPortInLinkTraining()
```

Reports whether any root-hub port is currently negotiating USB 3.x link training or awaiting slot enumeration.

**Returns** True when at least one port is in Polling or Recovery, or connected without an assigned slot.

### Initialize

```csharp
public bool Initialize(ulong devCap, ulong tscHz, ulong bar0Bytes)
```

Maps BAR 0, releases BIOS legacy ownership, binds IOMMU DMA and IRQ vector 0, resets xHCI, powers root ports, and enumerates attached HID, Hub, and Mass Storage devices.

| Parameter | Description |
| --- | --- |
| `devCap` | Derived DeviceCap lease for this PCIe xHCI controller. |
| `tscHz` | Calibrated CPU TSC frequency in Hertz. |
| `bar0Bytes` | Page-rounded byte length of PCIe BAR 0. |

**Returns** True when the controller initialized cleanly and entered running state.

### PollController

```csharp
public bool PollController()
```

Polls the xHCI Event Ring and root-hub PORTSC registers without requiring a fresh MSI-X edge, ensuring resilient interactive input and hotplug recovery.

**Returns** True when at least one keyboard or pointer HID event was decoded.

### ProcessInterruptEvents

```csharp
public bool ProcessInterruptEvents()
```

Processes all pending xHCI Event Ring TRBs on MSI-X, dispatches HID reports, and runs any triggered root or hub hotplug scans.

**Returns** True when at least one keyboard or pointer HID event was decoded.

### Shutdown

```csharp
public void Shutdown()
```

Halts the xHCI controller and cleanly unbinds and revokes all DMA VMOs, IRQ events, and BAR mappings.

### SleepMs

```csharp
public void SleepMs(ulong ms)
```

Waits &lt;paramref name="ms"/&gt; milliseconds using tickless WaitSetWait on this controller's IRQ handle.

| Parameter | Description |
| --- | --- |
| `ms` | Duration in milliseconds. |

### SubmitBulkTransfer

```csharp
public bool SubmitBulkTransfer(
    uint slotId,
    uint dci,
    bool isIn,
    ulong bufIova,
    uint byteLen
)
```

Submits one synchronous Normal Transfer TRB on a configured Bulk-OUT or Bulk-IN ring and awaits completion on MSI-X.

| Parameter | Description |
| --- | --- |
| `slotId` | Target xHCI Slot ID. |
| `dci` | Target Bulk endpoint Device Context Index. |
| `isIn` | True for Bulk-IN, false for Bulk-OUT. |
| `bufIova` | Non-identity VT-d IOVA of the transfer buffer. |
| `byteLen` | Transfer length in bytes. |

**Returns** True when the Bulk transfer completed with Success (1) or Short Packet (13).

### SubmitNetTxTransfer

```csharp
public bool SubmitNetTxTransfer(
    uint slotId,
    uint dci,
    ulong bufIova,
    uint byteLen,
    uint maxPkt
)
```

Submits one synchronous Bulk-OUT Ethernet frame transfer on the USB Ethernet TX ring, appending a zero-length packet when &lt;paramref name="byteLen"/&gt; is an exact multiple of &lt;paramref name="maxPkt"/&gt;.

| Parameter | Description |
| --- | --- |
| `slotId` | Target xHCI Slot ID. |
| `dci` | Target Bulk-OUT endpoint DCI. |
| `bufIova` | Non-identity IOMMU IOVA of the TX staging buffer. |
| `byteLen` | Transfer length in bytes. |
| `maxPkt` | Bulk-OUT endpoint maximum packet size in bytes. |

**Returns** True when the Bulk-OUT transfer completed cleanly.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `Bar0WindowBase` | `ulong` | Base virtual address window for PCIe BAR 0 MMIO mappings (16 MB stride per controller). |
| `Bar0WindowStride` | `ulong` | Virtual stride separating controller BAR 0 MMIO mappings (16 MB). |
| `CmdRingCount` | `uint` | Number of TRBs in the Command Ring. |
| `DmaVmoBytes` | `ulong` | Total byte length of each controller's DMA VMO (512 KB = 128 pages). |
| `DmaWindowBase` | `ulong` | Base virtual address window for per-controller 512 KB DMA VMOs (1 MB stride per controller). |
| `DmaWindowStride` | `ulong` | Virtual stride separating per-controller DMA VMOs (1 MB). |
| `EvtRingCount` | `uint` | Number of TRBs in the Event Ring. |
| `MaxHubPorts` | `int` | Maximum downstream ports tracked per USB hub. |
| `MaxHubs` | `int` | Maximum concurrent USB 2.0/3.0 hubs managed per controller. |
| `MaxPipes` | `int` | Maximum concurrent Interrupt IN pipes (keyboards, mice, hubs) per controller. |
| `MaxRootPorts` | `int` | Maximum root-hub ports tracked per controller. |
| `MaxSlots` | `int` | Maximum xHCI Device Slots managed per controller. |
| `OffCmdRing` | `ulong` | Offset of the 64-TRB Command Ring inside DmaVirtBase. |
| `OffCtrlData` | `ulong` | Offset of the reusable 1 KB EP0 Control Data buffer inside DmaVirtBase. |
| `OffDcbaa` | `ulong` | Offset of the 64-entry Device Context Base Address Array inside DmaVirtBase. |
| `OffEp0RingBase` | `ulong` | Offset of the 16 x 1 KB EP0 Transfer Rings (Slots 1..16). |
| `OffErst` | `ulong` | Offset of the Event Ring Segment Table inside DmaVirtBase. |
| `OffEvtRing` | `ulong` | Offset of the 256-TRB Event Ring inside DmaVirtBase. |
| `OffInputCtx` | `ulong` | Offset of the reusable 2 KB Input Context staging buffer inside DmaVirtBase. |
| `OffOutCtxBase` | `ulong` | Offset of the 16 x 2 KB Device Output Contexts (Slots 1..16). |
| `OffPipeBufBase` | `ulong` | Offset of the 16 x 64-byte Interrupt IN Data Buffers (Pipes 0..15). |
| `OffPipeRingBase` | `ulong` | Offset of the 16 x 1 KB Interrupt IN Transfer Rings (Pipes 0..15). |
| `OffScratchpadArr` | `ulong` | Offset of the 64-entry Scratchpad Buffer Pointer Array inside DmaVirtBase. |
| `OffScratchpadPages` | `ulong` | Offset of 64 x 4 KB Scratchpad Pages (256 KB) inside DmaVirtBase. |
| `PipeRingCount` | `uint` | Number of TRBs in each Interrupt IN pipe ring. |
| `_ac64` | `bool` | True when the xHCI controller supports native 64-bit MMIO register writes (HCCPARAMS1.AC64). |
| `_bulkInCycle` | `uint` | Bulk-IN transfer ring producer cycle bit. |
| `_bulkInEnq` | `uint` | Bulk-IN transfer ring enqueue index for USB Mass Storage. |
| `_bulkOutCycle` | `uint` | Bulk-OUT transfer ring producer cycle bit. |
| `_bulkOutEnq` | `uint` | Bulk-OUT transfer ring enqueue index for USB Mass Storage. |
| `_cmdCycle` | `uint` | Current Command Ring producer cycle state. |
| `_cmdEnqueue` | `uint` | Next Command Ring TRB enqueue index. |
| `_ctxSize` | `ulong` | xHCI context structure byte stride (32 or 64 bytes). |
| `_dbBase` | `ulong` | Virtual base address of xHCI Doorbell Array. |
| `_devCap` | `ulong` | Derived PCIe DeviceCap lease handle. |
| `_dmaVmo` | `ulong` | 512 KB DMA VMO handle bound into the controller's IOMMU domain. |
| `_enabledSlots` | `uint` | Maximum device slots enabled in CONFIG (up to 16). |
| `_ep0Cycle` | `uint[]` | Per-slot EP0 Transfer Ring cycle states. |
| `_ep0Enq` | `uint[]` | Per-slot EP0 Transfer Ring enqueue indices. |
| `_evtCycle` | `uint` | Current Event Ring consumer cycle state. |
| `_evtDequeue` | `uint` | Next Event Ring TRB dequeue index. |
| `_hubActive` | `uint[]` | Active flag per USB Hub slot (0..3). |
| `_hubDepth` | `uint[]` | Hub nesting depth (0 for hub on root port, up to 2). |
| `_hubNumPorts` | `uint[]` | Number of downstream ports on each active hub (1..16). |
| `_hubPendingScan` | `uint[]` | Non-zero when a Hub Status Change Interrupt IN completion requested a port scan. |
| `_hubPortSlot` | `uint[]` | Child xHCI Slot ID attached to each hub port (hubIdx \* 16 + (port - 1)), or 0. |
| `_hubRootPort` | `uint[]` | Root-hub port number anchoring each USB Hub. |
| `_hubRoute` | `uint[]` | xHCI Route String leading to each USB Hub. |
| `_hubSlot` | `uint[]` | xHCI Slot ID of each active USB Hub. |
| `_hubSpeed` | `uint[]` | USB speed code of each active hub (1=FS, 3=HS, 4=SS, 5=SS+). |
| `_hubTtPort` | `uint[]` | Inherited High-Speed Transaction Translator port number (or 0). |
| `_hubTtSlot` | `uint[]` | Inherited High-Speed Transaction Translator hub Slot ID (or 0). |
| `_maxPorts` | `uint` | Maximum root-hub ports reported by HCSPARAMS1 (clamped to 32). |
| `_netInCycle` | `uint` | Bulk-IN transfer ring producer cycle bit for USB Ethernet (NET.USB). |
| `_netInEnq` | `uint` | Bulk-IN transfer ring enqueue index for USB Ethernet (NET.USB). |
| `_netOutCycle` | `uint` | Bulk-OUT transfer ring producer cycle bit for USB Ethernet (NET.USB). |
| `_netOutEnq` | `uint` | Bulk-OUT transfer ring enqueue index for USB Ethernet (NET.USB). |
| `_opBase` | `ulong` | Virtual base address of xHCI Operational Registers. |
| `_pendingRootScan` | `bool` | Non-zero when a root-hub port status change event requested a hotplug/unplug scan. |
| `_pipeCycle` | `uint[]` | Ring producer cycle bit per Interrupt IN pipe. |
| `_pipeDci` | `uint[]` | Target Device Context Index (DCI) for each Interrupt IN pipe. |
| `_pipeEnq` | `uint[]` | Ring enqueue cursor per Interrupt IN pipe. |
| `_pipeFormats` | `HidPipeFormat[]` | Parsed or boot-configured HID report bit layout per Interrupt IN pipe (0..15). |
| `_pipeHubIdx` | `int[]` | Hub index (0..3) associated with a pipe when _pipeKind == 3. |
| `_pipeKind` | `uint[]` | Interrupt IN pipe kind per pipe slot (0=free, 1=keyboard, 2=mouse, 3=hub status change). |
| `_pipeMaxPkt` | `uint[]` | Maximum packet size for each Interrupt IN pipe. |
| `_pipePrevButtons` | `uint[]` | Per-pipe previous mouse button bitmask. |
| `_pipePrevKeyBits` | `uint[]` | Per-pipe previous 256-bit keyboard usage bitmap array (16 \* 8 = 128 words). |
| `_pipeSlot` | `uint[]` | Owning xHCI Slot ID for each Interrupt IN pipe. |
| `_rootPortSlot` | `uint[]` | Active xHCI Slot ID attached to each root-hub port (1..32), or 0 when empty. |
| `_rtBase` | `ulong` | Virtual base address of xHCI Runtime Registers. |
| `_slotActive` | `uint[]` | Per-slot active flags (indexed 0..16, slots 1..16). |
| `_slotParentHub` | `int[]` | Per-slot parent hub index (-1 for root-hub devices, 0..3 for hub children). |
| `_slotParentPort` | `uint[]` | Per-slot parent port number (1-based). |
| `_tscPerMs` | `ulong` | Calibrated TSC ticks per millisecond. |

[AdvanceEventDequeue](#advanceeventdequeue) / [AllocPipeSlot](#allocpipeslot) / [ClearPipePrevKeys](#clearpipeprevkeys) / [ComputeXhciInterval](#computexhciinterval) / [ConfigureAndScanHub](#configureandscanhub) / [CopyPipeFormat](#copypipeformat) / [DecodeHexNibble](#decodehexnibble) / [DisableSlot](#disableslot) / [DrainEventRingAndRearm](#draineventringandrearm) / [DrainNonBlockingEvents](#drainnonblockingevents) / [DrainPendingHotplugWork](#drainpendinghotplugwork) / [EnsureRootPortsPoweredAndSettled](#ensurerootportspoweredandsettled) / [EnumerateDevice](#enumeratedevice) / [HandleInterruptTransferEvent](#handleinterrupttransferevent) / [InitPipeRing](#initpipering) / [PostNetRxTrb](#postnetrxtrb) / [PostPipeInterruptTrb](#postpipeinterrupttrb) / [PushEp0Trb](#pushep0trb) / [ReadUsbMacAddress](#readusbmacaddress) / [RecoverHaltedBulkIn](#recoverhaltedbulkin) / [RecoverHaltedEp0](#recoverhaltedep0) / [RecoverHaltedPipe](#recoverhaltedpipe) / [ReleaseBiosOwnership](#releasebiosownership) / [ResetInternalTables](#resetinternaltables) / [RunCommand](#runcommand) / [RunEp0Control](#runep0control) / [ScanHubPorts](#scanhubports) / [ScanRootPorts](#scanrootports) / [SubmitNetOutTrbAndWait](#submitnetouttrbandwait) / [TeardownSlotRecursive](#teardownslotrecursive) / [UpdateEp0MaxPacketSize](#updateep0maxpacketsize) / [WaitForEventType](#waitforeventtype) / [WaitTicklessMs](#waitticklessms) / [WriteBulkEpCtx](#writebulkepctx) / [WriteInterruptEpCtx](#writeinterruptepctx) / [WriteMmioU64](#writemmiou64)

### AdvanceEventDequeue

```csharp
private void AdvanceEventDequeue()
```

Advances the Event Ring dequeue pointer by one slot, wrapping at EvtRingCount and toggling the consumer cycle bit.

### AllocPipeSlot

```csharp
private int AllocPipeSlot()
```

Allocates a free Interrupt IN pipe index (0..15), or returns -1 when full.

**Returns** Free pipe index or -1.

### ClearPipePrevKeys

```csharp
private void ClearPipePrevKeys(int pipeIdx)
```

Zeroes the 256-bit keyboard usage history slice for pipe &lt;paramref name="pipeIdx"/&gt;.

| Parameter | Description |
| --- | --- |
| `pipeIdx` | Pipe slot index (0..15). |

### ComputeXhciInterval

```csharp
private uint ComputeXhciInterval(uint speed, uint rawInterval)
```

Converts a USB Endpoint Descriptor bInterval field and device speed into a spec-compliant xHCI 1.2 Interval exponent (2..10).

| Parameter | Description |
| --- | --- |
| `speed` | xHCI device speed code (1=FS, 2=LS, 3=HS, 4=SS, 5=SS+). |
| `rawInterval` | Raw bInterval byte from the USB Endpoint Descriptor. |

**Returns** Clamped xHCI Interval exponent.

### ConfigureAndScanHub

```csharp
private bool ConfigureAndScanHub(
    uint slotId,
    ulong outCtxOff,
    uint rootPort,
    uint routeString,
    uint depth,
    uint speed,
    uint ttHubSlot,
    uint ttPort,
    uint intEp,
    uint intMaxPkt
)
```

Configures a USB 2.0 or 3.x Hub slot in xHCI (Hub=1, NumPorts, TTT, status-change Interrupt IN pipe), powers downstream ports, and enumerates connected children.

| Parameter | Description |
| --- | --- |
| `slotId` | Hub xHCI Slot ID. |
| `outCtxOff` | Byte offset of the hub's Output Context inside DmaVirtBase. |
| `rootPort` | Root-hub port number. |
| `routeString` | Route String to this hub. |
| `depth` | Hub nesting depth. |
| `speed` | Hub USB speed code. |
| `ttHubSlot` | Inherited High-Speed TT hub slot, or 0. |
| `ttPort` | Inherited High-Speed TT port, or 0. |
| `intEp` | Hub Status Change Interrupt IN endpoint number. |
| `intMaxPkt` | Hub Status Change Interrupt IN max packet bytes. |

**Returns** True when the hub configured and entered live status-change monitoring.

### CopyPipeFormat

```csharp
private void CopyPipeFormat(HidPipeFormat src, HidPipeFormat dst)
```

Copies all parsed HID bit-layout fields from &lt;paramref name="src"/&gt; into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `src` | Source format object. |
| `dst` | Destination per-pipe format object. |

### DecodeHexNibble

```csharp
private uint DecodeHexNibble(byte ch)
```

Decodes one ASCII hexadecimal character into its 4-bit value (0..15), or 255 on invalid input.

| Parameter | Description |
| --- | --- |
| `ch` | ASCII character byte. |

**Returns** Nibble value 0..15, or 255 if not hexadecimal.

### DisableSlot

```csharp
private void DisableSlot(uint slotId)
```

Issues xHCI Disable Slot (TRB Type 10) for &lt;paramref name="slotId"/&gt; and clears its DCBAA entry.

| Parameter | Description |
| --- | --- |
| `slotId` | Target xHCI Slot ID. |

### DrainEventRingAndRearm

```csharp
private bool DrainEventRingAndRearm()
```

Acknowledges USBSTS/IMAN before draining all pending Event Ring TRBs and updates ERDP (EHB=1) last per xHCI 1.2 Section 4.17.2.

**Returns** True when at least one keyboard or pointer HID event was decoded.

### DrainNonBlockingEvents

```csharp
private void DrainNonBlockingEvents()
```

Drains any queued events currently present in the Event Ring without blocking, preserving port-change notifications.

### DrainPendingHotplugWork

```csharp
private void DrainPendingHotplugWork()
```

Executes any queued root-hub or downstream USB hub hotplug/unplug scans cleanly outside the event-ring drain loop.

### EnsureRootPortsPoweredAndSettled

```csharp
private void EnsureRootPortsPoweredAndSettled()
```

Ensures Port Power (PORTSC.PP) is enabled on every root-hub port and waits briefly via tickless WaitSetWait for physical links to finish initial connection debounce.

### EnumerateDevice

```csharp
private uint EnumerateDevice(
    uint rootPort,
    uint routeString,
    uint depth,
    uint speed,
    uint ttHubSlot,
    uint ttPort,
    int parentHubIdx,
    uint parentPort
)
```

Enables an xHCI slot, addresses the USB device at (&lt;paramref name="rootPort"/&gt;, &lt;paramref name="routeString"/&gt;), inspects its descriptors, and configures HID, USB Hub, or Mass Storage pipes.

| Parameter | Description |
| --- | --- |
| `rootPort` | One-based root-hub port number. |
| `routeString` | xHCI 20-bit Route String (0 for root-hub devices). |
| `depth` | Hub nesting depth (0 for root port, 1..3 behind hubs). |
| `speed` | xHCI USB speed code (1=FS, 2=LS, 3=HS, 4=SS, 5=SS+). |
| `ttHubSlot` | Parent High-Speed hub Slot ID for Split Transactions, or 0. |
| `ttPort` | Parent High-Speed hub port number for Split Transactions, or 0. |
| `parentHubIdx` | Owning hub array index (-1 for root port). |
| `parentPort` | Immediate parent port number (1-based). |

**Returns** Assigned xHCI Slot ID on success, or 0 when the device was unsupported or failed bring-up.

### HandleInterruptTransferEvent

```csharp
private bool HandleInterruptTransferEvent(
    uint slotId,
    uint epId,
    uint compCode,
    uint status
)
```

Handles one Transfer Event TRB belonging to an active Keyboard, Mouse, or Hub Status Change Interrupt IN pipe.

| Parameter | Description |
| --- | --- |
| `slotId` | Event Slot ID. |
| `epId` | Event Endpoint DCI. |
| `compCode` | xHCI TRB completion code. |
| `status` | Raw 32-bit Transfer Event status word carrying residual length in bits 23:0. |

**Returns** True when a keyboard or mouse report produced a new user event.

### InitPipeRing

```csharp
private void InitPipeRing(ulong ringOff)
```

Zeroes a 64-TRB Transfer Ring and initializes its trailing Link TRB.

| Parameter | Description |
| --- | --- |
| `ringOff` | Byte offset inside DmaVirtBase. |

### PostNetRxTrb

```csharp
private void PostNetRxTrb(uint slotId, uint dci)
```

Posts one asynchronous Bulk-IN receive Normal TRB on the USB Ethernet RX ring and rings the endpoint doorbell.

| Parameter | Description |
| --- | --- |
| `slotId` | Target xHCI Slot ID. |
| `dci` | Target Bulk-IN endpoint DCI. |

### PostPipeInterruptTrb

```csharp
private void PostPipeInterruptTrb(int pipeIdx)
```

Queues one Normal TRB on Interrupt IN pipe &lt;paramref name="pipeIdx"/&gt; and rings its endpoint doorbell.

| Parameter | Description |
| --- | --- |
| `pipeIdx` | Pipe slot index (0..15). |

### PushEp0Trb

```csharp
private void PushEp0Trb(uint slotId, ulong param, uint status, uint ctrlNoCycle)
```

Appends one TRB to Endpoint 0's Transfer Ring for &lt;paramref name="slotId"/&gt;.

| Parameter | Description |
| --- | --- |
| `slotId` | Target xHCI Slot ID. |
| `param` | 64-bit TRB parameter value. |
| `status` | 32-bit TRB status value. |
| `ctrlNoCycle` | 32-bit TRB control word without cycle bit. |

### ReadUsbMacAddress

```csharp
private ulong ReadUsbMacAddress(uint slotId, uint strIndex)
```

Reads and parses a 12-hex-digit UTF-16LE USB String Descriptor into a packed 48-bit Ethernet MAC address.

| Parameter | Description |
| --- | --- |
| `slotId` | Target xHCI Slot ID. |
| `strIndex` | USB string descriptor index from CDC Ethernet Functional Descriptor. |

**Returns** 48-bit Ethernet MAC packed in low 48 bits, or a deterministic locally administered fallback MAC.

### RecoverHaltedBulkIn

```csharp
private void RecoverHaltedBulkIn(
    uint slotId,
    uint epId,
    ulong ringOff,
    uint enq,
    uint cyc
)
```

Resets a halted Bulk-IN endpoint and synchronizes its TR Dequeue Pointer.

| Parameter | Description |
| --- | --- |
| `slotId` | Target xHCI Slot ID. |
| `epId` | Target Bulk-IN endpoint DCI. |
| `ringOff` | Byte offset of the Bulk-IN transfer ring inside DmaVirtBase. |
| `enq` | Current software enqueue cursor. |
| `cyc` | Current software producer cycle bit. |

### RecoverHaltedEp0

```csharp
private void RecoverHaltedEp0(uint slotId)
```

Resets a halted EP0 endpoint after a USB STALL and advances its TR Dequeue Pointer to the current software enqueue position.

| Parameter | Description |
| --- | --- |
| `slotId` | Target xHCI Slot ID. |

### RecoverHaltedPipe

```csharp
private void RecoverHaltedPipe(
    uint slotId,
    uint epId,
    int pipeIdx,
    bool clearFeatureHalt
)
```

Resets a halted Interrupt IN endpoint after a USB stall, babble, or transient transaction error and synchronizes its TR Dequeue Pointer.

| Parameter | Description |
| --- | --- |
| `slotId` | Target xHCI Slot ID. |
| `epId` | Target Interrupt IN endpoint DCI. |
| `pipeIdx` | Pipe slot index (0..15). |
| `clearFeatureHalt` | True to also send USB CLEAR_FEATURE(ENDPOINT_HALT) on EP0. |

### ReleaseBiosOwnership

```csharp
private void ReleaseBiosOwnership(uint hcc1, ulong bar0Bytes)
```

Walks the xHCI Extended Capabilities list in BAR 0 and performs the USBLEGSUP OS ownership semaphore handoff and SMI disable.

| Parameter | Description |
| --- | --- |
| `hcc1` | Value of the xHCI HCCPARAMS1 capability register. |
| `bar0Bytes` | Mapped byte length of PCIe BAR 0. |

### ResetInternalTables

```csharp
private void ResetInternalTables()
```

Clears all per-slot, per-pipe, per-hub, and per-port tracking arrays prior to bring-up.

### RunCommand

```csharp
private bool RunCommand(
    ulong param,
    uint status,
    uint ctrlNoCycle,
    out uint outSlotId,
    out uint outCompCode
)
```

Submits one Command TRB on the xHCI Command Ring and awaits its Command Completion Event (Type 33).

| Parameter | Description |
| --- | --- |
| `param` | 64-bit TRB parameter field. |
| `status` | 32-bit TRB status field. |
| `ctrlNoCycle` | 32-bit TRB control field with cycle bit 0 clear. |
| `outSlotId` | Receives the Slot ID reported by the completion event. |
| `outCompCode` | Receives the xHCI completion code. |

**Returns** True when a Command Completion Event arrived.

### RunEp0Control

```csharp
private bool RunEp0Control(
    uint slotId,
    ulong setupPacket8,
    uint dataLen,
    bool isDataIn
)
```

Executes one USB Control transfer on Endpoint 0 of &lt;paramref name="slotId"/&gt;, recovering EP0 automatically if a device returns Stall Error (6).

| Parameter | Description |
| --- | --- |
| `slotId` | Target xHCI device Slot ID. |
| `setupPacket8` | Packed 8-byte USB Setup packet. |
| `dataLen` | Byte length of optional Data Stage, or 0. |
| `isDataIn` | True when the Data Stage is device-to-host. |

**Returns** True when the Status Stage completed with Success (1) or Short Packet (13).

### ScanHubPorts

```csharp
private void ScanHubPorts(int hubIdx)
```

Scans all downstream ports of USB Hub &lt;paramref name="hubIdx"/&gt; for hotplugged or unplugged devices.

| Parameter | Description |
| --- | --- |
| `hubIdx` | Zero-based hub array index (0..3). |

### ScanRootPorts

```csharp
private void ScanRootPorts()
```

Scans all root-hub ports for newly attached or detached USB devices and updates active slots and pipes.

### SubmitNetOutTrbAndWait

```csharp
private bool SubmitNetOutTrbAndWait(
    uint slotId,
    uint dci,
    ulong bufIova,
    uint byteLen
)
```

Enqueues one Normal TRB onto the USB Ethernet Bulk-OUT ring, rings the doorbell, and awaits its Transfer Event.

| Parameter | Description |
| --- | --- |
| `slotId` | Target xHCI Slot ID. |
| `dci` | Target Bulk-OUT endpoint DCI. |
| `bufIova` | Non-identity IOMMU IOVA of the buffer. |
| `byteLen` | Transfer byte length (0 for ZLP). |

**Returns** True when the TRB completed with Success or Short Packet.

### TeardownSlotRecursive

```csharp
private void TeardownSlotRecursive(uint slotId)
```

Recursively tears down an unplugged xHCI Slot ID, any downstream hub children, its Interrupt IN pipes, and any owned Mass Storage binding.

| Parameter | Description |
| --- | --- |
| `slotId` | xHCI Slot ID to disable and reclaim. |

### UpdateEp0MaxPacketSize

```csharp
private void UpdateEp0MaxPacketSize(uint slotId, ulong outCtxOff, uint newMaxPkt)
```

Updates EP0 Maximum Packet Size for Full-Speed devices that report 16, 32, or 64 bytes in their Device Descriptor using a clean xHCI 1.2 Input EP0 Context.

| Parameter | Description |
| --- | --- |
| `slotId` | Target xHCI Slot ID. |
| `outCtxOff` | Byte offset of the slot's Output Context (unused for clean Evaluate Context). |
| `newMaxPkt` | Validated EP0 max packet size. |

### WaitForEventType

```csharp
private bool WaitForEventType(
    uint targetType,
    uint filterSlot,
    uint filterEpId,
    out uint outSlotId,
    out uint outCompCode
)
```

Waits on the controller's MSI-X IRQ event until a matching Event TRB arrives while preserving any asynchronous port-change or HID/hub events encountered along the way.

| Parameter | Description |
| --- | --- |
| `targetType` | Expected Event TRB type (33=Command Completion, 32=Transfer Event). |
| `filterSlot` | Required Slot ID when non-zero. |
| `filterEpId` | Required Endpoint DCI when non-zero. |
| `outSlotId` | Receives the matching Event TRB Slot ID. |
| `outCompCode` | Receives the matching Event TRB Completion Code. |

**Returns** True when the matching event arrived within the bounded wait budget.

### WaitTicklessMs

```csharp
private void WaitTicklessMs(ulong ms)
```

Waits up to &lt;paramref name="ms"/&gt; milliseconds using tickless WaitSetWait on IrqHandle rather than busy-spinning CPU cycles.

| Parameter | Description |
| --- | --- |
| `ms` | Duration in milliseconds. |

### WriteBulkEpCtx

```csharp
private void WriteBulkEpCtx(
    uint dci,
    bool isIn,
    uint maxPkt,
    uint maxBurst,
    ulong ringOff
)
```

Writes an xHCI Bulk-OUT or Bulk-IN Endpoint Context into OffInputCtx for &lt;paramref name="dci"/&gt;.

| Parameter | Description |
| --- | --- |
| `dci` | Target endpoint Device Context Index. |
| `isIn` | True for Bulk-IN (EPType 6), false for Bulk-OUT (EPType 2). |
| `maxPkt` | Maximum packet size in bytes. |
| `maxBurst` | SuperSpeed maximum burst size (0..15) from the Endpoint Companion Descriptor. |
| `ringOff` | Byte offset of the transfer ring inside DmaVirtBase. |

### WriteInterruptEpCtx

```csharp
private void WriteInterruptEpCtx(
    uint dci,
    uint maxPkt,
    ulong ringOff,
    uint interval
)
```

Writes an xHCI Interrupt IN Endpoint Context into OffInputCtx for &lt;paramref name="dci"/&gt;.

| Parameter | Description |
| --- | --- |
| `dci` | Target endpoint Device Context Index. |
| `maxPkt` | Maximum packet size in bytes. |
| `ringOff` | Byte offset of the transfer ring inside DmaVirtBase. |
| `interval` | xHCI exponent interval (6 = 8 ms, 8 = 32 ms). |

### WriteMmioU64

```csharp
private void WriteMmioU64(ulong addr, ulong value)
```

Writes a 64-bit xHCI MMIO register atomically when AC64 is supported, or as ordered low and high 32-bit writes otherwise.

| Parameter | Description |
| --- | --- |
| `addr` | Mapped MMIO virtual register address. |
| `value` | 64-bit register value to store. |
