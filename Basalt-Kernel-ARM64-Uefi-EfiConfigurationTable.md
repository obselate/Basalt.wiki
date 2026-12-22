[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.EfiConfigurationTable`

**Declared access** `internal`

Represents one entry in the UEFI System Table configuration array.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `VendorGuid` | `EfiGuid` | GUID identifying the vendor table format. |
| `VendorTable` | `void*` | Physical pointer to the vendor table payload. |
