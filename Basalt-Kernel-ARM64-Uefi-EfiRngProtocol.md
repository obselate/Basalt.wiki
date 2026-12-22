[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.EfiRngProtocol`

**Declared access** `internal`

Minimal projection of the UEFI 2.x EFI_RNG_PROTOCOL interface for pre-ExitBootServices hardware entropy capture.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `GetInfo` | `void*` | Opaque function pointer for EFI_RNG_PROTOCOL.GetInfo. |
| `GetRng` | `nint` | Function pointer for EFI_RNG_PROTOCOL.GetRNG filling a caller buffer with hardware random bytes. |
