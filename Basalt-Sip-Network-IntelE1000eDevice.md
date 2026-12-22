[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.IntelE1000eDevice`

**Declared access** `public`

Drives Intel e1000e PCIe Gigabit Ethernet controllers (82574L, I217, I218, I219) behind hardware IOMMU DMA and MSI-X/MSI interrupts.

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

Initializes the Intel e1000e controller behind IOMMU DMA and vector 0 interrupts and arms 16 RX descriptors.

| Parameter | Description |
| --- | --- |
| `devCap` | Derived DeviceCap lease handle. |
| `vendorDeviceId` | Packed PCI Vendor/Device ID from Supervisor. |
| `msixVectors` | MSI-X vector count reported by BasaltBootInfo. |

**Returns** True when the NIC initialized cleanly and RX/TX rings are enabled.

### MaskInterrupt

```csharp
public static void MaskInterrupt()
```

Masks all e1000e interrupt causes during active masked-poll RX burst draining.

### RearmInterrupt

```csharp
public static void RearmInterrupt()
```

Acknowledges pending e1000e interrupt causes by reading ICR and re-enables IMS before blocking on WaitSetWait.

### RecycleRxBuffer

```csharp
public static void RecycleRxBuffer(ushort descIdx)
```

Clears descriptor status and advances RDT to return &lt;paramref name="descIdx"/&gt; to hardware RX ownership.

| Parameter | Description |
| --- | --- |
| `descIdx` | RX descriptor slot index (0..15). |

### Shutdown

```csharp
public static void Shutdown()
```

Disables RX/TX engines and releases the IRQ handle, IOMMU DMA binding, and DeviceCap lease.

### TransmitFrame

```csharp
public static bool TransmitFrame(ulong ethPtr, uint ethLen)
```

Transmits one raw L2 Ethernet II frame over the Intel e1000e legacy TX descriptor ring.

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

Pops one completed Ethernet II frame from the e1000e RX ring if DD=1.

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
| `OffRxDesc` | `ulong` | Offset of the 16-entry RX descriptor ring inside the DMA VMO. |
| `OffTxBufBase` | `ulong` | Base offset of the 16 x 2 KB TX packet buffers inside the DMA VMO. |
| `OffTxDesc` | `ulong` | Offset of the 16-entry TX descriptor ring inside the DMA VMO. |
| `PacketSlotStride` | `ulong` | Byte stride of each RX and TX packet buffer (2 KB). |
| `RingMask` | `uint` | Ring index wrap bitmask. |
| `RingSlots` | `uint` | Number of descriptors in both RX and TX legacy rings (power of two). |
| `_devCap` | `ulong` | Derived DeviceCap lease handle for the Intel e1000e endpoint. |
| `_dmaVmo` | `ulong` | 128 KB DMA VMO handle bound into the NIC IOMMU domain. |
| `_rxCur` | `uint` | Next software RX descriptor index to inspect for DD=1. |
| `_txTail` | `uint` | Next software TX descriptor index to enqueue. |

### ReadEepromWord

```csharp
private static ushort ReadEepromWord(uint wordAddr)
```

Reads one 16-bit word from the Intel NVM via the EERD register (0x0014).

| Parameter | Description |
| --- | --- |
| `wordAddr` | EEPROM word index (0..2). |

**Returns** 16-bit EEPROM word, or 0 on timeout.

### ReadMacAddress

```csharp
private static ulong ReadMacAddress()
```

Reads the 48-bit MAC address from RAL0/RAH0 or falls back to EERD EEPROM words 0..2.

**Returns** Packed 48-bit Ethernet MAC address.
