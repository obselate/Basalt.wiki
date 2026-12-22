[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.UefiSipImageReader`

**Declared access** `internal`

Dynamically enumerates and stages Ring-3 G# SIPs and foreign guests from \\EFI\\BASALT\\ into EfiLoaderData pages prior to ExitBootServices.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `MaxSipBytes` | `nuint` | Maximum byte size supported per staged binary (32 MB). |
| `StagedCount` | `uint` | Count of binaries currently staged in the dynamic descriptor table. |
| `ActiveBootSlot` | `byte` | Active boot directory slot (0 for primary \\EFI\\BASALT, 1 for fallback \\EFI\\BASALT.PREV, 2 for trial/promoting \\EFI\\BASALT.NEXT). |
| `SlotLifecycleState` | `byte` | Last observed durable [`BootSlotLifecycleState`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Uefi-BootSlotLifecycleState) value from `\EFI\BOOT\BASALT.SLOT`. |
| `SlotActionCode` | `byte` | Last computed [`BootSlotAction`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Uefi-BootSlotAction) code recorded during pre-execution slot selection. |
| `SlotSequence` | `ulong` | Last observed monotonic slot state sequence number. |
| `StagedKernelPhys` | `ulong` | 4 KB-aligned physical address below 4 GB holding the staged kernel EFI binary for Ring-3 installer handoff. |
| `StagedKernelBytes` | `nuint` | Exact file byte length of the staged kernel EFI binary. |
| `StagedBootCfgPhys` | `ulong` | 4 KB-aligned physical address below 4 GB holding the active slot's raw `BOOT.CFG` bytes. |
| `StagedBootCfgBytes` | `nuint` | Exact byte length of the active slot's raw `BOOT.CFG` file. |
| `BootSetStrictAuth` | `bool` | True when strict pre-execution Base OS boot-set authentication was enforced. |
| `PrimaryAuthError` | `BootSetAuthResult` | Authentication result recorded for the primary `\EFI\BASALT` slot. |
| `RecoveryAuthError` | `BootSetAuthResult` | Authentication result recorded for the recovery `\EFI\BASALT.PREV` slot when consulted. |

[GetKernelImagePtr](#getkernelimageptr) / [GetBootCfgPtr](#getbootcfgptr) / [TryGetImage](#trygetimage) / [GetPtrByTag](#getptrbytag) / [GetLengthByTag](#getlengthbytag) / [StageAndAuthenticateBootSet](#stageandauthenticatebootset) / [StageFromBootVolume](#stagefrombootvolume) / [ReclaimStagingFrames](#reclaimstagingframes)

### GetKernelImagePtr

```csharp
internal static byte* GetKernelImagePtr()
```

Returns a readable pointer to the staged kernel EFI binary in the active address space, or null if absent.

**Returns** Pointer to staged kernel EFI bytes, or null.

### GetBootCfgPtr

```csharp
internal static byte* GetBootCfgPtr()
```

Returns a readable pointer to the active slot's raw `BOOT.CFG` bytes in the active address space, or null if absent.

**Returns** Pointer to staged `BOOT.CFG` bytes, or null.

### TryGetImage

```csharp
internal static bool TryGetImage(
    uint index,
    out ulong nameTag,
    out byte* dataPtr,
    out nuint byteLength
)
```

Retrieves the staged image at zero-based `index`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based index below [`UefiSipImageReader.StagedCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Uefi-UefiSipImageReader). |
| `nameTag` | Receives the 8-byte ASCII image tag. |
| `dataPtr` | Receives a readable pointer to the image bytes. |
| `byteLength` | Receives the exact file byte length. |

**Returns** True when `index` is in bounds.

### GetPtrByTag

```csharp
internal static byte* GetPtrByTag(ulong nameTag)
```

Looks up a staged binary pointer by its 8-byte ASCII `nameTag`.

| Parameter | Description |
| --- | --- |
| `nameTag` | Little-endian 8-byte ASCII image identifier tag. |

**Returns** Pointer to the staged image bytes, or null if not present.

### GetLengthByTag

```csharp
internal static nuint GetLengthByTag(ulong nameTag)
```

Looks up a staged binary byte length by its 8-byte ASCII `nameTag`.

| Parameter | Description |
| --- | --- |
| `nameTag` | Little-endian 8-byte ASCII image identifier tag. |

**Returns** Exact staged byte length, or 0 if not present.

### StageAndAuthenticateBootSet

