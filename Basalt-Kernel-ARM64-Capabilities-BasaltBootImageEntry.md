[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Capabilities.BasaltBootImageEntry`

**Declared access** `internal`

Fixed 32-byte staged boot SIP executable descriptor published in the root supervisor boot handoff VMO.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `NameTag` | `ulong` | Little-endian 8-byte ASCII image identifier tag. |
| `ImageVmoHandle` | `ulong` | Packed read-only VMO handle containing the raw staged PE32+ or ELF64 bytes. |
| `ByteLength` | `ulong` | Exact valid byte length of the staged binary inside [`BasaltBootImageEntry.ImageVmoHandle`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-BasaltBootImageEntry). |
| `Reserved` | `ulong` | Reserved zero padding keeping each image entry exactly 32 bytes. |
