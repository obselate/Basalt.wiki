[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.EfiLoadedImageProtocol`

**Declared access** `internal`

Minimal projection of UEFI EFI_LOADED_IMAGE_PROTOCOL exposing device handle and LoadOptions.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `DeviceHandle` | `void*` | Device handle of the volume from which the EFI image was loaded. |
| `LoadOptionsSize` | `uint` | Byte size of the [`EfiLoadedImageProtocol.LoadOptions`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Uefi-EfiLoadedImageProtocol) buffer. |
| `LoadOptions` | `void*` | Pointer to firmware-supplied UTF-16 load options. |
