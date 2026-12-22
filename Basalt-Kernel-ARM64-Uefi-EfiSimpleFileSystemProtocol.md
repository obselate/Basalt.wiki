[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.EfiSimpleFileSystemProtocol`

**Declared access** `internal`

Minimal projection of UEFI EFI_SIMPLE_FILE_SYSTEM_PROTOCOL.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Revision` | `ulong` | Protocol revision number. |
| `OpenVolume` | `nint` | Function pointer that opens the root directory handle of the ESP volume. |
