[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.StagedBootImage`

**Declared access** `internal`

Describes one binary dynamically loaded from \\EFI\\BASALT\\ into EfiLoaderData pages prior to ExitBootServices.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `NameTag` | `ulong` | Little-endian 8-byte ASCII image identifier tag derived from the filename stem. |
| `PhysicalAddress` | `ulong` | 4 KB-aligned physical address below 4 GB holding the staged file bytes. |
| `ByteLength` | `nuint` | Exact valid file byte length. |
