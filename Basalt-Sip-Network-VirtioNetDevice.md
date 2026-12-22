[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.VirtioNetDevice`

**Declared access** `public`

Drives modern VirtIO 1.0 PCIe virtio-net-pci behind Intel VT-d DMA and remapped MSI-X RX/TX split virtqueues.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Bar4VirtBase` | `ulong` | Virtual mapping base for PCIe BAR 4 (16 KB VirtIO modern capability aperture). |
| `DmaIovaBase` | `ulong` | Non-identity VT-d IOVA base for the 128 KB VirtIO-Net DMA VMO. |
| `DmaVirtBase` | `ulong` | Virtual mapping base for the 128 KB VirtIO-Net queue and packet DMA VMO. |
| `DmaVmoBytes` | `ulong` | Byte length of the VirtIO-Net DMA VMO (128 KB). |
| `LastInitError` | `ulong` | Diagnostic initialization error code (0 on success). |
| `Mac48` | `ulong` | Hardware 48-bit Ethernet MAC address packed little-endian (byte 0 in low 8 bits). |
| `RxIrqHandle` | `ulong` | Kernel-mediated MSI-X IRQ event handle for VirtIO RX queue 0. |
| `RxPackets` | `ulong` | Cumulative number of Ethernet frames received from hardware RX DMA. |
| `TxBuildScratchVirt` | `ulong` | Virtual scratch buffer inside the DMA VMO used by Ipv4Stack for Ethernet frame assembly (2 KB). |
| `TxPackets` | `ulong` | Cumulative number of Ethernet frames transmitted over hardware TX DMA. |
| `VendorDeviceId` | `ulong` | Packed PCI Vendor (low 16) and Device (high 16) identifier for virtio-net-pci. |

[Initialize](#initialize) / [MaskInterrupt](#maskinterrupt) / [RearmInterrupt](#rearminterrupt) / [RecycleRxBuffer](#recyclerxbuffer) / [Shutdown](#shutdown) / [TransmitFrame](#transmitframe) / [TryPopRxFrame](#trypoprxframe)

### Initialize

```csharp
public static bool Initialize(ulong devCap)
```

Initializes virtio-net-pci behind Intel VT-d DMA and MSI-X and pre-posts 16 RX DMA buffers.

| Parameter | Description |
| --- | --- |
| `devCap` | Derived DeviceCap lease for virtio-net-pci. |

**Returns** True when hardware bring-up succeeded and RX/TX queues are active.

### MaskInterrupt

```csharp
public static void MaskInterrupt()
```

Sets VRING_AVAIL_F_NO_INTERRUPT on RX virtqueue 0 to suppress per-packet interrupts during burst draining.

### RearmInterrupt

```csharp
public static void RearmInterrupt()
```

Clears VRING_AVAIL_F_NO_INTERRUPT on RX virtqueue 0 so hardware delivers an MSI-X interrupt when the next frame arrives.

### RecycleRxBuffer

```csharp
public static void RecycleRxBuffer(ushort descIdx)
```

Re-posts an RX descriptor slot to RX virtqueue 0 and notifies the device.

| Parameter | Description |
| --- | --- |
| `descIdx` | RX buffer slot index (0..15) previously returned by &lt;see cref="TryPopRxFrame"/&gt;. |

### Shutdown

```csharp
public static void Shutdown()
```

Resets virtio-net-pci and releases all MSI-X IRQ handles, VT-d DMA bindings, and device capabilities.

### TransmitFrame

```csharp
public static bool TransmitFrame(ulong ethPtr, uint ethLen)
```

Transmits one raw L2 Ethernet II frame over TX virtqueue 1 with a 12-byte zeroed VirtIO 1.0 header.

| Parameter | Description |
| --- | --- |
| `ethPtr` | Virtual address of the raw L2 Ethernet frame bytes. |
| `ethLen` | Exact byte length of the Ethernet frame (14..1514). |

**Returns** True when the hardware TX descriptor completed cleanly.

### TryPopRxFrame

```csharp
public static bool TryPopRxFrame(
    out ulong outEthPtr,
    out uint outEthLen,
    out ushort outDescIdx
)
```

Pops one completed Ethernet II frame from RX virtqueue 0 if available.

| Parameter | Description |
| --- | --- |
| `outEthPtr` | Receives the virtual address of the Ethernet II frame payload (past the 12-byte VirtIO header). |
| `outEthLen` | Receives the byte length of the Ethernet II frame. |
| `outDescIdx` | Receives the RX descriptor slot index to recycle via &lt;see cref="RecycleRxBuffer"/&gt;. |

**Returns** True when a received Ethernet frame was dequeued.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `OffRxAvail` | `ulong` | Offset of the RX available ring inside the DMA VMO. |
| `OffRxBufBase` | `ulong` | Base offset of the 16 RX packet buffers inside the DMA VMO. |
| `OffRxDesc` | `ulong` | Offset of the RX descriptor table inside the DMA VMO. |
| `OffRxUsed` | `ulong` | Offset of the RX used ring inside the DMA VMO. |
| `OffTxAvail` | `ulong` | Offset of the TX available ring inside the DMA VMO. |
| `OffTxBufBase` | `ulong` | Base offset of the 16 TX packet buffers inside the DMA VMO. |
| `OffTxDesc` | `ulong` | Offset of the TX descriptor table inside the DMA VMO. |
| `OffTxUsed` | `ulong` | Offset of the TX used ring inside the DMA VMO. |
| `PacketSlotCount` | `ushort` | Number of pre-posted RX and TX packet slots. |
| `PacketSlotStride` | `ulong` | Byte stride of each RX and TX packet buffer (2 KB). |
| `VirtioNetHdrBytes` | `uint` | VirtIO 1.0 virtio_net_hdr_v1 byte length when VIRTIO_F_VERSION_1 is negotiated. |
| `_cfgIrq` | `ulong` | Kernel-mediated MSI-X IRQ event handle for VirtIO config vector 0. |
| `_devCap` | `ulong` | Derived DeviceCap lease handle for virtio-net-pci. |
| `_dmaVmo` | `ulong` | 128 KB DMA VMO handle bound into the NIC's IOMMU domain. |
| `_nextTxSlot` | `ushort` | Next TX packet slot index (0..15). |
| `_rxAvailIdx` | `ushort` | Next RX available ring index. |
| `_rxLastUsed` | `ushort` | Last observed RX used ring index. |
| `_rxNotifyVirt` | `ulong` | Ring-3 MMIO virtual address for kicking RX queue 0. |
| `_rxQueueSize` | `ushort` | Hardware RX virtqueue size reported by COMMON_CFG. |
| `_txAvailIdx` | `ushort` | Next TX available ring index. |
| `_txIrq` | `ulong` | Kernel-mediated MSI-X IRQ event handle for VirtIO TX queue 1. |
| `_txLastUsed` | `ushort` | Last observed TX used ring index. |
| `_txNotifyVirt` | `ulong` | Ring-3 MMIO virtual address for kicking TX queue 1. |
| `_txQueueSize` | `ushort` | Hardware TX virtqueue size reported by COMMON_CFG. |

### ConfigureVirtqueue

```csharp
private static bool ConfigureVirtqueue(
    ushort qIdx,
    ulong descOff,
    ulong availOff,
    ulong usedOff,
    ushort msixVec,
    out ushort outQSize,
    out ulong outNotifyVirt
)
```

Programs one VirtIO 1.0 split virtqueue in BAR 4 COMMON_CFG and binds its MSI-X vector.

| Parameter | Description |
| --- | --- |
| `qIdx` | Virtqueue index (0=RX, 1=TX). |
| `descOff` | Descriptor table byte offset inside DMA VMO. |
| `availOff` | Available ring byte offset inside DMA VMO. |
| `usedOff` | Used ring byte offset inside DMA VMO. |
| `msixVec` | MSI-X vector number assigned to this virtqueue. |
| `outQSize` | Receives the hardware queue size. |
| `outNotifyVirt` | Receives the mapped MMIO doorbell address in BAR 4 NOTIFY_CFG. |

**Returns** True when the virtqueue enabled cleanly.

### PostRxDescriptor

```csharp
private static void PostRxDescriptor(ushort slot)
```

Publishes one device-writable 2048-byte RX packet descriptor into RX virtqueue 0.

| Parameter | Description |
| --- | --- |
| `slot` | RX descriptor slot index (0..15). |
