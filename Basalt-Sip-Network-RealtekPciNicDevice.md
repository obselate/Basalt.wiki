[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Network](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Network)

# `Basalt.Sip.Network.RealtekPciNicDevice`

**Declared access** `public`

Drives Realtek PCIe Ethernet controllers (RTL8111, RTL8168, RTL8125, RTL8126) behind hardware IOMMU DMA and MSI-X/MSI interrupts.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `LastInitError` | `ulong` | Diagnostic initialization error code (0 on success). |
| `Mac48` | `ulong` | Hardware 48-bit Ethernet MAC address packed little-endian. |
| `RxIrqHandle` | `ulong` | Kernel-mediated MSI-X or MSI IRQ event handle bound to vector 0. |
| `RxPackets` | `ulong` | Cumulative number of Ethernet frames received from hardware RX DMA. |
| `TxPackets` | `ulong` | Cumulative number of Ethernet frames transmitted over hardware TX DMA. |
| `VendorDeviceId` | `ulong` | Packed PCI Vendor (low 16) and Device (high 16) identifier. |

[Initialize](#initialize) / [MaskInterrupt](#maskinterrupt) / [RearmInterrupt](#rearminterrupt) / [RecycleRxBuffer](#recyclerxbuffer) / [Shutdown](#shutdown) / [TransmitFrame](#transmitframe) / [TryPopRxFrame](#trypoprxframe) / [VerifyDescriptorRingSelfTest](#verifydescriptorringselftest)

### Initialize

```csharp
public static bool Initialize(ulong devCap, ulong vendorDeviceId, ulong bar2Size)
```

Initializes the Realtek PCIe NIC behind IOMMU DMA and vector 0 interrupts and arms 16 RX descriptors.

| Parameter | Description |
| --- | --- |
| `devCap` | Derived DeviceCap lease handle. |
| `vendorDeviceId` | Packed PCI Vendor/Device ID from Supervisor. |
| `bar2Size` | Page-rounded BAR 2 byte length from BasaltBootInfo. |

**Returns** True when the NIC initialized cleanly.

### MaskInterrupt

```csharp
public static void MaskInterrupt()
```

Masks Realtek RX/TX interrupts during active masked-poll RX burst draining.

### RearmInterrupt

```csharp
public static void RearmInterrupt()
```

Acknowledges pending ISR status bits and re-enables ROK/TOK interrupts.

### RecycleRxBuffer

```csharp
public static void RecycleRxBuffer(ushort descIdx)
```

Re-arms RX descriptor &lt;paramref name="descIdx"/&gt; with OWN and EOR (for the final slot) for hardware DMA reuse.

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

Transmits one raw L2 Ethernet II frame over the Realtek normal-priority TX descriptor ring.

| Parameter | Description |
| --- | --- |
| `ethPtr` | Virtual address of the raw L2 Ethernet frame bytes. |
| `ethLen` | Exact byte length of the Ethernet frame (14..1522). |

**Returns** True when the NIC cleared OWN on the submitted TX descriptor.

### TryPopRxFrame

```csharp
public static bool TryPopRxFrame(
    out ulong outEthPtr,
    out uint outEthLen,
    out ushort outDescIdx
)
```

Pops one completed Ethernet II frame from the Realtek RX ring if OWN is clear.

| Parameter | Description |
| --- | --- |
| `outEthPtr` | Receives the virtual address of the Ethernet II frame payload. |
| `outEthLen` | Receives the byte length of the Ethernet II frame (minus 4-byte FCS). |
| `outDescIdx` | Receives the RX descriptor index to recycle via &lt;see cref="RecycleRxBuffer"/&gt;. |

**Returns** True when a completed RX frame was dequeued.

### VerifyDescriptorRingSelfTest

```csharp
public static bool VerifyDescriptorRingSelfTest(ulong scratchAddr)
```

Verifies Realtek RX/TX descriptor ring OWN/EOR/FS/LS bit layouts and 64-bit IOVA encoding in an isolated scratch buffer.

| Parameter | Description |
| --- | --- |
| `scratchAddr` | Mapped writable 4 KB scratch buffer. |

**Returns** True when all descriptor encoding invariants match hardware expectations.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `DescEor` | `uint` | Descriptor end-of-ring wrap marker set on the final slot (EOR). |
| `DescFs` | `uint` | Descriptor first-segment marker for TX frames (FS). |
| `DescLs` | `uint` | Descriptor last-segment marker for TX frames (LS). |
| `DescOwn` | `uint` | Descriptor ownership bit transferred to NIC DMA hardware (OWN). |
| `DmaIovaBase` | `ulong` | Non-identity IOMMU IOVA base for the 128 KB DMA VMO. |
| `DmaVirtBase` | `ulong` | Virtual mapping base for the 128 KB descriptor and packet DMA VMO. |
| `DmaVmoBytes` | `ulong` | Total byte length of the DMA VMO (128 KB). |
| `MmioVirtBase` | `ulong` | Virtual mapping base for the Realtek MMIO BAR (BAR 2 standard, BAR 0 fallback). |
| `OffRxBufBase` | `ulong` | Base offset of the 16 x 2 KB RX packet buffers inside the DMA VMO. |
| `OffRxDesc` | `ulong` | Offset of the 16-entry RX descriptor ring inside the DMA VMO. |
| `OffTxBufBase` | `ulong` | Base offset of the 16 x 2 KB TX packet buffers inside the DMA VMO. |
| `OffTxDesc` | `ulong` | Offset of the 16-entry TX descriptor ring inside the DMA VMO. |
| `PacketSlotStride` | `ulong` | Byte stride of each RX and TX packet buffer (2 KB). |
| `RingMask` | `uint` | Ring index wrap bitmask. |
| `RingSlots` | `uint` | Number of descriptors in both RX and TX rings. |
| `_devCap` | `ulong` | Derived DeviceCap lease handle. |
| `_dmaVmo` | `ulong` | 128 KB DMA VMO handle bound into the NIC IOMMU domain. |
| `_isRtl8125` | `bool` | True when the active controller uses RTL8125/8126 2.5G/5G register offsets. |
| `_rxCur` | `uint` | Next software RX descriptor index to inspect. |
| `_txTail` | `uint` | Next software TX descriptor index to enqueue. |

### InitRxRingInMemory

```csharp
private static void InitRxRingInMemory(ulong ringAddr, ulong bufIovaBase)
```

Populates a 16-entry Realtek RX descriptor ring at &lt;paramref name="ringAddr"/&gt; pointing to contiguous 2 KB buffers at &lt;paramref name="bufIovaBase"/&gt;.

| Parameter | Description |
| --- | --- |
| `ringAddr` | Virtual address of the 256-byte RX descriptor array. |
| `bufIovaBase` | Starting 64-bit IOVA of the 16 x 2 KB RX buffers. |

### MaskInterrupts

```csharp
private static void MaskInterrupts()
```

Masks all Realtek interrupt sources across RTL8168 and RTL8125 register layouts.

### WriteTxDescriptor

```csharp
private static void WriteTxDescriptor(
    ulong descAddr,
    ulong bufIova,
    uint frameLen,
    bool isEndOfRing
)
```

Writes one 16-byte Realtek TX descriptor with OWN, FS, LS, optional EOR, byte length, and 64-bit IOVA.

| Parameter | Description |
| --- | --- |
| `descAddr` | Virtual address of the 16-byte TX descriptor slot. |
| `bufIova` | 64-bit IOVA of the packet buffer. |
| `frameLen` | Ethernet frame byte length. |
| `isEndOfRing` | True when writing the final descriptor slot (sets EOR). |
