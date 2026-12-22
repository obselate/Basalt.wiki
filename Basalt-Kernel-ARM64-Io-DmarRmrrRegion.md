[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Io.DmarRmrrRegion`

**Declared access** `internal`

Stores one validated Intel VT-d Reserved Memory Region Reporting (RMRR) entry from ACPI DMAR.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `BasePhys` | `ulong` | 4 KB-aligned inclusive base physical address of this reserved DMA region. |
| `LimitPhys` | `ulong` | Page-rounded inclusive limit physical address of this reserved DMA region. |
| `Segment` | `ushort` | PCI segment group served by this RMRR entry. |
| `ScopeCount` | `byte` | Number of explicit PCI endpoint BDF scopes recorded in [`DmarRmrrRegion.ExplicitScopeBdfs`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DmarRmrrRegion). |
| `BridgeRangeCount` | `byte` | Number of explicit PCI sub-hierarchy bridge bus ranges recorded in [`DmarRmrrRegion.BridgeBusRanges`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DmarRmrrRegion). |
| `IncludeAll` | `byte` | Non-zero when an AMD-Vi IVMD type 0x20 unity block applies to all BDFs on [`DmarRmrrRegion.Segment`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DmarRmrrRegion). |
| `HasBdfRange` | `byte` | Non-zero when an AMD-Vi IVMD type 0x22 unity block covers [`DmarRmrrRegion.BdfRangeStart`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DmarRmrrRegion) through [`DmarRmrrRegion.BdfRangeEnd`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DmarRmrrRegion). |
| `BdfRangeStart` | `ushort` | Inclusive starting BDF for an AMD-Vi IVMD type 0x22 unity range. |
| `ExplicitScopeBdfs` | `DmarRmrrRegion.<ExplicitScopeBdfs>e__FixedBuffer` | Up to 8 explicit PCI Bus/Device/Function endpoint scopes governed by this RMRR or IVMD region. |
| `BridgeBusRanges` | `DmarRmrrRegion.<BridgeBusRanges>e__FixedBuffer` | Up to 8 explicit PCI sub-hierarchy bridge bus ranges encoded as (subordinate &lt;&lt; 8) \| secondary. |
| `BdfRangeEnd` | `ushort` | Inclusive ending BDF for an AMD-Vi IVMD type 0x22 unity range. |
| `Pad0` | `ushort` | Explicit alignment padding. |
| `Pad1` | `uint` | Explicit alignment padding. |
