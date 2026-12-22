[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.UefiBootVariables`

**Declared access** `internal`

Queries UEFI Secure Boot NVRAM state, applies pending installer Boot#### requests, and flushes prior flight-recorder logs strictly before ExitBootServices.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `SecureBootActive` | `byte` | Non-zero when UEFI firmware reports SecureBoot equal to 1. |
| `SetupModeActive` | `byte` | Non-zero when UEFI firmware reports SetupMode equal to 1. |
| `NvramBootRegistered` | `byte` | Non-zero when a pending installer NVRAM.REQ entry was committed to Boot#### and BootOrder. |

### ReadSecureBootState

```csharp
internal static void ReadSecureBootState(EfiSystemTable* systemTable)
```

Reads only UEFI SecureBoot and SetupMode variables without modifying NVRAM or the ESP.

| Parameter | Description |
| --- | --- |
| `systemTable` | UEFI system table passed to EfiMain. |

### ProcessPreExitBootServices

```csharp
internal static void ProcessPreExitBootServices(
    void* imageHandle,
    EfiSystemTable* systemTable,
    bool readOnlyMode
)
```

Reads UEFI SecureBoot and SetupMode state, flushes any prior BasaltFlightRec variable to \\EFI\\BASALT\\LASTBOOT.LOG, and consumes \\EFI\\BASALT\\NVRAM.REQ before ExitBootServices unless read-only mode is active.

| Parameter | Description |
| --- | --- |
| `imageHandle` | UEFI image handle passed to EfiMain. |
| `systemTable` | UEFI system table passed to EfiMain. |
| `readOnlyMode` | True when profile=hwcheck read-only hardware compatibility mode forbids any ESP or NVRAM writes. |

### WritePreExitBootFlightLog

```csharp
internal static void WritePreExitBootFlightLog(
    void* imageHandle,
    EfiSystemTable* systemTable,
    bool readOnlyMode,
    string stageLabel,
    ulong statusWord
)
```

Writes the finalized 4 KB BFLT0001 flight recorder directly to \\EFI\\BASALT\\LASTBOOT.LOG on a pre-ExitBootServices failure unless read-only mode is active.

| Parameter | Description |
| --- | --- |
| `imageHandle` | UEFI image handle passed to EfiMain. |
| `systemTable` | UEFI system table passed to EfiMain. |
| `readOnlyMode` | True to suppress ESP writes in read-only compatibility mode. |
| `stageLabel` | Short uppercase failure stage label. |
| `statusWord` | Primary diagnostic status word. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `EfiFileModeReadWrite` | `ulong` | UEFI file open mode permitting read and write access for request consumption. |
| `EfiFileModeReadWriteCreate` | `ulong` | UEFI file open mode creating or overwriting a file for flight-recorder log persistence. |
| `EfiVarAttrNvBsRt` | `uint` | UEFI non-volatile boot-service and runtime variable attributes. |
| `NvramReqMagic` | `ulong` | Magic signature validating an 80-byte installer NVRAM.REQ payload ("BASALTNV"). |

### TryFlushPriorFlightRecorderVariable

```csharp
private static void TryFlushPriorFlightRecorderVariable(
    void* imageHandle,
    EfiSystemTable* systemTable,
    EfiRuntimeServices* rt
)
```

Flushes a saved BasaltFlightRec UEFI NV variable into \\EFI\\BASALT\\LASTBOOT.LOG and clears the variable.

| Parameter | Description |
| --- | --- |
| `imageHandle` | UEFI image handle passed to EfiMain. |
| `systemTable` | UEFI system table passed to EfiMain. |
| `rt` | Active UEFI Runtime Services table. |

### TryWriteEspFile

```csharp
private static bool TryWriteEspFile(
    void* imageHandle,
    EfiSystemTable* systemTable,
    string espPath,
    byte* data,
    nuint byteLen
)
```

Writes raw bytes to a file path on the boot ESP using UEFI SimpleFileSystemProtocol prior to ExitBootServices.

| Parameter | Description |
| --- | --- |
| `imageHandle` | UEFI image handle passed to EfiMain. |
| `systemTable` | UEFI system table passed to EfiMain. |
| `espPath` | Backslash-delimited ESP file path. |
| `data` | Pointer to bytes to write. |
| `byteLen` | Exact byte length to write. |

**Returns** True when the file was created and written cleanly.

### TryApplyPendingNvramRequest

```csharp
private static void TryApplyPendingNvramRequest(
    void* imageHandle,
    EfiSystemTable* systemTable,
    EfiRuntimeServices* rt
)
```

Reads and consumes \\EFI\\BASALT\\NVRAM.REQ on the boot ESP to register Basalt OS in UEFI Boot#### and BootOrder.

| Parameter | Description |
| --- | --- |
| `imageHandle` | UEFI image handle passed to EfiMain. |
| `systemTable` | UEFI system table passed to EfiMain. |
| `rt` | Active UEFI Runtime Services table. |

### HexDigit

```csharp
private static char HexDigit(uint nibble)
```

Converts a 4-bit nibble into an uppercase hexadecimal UTF-16 character.

| Parameter | Description |
| --- | --- |
| `nibble` | Value in range 0..15. |

**Returns** Uppercase ASCII hex digit.
