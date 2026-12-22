[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.AcpiRsdp20`

**Declared access** `internal`

Represents the ACPI 2.0+ Root System Description Pointer structure.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Signature` | `ulong` | 8-byte ASCII signature equal to "RSD PTR ". |
| `Checksum` | `byte` | ACPI 1.0 header checksum byte. |
| `OemId` | `AcpiRsdp20.<OemId>e__FixedBuffer` | 6-byte OEM identifier string. |
| `Revision` | `byte` | ACPI specification revision (2 or greater for XSDT). |
| `RsdtAddress` | `uint` | 32-bit legacy RSDT physical address. |
| `Length` | `uint` | Total structure length in bytes. |
| `XsdtAddress` | `ulong` | 64-bit physical address of the Extended System Description Table. |
| `ExtendedChecksum` | `byte` | Extended ACPI 2.0+ checksum byte. |
| `Reserved` | `AcpiRsdp20.<Reserved>e__FixedBuffer` | Reserved 3-byte trailer. |
