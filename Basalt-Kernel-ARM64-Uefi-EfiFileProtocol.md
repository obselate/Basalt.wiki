[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.EfiFileProtocol`

**Declared access** `internal`

Minimal projection of UEFI EFI_FILE_PROTOCOL supporting read-only file access.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Revision` | `ulong` | Protocol revision number. |
| `Open` | `nint` | Function pointer that opens a file relative to this directory handle. |
| `Close` | `nint` | Function pointer that closes this file handle. |
| `Delete` | `nint` | Function pointer that deletes and closes this open file handle. |
| `Read` | `nint` | Function pointer that reads bytes from this file handle into a caller buffer. |
| `Write` | `nint` | Function pointer that writes bytes from a caller buffer into this open file handle. |
| `SetPosition` | `nint` | Function pointer that sets the current byte position of a file or resets a directory iterator to 0. |
| `Flush` | `nint` | Function pointer that flushes buffered data and metadata associated with this file handle. |
