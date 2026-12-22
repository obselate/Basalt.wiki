[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.EfiGraphicsOutputProtocol`

**Declared access** `internal`

Represents the UEFI Graphics Output Protocol interface table.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `QueryMode` | `void*` | Opaque pointer to EFI_GRAPHICS_OUTPUT_PROTOCOL.QueryMode. |
| `SetMode` | `void*` | Opaque pointer to EFI_GRAPHICS_OUTPUT_PROTOCOL.SetMode. |
| `Blt` | `void*` | Opaque pointer to EFI_GRAPHICS_OUTPUT_PROTOCOL.Blt. |
| `Mode` | `EfiGraphicsOutputProtocolMode*` | Pointer to the active GOP mode state. |
