[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Platform.AcpiSdtHeader`

**Declared access** `internal`

Represents the standard 36-byte ACPI System Description Table header.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Signature` | `uint` | 4-byte ASCII table signature (such as XSDT, APIC, FACP, MCFG, DMAR, IVRS, or IORT). |
| `Length` | `uint` | Total byte length of the table including header and body. |
| `Revision` | `byte` | Table format revision byte. |
| `Checksum` | `byte` | Byte checksum making the sum of all table bytes equal 0 modulo 256. |
| `OemId` | `AcpiSdtHeader.<OemId>e__FixedBuffer` | 6-byte OEM identifier. |
| `OemTableId` | `ulong` | 8-byte OEM table identifier. |
| `OemRevision` | `uint` | OEM revision number. |
| `CreatorId` | `uint` | Creator vendor identifier. |
| `CreatorRevision` | `uint` | Creator tool revision. |
