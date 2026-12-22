[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.UefiBootOptionsReader`

**Declared access** `internal`

Reads runtime boot options from ESP \\EFI\\BASALT\\BOOT.CFG and UEFI LoadOptions prior to ExitBootServices.

## Internal members

### Read

```csharp
internal static BootConfig Read(void* imageHandle, EfiSystemTable* systemTable)
```

Reads boot configuration from the loaded image volume and UEFI LoadOptions.

| Parameter | Description |
| --- | --- |
| `imageHandle` | The UEFI image handle passed to EfiMain. |
| `systemTable` | The UEFI system table passed to EfiMain. |

**Returns** The resolved [`BootConfig`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-BootConfig) with LoadOptions taking precedence over BOOT.CFG.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `EfiFileModeRead` | `ulong` | UEFI file open mode flag for read-only access. |

### TryReadBootCfgFile

```csharp
private static void TryReadBootCfgFile(
    void* deviceHandle,
    EfiBootServices* bootServices,
    ref BootConfig config
)
```

Attempts to read and parse \\EFI\\BASALT\\BOOT.CFG from the boot volume.

| Parameter | Description |
| --- | --- |
| `deviceHandle` | Device handle owning the boot volume. |
| `bootServices` | UEFI boot services pointer. |
| `config` | Configuration structure updated if the file exists and parses cleanly. |
