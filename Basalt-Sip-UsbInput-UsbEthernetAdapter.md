[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.UsbInput](https://github.com/obselate/Basalt/wiki/Basalt-Sip-UsbInput)

# `Basalt.Sip.UsbInput.UsbEthernetAdapter`

**Declared access** `public`

Ring-3 USB CDC-ECM and CDC-NCM (including RTL8153) Ethernet bridge hosted inside XHCI.EXE, exposing raw L2 Ethernet frames over the shared 128 KB NET.USB packet ring.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `BridgeEp` | `ulong` | Active NET.USB bridge notification channel endpoint handle, or 0 when unbound. |
| `IsReady` | `bool` | True when a USB CDC-ECM or CDC-NCM Ethernet adapter has been enumerated and initialized. |
| `Mac48` | `ulong` | 48-bit Ethernet MAC address parsed from the adapter's USB iMACAddress string descriptor. |
| `MaxRxTransferBytes` | `uint` | Maximum single Bulk-IN transfer size in bytes posted on the USB Ethernet RX ring. |
| `NicKind` | `uint` | Active USB Ethernet driver kind (NicKindUsbCdcEcm, NicKindUsbCdcNcm, or NicKindNone). |
| `OffNetInRing` | `ulong` | Byte offset of the 64-TRB Bulk-IN Transfer Ring inside the owning controller's 512 KB DMA VMO. |
| `OffNetOutRing` | `ulong` | Byte offset of the 64-TRB Bulk-OUT Transfer Ring inside the owning controller's 512 KB DMA VMO. |
| `OffNetRxBuf` | `ulong` | Byte offset of the 4 KB Bulk-IN Ethernet RX staging buffer inside the owning controller's DMA VMO. |
| `OffNetTxBuf` | `ulong` | Byte offset of the 4 KB Bulk-OUT Ethernet TX staging buffer inside the owning controller's DMA VMO. |
| `VendorDeviceId` | `ulong` | Packed USB vendor and product identifier ((pid &lt;&lt; 16) \| vid). |

[AcceptBridgeSession](#acceptbridgesession) / [ActiveInDciOnController](#activeindcioncontroller) / [ActiveSlotOnController](#activeslotoncontroller) / [CloseBridge](#closebridge) / [DetachIfSlot](#detachifslot) / [FlushPendingTx](#flushpendingtx) / [InitializeDevice](#initializedevice) / [MatchesRxEvent](#matchesrxevent) / [OnRxCompleted](#onrxcompleted) / [ResetState](#resetstate) / [Shutdown](#shutdown)

### AcceptBridgeSession

```csharp
public static int AcceptBridgeSession(ulong ctrlEp)
```

Accepts a linearly transferred NET.USB bridge endpoint and 128 KB shared packet ring VMO from Supervisor.

| Parameter | Description |
| --- | --- |
| `ctrlEp` | Supervisor control channel endpoint. |

**Returns** RpcOk on success, or an explicit negative RPC error code.

### ActiveInDciOnController

```csharp
public static uint ActiveInDciOnController(int ctrlIndex)
```

Returns the active USB Ethernet Bulk-IN DCI on &lt;paramref name="ctrlIndex"/&gt;, or 0 if not attached to that controller.

| Parameter | Description |
| --- | --- |
| `ctrlIndex` | Zero-based xHCI controller index. |

**Returns** Active Bulk-IN DCI or 0.

### ActiveSlotOnController

```csharp
public static uint ActiveSlotOnController(int ctrlIndex)
```

Returns the active USB Ethernet Slot ID on &lt;paramref name="ctrlIndex"/&gt;, or 0 if not attached to that controller.

| Parameter | Description |
| --- | --- |
| `ctrlIndex` | Zero-based xHCI controller index. |

**Returns** Active Slot ID or 0.

### CloseBridge

```csharp
public static void CloseBridge()
```

Closes the mapped NET.USB packet ring and channel endpoint cleanly when the peer disconnects or XHCI.EXE shuts down.

### DetachIfSlot

```csharp
public static void DetachIfSlot(int ctrlIndex, uint slotId)
```

Detaches the USB Ethernet adapter when its owning xHCI slot is unplugged.

| Parameter | Description |
| --- | --- |
| `ctrlIndex` | Zero-based xHCI controller index. |
| `slotId` | Unplugged xHCI Slot ID. |

### FlushPendingTx

```csharp
public static bool FlushPendingTx()
```

Drains all queued outbound Ethernet frames from the NET.USB TX ring and submits them over Bulk-OUT to the USB Ethernet adapter.

**Returns** True when at least one outbound Ethernet frame was transmitted.

### InitializeDevice

```csharp
public static bool InitializeDevice(
    int ctrlIndex,
    ulong dmaVirtBase,
    ulong dmaIovaBase,
    uint slotId,
    uint bulkOutDci,
    uint bulkInDci,
    uint bulkOutMaxPkt,
    uint nicKind,
    ulong mac48,
    ulong vendorDeviceId
)
```

Registers an enumerated USB CDC-ECM or CDC-NCM adapter bound to &lt;paramref name="ctrlIndex"/&gt; and &lt;paramref name="slotId"/&gt;.

| Parameter | Description |
| --- | --- |
| `ctrlIndex` | Zero-based owning xHCI controller index. |
| `dmaVirtBase` | Mapped virtual base of the owning controller's DMA VMO. |
| `dmaIovaBase` | Non-identity IOMMU IOVA base of the owning controller's DMA VMO. |
| `slotId` | xHCI device Slot ID. |
| `bulkOutDci` | Configured Bulk-OUT endpoint DCI. |
| `bulkInDci` | Configured Bulk-IN endpoint DCI. |
| `bulkOutMaxPkt` | Bulk-OUT endpoint maximum packet size in bytes. |
| `nicKind` | InputNetworkProtocol.NicKindUsbCdcEcm or NicKindUsbCdcNcm. |
| `mac48` | 48-bit Ethernet MAC address in low 48 bits. |
| `vendorDeviceId` | Packed ((pid &lt;&lt; 16) \| vid) device identity. |

**Returns** True when the adapter was registered cleanly.

### MatchesRxEvent

```csharp
public static bool MatchesRxEvent(int ctrlIndex, uint slotId, uint epId)
```

Returns true when an incoming xHCI Transfer Event matches the active USB Ethernet Bulk-IN endpoint.

| Parameter | Description |
| --- | --- |
| `ctrlIndex` | Zero-based xHCI controller index. |
| `slotId` | Transfer Event Slot ID. |
| `epId` | Transfer Event Endpoint DCI. |

**Returns** True when the event belongs to the USB Ethernet RX pipe.

### OnRxCompleted

```csharp
public static void OnRxCompleted(uint actualLen)
```

Processes a completed Bulk-IN USB Ethernet transfer of &lt;paramref name="actualLen"/&gt; bytes and pushes decoded L2 Ethernet frames into the NET.USB RX ring.

| Parameter | Description |
| --- | --- |
| `actualLen` | Exact byte count received into OffNetRxBuf. |

### ResetState

```csharp
public static void ResetState()
```

Resets all USB Ethernet adapter state prior to controller enumeration.

### Shutdown

```csharp
public static void Shutdown()
```

Releases all NET.USB bridge resources during XHCI.EXE shutdown.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `BridgeRingVaddr` | `ulong` | Virtual mapping base for the 128 KB shared NET.USB packet ring VMO inside XHCI.EXE. |
| `Ndp16Signature` | `uint` | CDC-NCM 16-bit Datagram Pointer Table signature ("NCM0" little-endian). |
| `Nth16Signature` | `uint` | CDC-NCM 16-bit Transfer Header signature ("NCMH" little-endian). |
| `_bridgeRingVmo` | `ulong` | Mapped 128 KB NET.USB shared packet ring VMO handle, or 0 when unbound. |
| `_bulkInDci` | `uint` | Configured Bulk-IN endpoint Device Context Index. |
| `_bulkOutDci` | `uint` | Configured Bulk-OUT endpoint Device Context Index. |
| `_bulkOutMaxPkt` | `uint` | Maximum USB packet size of the Bulk-OUT endpoint (used for ZLP termination). |
| `_ctrlIndex` | `int` | Owning xHCI controller index (-1 when detached). |
| `_dmaIovaBase` | `ulong` | Non-identity IOMMU IOVA base of the owning controller's 512 KB DMA VMO. |
| `_dmaVirtBase` | `ulong` | Mapped virtual base of the owning controller's 512 KB DMA VMO. |
| `_ncmTxSeq` | `ushort` | Monotonic 16-bit sequence counter for outbound CDC-NCM NTH16 headers. |
| `_slotId` | `uint` | Owning xHCI device Slot ID. |

### DecodeNcmRxBlock

```csharp
private static void DecodeNcmRxBlock(ulong ntbAddr, uint ntbLen)
```

Parses a CDC-NCM 16-bit NTB (NTH16 + chained NDP16 datagram tables) and pushes each valid Ethernet frame into the NET.USB RX ring.

| Parameter | Description |
| --- | --- |
| `ntbAddr` | Mapped virtual address of the received NTB buffer. |
| `ntbLen` | Exact received byte length of the Bulk-IN transfer. |

### EncodeNcmTxBlock

```csharp
private static uint EncodeNcmTxBlock(ulong frameSrc, uint frameLen, ulong dstBuf)
```

Encodes one raw Ethernet frame into a single-datagram CDC-NCM 16-bit NTB (NTH16 + NDP16 + payload).

| Parameter | Description |
| --- | --- |
| `frameSrc` | Source mapped virtual address of the raw L2 Ethernet frame. |
| `frameLen` | Byte length of the Ethernet frame (14..1522). |
| `dstBuf` | Destination mapped virtual address in OffNetTxBuf (at least 4 KB). |

**Returns** Total byte length of the encoded CDC-NCM NTB transfer block.

### PushRxFrameToBridge

```csharp
private static void PushRxFrameToBridge(ulong frameAddr, uint frameLen)
```

Copies one raw L2 Ethernet frame into the next available NET.USB RX ring slot and signals NET.EXE.

| Parameter | Description |
| --- | --- |
| `frameAddr` | Mapped virtual address of the received L2 Ethernet frame. |
| `frameLen` | Byte length of the Ethernet frame (14..1522). |
