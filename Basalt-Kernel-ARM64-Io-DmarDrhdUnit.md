[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Io.DmarDrhdUnit`

**Declared access** `internal`

Stores one validated Intel VT-d DMA Remapping Hardware Unit Definition (DRHD) entry from ACPI DMAR.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `RegisterBasePhys` | `ulong` | 4 KB-aligned MMIO register base physical address of this VT-d unit. |
| `Segment` | `ushort` | PCI segment group served by this DRHD unit. |
| `Flags` | `byte` | Raw DRHD flags byte (bit 0 indicates INCLUDE_PCI_ALL). |
| `ScopeCount` | `byte` | Number of explicit PCI endpoint BDF device scopes recorded in [`DmarDrhdUnit.ExplicitScopeBdfs`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DmarDrhdUnit). |
| `SizeEncoding` | `byte` | Size encoding from VT-d 4.0+ DRHD header (0 indicates at least 4 KB). |
| `BridgeRangeCount` | `byte` | Number of explicit PCI sub-hierarchy bridge bus ranges recorded in [`DmarDrhdUnit.BridgeBusRanges`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DmarDrhdUnit). |
| `Pad1` | `ushort` | Explicit alignment padding. |
| `ExplicitScopeBdfs` | `DmarDrhdUnit.<ExplicitScopeBdfs>e__FixedBuffer` | Up to 8 explicit PCI Bus/Device/Function scopes attached to this non-catch-all DRHD unit. |
| `BridgeBusRanges` | `DmarDrhdUnit.<BridgeBusRanges>e__FixedBuffer` | Up to 8 explicit PCI sub-hierarchy bridge bus ranges encoded as (subordinate &lt;&lt; 8) \| secondary. |
