[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.X86_64.HardwareIommuUnitState`

**Declared access** `internal`

Holds hardware MMIO base and permanent Root, IRTA, and Queued Invalidation state for one VT-d or AMD-Vi unit.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Active` | `uint` | Non-zero while this hardware unit is active. |
| `Segment` | `ushort` | PCI segment group served by this unit. |
| `FaultRegCount` | `ushort` | Number of VT-d Fault Recording Registers (NFR + 1). |
| `FaultRegOffset` | `uint` | Byte offset of the first VT-d Fault Recording Register (FRO \* 16). |
| `IotlbRegOffset` | `uint` | Byte offset of the VT-d IOTLB Register (IRO \* 16 + 8). |
| `QiTail` | `uint` | Current tail entry index (0..255) into the 4 KB Queued Invalidation ring. |
| `QiWaitSeq` | `uint` | Monotonic sequence number written by hardware on each Invalidation Wait completion. |
| `UseEim` | `byte` | Non-zero when Extended Interrupt Mode (32-bit x2APIC destination IDs) is enabled in IRTA. |
| `Coherent` | `byte` | Non-zero when hardware page walks snoop CPU caches. |
| `RequireWbf` | `byte` | Non-zero when CAP.RWBF requires explicit write-buffer flushing. |
| `CachingMode` | `byte` | Non-zero when CAP.CM caching mode is active. |
| `PsiSupported` | `byte` | Non-zero when CAP.PSI page-selective IOTLB invalidation is supported. |
| `HasIr` | `byte` | Non-zero when ECAP.IR indicates this VT-d unit supports hardware Interrupt Remapping. |
| `AgawCode` | `byte` | Hardware VT-d Context Entry AW encoding selected for this unit (1 for 3-level 39-bit, 2 for 4-level 48-bit, 3 for 5-level 57-bit). |
| `IncludePciAll` | `byte` | Non-zero when this DRHD unit has INCLUDE_PCI_ALL set in ACPI DMAR. |
| `IommuPciBdf` | `ushort` | PCI Bus/Device/Function of the AMD-Vi IOMMU capability function itself. |
| `PadUnit0` | `ushort` | Explicit alignment padding. |
| `PadUnit1` | `uint` | Explicit alignment padding. |
| `MmioBasePhys` | `ulong` | MMIO physical base address of the IOMMU register aperture. |
| `RootTablePhys` | `ulong` | 4 KB physical address of the VT-d Root Table (or 2 MB AMD-Vi Device Table). |
| `IrtaTablePhys` | `ulong` | 16 KB-contiguous physical base address of the 1,024-entry Interrupt Remapping Table. |
| `QiRingPhys` | `ulong` | 4 KB physical address of the 256-entry Queued Invalidation ring (or AMD-Vi Command Buffer). |
| `QiStatusPhys` | `ulong` | 4 KB physical address of the hardware Invalidation Wait completion status page. |
| `DummyRootPhys` | `ulong` | 4 KB physical address of the zeroed default-deny AMD-Vi dummy SLPT root page. |
| `EventLogPhys` | `ulong` | 4 KB physical address of the 256-entry AMD-Vi Event Log ring buffer. |
