[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.UsbNetBridgeDevice`

**Declared access** `public`

Bridges raw L2 Ethernet II frames between NET.EXE and a USB CDC-ECM or CDC-NCM adapter hosted in XHCI.EXE over the shared 128 KB NET.USB packet ring.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `LastInitError` | `ulong` | Diagnostic initialization error code (0 on success). |
| `Mac48` | `ulong` | Hardware 48-bit Ethernet MAC address reported by XHCI.EXE. |
| `RxIrqHandle` | `ulong` | Notification channel endpoint handle signaled by XHCI.EXE whenever RX frames arrive. |
| `RxPackets` | `ulong` | Cumulative number of Ethernet frames received over NET.USB. |
| `TxPackets` | `ulong` | Cumulative number of Ethernet frames transmitted over NET.USB. |
| `VendorDeviceId` | `ulong` | Packed USB Vendor (low 16) and Product (high 16) identifier. |

[Initialize](#initialize) / [RecycleRxBuffer](#recyclerxbuffer) / [Shutdown](#shutdown) / [TransmitFrame](#transmitframe) / [TryPopRxFrame](#trypoprxframe) / [VerifyNcmFramingSelfTest](#verifyncmframingselftest)

### Initialize

```csharp
public static bool Initialize(
    ulong bridgeEp,
    ulong ringVmo,
    ulong mac48,
    ulong vendorDeviceId
)
```

Maps the 128 KB NET.USB packet ring VMO and binds the notification channel endpoint connected to XHCI.EXE.

| Parameter | Description |
| --- | --- |
| `bridgeEp` | Channel endpoint handle connected to XHCI.EXE. |
| `ringVmo` | Derived RW grant for the 128 KB NET.USB packet ring VMO. |
| `mac48` | 48-bit Ethernet MAC address. |
| `vendorDeviceId` | Packed USB vendor/product ID. |

**Returns** True when the bridge mapped and verified cleanly.

### RecycleRxBuffer

```csharp
public static void RecycleRxBuffer(ushort descIdx)
```

Advances RxReadSeq in the NET.USB shared ring to release the consumed RX frame slot.

| Parameter | Description |
| --- | --- |
| `descIdx` | Slot index previously returned by &lt;see cref="TryPopRxFrame"/&gt;. |

### Shutdown

```csharp
public static void Shutdown()
```

Unmaps the 128 KB NET.USB ring VMO and revokes the notification channel endpoint.

### TransmitFrame

```csharp
public static bool TransmitFrame(ulong ethPtr, uint ethLen)
```

Enqueues one raw L2 Ethernet II frame into the NET.USB TX ring and signals XHCI.EXE.

| Parameter | Description |
| --- | --- |
| `ethPtr` | Virtual address of the raw L2 Ethernet frame bytes. |
| `ethLen` | Exact byte length of the Ethernet frame (14..1522). |

**Returns** True when the frame was enqueued cleanly.

### TryPopRxFrame

```csharp
public static bool TryPopRxFrame(
    out ulong outEthPtr,
    out uint outEthLen,
    out ushort outDescIdx
)
```

Peeks the next unread Ethernet II frame from the NET.USB RX ring.

| Parameter | Description |
| --- | --- |
| `outEthPtr` | Receives the virtual address of the Ethernet II frame payload. |
| `outEthLen` | Receives the byte length of the Ethernet II frame. |
| `outDescIdx` | Receives the RX ring slot index to advance via &lt;see cref="RecycleRxBuffer"/&gt;. |

**Returns** True when a received Ethernet frame was available.

### VerifyNcmFramingSelfTest

```csharp
public static bool VerifyNcmFramingSelfTest(ulong scratchAddr)
```

Verifies CDC-NCM NTH16/NDP16 multi-datagram framing and parsing inside a 4 KB scratch buffer.

| Parameter | Description |
| --- | --- |
| `scratchAddr` | Mapped writable 4 KB scratch buffer. |

**Returns** True when round-trip NTH16/NDP16 framing matches exact datagram boundaries and bytes.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `Ndp16Signature` | `uint` | CDC-NCM 16-bit Datagram Pointer Table signature ("NCM0" little-endian). |
| `Nth16Signature` | `uint` | CDC-NCM 16-bit Transfer Header signature ("NCMH" little-endian). |
| `SharedRingVirtBase` | `ulong` | Virtual mapping base for the 128 KB shared NET.USB packet ring VMO inside NET.EXE. |
| `_ringVmo` | `ulong` | Mapped 128 KB shared NET.USB packet ring VMO handle. |
