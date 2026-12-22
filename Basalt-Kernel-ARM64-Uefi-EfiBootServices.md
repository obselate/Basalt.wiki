[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.EfiBootServices`

**Declared access** `internal`

Minimal projection of the UEFI 2.x EFI_BOOT_SERVICES dispatch table.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `AllocatePages` | `nint` | Function pointer for EFI_BOOT_SERVICES.AllocatePages. |
| `FreePages` | `nint` | Function pointer for EFI_BOOT_SERVICES.FreePages. |
| `GetMemoryMap` | `nint` | Function pointer for EFI_BOOT_SERVICES.GetMemoryMap. |
| `HandleProtocol` | `nint` | Function pointer for EFI_BOOT_SERVICES.HandleProtocol. |
| `LoadImage` | `nint` | Function pointer for EFI_BOOT_SERVICES.LoadImage loading a PE32+ EFI image from buffer or device path. |
| `StartImage` | `nint` | Function pointer for EFI_BOOT_SERVICES.StartImage transferring UEFI execution to a loaded image handle. |
| `UnloadImage` | `nint` | Function pointer for EFI_BOOT_SERVICES.UnloadImage releasing a loaded UEFI image handle. |
| `ExitBootServices` | `nint` | Function pointer for EFI_BOOT_SERVICES.ExitBootServices. |
| `LocateProtocol` | `nint` | Function pointer for EFI_BOOT_SERVICES.LocateProtocol. |
