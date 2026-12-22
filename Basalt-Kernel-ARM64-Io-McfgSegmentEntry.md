[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Io.McfgSegmentEntry`

**Declared access** `internal`

Stores one validated ACPI MCFG PCIe Enhanced Configuration Access Mechanism segment window.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `EcamBasePhys` | `ulong` | Physical base address corresponding to PCI Bus 0 of this segment group. |
| `Segment` | `ushort` | PCI segment group number. |
| `StartBus` | `byte` | First PCI bus number decoded by this segment allocation. |
| `EndBus` | `byte` | Last inclusive PCI bus number decoded by this segment allocation. |
| `Pad` | `uint` | Explicit alignment padding. |
