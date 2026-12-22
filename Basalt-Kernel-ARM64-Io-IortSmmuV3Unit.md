[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Io.IortSmmuV3Unit`

**Declared access** `internal`

Stores one validated ARM SMMUv3 hardware node decoded from ACPI IORT.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `BasePhys` | `ulong` | 4 KB-aligned MMIO register base physical address of this SMMUv3 unit. |
| `NodeOffset` | `uint` | Byte offset of this SMMUv3 node inside the ACPI IORT table used to match PCI Root Complex ID mappings. |
| `Flags` | `uint` | Raw IORT SMMUv3 flags word (bit 0 indicates hardware page-table walk coherency). |
| `EventGsiv` | `uint` | GIC SPI interrupt identifier for the SMMUv3 event queue, or 0 if MSI-only. |
| `PriGsiv` | `uint` | GIC SPI interrupt identifier for the SMMUv3 PRI queue, or 0 if unsupported. |
| `GerrGsiv` | `uint` | GIC SPI interrupt identifier for SMMUv3 global errors, or 0 if unsupported. |
| `SyncGsiv` | `uint` | GIC SPI interrupt identifier for SMMUv3 CMDQ sync completion, or 0 if polling. |
| `TargetItsId` | `uint` | Resolved target GICv3 ITS identifier mapped downstream of this SMMUv3, or 0xFFFFFFFF when absent. |
| `ItsInputBase` | `uint` | Input StreamID base for the SMMUv3-to-ITS translation mapping. |
| `ItsIdCount` | `uint` | Inclusive count-minus-one of IDs covered by the SMMUv3-to-ITS mapping. |
| `ItsOutputBase` | `uint` | Output ITS DeviceID base for the SMMUv3-to-ITS translation mapping. |
| `ItsMappingFlags` | `uint` | Raw flags word of the SMMUv3-to-ITS ID mapping (bit 0 indicates single-ID mapping). |
