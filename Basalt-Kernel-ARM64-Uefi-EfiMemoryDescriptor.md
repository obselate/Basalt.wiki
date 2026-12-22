[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.EfiMemoryDescriptor`

**Declared access** `internal`

Represents a physical memory map entry returned by UEFI GetMemoryMap.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Type` | `uint` | UEFI memory type enumeration value. |
| `Pad` | `uint` | Structure alignment padding. |
| `PhysicalStart` | `ulong` | Starting 4 KB-aligned physical address of the region. |
| `VirtualStart` | `ulong` | Virtual address assigned by firmware, if any. |
| `NumberOfPages` | `ulong` | Length of the memory region in 4 KB pages. |
| `Attribute` | `ulong` | UEFI cacheability and protection attribute bitmask. |
