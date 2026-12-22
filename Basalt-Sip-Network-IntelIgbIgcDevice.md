[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.IntelIgbIgcDevice`

**Declared access** `public`

Drives Intel igb and igc PCIe Ethernet controllers (82576, I350, I210, I211, I225, I226) behind hardware IOMMU DMA and MSI-X/MSI interrupts.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `LastInitError` | `ulong` | Diagnostic initialization error code (0 on success). |
| `Mac48` | `ulong` | Hardware 48-bit Ethernet MAC address packed little-endian (byte 0 in low 8 bits). |
| `RxIrqHandle` | `ulong` | Kernel-mediated MSI-X or MSI IRQ event handle bound to vector 0. |
| `RxPackets` | `ulong` | Cumulative number of Ethernet frames received from hardware RX DMA. |
| `TxPackets` | `ulong` | Cumulative number of Ethernet frames transmitted over hardware TX DMA. |
| `VendorDeviceId` | `ulong` | Packed PCI Vendor (low 16) and Device (high 16) identifier. |

[Initialize](#initialize) / [MaskInterrupt](#maskinterrupt) / [RearmInterrupt](#rearminterrupt) / [RecycleRxBuffer](#recyclerxbuffer) / [Shutdown](#shutdown) / [TransmitFrame](#transmitframe) / [TryPopRxFrame](#trypoprxframe)

### Initialize

```csharp
public static bool Initialize(
    ulong devCap,
    ulong vendorDeviceId,
    ulong msixVectors
)
```

Initializes the Intel igb/igc controller behind IOMMU DMA and vector 0 interrupts and enables RXQ0/TXQ0.

| Parameter | Description |
| --- | --- |
| `devCap` | Derived DeviceCap lease handle. |
| `vendorDeviceId` | Packed PCI Vendor/Device ID from Supervisor. |
| `msixVectors` | MSI-X vector count reported by BasaltBootInfo. |

**Returns** True when the NIC initialized cleanly and RXQ0/TXQ0 are enabled.

### MaskInterrupt

```csharp
public static void MaskInterrupt()
```

Masks igb/igc interrupt delivery during active masked-poll RX burst draining.

### RearmInterrupt

```csharp
public static void RearmInterrupt()
```

Acknowledges EICR or legacy ICR and re-enables EIMS or IMS vector 0 before blocking on WaitSetWait.

### RecycleRxBuffer

```csharp
public static void RecycleRxBuffer(ushort descIdx)
```

Restores the packet buffer IOVA in the Advanced RX descriptor and advances RDT0 to return &lt;paramref name="descIdx"/&gt; to hardware RX ownership.

| Parameter | Description |
| --- | --- |
| `descIdx` | RX descriptor slot index (0..15). |

### Shutdown

```csharp
public static void Shutdown()
```

Disables RXQ0/TXQ0 and releases the IRQ handle, IOMMU DMA binding, and DeviceCap lease.

### TransmitFrame

```csharp
public static bool TransmitFrame(ulong ethPtr, uint ethLen)
```

Transmits one raw L2 Ethernet II frame over igb/igc TXQ0.

| Parameter | Description |
| --- | --- |
| `ethPtr` | Virtual address of the raw L2 Ethernet frame bytes. |
| `ethLen` | Exact byte length of the Ethernet frame (14..1522). |

**Returns** True when the hardware TX descriptor completed with DD=1.

### TryPopRxFrame

```csharp
public static bool TryPopRxFrame(
    out ulong outEthPtr,
    out uint outEthLen,
    out ushort outDescIdx
)
```

Pops one completed Ethernet II frame from igb/igc RXQ0 Advanced One-Buffer descriptor ring if DD=1.

| Parameter | Description |
| --- | --- |
| `outEthPtr` | Receives the virtual address of the Ethernet II frame payload. |
| `outEthLen` | Receives the byte length of the Ethernet II frame. |
| `outDescIdx` | Receives the RX descriptor index to recycle via &lt;see cref="RecycleRxBuffer"/&gt;. |

**Returns** True when a completed RX Ethernet frame was dequeued.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `Bar0VirtBase` | `ulong` | Virtual mapping base for PCIe BAR 0 MMIO registers (128 KB). |
| `DmaIovaBase` | `ulong` | Non-identity IOMMU IOVA base for the 128 KB DMA VMO. |
| `DmaVirtBase` | `ulong` | Virtual mapping base for the 128 KB descriptor and packet DMA VMO. |
| `DmaVmoBytes` | `ulong` | Total byte length of the DMA VMO (128 KB). |
| `OffRxBufBase` | `ulong` | Base offset of the 16 x 2 KB RX packet buffers inside the DMA VMO. |
| `OffRxDesc` | `ulong` | Offset of the 16-entry RXQ0 descriptor ring inside the DMA VMO. |
| `OffTxBufBase` | `ulong` | Base offset of the 16 x 2 KB TX packet buffers inside the DMA VMO. |
| `OffTxDesc` | `ulong` | Offset of the 16-entry TXQ0 descriptor ring inside the DMA VMO. |
| `PacketSlotStride` | `ulong` | Byte stride of each RX and TX packet buffer (2 KB). |
| `RingMask` | `uint` | Ring index wrap bitmask. |
| `RingSlots` | `uint` | Number of descriptors in both RX and TX queue 0 rings. |
| `_devCap` | `ulong` | Derived DeviceCap lease handle for the Intel igb/igc endpoint. |
| `_dmaVmo` | `ulong` | 128 KB DMA VMO handle bound into the NIC IOMMU domain. |
| `_msixActive` | `bool` | True when hardware MSI-X extended interrupt registers (EICR/EIMS/EIAC/EIAM) are active. |
| `_rxCur` | `uint` | Next software RX descriptor index to inspect for DD=1. |
| `_txTail` | `uint` | Next software TX descriptor index to enqueue. |