```csharp
internal static bool StageAndAuthenticateBootSet(
    void* imageHandle,
    EfiSystemTable* systemTable,
    bool secureBootActive,
    out BootConfig resolvedConfig
)
```

Enumerates and authenticates the complete primary `\EFI\BASALT` boot set (falling back to authenticated `\EFI\BASALT.PREV` if primary fails) before ExitBootServices.

| Parameter | Description |
| --- | --- |
| `imageHandle` | UEFI image handle passed to EfiMain. |
| `systemTable` | UEFI system table passed to EfiMain. |
| `secureBootActive` | True when UEFI firmware reports SecureBoot enabled. |
| `resolvedConfig` | Receives the effective boot configuration from the authenticated slot. |

**Returns** True when a slot passed all required checks and is staged for execution.

### StageFromBootVolume

```csharp
internal static void StageFromBootVolume(
    void* imageHandle,
    EfiSystemTable* systemTable
)
```

Legacy wrapper staging the boot volume without caller-provided Secure Boot state.

| Parameter | Description |
| --- | --- |
| `imageHandle` | UEFI image handle passed to EfiMain. |
| `systemTable` | UEFI system table passed to EfiMain. |

### ReclaimStagingFrames

```csharp
internal static void ReclaimStagingFrames()
```

Returns all EfiLoaderData physical pages used for boot binary staging back to [`PhysicalAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator) after VMO copy completes.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `EfiFileModeRead` | `ulong` | UEFI file open mode flag for read-only access. |
| `EfiFileModeReadWriteCreate` | `ulong` | UEFI file open mode creating or overwriting a file for slot state persistence. |
| `EfiVarAttrBsOnly` | `uint` | UEFI non-volatile attribute bit omitted for volatile boot-services-only handoff variables. |
| `EfiFileDirectory` | `ulong` | UEFI EFI_FILE_INFO attribute bit indicating a directory entry. |
| `AllocateMaxAddress` | `uint` | UEFI AllocatePages mode requesting pages at or below the supplied physical address ceiling. |
| `EfiLoaderData` | `uint` | UEFI memory type preserved across ExitBootServices as non-conventional loader data. |
| `EfiBufferTooSmall` | `ulong` | UEFI status code indicating the caller-supplied directory entry buffer was too small. |
| `_tablePhys` | `ulong` | Physical address of the dynamically allocated [`StagedBootImage`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Uefi-StagedBootImage) descriptor array. |
| `_tablePages` | `ulong` | Number of 4 KB pages backing [`UefiSipImageReader._tablePhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Uefi-UefiSipImageReader). |
| `_tableCapacity` | `uint` | Current descriptor capacity of [`UefiSipImageReader._tablePhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Uefi-UefiSipImageReader). |

[GetSlot](#getslot) / [EnsureTableCapacity](#ensuretablecapacity) / [ResolveDataPtr](#resolvedataptr) / [TryStageAndVerifySlot](#trystageandverifyslot) / [IsBaseOnlySlot](#isbaseonlyslot) / [HasForbiddenLoadOptionsOverride](#hasforbiddenloadoptionsoverride) / [MergeLoadOptions](#mergeloadoptions) / [TryStageSlotBootCfg](#trystageslotbootcfg) / [StageDirectoryIntoTable](#stagedirectoryintotable) / [ReleaseSlotResourcesBeforeExitBootServices](#releaseslotresourcesbeforeexitbootservices) / [TryReadSlotStateFile](#tryreadslotstatefile) / [TryWriteSlotStateFile](#trywriteslotstatefile) / [ConsumeTrialHandoffVariable](#consumetrialhandoffvariable) / [DeleteTrialHandoffVariable](#deletetrialhandoffvariable) / [TryChainloadNextKernel](#trychainloadnextkernel) / [TryBuildChildKernelDevicePath](#trybuildchildkerneldevicepath) / [StageKernelForSlot](#stagekernelforslot) / [EqualsExactAscii](#equalsexactascii) / [TryStageSingleKernelPath](#trystagesinglekernelpath) / [SortStagedImagesByTag](#sortstagedimagesbytag) / [IsSkippedEntryName](#isskippedentryname) / [ComputeImageNameTag](#computeimagenametag) / [EqualsIgnoreCaseAscii](#equalsignorecaseascii) / [ReadFileIntoBuffer](#readfileintobuffer)

### GetSlot

```csharp
private static StagedBootImage* GetSlot(uint index)
```

Returns a pointer to the descriptor slot at zero-based `index`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based staged image index. |

**Returns** Pointer to the [`StagedBootImage`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Uefi-StagedBootImage) record, or null if unallocated.

### EnsureTableCapacity

```csharp
private static bool EnsureTableCapacity(EfiBootServices* bootServices)
```

Ensures the dynamic descriptor table has space for at least one additional [`StagedBootImage`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Uefi-StagedBootImage) entry.

| Parameter | Description |
| --- | --- |
| `bootServices` | Active UEFI Boot Services dispatch table. |

**Returns** True when capacity is available.

### ResolveDataPtr

```csharp
private static byte* ResolveDataPtr(ulong physAddr)
```

Converts a staged physical base address into an accessible pointer before or after higher-half activation.

| Parameter | Description |
| --- | --- |
| `physAddr` | Physical address below 4 GB returned by UEFI AllocatePages. |

**Returns** Readable byte pointer in the active address space.

### TryStageAndVerifySlot

```csharp
private static bool TryStageAndVerifySlot(
    EfiFileProtocol* rootDir,
    string slotDirPath,
    bool allowBootDirKernelFallback,
    bool secureBootActive,
    bool hasLoadOptions,
    in BootConfig loadOptsCfg,
    EfiBootServices* bootServices,
    out BootConfig slotCfg,
    out bool strict,
    out BootSetAuthResult authErr
)
```

Attempts to stage one boot slot directory, read its `BOOT.CFG`, stage its kernel, and verify the complete boot set when strict authentication applies.

| Parameter | Description |
| --- | --- |
| `rootDir` | Open UEFI ESP root directory handle. |
| `slotDirPath` | Slot directory path (`\EFI\BASALT`, `\EFI\BASALT.PREV`, or `\EFI\BASALT.NEXT`). |
| `allowBootDirKernelFallback` | True only for primary `\EFI\BASALT` to allow loading `\EFI\BOOT\BOOT{X64,AA64}.EFI` when absent from the slot. |
| `secureBootActive` | True when UEFI Secure Boot is enabled. |
| `hasLoadOptions` | True when UEFI LoadOptions supplied recognized boot options. |
| `loadOptsCfg` | Parsed UEFI LoadOptions configuration. |
| `bootServices` | Active UEFI Boot Services dispatch table. |
| `slotCfg` | Receives the resolved configuration for this slot. |
| `strict` | Receives true when strict Base OS manifest authentication applied. |
| `authErr` | Receives the authentication status code. |

**Returns** True when the slot is complete and authenticated.

### IsBaseOnlySlot

```csharp
private static bool IsBaseOnlySlot()
```

Checks whether every staged image in the current slot is a canonical Base OS SIP tag.

**Returns** True when the slot contains no verification harness or non-Base binaries.

### HasForbiddenLoadOptionsOverride

```csharp
private static bool HasForbiddenLoadOptionsOverride(
    in BootConfig signedCfg,
    in BootConfig loadOptsCfg
)
```

Checks whether UEFI LoadOptions attempts to change any security-sensitive boot policy field.

| Parameter | Description |
| --- | --- |
| `signedCfg` | Configuration parsed from the slot's signed `BOOT.CFG`. |
| `loadOptsCfg` | Configuration parsed from UEFI LoadOptions. |

**Returns** True when LoadOptions overrides `root`, `profile`, `auto_halt`, or `hwcompat`.

### MergeLoadOptions

```csharp
private static void MergeLoadOptions(
    in BootConfig loadOptsCfg,
    ref BootConfig target
)
```

Applies non-strict UEFI LoadOptions fields on top of a verification ESP configuration.

| Parameter | Description |
| --- | --- |
| `loadOptsCfg` | Parsed UEFI LoadOptions. |
| `target` | Configuration updated in place. |

### TryStageSlotBootCfg

```csharp
private static void TryStageSlotBootCfg(
    EfiFileProtocol* rootDir,
    string slotDirPath,
    EfiBootServices* bootServices
)
```

Reads `\EFI\BASALT\BOOT.CFG` or `\EFI\BASALT.PREV\BOOT.CFG` into one dedicated EfiLoaderData page.

| Parameter | Description |
| --- | --- |
| `rootDir` | Open UEFI ESP root directory handle. |
| `slotDirPath` | Candidate slot directory path. |
| `bootServices` | Active UEFI Boot Services dispatch table. |

### StageDirectoryIntoTable

```csharp
private static bool StageDirectoryIntoTable(
    EfiFileProtocol* rootDir,
    string dirPathLiteral,
    EfiBootServices* bootServices
)
```

Stages all regular executable files from `dirPathLiteral` into the dynamic descriptor table.

| Parameter | Description |
| --- | --- |
| `rootDir` | Open UEFI ESP root directory handle. |
| `dirPathLiteral` | Backslash-delimited directory path relative to the ESP root. |
| `bootServices` | Active UEFI Boot Services dispatch table. |

**Returns** True when the directory opened cleanly and at least one binary was staged.

### ReleaseSlotResourcesBeforeExitBootServices

```csharp
private static void ReleaseSlotResourcesBeforeExitBootServices(
    EfiBootServices* bootServices
)
```

Frees all UEFI-allocated staging buffers (SIPs, kernel, and `BOOT.CFG`) prior to ExitBootServices when switching A/B boot slots or rejecting a slot.

| Parameter | Description |
| --- | --- |
| `bootServices` | Active UEFI Boot Services dispatch table. |

### TryReadSlotStateFile

```csharp
private static bool TryReadSlotStateFile(
    EfiFileProtocol* rootDir,
    out BasaltSlotRecord record
)
```

Reads and validates the 512-byte `\EFI\BOOT\BASALT.SLOT` A/B lifecycle record.

| Parameter | Description |
| --- | --- |
| `rootDir` | Open UEFI ESP root directory handle. |
| `record` | Receives the parsed and CRC-validated slot record. |

**Returns** True when the slot state file existed and passed validation.

### TryWriteSlotStateFile

```csharp
private static bool TryWriteSlotStateFile(
    EfiFileProtocol* rootDir,
    in BasaltSlotRecord record
)
```

Writes and flushes a 512-byte CRC-32-protected `\EFI\BOOT\BASALT.SLOT` record prior to ExitBootServices.

| Parameter | Description |
| --- | --- |
| `rootDir` | Open UEFI ESP root directory handle. |
| `record` | Slot record to persist. |

**Returns** True when the file was written and flushed cleanly.

### ConsumeTrialHandoffVariable

```csharp
private static bool ConsumeTrialHandoffVariable(
    EfiRuntimeServices* rt,
    ulong expectedSequence
)
```

Reads and immediately deletes the volatile boot-services-only `BasaltTrialHandoff` sequence variable.

| Parameter | Description |
| --- | --- |
| `rt` | Active UEFI Runtime Services table. |
| `expectedSequence` | Sequence number from `\EFI\BOOT\BASALT.SLOT`. |

**Returns** True when the variable existed with an exact matching sequence number.

### DeleteTrialHandoffVariable

```csharp
private static void DeleteTrialHandoffVariable(EfiRuntimeServices* rt)
```

Deletes the volatile boot-services-only `BasaltTrialHandoff` variable if present.

| Parameter | Description |
| --- | --- |
| `rt` | Active UEFI Runtime Services table. |

### TryChainloadNextKernel

```csharp
private static bool TryChainloadNextKernel(
    void* imageHandle,
    EfiLoadedImageProtocol* parentLoadedImage,
    EfiSystemTable* systemTable,
    EfiSimpleFileSystemProtocol* sfs,
    ref EfiFileProtocol* rootDir,
    ulong sequence,
    byte* kernelPtr,
    nuint kernelBytes
)
```

Sets the volatile boot-services-only `BasaltTrialHandoff` variable, loads the authenticated `\EFI\BASALT.NEXT` kernel via `LoadImage`, and transfers execution via `StartImage`.

| Parameter | Description |
| --- | --- |
| `imageHandle` | Parent UEFI image handle. |
| `parentLoadedImage` | Loaded image protocol for the parent image. |
| `systemTable` | UEFI system table. |
| `sfs` | ESP Simple File System protocol used to reopen `rootDir` if `StartImage` fails. |
| `rootDir` | Open UEFI ESP root directory handle (closed before `StartImage`, reopened on failure). |
| `sequence` | Sequence number to pass in the volatile handoff variable. |
| `kernelPtr` | Readable pointer to the authenticated `\EFI\BASALT.NEXT` kernel binary. |
| `kernelBytes` | Exact byte length of the kernel binary. |

**Returns** True only if chainload succeeded and returned cleanly (normally `StartImage` does not return).

### TryBuildChildKernelDevicePath

```csharp
private static bool TryBuildChildKernelDevicePath(
    EfiBootServices* bs,
    void* deviceHandle,
    string filePath,
    byte* dst,
    int dstCapacity
)
```

Constructs a concatenated UEFI device path combining `deviceHandle` and a `MEDIA_FILEPATH_DP` node for `filePath`.

| Parameter | Description |
| --- | --- |
| `bs` | Active UEFI Boot Services table. |
| `deviceHandle` | Parent ESP volume device handle. |
| `filePath` | Backslash-delimited UEFI file path. |
| `dst` | Destination byte buffer for the constructed device path. |
| `dstCapacity` | Capacity of `dst` in bytes. |

**Returns** True when the device path fit within `dstCapacity` and was constructed cleanly.

### StageKernelForSlot

```csharp
private static void StageKernelForSlot(
    EfiFileProtocol* rootDir,
    string slotDirPath,
    bool allowBootDirKernelFallback,
    EfiBootServices* bootServices
)
```

Stages the target slot's signed UEFI kernel image for pre-execution verification and Ring-3 installer handoff.

| Parameter | Description |
| --- | --- |
| `rootDir` | Open UEFI ESP root directory handle. |
| `slotDirPath` | Candidate slot directory path (`\EFI\BASALT`, `\EFI\BASALT.PREV`, or `\EFI\BASALT.NEXT`). |
| `allowBootDirKernelFallback` | True to fall back to `\EFI\BOOT\BOOT{X64,AA64}.EFI` when absent from the slot directory. |
| `bootServices` | Active UEFI Boot Services dispatch table. |

### EqualsExactAscii

```csharp
private static bool EqualsExactAscii(string left, string right)
```

Compares two short ASCII strings for exact equality without managed string helper dependencies.

| Parameter | Description |
| --- | --- |
| `left` | First string literal. |
| `right` | Second string literal. |

**Returns** True when lengths and characters match identically.

### TryStageSingleKernelPath

```csharp
private static bool TryStageSingleKernelPath(
    EfiFileProtocol* rootDir,
    string pathLiteral,
    EfiBootServices* bootServices
)
```

Attempts to read one candidate UEFI kernel binary path into dedicated EfiLoaderData pages.

| Parameter | Description |
| --- | --- |
| `rootDir` | Open UEFI ESP root directory handle. |
| `pathLiteral` | Candidate ESP file path. |
| `bootServices` | Active UEFI Boot Services dispatch table. |

**Returns** True when the kernel binary was staged cleanly.

### SortStagedImagesByTag

```csharp
private static void SortStagedImagesByTag()
```

Sorts the dynamic staged-image descriptor table in ascending order of [`StagedBootImage.NameTag`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Uefi-StagedBootImage) for deterministic boot handoff ordering.

### IsSkippedEntryName

```csharp
private static bool IsSkippedEntryName(char* name)
```

Checks whether a UTF-16 directory entry name should be skipped (dot entries or BOOT.CFG).

| Parameter | Description |
| --- | --- |
| `name` | Null-terminated UTF-16 filename. |

**Returns** True when the entry is not a staged binary.

### ComputeImageNameTag

```csharp
private static ulong ComputeImageNameTag(char* fileName)
```

Packs the uppercase filename stem before the last dot into an 8-byte little-endian ASCII tag.

| Parameter | Description |
| --- | --- |
| `fileName` | Null-terminated UTF-16 filename. |

**Returns** Non-zero 8-byte ASCII image tag, or 0 if invalid.

### EqualsIgnoreCaseAscii

```csharp
private static bool EqualsIgnoreCaseAscii(char* utf16, string ascii)
```

Compares a null-terminated UTF-16 string with an ASCII literal ignoring ASCII case.

| Parameter | Description |
| --- | --- |
| `utf16` | Null-terminated UTF-16 string pointer. |
| `ascii` | Expected uppercase ASCII string. |

**Returns** True when lengths and characters match case-insensitively.

### ReadFileIntoBuffer

```csharp
private static nuint ReadFileIntoBuffer(
    EfiFileProtocol* dir,
    char* fileName,
    byte* dst,
    nuint expectedBytes
)
```

Reads an entire file from `dir` into `dst` up to `expectedBytes`.

| Parameter | Description |
| --- | --- |
| `dir` | Open \\EFI\\BASALT directory handle. |
| `fileName` | Null-terminated UTF-16 filename relative to `dir`. |
| `dst` | Destination byte buffer pointer. |
| `expectedBytes` | Allocated capacity of `dst` in bytes. |

**Returns** Total bytes read, or 0 on error.
