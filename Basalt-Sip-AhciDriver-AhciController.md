[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.AhciDriver](https://github.com/obselate/Basalt/wiki/Basalt-Sip-AhciDriver)

# `Basalt.Sip.AhciDriver.AhciController`

**Declared access** `public`

Hardware PCIe AHCI 1.3.1 controller driver performing BIOS handoff, port discovery, ATA IDENTIFY, GPT BasaltFS partition scoping, and 64-bit PRDT scatter-gather DMA over IOMMU.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `AbarBase` | `ulong` | Fixed Ring-3 virtual address where PCIe AHCI ABAR (BAR 5 or fallback BAR 0) is mapped uncacheable RW+NX. |
| `MaxPrdtPages` | `ulong` | Maximum 4 KB PRDT scatter-gather pages submitted in one AHCI DMA EXT command (512 KB). |
| `WorkIova` | `ulong` | Non-identity 4 GB I/O virtual base address bound for the 16 KB AHCI workspace VMO. |
| `WorkVaddr` | `ulong` | Fixed Ring-3 virtual address where the 16 KB AHCI command-list, FIS, command-table, and scratch VMO is mapped. |
| `WorkVmoBytes` | `ulong` | Total byte size of the AHCI DMA workspace VMO (four 4 KB pages). |

[CleanupHardware](#cleanuphardware) / [Initialize](#initialize) / [InspectPartitionSafety](#inspectpartitionsafety) / [StopPort](#stopport) / [SubmitDmaExt](#submitdmaext) / [SubmitFlushExt](#submitflushext)

### CleanupHardware

```csharp
public static void CleanupHardware(ulong devCap, ulong workVmo, ulong hbaIrq)
```

Unbinds and revokes the AHCI workspace VMO and interrupt event capability.

| Parameter | Description |
| --- | --- |
| `devCap` | Leased AHCI DeviceCap handle. |
| `workVmo` | Workspace VMO handle, or 0. |
| `hbaIrq` | Bound IrqEvent handle, or 0. |

### Initialize

```csharp
public static int Initialize(
    ulong devCap,
    ulong abarIndex,
    ulong tscHz,
    DiskProvisionGuard provGuard,
    out ulong outAbarVirt,
    out ulong outWorkVmo,
    out ulong outIrq,
    out ulong outPortBase,
    out uint outPortBit,
    out ulong outTotalSectors,
    out ulong outPartBaseLba,
    out ulong outVisibleBlocks,
    out ulong outSerialWord,
    out bool outHasWriteCache,
    out bool outReadOnlyFat32
)
```

Initializes the AHCI HBA behind the IOMMU, probes all implemented ports, and locates the first attached SATA disk while populating &lt;paramref name="provGuard"/&gt;.

| Parameter | Description |
| --- | --- |
| `devCap` | Leased DeviceCap capability handle for the PCIe AHCI controller. |
| `abarIndex` | PCI BAR index hosting ABAR (5 per AHCI spec, or 0 fallback). |
| `tscHz` | Platform calibrated TSC frequency in Hz. |
| `provGuard` | Non-destructive GPT provisioning guard populated with foreign, ESP, and BasaltFS extents. |
| `outAbarVirt` | Receives the Ring-3 mapped ABAR virtual base address. |
| `outWorkVmo` | Receives the 16 KB DMA workspace VMO handle. |
| `outIrq` | Receives the bound MSI or MSI-X IrqEvent handle. |
| `outPortBase` | Receives the mapped register base address of the active SATA port. |
| `outPortBit` | Receives the single-bit mask (1 &lt;&lt; port) for global HBA.IS acknowledgement. |
| `outTotalSectors` | Receives total physical 512-byte sectors reported by ATA IDENTIFY. |
| `outPartBaseLba` | Receives the starting 512-byte sector LBA of the authorized BasaltFS extent, or 0 if unprovisioned. |
| `outVisibleBlocks` | Receives the count of authorized BasaltFS 512-byte sectors exposed to normal clients, or 0 if unprovisioned. |
| `outSerialWord` | Receives the unswapped 8-byte little-endian ASCII serial prefix. |
| `outHasWriteCache` | Receives true when the drive advertises an enabled volatile write cache. |
| `outReadOnlyFat32` | Receives true when the drive is a read-only superfloppy FAT32 media volume. |

**Returns** 1 when an attached SATA disk is ready, 2 when no SATA disk is present, or a negative error code.

### InspectPartitionSafety

```csharp
public static bool InspectPartitionSafety(
    ulong abarVirt,
    ulong portBase,
    uint portBit,
    ulong hbaIrq,
    ulong tscHz,
    ulong totalSectors,
    DiskProvisionGuard provGuard,
    out ulong outPartBaseLba,
    out ulong outVisibleBlocks,
    out bool outReadOnlyFat32
)
```

Scans the SATA drive read-only to populate &lt;paramref name="provGuard"/&gt; and locate a whole-disk BasaltFS volume or dedicated BasaltFS GPT partition.

| Parameter | Description |
| --- | --- |
| `abarVirt` | Mapped ABAR virtual base address. |
| `portBase` | Mapped active port register base address. |
| `portBit` | Single-bit port mask for HBA.IS acknowledgement. |
| `hbaIrq` | Bound IrqEvent handle. |
| `tscHz` | Calibrated platform TSC frequency in Hz. |
| `totalSectors` | Total 512-byte sectors reported by ATA IDENTIFY. |
| `provGuard` | Non-destructive GPT provisioning guard populated with foreign, ESP, and BasaltFS extents. |
| `outPartBaseLba` | Receives authorized starting 512-byte sector LBA. |
| `outVisibleBlocks` | Receives authorized 512-byte sector count. |
| `outReadOnlyFat32` | Receives true when LBA 0 is a superfloppy FAT32 volume exposed strictly read-only. |

**Returns** True when normal client writes are authorized to the returned BasaltFS extent.

### StopPort

```csharp
public static void StopPort(ulong portBase, ulong tscHz)
```

Stops an AHCI port command engine cleanly before shutdown or controller teardown.

| Parameter | Description |
| --- | --- |
| `portBase` | Mapped port register base address, or 0. |
| `tscHz` | Calibrated platform TSC frequency in Hz. |

### SubmitDmaExt

```csharp
public static bool SubmitDmaExt(
    ulong abarVirt,
    ulong portBase,
    uint portBit,
    ulong hbaIrq,
    ulong tscHz,
    bool isWrite,
    ulong lba,
    ulong sectorCount,
    ulong basePageIova
)
```

Submits a 48-bit LBA READ DMA EXT or WRITE DMA EXT command across up to 128 4 KB PRDT scatter-gather pages.

| Parameter | Description |
| --- | --- |
| `abarVirt` | Mapped ABAR virtual base address. |
| `portBase` | Mapped active port register base address. |
| `portBit` | Single-bit port mask for global HBA.IS clearing. |
| `hbaIrq` | Bound MSI or MSI-X IrqEvent handle. |
| `tscHz` | Calibrated platform TSC frequency in Hz. |
| `isWrite` | True for WRITE DMA EXT, false for READ DMA EXT. |
| `lba` | Starting 512-byte sector LBA. |
| `sectorCount` | Number of 512-byte sectors (1..1024). |
| `basePageIova` | 4 KB-aligned starting IOVA inside a registered client DMA buffer. |

**Returns** True when the hardware DMA transfer completed without task-file error.

### SubmitFlushExt

```csharp
public static bool SubmitFlushExt(
    ulong abarVirt,
    ulong portBase,
    uint portBit,
    ulong hbaIrq,
    ulong tscHz
)
```

Issues ATA FLUSH CACHE EXT (0xEA) to commit volatile drive write-cache contents to non-volatile media.

| Parameter | Description |
| --- | --- |
| `abarVirt` | Mapped ABAR virtual base address. |
| `portBase` | Mapped active port register base address. |
| `portBit` | Single-bit port mask for global HBA.IS clearing. |
| `hbaIrq` | Bound MSI or MSI-X IrqEvent handle. |
| `tscHz` | Calibrated platform TSC frequency in Hz. |

**Returns** True when FLUSH CACHE EXT completed cleanly.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `AtaCmdFlushCacheExt` | `byte` | ATA command opcode for 48-bit FLUSH CACHE EXT. |
| `AtaCmdIdentify` | `byte` | ATA command opcode for IDENTIFY DEVICE. |
| `AtaCmdReadDmaExt` | `byte` | ATA command opcode for 48-bit LBA READ DMA EXT. |
| `AtaCmdWriteDmaExt` | `byte` | ATA command opcode for 48-bit LBA WRITE DMA EXT. |
| `CmdTableOffset` | `ulong` | Byte offset inside the workspace VMO for Slot 0 Command Table (CFIS + 128-entry PRDT). |
| `FisOffset` | `ulong` | Byte offset inside the workspace VMO for the 256-byte Received FIS area. |
| `ScratchOffset` | `ulong` | Byte offset inside the workspace VMO for the 4 KB IDENTIFY and GPT sector scratch buffer. |

### CheckRangeAllZeroAhci

```csharp
private static bool CheckRangeAllZeroAhci(
    ulong abarVirt,
    ulong portBase,
    uint portBit,
    ulong hbaIrq,
    ulong tscHz,
    ulong startLba,
    ulong sectorCount,
    out bool outReadOk
)
```

Scans &lt;paramref name="sectorCount"/&gt; 512-byte sectors starting at &lt;paramref name="startLba"/&gt; read-only over AHCI and returns true only if every byte is zero.

| Parameter | Description |
| --- | --- |
| `abarVirt` | Mapped ABAR virtual base address. |
| `portBase` | Mapped active port register base address. |
| `portBit` | Single-bit port mask for HBA.IS acknowledgement. |
| `hbaIrq` | Bound IrqEvent handle. |
| `tscHz` | Calibrated platform TSC frequency in Hz. |
| `startLba` | Starting 512-byte physical sector LBA. |
| `sectorCount` | Number of 512-byte sectors to check. |
| `outReadOk` | Receives false if any DMA read failed. |

**Returns** True when all reads succeeded and every byte in the range was zero.

### IssueSlot0Command

```csharp
private static bool IssueSlot0Command(
    ulong abarVirt,
    ulong portBase,
    uint portBit,
    ulong hbaIrq,
    ulong tscHz,
    byte ataCmd,
    bool isWrite,
    byte deviceReg,
    ulong lba,
    ulong sectorCount,
    ulong basePageIova,
    ulong totalBytes,
    ulong prdtCount
)
```

Populates Slot 0 Command Header, H2D Register FIS, and PRDT scatter-gather entries, issues PxCI bit 0, and awaits MSI/MSI-X completion.

| Parameter | Description |
| --- | --- |
| `abarVirt` | Mapped ABAR virtual base address. |
| `portBase` | Mapped active port register base address. |
| `portBit` | Single-bit port mask for global HBA.IS clearing. |
| `hbaIrq` | Bound IrqEvent handle. |
| `tscHz` | Calibrated platform TSC frequency in Hz. |
| `ataCmd` | ATA command byte (0xEC, 0x25, 0x35, or 0xEA). |
| `isWrite` | True for host-to-device DMA writes. |
| `deviceReg` | ATA Device register byte (0x40 for LBA mode, 0x00 for IDENTIFY). |
| `lba` | 48-bit starting sector LBA. |
| `sectorCount` | Sector count (0..1024). |
| `basePageIova` | Starting 4 KB-aligned IOVA for PRDT entries, or 0 when prdtCount is 0. |
| `totalBytes` | Exact transfer byte length, or 0 when prdtCount is 0. |
| `prdtCount` | Number of 4 KB PRDT entries (0..128). |

**Returns** True when Slot 0 completed with zero task-file errors.

### ProbeAndConfigurePort

```csharp
private static bool ProbeAndConfigurePort(
    ulong abarVirt,
    ulong portBase,
    uint portBit,
    ulong hbaIrq,
    ulong tscHz,
    DiskProvisionGuard provGuard,
    out ulong outTotalSectors,
    out ulong outPartBaseLba,
    out ulong outVisibleBlocks,
    out ulong outSerialWord,
    out bool outHasWriteCache,
    out bool outReadOnlyFat32
)
```

Configures one active SATA port, issues IDENTIFY DEVICE, and inspects GPT partitions into &lt;paramref name="provGuard"/&gt;.

| Parameter | Description |
| --- | --- |
| `abarVirt` | Mapped ABAR virtual base address. |
| `portBase` | Mapped port register base address. |
| `portBit` | Single-bit port mask for HBA.IS acknowledgement. |
| `hbaIrq` | Bound IrqEvent handle. |
| `tscHz` | Calibrated platform TSC frequency in Hz. |
| `provGuard` | Non-destructive GPT provisioning guard populated with foreign, ESP, and BasaltFS extents. |
| `outTotalSectors` | Receives total physical 512-byte sectors reported by ATA IDENTIFY. |
| `outPartBaseLba` | Receives authorized starting 512-byte sector LBA, or 0 if unprovisioned. |
| `outVisibleBlocks` | Receives authorized sector count, or 0 if unprovisioned. |
| `outSerialWord` | Receives unswapped 8-byte ASCII serial prefix. |
| `outHasWriteCache` | Receives true when volatile write cache is enabled. |
| `outReadOnlyFat32` | Receives true when the port hosts a read-only superfloppy FAT32 media volume. |

**Returns** True when the port hosts a reachable SATA disk with at least 128 sectors.
