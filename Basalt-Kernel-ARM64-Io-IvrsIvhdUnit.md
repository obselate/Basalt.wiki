[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Io.IvrsIvhdUnit`

**Declared access** `internal`

Stores one validated AMD-Vi I/O Virtualization Hardware Definition (IVHD) entry from ACPI IVRS.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `IommuBasePhys` | `ulong` | MMIO register base physical address of this AMD-Vi IOMMU unit. |
| `EfrImage` | `ulong` | 64-bit Extended Feature Register image from IVHD type 0x11 or 0x40 headers, or 0 for type 0x10. |
| `Segment` | `ushort` | PCI segment group served by this IVHD unit. |
| `DeviceId` | `ushort` | PCI DeviceID (Bus/Device/Function) of the IOMMU capability function itself. |
| `CapabilityOffset` | `ushort` | PCI capability offset of the IOMMU capability block. |
| `IommuInfo` | `ushort` | IVHD info word reporting MSI message numbers and unit attributes. |
| `FeatureInfo` | `uint` | IVHD feature reporting word (EFR/attributes). |
| `BlockType` | `byte` | IVHD block type (0x10, 0x11, or 0x40). |
| `Flags` | `byte` | IVHD flags byte (bit 4 indicates IOTLB support). |
| `IncludeAll` | `byte` | Non-zero when an IVHD All device entry or catch-all fallback applies to this segment. |
| `ScopeCount` | `byte` | Number of explicit PCI endpoint BDF scopes recorded in [`IvrsIvhdUnit.ExplicitScopeBdfs`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IvrsIvhdUnit). |
| `RangeCount` | `byte` | Number of explicit PCI BDF ranges recorded in [`IvrsIvhdUnit.BdfRanges`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IvrsIvhdUnit). |
| `Pad0` | `byte` | Explicit alignment padding. |
| `Pad1` | `ushort` | Explicit alignment padding. |
| `ExplicitScopeBdfs` | `IvrsIvhdUnit.<ExplicitScopeBdfs>e__FixedBuffer` | Up to 8 explicit PCI Bus/Device/Function scopes attached to this IVHD unit. |
| `BdfRanges` | `IvrsIvhdUnit.<BdfRanges>e__FixedBuffer` | Up to 8 inclusive PCI Bus/Device/Function ranges packed as (endBdf &lt;&lt; 16) \| startBdf. |
