[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.NetLinkManager`

**Declared access** `public`

Unified L2 Ethernet link manager abstracting VirtIO-Net, Intel e1000e, Intel igb/igc, Realtek PCIe, and USB CDC-ECM/NCM adapters behind one zero-copy frame interface.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `RxPackets` | `ulong` | `get` | Cumulative number of Ethernet frames received across the active backend. |
| `TxPackets` | `ulong` | `get` | Cumulative number of Ethernet frames transmitted across the active backend. |

| Field | Type | Description |
| --- | --- | --- |
| `ActiveNicKind` | `uint` | Active NIC driver kind constant from InputNetworkProtocol.NicKind\*. |
| `LastInitError` | `ulong` | Diagnostic initialization error code (0 on success). |
| `Mac48` | `ulong` | Hardware 48-bit Ethernet MAC address packed little-endian. |
| `RxIrqHandle` | `ulong` | Kernel-mediated RX interrupt or NET.USB notification handle for tickless WaitSetWait blocking. |
| `TscHz` | `ulong` | Calibrated CPU TSC frequency in Hertz used for bounded protocol timeouts and TCP RTOs. |
| `TxBuildScratchVirt` | `ulong` | Virtual base address of the dedicated 4 KB Ethernet TX assembly scratch buffer usable across all NIC backends. |
| `VendorDeviceId` | `ulong` | Packed Vendor/Device identifier reported by the active NIC backend. |

[Initialize](#initialize) / [MaskRxInterrupt](#maskrxinterrupt) / [RearmRxInterrupt](#rearmrxinterrupt) / [RecycleRxBuffer](#recyclerxbuffer) / [Shutdown](#shutdown) / [TransmitFrame](#transmitframe) / [TryPopRxFrame](#trypoprxframe) / [WaitForRxFrameTimed](#waitforrxframetimed)

### Initialize

```csharp
public static bool Initialize(
    uint nicKind,
    ulong primaryHandle,
    ulong secondaryHandle,
    ulong vendorDeviceId,
    ulong argBar0OrMac,
    ulong bar2Size,
    ulong msixVectors,
    ulong tscHz
)
```

Initializes the selected PCIe or USB Ethernet NIC backend and allocates the shared 4 KB TX assembly scratch VMO.

| Parameter | Description |
| --- | --- |
| `nicKind` | InputNetworkProtocol.NicKind\* selector passed by Supervisor. |
| `primaryHandle` | PCIe DeviceCap lease (for PCIe NICs) or NET.USB bridge channel endpoint (for USB NICs). |
| `secondaryHandle` | NET.USB 128 KB ring VMO grant (for USB NICs), or 0 for PCIe NICs. |
| `vendorDeviceId` | Packed vendor/device ID. |
| `argBar0OrMac` | BAR 0 size for PCIe NICs or 48-bit MAC address for USB NICs. |
| `bar2Size` | BAR 2 size for PCIe NICs. |
| `msixVectors` | MSI-X vector count for PCIe NICs. |
| `tscHz` | Calibrated TSC frequency in Hz. |

**Returns** True when the NIC initialized and entered active link state.

### MaskRxInterrupt

```csharp
public static void MaskRxInterrupt()
```

Masks NIC RX interrupts during active masked-poll RX burst draining.

### RearmRxInterrupt

```csharp
public static void RearmRxInterrupt()
```

Acknowledges and rearms NIC RX interrupts before blocking on WaitSetWait.

### RecycleRxBuffer

```csharp
public static void RecycleRxBuffer(ushort descIdx)
```

Returns a consumed RX frame slot back to the active NIC backend.

| Parameter | Description |
| --- | --- |
| `descIdx` | Backend descriptor slot index returned by &lt;see cref="TryPopRxFrame"/&gt;. |

### Shutdown

```csharp
public static void Shutdown()
```

Shuts down the active NIC backend and unmaps the TX scratch VMO.

### TransmitFrame

```csharp
public static bool TransmitFrame(ulong ethPtr, uint ethLen)
```

Transmits one raw L2 Ethernet II frame through the active NIC backend.

| Parameter | Description |
| --- | --- |
| `ethPtr` | Virtual address of the Ethernet frame bytes. |
| `ethLen` | Exact byte length of the Ethernet frame (14..1522). |

**Returns** True when the frame transmitted cleanly.

### TryPopRxFrame

```csharp
public static bool TryPopRxFrame(
    out ulong outEthPtr,
    out uint outEthLen,
    out ushort outDescIdx
)
```

Pops one received L2 Ethernet II frame from the active NIC backend without blocking.

| Parameter | Description |
| --- | --- |
| `outEthPtr` | Receives virtual address of the Ethernet frame payload. |
| `outEthLen` | Receives byte length of the Ethernet frame. |
| `outDescIdx` | Receives backend descriptor index to recycle via &lt;see cref="RecycleRxBuffer"/&gt;. |

**Returns** True when a frame was dequeued.

### WaitForRxFrameTimed

```csharp
public static bool WaitForRxFrameTimed(
    ulong timeoutMs,
    out ulong outEthPtr,
    out uint outEthLen,
    out ushort outDescIdx
)
```

Waits ticklessly on &lt;see cref="RxIrqHandle"/&gt; up to &lt;paramref name="timeoutMs"/&gt; milliseconds until one raw L2 Ethernet frame arrives.

| Parameter | Description |
| --- | --- |
| `timeoutMs` | Maximum wait duration in milliseconds (0 uses 1000 ms). |
| `outEthPtr` | Receives virtual address of the Ethernet frame payload. |
| `outEthLen` | Receives byte length of the Ethernet frame. |
| `outDescIdx` | Receives backend descriptor slot index to recycle. |

**Returns** True when an Ethernet frame arrived before the deadline expired.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_scratchVmo` | `ulong` | Backing 4 KB VMO handle for &lt;see cref="TxBuildScratchVirt"/&gt;. |
