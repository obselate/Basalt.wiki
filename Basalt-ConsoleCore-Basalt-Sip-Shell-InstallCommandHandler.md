[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.InstallCommandHandler`

**Declared access** `public`

Executes the Basalt Console `install` noun (`status`, `inspect`, `run`, `update`, `rollback`) with Ring-3 Authenticode verification and non-destructive GPT/FAT32 provisioning.

## Public members

### Execute

```csharp
public static void Execute(
    CommandExecutor exec,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes the `install` console noun (`status`, `inspect`, `run`, `update`, `rollback`).

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor providing SUP.DIR and key-value option helpers. |
| `line` | Input ASCII command line buffer. |
| `st` | Parsed command stage. |
| `result` | Reusable output table populated with structured installer diagnostics. |

### TryConfirmPendingTrialBoot

```csharp
public static bool TryConfirmPendingTrialBoot(
    CommandExecutor exec,
    out string outStatus
)
```

Automatically promotes a healthy `TrialBooting` or `Promoting``\EFI\BASALT.NEXT` boot slot into `\EFI\BASALT`.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `outStatus` | Receives a short operator status message. |

**Returns** True when a pending trial or promotion was confirmed cleanly.

### TryDetectBlankInstallTarget

```csharp
public static bool TryDetectBlankInstallTarget(
    CommandExecutor exec,
    out string hint
)
```

Probes for a completely blank NVMe or SATA disk when booted from RAMDisk and returns a concise first-boot install hint.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `hint` | Receives the first-boot console notice when a blank install target is found, or empty string otherwise. |

**Returns** True when booted on RAMDisk and an unpartitioned blank NVMe or SATA target disk is available.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `AdminBlkRingBase` | `ulong` | Virtual base address for the transient 4 KB admin block session ring VMO. |
| `BootImageMapBase` | `ulong` | Virtual base address for mapping one staged boot PE32+ image during Authenticode verification and ESP installation (up to 4 MB). |
| `CopyStagingBase` | `ulong` | Virtual base address for the transient 2 MB file copy buffer used by `install update` and `install rollback`. |
| `MaxBootImageBytes` | `ulong` | Maximum supported single PE32+ boot image byte size for Ring-3 verification and A/B copy (2 MB). |
| `NvramReqMagic` | `ulong` | Magic word identifying an 80-byte pre-ExitBootServices NVRAM.REQ payload ("BASALTNV"). |
| `OtaBundleMapBase` | `ulong` | Virtual base address for mapping a downloaded Tier-1 Base OS OTA `.bpkg` release bundle (up to 16 MB). |
| `SlotStateBytes` | `ulong` | Exact byte length of `\EFI\BOOT\BASALT.SLOT`. |
| `SlotStateConfirmed` | `uint` | Slot lifecycle state: primary `\EFI\BASALT` is confirmed healthy. |
| `SlotStateMagic` | `ulong` | Magic word identifying a 512-byte `\EFI\BOOT\BASALT.SLOT` A/B state record ("BSLTSLT1"). |
| `SlotStatePromoting` | `uint` | Slot lifecycle state: `\EFI\BASALT.NEXT` is being promoted into `\EFI\BASALT`. |
| `SlotStateRolledBack` | `uint` | Slot lifecycle state: trial failed and reverted to `\EFI\BASALT`. |
| `SlotStateTrialBooting` | `uint` | Slot lifecycle state: `\EFI\BASALT.NEXT` trial boot is running prior to health confirmation. |
| `SlotStateTrialPending` | `uint` | Slot lifecycle state: `\EFI\BASALT.NEXT` is staged and awaiting trial boot. |
| `SlotStateVersion` | `uint` | Supported `\EFI\BOOT\BASALT.SLOT` on-disk record version. |
| `_otaEmptyPub` | `byte[]` | Reusable empty 2,649-byte key buffer for Tier-1 OTA signature verification. |
| `_otaParsed` | `BpkgParsedManifest` | Reusable parsed manifest container for `install update https://...` OTA bundle validation. |
| `_shaActual` | `byte[]` | Reusable 32-byte readback SHA-256 digest buffer for ESP readback verification. |
| `_shaExpected` | `byte[]` | Reusable 32-byte expected SHA-256 digest buffer for ESP readback verification. |

[AppendDiskSerial](#appenddiskserial) / [AppendKvRow](#appendkvrow) / [AppendKvU64Row](#appendkvu64row) / [BaseImageFileName](#baseimagefilename) / [CloseAdminBlockSession](#closeadminblocksession) / [ConfirmTrialOnTarget](#confirmtrialontarget) / [CopySlotFiles](#copyslotfiles) / [ExecuteInspect](#executeinspect) / [ExecuteInstallConfirm](#executeinstallconfirm) / [ExecuteInstallRollback](#executeinstallrollback) / [ExecuteInstallRun](#executeinstallrun) / [ExecuteInstallUpdate](#executeinstallupdate) / [ExecuteOtaBundleUpdate](#executeotabundleupdate) / [ExecuteStatus](#executestatus) / [FetchBootImageVmo](#fetchbootimagevmo) / [FindKvOption](#findkvoption) / [GetBaseImageTags](#getbaseimagetags) / [HasBootSetMarker](#hasbootsetmarker) / [InspectOneBlockTarget](#inspectoneblocktarget) / [IsFallbackLoaderOurs](#isfallbackloaderours) / [KernelFileNameForArch](#kernelfilenameforarch) / [LayoutStateName](#layoutstatename) / [MatchesSlotKernelBytes](#matchesslotkernelbytes) / [OpenAdminBlockSession](#openadminblocksession) / [ProbeBlankTarget](#probeblanktarget) / [ReadEspSlotState](#readespslotstate) / [ReadOtaStampSec](#readotastampsec) / [ResolveInstallTarget](#resolveinstalltarget) / [SetDiskRefusalError](#setdiskrefusalerror) / [SyncFsVolumeOnExec](#syncfsvolumeonexec) / [VerifyAllStagedBaseImages](#verifyallstagedbaseimages) / [VerifyMappedBootImageVmo](#verifymappedbootimagevmo) / [WriteAndVerifyEspFile](#writeandverifyespfile) / [WriteDefaultBootConfig](#writedefaultbootconfig) / [WriteDefaultBootConfigVerified](#writedefaultbootconfigverified) / [WriteEspSlotState](#writeespslotstate) / [WriteNvramRequestFile](#writenvramrequestfile) / [WriteOtaStampSec](#writeotastampsec) / [WriteVerifiedBaseImagesToEsp](#writeverifiedbaseimagestoesp) / [WriteVerifiedBaseImagesToEspSlotOnly](#writeverifiedbaseimagestoespslotonly)

### AppendDiskSerial

```csharp
private static void AppendDiskSerial(
    byte[] dst,
    ref int len,
    int cap,
    ulong serialWord
)
```

Appends printable trimmed ASCII characters from an 8-byte little-endian serial word, or `"unknown"` when empty.

| Parameter | Description |
| --- | --- |
| `dst` | Destination ASCII byte buffer. |
| `len` | Current valid byte count updated in place. |
| `cap` | Maximum capacity of &lt;paramref name="dst"/&gt;. |
| `serialWord` | Packed 8-byte little-endian serial prefix. |

### AppendKvRow

```csharp
private static void AppendKvRow(ConsoleTable result, string key, string val)
```

Appends one string key-value row to a 2-column ConsoleTable.

| Parameter | Description |
| --- | --- |
| `result` | Destination table. |
| `key` | Property name. |
| `val` | Property string value. |

### AppendKvU64Row

```csharp
private static void AppendKvU64Row(ConsoleTable result, string key, ulong val)
```

Appends one unsigned-integer key-value row to a 2-column ConsoleTable.

| Parameter | Description |
| --- | --- |
| `result` | Destination table. |
| `key` | Property name. |
| `val` | Unsigned 64-bit property value. |

### BaseImageFileName

```csharp
private static string BaseImageFileName(int index, ulong archKind)
```

Returns the ESP filename for Base OS image index &lt;paramref name="index"/&gt; (0..7).

| Parameter | Description |
| --- | --- |
| `index` | Zero-based Base OS image index. |
| `archKind` | Target architecture identifier (1=x64, 2=arm64). |

**Returns** Target uppercase FAT32 filename.

### CloseAdminBlockSession

```csharp
private static void CloseAdminBlockSession(
    ulong blkEp,
    ulong blkRingVmo,
    ulong dmaVmo,
    ulong bufSlot
)
```

Unregisters the 512 KB DMA staging buffer and closes all handles associated with an admin block session.

| Parameter | Description |
| --- | --- |
| `blkEp` | Admin block channel endpoint handle. |
| `blkRingVmo` | Client-owned 4 KB block session ring VMO handle. |
| `dmaVmo` | Client-owned 512 KB DMA staging VMO handle. |
| `bufSlot` | Registered DMA buffer slot index. |

### ConfirmTrialOnTarget

```csharp
private static bool ConfirmTrialOnTarget(
    CommandExecutor exec,
    ulong targetTag,
    out string outStatus
)
```

Runs the crash-safe promotion sequence (`BASALT -> BASALT.PREV`, `Promoting`, `BASALT.NEXT -> BASALT+BOOT`, `ota.stamp`, `Confirmed`) on &lt;paramref name="targetTag"/&gt;.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `targetTag` | Target block service tag (`BLK.NVME` or `BLK.AHCI`). |
| `outStatus` | Receives a short diagnostic message. |

**Returns** True when promotion and durable confirmation completed cleanly.

### CopySlotFiles

```csharp
private static bool CopySlotFiles(
    Fat32EspProvisioner prov,
    uint srcCl,
    uint dstCl,
    ulong archKind,
    bool requireVerify
)
```

Copies all Base OS images and BOOT.CFG between slot directories using &lt;see cref="CopyStagingBase"/&gt; with atomic replacement and SHA-256 readback verification.

| Parameter | Description |
| --- | --- |
| `prov` | Mounted FAT32 ESP provisioner. |
| `srcCl` | Source slot directory cluster. |
| `dstCl` | Destination slot directory cluster. |
| `archKind` | Target architecture identifier (1=x64, 2=arm64). |
| `requireVerify` | True on rollback and promotion to enforce Authenticode verification on every PE image. |

**Returns** True when all slot files were copied and verified cleanly.

### ExecuteInspect

```csharp
private static void ExecuteInspect(CommandExecutor exec, ConsoleTable result)
```

Executes `install inspect` enumerating candidate physical block devices, serial prefixes, layout states, foreign partition protection counts, ESP geometry, and free unallocated space.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `result` | Output structured disk inspection table. |

### ExecuteInstallConfirm

```csharp
private static void ExecuteInstallConfirm(
    CommandExecutor exec,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `install confirm [target:nvme\|ahci]` promoting a healthy `\EFI\BASALT.NEXT` trial boot into `\EFI\BASALT`.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `line` | Input ASCII command line buffer. |
| `st` | Parsed command stage. |
| `result` | Output structured confirmation result table. |

### ExecuteInstallRollback

```csharp
private static void ExecuteInstallRollback(
    CommandExecutor exec,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `install rollback [target:nvme\|ahci]` restoring Authenticode-verified images from `\EFI\BASALT.PREV\` into `\EFI\BASALT\`.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `line` | Input ASCII command line buffer. |
| `st` | Parsed command stage. |
| `result` | Output structured rollback result table. |

### ExecuteInstallRun

```csharp
private static void ExecuteInstallRun(
    CommandExecutor exec,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `install run [target:nvme\|ahci] [confirm:erase]` verifying all 8 PE32+ images, enforcing disk-layout safety, preserving existing BasaltFS data and foreign fallback loaders, and writing Base OS + BOOT.CFG + NVRAM.REQ.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `line` | Input ASCII command line buffer. |
| `st` | Parsed command stage. |
| `result` | Output structured install result table. |

### ExecuteInstallUpdate

```csharp
private static void ExecuteInstallUpdate(
    CommandExecutor exec,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `install update [target:nvme\|ahci]` backing up active `\EFI\BASALT\` to `\EFI\BASALT.PREV\` before writing verified Base OS images.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `line` | Input ASCII command line buffer. |
| `st` | Parsed command stage. |
| `result` | Output structured update result table. |

### ExecuteOtaBundleUpdate

```csharp
private static void ExecuteOtaBundleUpdate(
    CommandExecutor exec,
    byte[] line,
    int urlOff,
    int urlLen,
    ulong targetTag,
    string targetLabel,
    ConsoleTable result
)
```

Executes `install update https://... [target:nvme\|ahci]` streaming a Tier-1 signed Base OS OTA `.bpkg`, verifying hybrid `BSLTSIG1` + per-image Authenticode, backing up `\EFI\BASALT\` to `\EFI\BASALT.PREV\`, and atomically writing all 8 updated images.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `line` | Source ASCII command line buffer. |
| `urlOff` | Starting byte offset of the `https://` OTA bundle URL. |
| `urlLen` | Byte length of the OTA bundle URL. |
| `targetTag` | Target block service tag (`BLK.NVME` or `BLK.AHCI`). |
| `targetLabel` | Human-readable target label. |
| `result` | Output structured OTA update report or error. |

### ExecuteStatus

```csharp
private static void ExecuteStatus(CommandExecutor exec, ConsoleTable result)
```

Executes `install status` displaying UEFI Secure Boot, A/B slot, NVRAM registration, and live kernel Authenticode verification status.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `result` | Output structured key-value table. |

### FetchBootImageVmo

```csharp
private static bool FetchBootImageVmo(
    CommandExecutor exec,
    ulong imageTag,
    out ulong outVmo,
    out ulong outBytes,
    out ulong outBootFlags,
    out ulong outArchKind
)
```

Requests an attenuated read-only VMO grant for one staged boot image from Supervisor via DirOpGetBootImageVmo.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `imageTag` | 0 for the running kernel EFI binary, or an 8-byte ASCII BasaltBootImageEntry tag. |
| `outVmo` | Receives the read-only VMO grant handle (caller must revoke). |
| `outBytes` | Receives the exact image byte length. |
| `outBootFlags` | Receives the BasaltBootInfo BootFlags byte. |
| `outArchKind` | Receives the BasaltBootInfo ArchKind byte (1=x64, 2=arm64). |

**Returns** True when Supervisor returned RpcOk and delivered the VMO grant.

### FindKvOption

```csharp
private static bool FindKvOption(
    byte[] line,
    ParsedCommandStage st,
    string key,
    out int outValOff,
    out int outValLen
)
```

Finds a `key:value` option inside &lt;paramref name="st"/&gt; and returns the slice of `value`.

| Parameter | Description |
| --- | --- |
| `line` | Input ASCII command line buffer. |
| `st` | Parsed command stage. |
| `key` | Target option key name. |
| `outValOff` | Receives value starting offset in &lt;paramref name="line"/&gt;. |
| `outValLen` | Receives value byte length. |

**Returns** True when the key option was present.

### GetBaseImageTags

```csharp
private static ulong[] GetBaseImageTags()
```

Returns the ordered 8-entry list of Base OS boot image tags (0 for kernel EFI followed by the 7 Base OS SIPs).

**Returns** 8-element array of boot image tags.

### HasBootSetMarker

```csharp
private static bool HasBootSetMarker(ulong addr, ulong byteLen)
```

Checks whether a mapped ASCII `BOOT.CFG` buffer contains `# BASALT-BOOTSET-V1`.

| Parameter | Description |
| --- | --- |
| `addr` | Readable virtual address of `BOOT.CFG`. |
| `byteLen` | Exact byte length of `BOOT.CFG`. |

**Returns** True when the signed boot-set manifest header line is present.

### InspectOneBlockTarget

```csharp
private static void InspectOneBlockTarget(
    CommandExecutor exec,
    ulong serviceTag,
    string label,
    bool writableTarget,
    ConsoleTable result
)
```

Connects an admin inspection session to one block service tag and appends its disk layout row to &lt;paramref name="result"/&gt;.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `serviceTag` | Target block service tag. |
| `label` | Display target name (nvme, ahci, or usb). |
| `writableTarget` | True when the target supports installation writes (nvme or ahci). |
| `result` | Destination inspection table. |

### IsFallbackLoaderOurs

```csharp
private static bool IsFallbackLoaderOurs(
    Fat32EspProvisioner prov,
    uint bootCl,
    uint basaltCl,
    uint prevCl,
    string kernName,
    out bool outExists
)
```

Checks whether an existing `\EFI\BOOT` fallback loader is ours by Authenticode verification or exact comparison against `\EFI\BASALT` or `\EFI\BASALT.PREV`.

| Parameter | Description |
| --- | --- |
| `prov` | Mounted FAT32 ESP provisioner. |
| `bootCl` | Starting cluster of `\EFI\BOOT`. |
| `basaltCl` | Starting cluster of `\EFI\BASALT`. |
| `prevCl` | Starting cluster of `\EFI\BASALT.PREV`. |
| `kernName` | Architecture loader filename (`BOOTX64.EFI` or `BOOTAA64.EFI`). |
| `outExists` | Receives true when a fallback loader currently exists in `\EFI\BOOT`. |

**Returns** True when no fallback loader exists or the existing fallback loader is recognized as ours.

### KernelFileNameForArch

```csharp
private static string KernelFileNameForArch(ulong archKind)
```

Returns the UEFI filename for the running kernel EFI binary matching &lt;paramref name="archKind"/&gt;.

| Parameter | Description |
| --- | --- |
| `archKind` | Target architecture identifier (1=x64, 2=arm64). |

**Returns** `"BOOTAA64.EFI"` for ARM64 or `"BOOTX64.EFI"` for x86_64.

### LayoutStateName

```csharp
private static string LayoutStateName(uint layoutState)
```

Maps a SipServiceProtocol.DiskLayout\* numeric constant to its concise display token.

| Parameter | Description |
| --- | --- |
| `layoutState` | Driver layout classification constant. |

**Returns** Display token (`blank`, `gpt`, `mbr`, `gpt-bad`, `data`, or `unreadable`).

### MatchesSlotKernelBytes

```csharp
private static bool MatchesSlotKernelBytes(
    Fat32EspProvisioner prov,
    uint slotCl,
    string kernName,
    uint expectedSize
)
```

Compares &lt;paramref name="expectedSize"/&gt; bytes loaded at &lt;see cref="CopyStagingBase"/&gt; against &lt;paramref name="kernName"/&gt; inside &lt;paramref name="slotCl"/&gt;.

| Parameter | Description |
| --- | --- |
| `prov` | Mounted FAT32 ESP provisioner. |
| `slotCl` | Slot directory starting cluster (`\EFI\BASALT` or `\EFI\BASALT.PREV`). |
| `kernName` | Architecture loader filename. |
| `expectedSize` | Expected file byte length already loaded at &lt;see cref="CopyStagingBase"/&gt;. |

**Returns** True when the slot file exists with the exact same size and content.

### OpenAdminBlockSession

```csharp
private static bool OpenAdminBlockSession(
    CommandExecutor exec,
    ulong serviceTag,
    out ulong outBlkEp,
    out ulong outBlkRingVmo,
    out ulong outDmaVmo,
    out ulong outBufSlot,
    out ulong outTotalSectors,
    out uint outForeignCount,
    out ulong outBasaltVisible,
    out uint outLayoutState,
    out ulong outSerialWord
)
```

Opens an admin provisioning block session over DirOpConnectAdminBlock, registers a 512 KB DMA staging VMO, and queries disk layout.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `serviceTag` | Target block service tag (BLK.NVME, BLK.AHCI, or BLK.USB). |
| `outBlkEp` | Receives client block channel endpoint handle. |
| `outBlkRingVmo` | Receives client-owned 4 KB block session ring VMO handle. |
| `outDmaVmo` | Receives client-owned 512 KB DMA staging VMO handle mapped at &lt;see cref="Fat32EspProvisioner.DmaStagingBase"/&gt;. |
| `outBufSlot` | Receives registered DMA buffer slot index. |
| `outTotalSectors` | Receives total physical 512-byte disk sectors. |
| `outForeignCount` | Receives driver-reported pre-existing foreign partition count. |
| `outBasaltVisible` | Receives current BasaltFS visible sector count. |
| `outLayoutState` | Receives driver-classified SipServiceProtocol.DiskLayout\* state. |
| `outSerialWord` | Receives packed 8-byte little-endian ASCII serial prefix. |

**Returns** True when the admin block session and DMA staging buffer are ready.

### ProbeBlankTarget

```csharp
private static bool ProbeBlankTarget(CommandExecutor exec, ulong serviceTag)
```

Opens a transient admin inspection session on one block service and reports whether the driver classified it as a blank disk with zero foreign partitions.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `serviceTag` | Target block service tag (`BLK.NVME` or `BLK.AHCI`). |

**Returns** True when the driver reported DiskLayoutBlank, total size is at least 128 MB, and zero foreign partitions are locked.

### ReadEspSlotState

```csharp
private static bool ReadEspSlotState(
    Fat32EspProvisioner prov,
    uint bootCl,
    out uint outState,
    out ulong outSeq,
    out uint outAttempts,
    out ulong outPendingStamp,
    out ulong outConfirmedStamp
)
```

Reads and validates `\EFI\BOOT\BASALT.SLOT` using a temporary 4 KB mapping at &lt;see cref="BootImageMapBase"/&gt;.

| Parameter | Description |
| --- | --- |
| `prov` | Mounted FAT32 ESP provisioner. |
| `bootCl` | Starting cluster of `\EFI\BOOT`. |
| `outState` | Receives slot lifecycle state code. |
| `outSeq` | Receives monotonic state sequence number. |
| `outAttempts` | Receives remaining trial boot attempts. |
| `outPendingStamp` | Receives pending OTA timestamp. |
| `outConfirmedStamp` | Receives confirmed OTA anti-rollback timestamp. |

**Returns** True when a valid CRC-32-protected slot record was read.

### ReadOtaStampSec

```csharp
private static ulong ReadOtaStampSec(CommandExecutor exec)
```

Reads the persisted 8-byte Base OS OTA anti-rollback stamp from `/system/keys/ota.stamp` (returns 0 if absent).

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |

**Returns** Last accepted OTA UNIX timestamp in seconds, or 0.

### ResolveInstallTarget

```csharp
private static bool ResolveInstallTarget(
    byte[] line,
    ParsedCommandStage st,
    out ulong outServiceTag,
    out string outLabel
)
```

Resolves the optional `target:<nvme\|ahci>` option from &lt;paramref name="st"/&gt; (defaulting to nvme).

| Parameter | Description |
| --- | --- |
| `line` | Input ASCII command line buffer. |
| `st` | Parsed command stage. |
| `outServiceTag` | Receives ServiceTagBlockNvme or ServiceTagBlockAhci. |
| `outLabel` | Receives `"nvme"` or `"ahci"`. |

**Returns** True when the target argument is valid.

### SetDiskRefusalError

```csharp
private static void SetDiskRefusalError(
    ConsoleTable result,
    string diskKindName,
    ulong diskMb,
    ulong serialWord,
    string reasonSuffix,
    string eraseTargetLabel
)
```

Formats a standardized disk refusal message naming the bus, size in MB, and serial into &lt;paramref name="result"/&gt;.

| Parameter | Description |
| --- | --- |
| `result` | Destination console table receiving the error text. |
| `diskKindName` | Bus display label (`NVMe` or `SATA`). |
| `diskMb` | Disk capacity in MB. |
| `serialWord` | Little-endian 8-byte ASCII serial prefix from the block driver. |
| `reasonSuffix` | Descriptive refusal sentence following the disk identity. |
| `eraseTargetLabel` | Non-empty target label (`nvme` or `ahci`) when appending ` confirm:erase'`. |

### SyncFsVolumeOnExec

```csharp
private static bool SyncFsVolumeOnExec(CommandExecutor exec)
```

Commits a durable BasaltFS volume sync through the active FS.ROOT session.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |

**Returns** True when FsOpSyncVolume succeeded.

### VerifyAllStagedBaseImages

```csharp
private static bool VerifyAllStagedBaseImages(
    CommandExecutor exec,
    out ulong outArchKind
)
```

Verifies PE32+ Authenticode signatures on the running kernel EFI binary and all 7 Base OS SIPs before writing any disk sectors.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `outArchKind` | Receives the active BasaltBootInfo ArchKind (1=x64, 2=arm64). |

**Returns** True when all 8 images passed Ring-3 RSA-2048 Authenticode verification.

### VerifyMappedBootImageVmo

```csharp
private static bool VerifyMappedBootImageVmo(ulong vmo, ulong byteLen)
```

Maps a staged boot image VMO read-only at &lt;see cref="BootImageMapBase"/&gt;, verifies its Authenticode signature, and unmaps it cleanly.

| Parameter | Description |
| --- | --- |
| `vmo` | Read-only boot image VMO grant handle. |
| `byteLen` | Exact PE32+ image byte length. |

**Returns** True when the image passed RSA-2048 Authenticode verification.

### WriteAndVerifyEspFile

```csharp
private static bool WriteAndVerifyEspFile(
    Fat32EspProvisioner prov,
    uint dirCl,
    string fname,
    ulong srcVaddr,
    uint fileSize
)
```

Writes a file using crash-safe cluster replacement and verifies persisted bytes by reading them back into &lt;see cref="CopyStagingBase"/&gt; and comparing SHA-256 digests.

| Parameter | Description |
| --- | --- |
| `prov` | Mounted FAT32 ESP provisioner. |
| `dirCl` | Target directory cluster. |
| `fname` | Target filename. |
| `srcVaddr` | Source payload virtual address. |
| `fileSize` | Exact payload byte length. |

**Returns** True when write and readback SHA-256 verification both succeeded.

### WriteDefaultBootConfig

```csharp
private static bool WriteDefaultBootConfig(
    CommandExecutor exec,
    Fat32EspProvisioner prov,
    uint basaltCl
)
```

Writes the active slot's authenticated signed `\EFI\BASALT\BOOT.CFG` file to the target ESP.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor used to request the authenticated `BOOT.CFG` VMO from Supervisor. |
| `prov` | Mounted FAT32 ESP provisioner. |
| `basaltCl` | Starting cluster of `\EFI\BASALT`. |

**Returns** True when the signed BOOT.CFG was written cleanly.

### WriteDefaultBootConfigVerified

```csharp
private static bool WriteDefaultBootConfigVerified(
    CommandExecutor exec,
    Fat32EspProvisioner prov,
    uint slotCl
)
```

Writes the active slot's authenticated signed `BOOT.CFG` to &lt;paramref name="slotCl"/&gt; with atomic replace and SHA-256 readback verification.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `prov` | Mounted FAT32 ESP provisioner. |
| `slotCl` | Target slot directory cluster. |

**Returns** True when the signed BOOT.CFG was written and verified cleanly.

### WriteEspSlotState

```csharp
private static bool WriteEspSlotState(
    Fat32EspProvisioner prov,
    uint bootCl,
    uint state,
    ulong seq,
    uint attempts,
    ulong pendingStamp,
    ulong confirmedStamp
)
```

Writes a 512-byte CRC-32-protected `\EFI\BOOT\BASALT.SLOT` record using crash-safe cluster replacement.

| Parameter | Description |
| --- | --- |
| `prov` | Mounted FAT32 ESP provisioner. |
| `bootCl` | Starting cluster of `\EFI\BOOT`. |
| `state` | Lifecycle state code to record. |
| `seq` | Monotonic sequence number. |
| `attempts` | Remaining trial boot attempts. |
| `pendingStamp` | Pending OTA timestamp or 0. |
| `confirmedStamp` | Confirmed OTA anti-rollback floor timestamp. |

**Returns** True when the slot state file was written and replaced cleanly.

### WriteNvramRequestFile

```csharp
private static bool WriteNvramRequestFile(
    Fat32EspProvisioner prov,
    uint basaltCl,
    ulong archKind
)
```

Writes the 80-byte pre-ExitBootServices `\EFI\BASALT\NVRAM.REQ` descriptor so first cold boot registers `Boot005A` and prepends `BootOrder`.

| Parameter | Description |
| --- | --- |
| `prov` | Mounted FAT32 ESP provisioner containing ESP GPT partition metadata. |
| `basaltCl` | Starting cluster of `\EFI\BASALT`. |
| `archKind` | Target architecture identifier (1=x64, 2=arm64). |

**Returns** True when NVRAM.REQ was written cleanly.

### WriteOtaStampSec

```csharp
private static bool WriteOtaStampSec(CommandExecutor exec, ulong stampSec)
```

Persists the verified Base OS OTA UNIX timestamp into `/system/keys/ota.stamp`.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `stampSec` | Verified OTA bundle UNIX timestamp. |

**Returns** True when written cleanly.

### WriteVerifiedBaseImagesToEsp

```csharp
private static bool WriteVerifiedBaseImagesToEsp(
    CommandExecutor exec,
    Fat32EspProvisioner prov,
    uint basaltCl,
    uint bootCl,
    ulong archKind,
    bool fallbackIsOurs,
    out uint outFallbackResult
)
```

Fetches, Authenticode-verifies, and writes the kernel EFI binary plus all 7 Base OS SIPs into `\EFI\BASALT` and `\EFI\BOOT`, preserving any foreign fallback loader as `.OLD`.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `prov` | Mounted FAT32 ESP provisioner. |
| `basaltCl` | Starting cluster of `\EFI\BASALT`. |
| `bootCl` | Starting cluster of `\EFI\BOOT`. |
| `archKind` | Target architecture identifier (1=x64, 2=arm64). |
| `fallbackIsOurs` | True when an existing `\EFI\BOOT` loader was verified as ours prior to overwriting `\EFI\BASALT`. |
| `outFallbackResult` | Receives Fat32EspProvisioner.Fallback\* status for `\EFI\BOOT`. |

**Returns** True when all 8 verified binaries were written cleanly.

### WriteVerifiedBaseImagesToEspSlotOnly

```csharp
private static bool WriteVerifiedBaseImagesToEspSlotOnly(
    CommandExecutor exec,
    Fat32EspProvisioner prov,
    uint slotCl,
    ulong archKind
)
```

Fetches, Authenticode-verifies, writes, and SHA-256-readback-verifies the kernel EFI binary and all 7 Base OS SIPs into a single slot directory.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `prov` | Mounted FAT32 ESP provisioner. |
| `slotCl` | Starting cluster of the target slot directory. |
| `archKind` | Target architecture identifier (1=x64, 2=arm64). |

**Returns** True when all 8 verified binaries were written and read back cleanly.
