[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Io.IortPciMapping`

**Declared access** `internal`

Stores one validated PCI Root Complex ID mapping entry from ACPI IORT.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `InputBase` | `uint` | Starting PCI requester identifier (BDF) covered by this mapping. |
| `IdCount` | `uint` | Number of requester identifiers in this mapping minus one (IORT specification encoding). |
| `OutputBase` | `uint` | Starting output StreamID or ITS DeviceID produced by this mapping. |
| `OutputReference` | `uint` | Byte offset of the target IORT node referenced by this mapping. |
| `Flags` | `uint` | Raw IORT ID mapping flags (bit 0 indicates single output ID mapping). |
| `Segment` | `ushort` | PCI segment group number from the owning PCI Root Complex node. |
| `TargetKind` | `byte` | Resolved target node kind (1 = SMMUv3 unit, 2 = direct ITS Group). |
| `TargetIndex` | `byte` | Zero-based index into parsed SMMUv3 units when [`IortPciMapping.TargetKind`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IortPciMapping) is 1. |
| `DirectItsId` | `uint` | Direct GICv3 ITS identifier when [`IortPciMapping.TargetKind`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IortPciMapping) is 2, or 0xFFFFFFFF otherwise. |
| `Pad0` | `uint` | Explicit alignment padding. |
