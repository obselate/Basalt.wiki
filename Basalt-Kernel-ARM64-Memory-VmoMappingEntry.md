[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Memory.VmoMappingEntry`

**Declared access** `internal`

Tracks a single active virtual mapping of a VMO inside a task address space.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Active` | `uint` | Non-zero when this mapping slot is live. |
| `TaskId` | `uint` | Task identifier owning the virtual address space. |
| `UserVirt` | `ulong` | Starting 4 KB-aligned Ring-3 virtual address of the mapping. |
| `PageCount` | `uint` | Number of contiguous 4 KB pages mapped. |
| `StartPage` | `uint` | Zero-based starting page index inside the backing VMO. |
| `IsDerivedGrant` | `byte` | Non-zero if this mapping was created via an attenuated derived VMO grant. |
| `Pad0` | `byte` | Reserved alignment byte. |
| `Pad1` | `ushort` | Reserved alignment word. |
| `Pad2` | `uint` | Explicit 8-byte alignment padding. |
