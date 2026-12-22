[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.EfiGuids`

**Declared access** `internal`

Defines constant UEFI GUID values required during early kernel boot.

## Internal members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `Acpi10Table` | `EfiGuid` | `get` | Gets the ACPI 1.0 legacy configuration table GUID for firmware lacking an ACPI 2.0+ table entry. |
| `Acpi20Table` | `EfiGuid` | `get` | Gets the ACPI 2.0+ configuration table GUID. |
| `GraphicsOutputProtocol` | `EfiGuid` | `get` | Gets the UEFI Graphics Output Protocol GUID. |
| `LoadedImageProtocol` | `EfiGuid` | `get` | Gets the UEFI Loaded Image Protocol GUID. |
| `GlobalVariable` | `EfiGuid` | `get` | Gets the UEFI Global Variable namespace GUID (8BE4DF61-93CA-11D2-AA0D-00E098032B8C). |
| `SimpleFileSystemProtocol` | `EfiGuid` | `get` | Gets the UEFI Simple File System Protocol GUID. |
| `BasaltVendor` | `EfiGuid` | `get` | Gets the Basalt OS UEFI vendor variable namespace GUID (BA5A1701-F116-4F53-8000-424153414C54). |
| `DevicePathProtocol` | `EfiGuid` | `get` | Gets the UEFI Device Path Protocol GUID (09576E91-6D3F-11D2-8E39-00A0C969723B). |
| `RngProtocol` | `EfiGuid` | `get` | Gets the UEFI Random Number Generator Protocol GUID (3152BCA5-EADE-433D-862E-C01CDC291F44). |
