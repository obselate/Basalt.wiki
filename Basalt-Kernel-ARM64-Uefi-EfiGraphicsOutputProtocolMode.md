[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.EfiGraphicsOutputProtocolMode`

**Declared access** `internal`

Describes the active framebuffer base and mode information for UEFI GOP.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `MaxMode` | `uint` | Number of graphics modes supported by firmware. |
| `Mode` | `uint` | Currently active graphics mode index. |
| `Info` | `EfiGraphicsOutputModeInfo*` | Pointer to geometry metadata for the active mode. |
| `SizeOfInfo` | `nuint` | Byte size of the [`EfiGraphicsOutputProtocolMode.Info`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Uefi-EfiGraphicsOutputProtocolMode) structure. |
| `FrameBufferBase` | `ulong` | Physical base address of the linear framebuffer. |
| `FrameBufferSize` | `nuint` | Total size of the linear framebuffer in bytes. |
