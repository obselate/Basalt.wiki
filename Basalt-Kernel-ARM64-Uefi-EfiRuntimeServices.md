[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.EfiRuntimeServices`

**Declared access** `internal`

Minimal projection of the UEFI 2.x EFI_RUNTIME_SERVICES dispatch table used strictly prior to ExitBootServices.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `GetTime` | `nint` | Function pointer for EFI_RUNTIME_SERVICES.GetTime reading the platform hardware RTC prior to ExitBootServices. |
| `GetVariable` | `nint` | Function pointer for EFI_RUNTIME_SERVICES.GetVariable. |
| `SetVariable` | `nint` | Function pointer for EFI_RUNTIME_SERVICES.SetVariable. |
