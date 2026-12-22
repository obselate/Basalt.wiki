[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.CommandExecutor`

**Declared access** `public`

Executes all nine Basalt interactive console nouns (`system`, `service`, `task`, `device`, `volume`, `file`, `window`, `cap`, `pkg`) against live Ring-3 services and Ring-0 telemetry.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `ActiveKeymap` | `uint` | Active keyboard layout identifier (`KeyboardLayouts.LayoutUs`..`LayoutDvorak`). |
| `BootInfoBase` | `ulong` | Mapped virtual base address of read-only BasaltBootInfo v1, or 0 if unavailable. |
| `CachedFreeFrames` | `ulong` | Last cached Ring-0 free memory page count (4 KB frames) for top-bar telemetry. |
| `CachedTotalFrames` | `ulong` | Last cached Ring-0 total memory page count (4 KB frames) for top-bar telemetry. |
| `CachedVolumeKind` | `uint` | Last cached volume backend identifier (1=NVMe, 2=USB-GPT, 3=RAMDisk, 4=SATA-AHCI). |
| `CachedVolumeTotalBlocks` | `ulong` | Last cached volume total 4 KB blocks. |
| `CachedVolumeUsedBlocks` | `ulong` | Last cached volume used 4 KB blocks. |
| `ClearRequested` | `bool` | Non-zero when the console requested a full screen clear. |
| `CompEp` | `ulong` | Connected UI.COMP compositor channel endpoint handle. |
| `CompRingBase` | `ulong` | Mapped virtual base address of the 4 KB UI.COMP session ring. |
| `Ctx` | `ShellContext` | Active shell IPC context holding SUP.DIR and FS.ROOT channels. |
| `CurrentUser` | `byte[]` | Active console account identifier buffer (default `"default"`). |
| `CurrentUserLen` | `int` | Valid byte length of &lt;see cref="CurrentUser"/&gt;. |
| `CwdInode` | `uint` | Current working directory inode identifier (1 = root `/`). |
| `CwdPath` | `byte[]` | Current working directory path ASCII buffer. |
| `CwdPathLen` | `int` | Valid byte length of &lt;see cref="CwdPath"/&gt;. |
| `HidEp` | `ulong` | Optional connected HID.IN client channel endpoint handle for live keymap synchronization. |
| `HidRingBase` | `ulong` | Optional mapped virtual base address of the 4 KB HID.IN session ring. |
| `HomePath` | `byte[]` | Active user workspace home directory path buffer (default `"/users/default"`). |
| `HomePathLen` | `int` | Valid byte length of &lt;see cref="HomePath"/&gt;. |
| `InteractiveMode` | `uint` | Requested interactive console modal mode (0 = none, 1 = file view pager, 2 = file edit text editor). |
| `InteractivePath` | `byte[]` | Normalized target file path buffer for interactive pager or editor requests. |
| `InteractivePathLen` | `int` | Valid byte length of &lt;see cref="InteractivePath"/&gt;. |
| `OpenWindowRequest` | `uint` | Requested window open target (0 = none, 1 = console, 2 = inspector). |
| `TscHz` | `ulong` | Calibrated TSC frequency in Hertz. |

[Constructor](#constructor) / [ControlService](#controlservice) / [ExecuteLine](#executeline) / [PopulateDeviceList](#populatedevicelist) / [PopulateFileList](#populatefilelist) / [PopulateServiceList](#populateservicelist) / [PopulateTaskList](#populatetasklist) / [ReadFileIntoBuffer](#readfileintobuffer) / [RefreshStatusTelemetry](#refreshstatustelemetry) / [RegisterStagedBinary](#registerstagedbinary) / [ResolvePath](#resolvepath) / [ResolvePathUtf8](#resolvepathutf8) / [RunGuestBinary](#runguestbinary) / [SeedDefaultVolumeIfEmpty](#seeddefaultvolumeifempty) / [SetHidSession](#sethidsession) / [WriteBytesFileUtf8](#writebytesfileutf8) / [WriteExistingVmoUtf8](#writeexistingvmoutf8)

### Constructor

```csharp
public CommandExecutor(
    ShellContext ctx,
    ulong bootInfoBase,
    ulong compEp,
    ulong compRingBase,
    ulong tscHz,
    ulong picoHostVmo,
    ulong picoHostBytes
)
```

Initializes the command executor with live IPC channels and system metadata.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell IPC context. |
| `bootInfoBase` | Mapped virtual base address of read-only BasaltBootInfo v1. |
| `compEp` | Connected UI.COMP channel endpoint. |
| `compRingBase` | Mapped virtual base address of the UI.COMP session ring. |
| `tscHz` | Platform calibrated TSC frequency in Hertz. |
| `picoHostVmo` | Read-only PICOHOST.EXE image VMO handle. |
| `picoHostBytes` | Exact byte length of PICOHOST.EXE. |

### ControlService

```csharp
public int ControlService(ulong serviceTag, ulong action)
```

Requests Supervisor to restart a named service tag directly (used by both console and inspector).

| Parameter | Description |
| --- | --- |
| `serviceTag` | 8-byte uppercase ASCII service tag. |
| `action` | Action code (1=start, 2=stop, 3=restart). |

**Returns** RpcOk on success, or negative RPC status.

### ExecuteLine

```csharp
public void ExecuteLine(
    byte[] line,
    int len,
    ParsedCommandLine parsed,
    ConsoleTable result
)
```

Executes a complete ASCII command line including pipes and stores the structured output in &lt;paramref name="result"/&gt;.

| Parameter | Description |
| --- | --- |
| `line` | Input ASCII command buffer. |
| `len` | Valid byte length of &lt;paramref name="line"/&gt;. |
| `parsed` | Reusable parsed command line structure. |
| `result` | Reusable output table receiving structured command output. |

### PopulateDeviceList

```csharp
public void PopulateDeviceList(ConsoleTable result)
```

Populates a structured `device list` table from the mapped read-only BasaltBootInfo PCIe inventory.

| Parameter | Description |
| --- | --- |
| `result` | Destination table populated with PCIe endpoints. |

### PopulateFileList

```csharp
public void PopulateFileList(uint dirInode, ConsoleTable result)
```

Populates a structured `file list` table for directory &lt;paramref name="dirInode"/&gt;.

| Parameter | Description |
| --- | --- |
| `dirInode` | Target BasaltFS directory inode identifier. |
| `result` | Destination table populated with directory entries. |

### PopulateServiceList

```csharp
public void PopulateServiceList(ConsoleTable result)
```

Populates a structured `service list` table directly for both the console and the visual inspector.

| Parameter | Description |
| --- | --- |
| `result` | Destination table populated with active service rows. |

### PopulateTaskList

```csharp
public void PopulateTaskList(ConsoleTable result)
```

Populates a structured `task list` table of tracked user Pico-process tasks after reaping any exited threads.

| Parameter | Description |
| --- | --- |
| `result` | Destination table populated with tracked tasks. |

### ReadFileIntoBuffer

```csharp
public bool ReadFileIntoBuffer(
    byte[] pathBuf,
    int pathLen,
    byte[] outBuf,
    int outCap,
    out int outLen,
    out bool outExisted
)
```

Reads a BasaltFS v2 file at &lt;paramref name="pathBuf"/&gt; directly into &lt;paramref name="outBuf"/&gt; up to &lt;paramref name="outCap"/&gt; bytes.

| Parameter | Description |
| --- | --- |
| `pathBuf` | Absolute or CWD-relative UTF-8 path buffer. |
| `pathLen` | Valid byte length of &lt;paramref name="pathBuf"/&gt;. |
| `outBuf` | Destination byte buffer. |
| `outCap` | Maximum capacity of &lt;paramref name="outBuf"/&gt;. |
| `outLen` | Receives byte length copied into &lt;paramref name="outBuf"/&gt;. |
| `outExisted` | Receives true when the regular file existed on disk. |

**Returns** True when lookup succeeded (even if the file does not yet exist for `file edit`), or false on I/O error or directory collision.

### RefreshStatusTelemetry

```csharp
public void RefreshStatusTelemetry()
```

Refreshes cached Ring-0 memory and mounted volume telemetry for the desktop top bar.

### RegisterStagedBinary

```csharp
public void RegisterStagedBinary(int slot, ulong vmo, ulong byteLen)
```

Registers one staged boot binary VMO so first-boot volume seeding can populate `/apps` and `/lib`.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based staged slot index (0..15). |
| `vmo` | Read-only VMO handle with RightsGrant. |
| `byteLen` | Exact image byte length. |

### ResolvePath

```csharp
public bool ResolvePath(
    byte[] buf,
    int off,
    int len,
    out uint outParent,
    out uint outInode,
    out uint outKind,
    out ulong outByteLen,
    out ulong outName0,
    out ulong outName1
)
```

Resolves an absolute or relative BasaltFS path into its parent directory inode, final inode (0 if creating), kind, length, and inline leaf name (max 16 bytes).

| Parameter | Description |
| --- | --- |
| `buf` | Source ASCII buffer. |
| `off` | Path starting offset. |
| `len` | Path byte length. |
| `outParent` | Receives parent directory inode. |
| `outInode` | Receives resolved entry inode (0 if leaf does not yet exist). |
| `outKind` | Receives entry kind (1=dir, 2=file, 0=missing). |
| `outByteLen` | Receives entry byte length. |
| `outName0` | Receives leaf first 8-byte name chunk. |
| `outName1` | Receives leaf second 8-byte name chunk. |

**Returns** True when all intermediate directories existed.

### ResolvePathUtf8

```csharp
public bool ResolvePathUtf8(
    byte[] buf,
    int off,
    int len,
    out uint outParent,
    out uint outInode,
    out uint outKind,
    out ulong outByteLen,
    out int outLeafOff,
    out int outLeafLen
)
```

Resolves an arbitrary 1..1024 byte UTF-8 path via server-side FsOpLookupPath in O(depth).

| Parameter | Description |
| --- | --- |
| `buf` | Source UTF-8 path buffer. |
| `off` | Path starting offset. |
| `len` | Path byte length. |
| `outParent` | Receives parent directory inode identifier. |
| `outInode` | Receives resolved entry inode identifier (0 if leaf does not yet exist). |
| `outKind` | Receives entry kind (1=dir, 2=file, 0=missing). |
| `outByteLen` | Receives entry byte length or child count. |
| `outLeafOff` | Receives byte offset of the leaf segment relative to &lt;paramref name="off"/&gt;. |
| `outLeafLen` | Receives byte length of the leaf segment (1..255, or 0 for root/dot). |

**Returns** True when all intermediate directories existed and leaf syntax is valid.

### RunGuestBinary

```csharp
public void RunGuestBinary(
    byte[] line,
    int pathOff,
    int pathLen,
    bool waitForExit,
    ConsoleTable result
)
```

Launches a BasaltFS ELF64 or Win64 PE32+ guest binary in an isolated Pico-process sandbox.

| Parameter | Description |
| --- | --- |
| `line` | Source command buffer. |
| `pathOff` | Path token offset. |
| `pathLen` | Path token length. |
| `waitForExit` | True to wait for completion and capture guest stdout. |
| `result` | Output table receiving exit status and stdout. |

### SeedDefaultVolumeIfEmpty

```csharp
public void SeedDefaultVolumeIfEmpty()
```

Seeds default workspace welcome note and optional staged foreign demo binaries without adding extra directories to root "/".

### SetHidSession

```csharp
public void SetHidSession(ulong hidEp, ulong hidRingBase)
```

Binds a live HID.IN client session and synchronizes the active keyboard layout table immediately.

| Parameter | Description |
| --- | --- |
| `hidEp` | Connected HID.IN client channel endpoint handle, or 0. |
| `hidRingBase` | Mapped virtual base address of the 4 KB HID.IN session ring. |

### WriteBytesFileUtf8

```csharp
public bool WriteBytesFileUtf8(
    uint dirInode,
    byte[] nameBuf,
    int nameOff,
    int nameLen,
    byte[] data,
    int off,
    int len
)
```

Writes a byte slice into BasaltFS v2 under &lt;paramref name="dirInode"/&gt; with a 1..255 byte UTF-8 leaf filename.

| Parameter | Description |
| --- | --- |
| `dirInode` | Parent directory inode identifier. |
| `nameBuf` | Source buffer containing the leaf filename bytes. |
| `nameOff` | Starting offset of the leaf filename inside &lt;paramref name="nameBuf"/&gt;. |
| `nameLen` | Byte length of the leaf filename (1..255). |
| `data` | Source payload byte array. |
| `off` | Starting payload offset. |
| `len` | Payload byte length. |

**Returns** True on success.

### WriteExistingVmoUtf8

```csharp
public bool WriteExistingVmoUtf8(
    uint dirInode,
    byte[] nameBuf,
    int nameOff,
    int nameLen,
    ulong srcVmo,
    ulong byteLen
)
```

Writes an existing readable VMO into BasaltFS v2 under &lt;paramref name="dirInode"/&gt; with a 1..255 byte UTF-8 leaf filename.

| Parameter | Description |
| --- | --- |
| `dirInode` | Parent directory inode identifier. |
| `nameBuf` | Source buffer containing the leaf filename bytes. |
| `nameOff` | Starting offset of the leaf filename inside &lt;paramref name="nameBuf"/&gt;. |
| `nameLen` | Byte length of the leaf filename (1..255). |
| `srcVmo` | Readable VMO handle with RightsGrant. |
| `byteLen` | Exact file byte length. |

**Returns** True on success.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `MaxCaps` | `int` | Maximum user-created VMO capabilities tracked by the `cap` noun. |
| `MaxTasks` | `int` | Maximum concurrent user-launched Pico-process tasks tracked by the interactive console. |
| `PicoCtrlBase` | `ulong` | Base virtual address for per-task 4 KB PicoHost control VMOs (stride 4 KB, up to 8 concurrent tasks). |
| `ScratchBase` | `ulong` | Temporary 256 KB scratch mapping base for FS reads, RPC list VMOs, and binary header checks. |
| `_capActive` | `uint[]` | Tracked user capability active flags. |
| `_capHandles` | `ulong[]` | Tracked user capability packed kernel handles. |
| `_capIds` | `uint[]` | Tracked user capability numeric IDs. |
| `_capRights` | `uint[]` | Tracked user capability rights flags (1=ro, 2=rw). |
| `_capSizes` | `ulong[]` | Tracked user capability byte lengths. |
| `_nextCapId` | `uint` | Next monotonic user capability identifier. |
| `_nextTaskId` | `uint` | Next monotonic user task identifier. |
| `_picoHostBytes` | `ulong` | Exact byte length of PICOHOST.EXE. |
| `_picoHostVmo` | `ulong` | Read-only PICOHOST.EXE VMO handle for launching user ELF/PE apps. |
| `_picoReady` | `bool` | True once shared PICOHOST.EXE template VMOs are prepared. |
| `_pipeScratch` | `ConsoleTable` | Reusable temporary table for pipe execution. |
| `_stageBytes` | `ulong[]` | Exact byte lengths for each staged image in &lt;see cref="_stageVmos"/&gt;. |
| `_stageVmos` | `ulong[]` | Staged read-only VMO handles for first-boot `/apps` and `/lib` seeding. |
| `_taskActive` | `uint[]` | Tracked user task active flags. |
| `_taskBootEps` | `ulong[]` | Tracked user task bootstrap channel endpoints. |
| `_taskBootRings` | `ulong[]` | Tracked user task bootstrap channel ring VMOs. |
| `_taskCtrlVmos` | `ulong[]` | Tracked user task 4 KB control VMOs. |
| `_taskHandles` | `ulong[]` | Tracked user task kernel Task handles. |
| `_taskIds` | `uint[]` | Tracked user task identifiers. |
| `_taskKinds` | `uint[]` | Tracked user task guest kind (1=ELF64, 2=PE32+). |
| `_taskName0` | `ulong[]` | Tracked user task binary name chunks (first 8 bytes). |
| `_taskName1` | `ulong[]` | Tracked user task binary name chunks (second 8 bytes). |
| `_taskPrivVmos` | `ulong[]` | Private writable section VMOs for tracked user tasks (MaxTasks \* 16). |
| `_taskThreads` | `ulong[]` | Tracked user task kernel Thread handles. |

[AddHelpRow](#addhelprow) / [AddKvBytes](#addkvbytes) / [AddKvHex](#addkvhex) / [AddKvLiteral](#addkvliteral) / [AddKvSlice](#addkvslice) / [AddKvU64](#addkvu64) / [AddKvUtcTimestamp](#addkvutctimestamp) / [AppendInodeTimestamps](#appendinodetimestamps) / [BuildNormalizedTargetPath](#buildnormalizedtargetpath) / [DescribePciClass](#describepciclass) / [EnsurePkgsDirectory](#ensurepkgsdirectory) / [ExecuteCap](#executecap) / [ExecuteDevice](#executedevice) / [ExecuteFile](#executefile) / [ExecuteHelp](#executehelp) / [ExecuteService](#executeservice) / [ExecuteSystem](#executesystem) / [ExecuteTask](#executetask) / [ExecuteVolume](#executevolume) / [ExecuteVolumeList](#executevolumelist) / [ExecuteVolumeMount](#executevolumemount) / [ExecuteVolumeUnmount](#executevolumeunmount) / [ExecuteWindow](#executewindow) / [FindCapSlot](#findcapslot) / [FormatBdf](#formatbdf) / [FormatEntropySources](#formatentropysources) / [LookupChildEntry](#lookupchildentry) / [ReadLeadingRangeVmo](#readleadingrangevmo) / [ReapExitedTasks](#reapexitedtasks) / [SeedStagedFile](#seedstagedfile) / [StopTaskSlot](#stoptaskslot) / [TryOpenWithDeclarativeHandler](#tryopenwithdeclarativehandler) / [UpdateCwdPathString](#updatecwdpathstring) / [WriteBytesFile](#writebytesfile) / [WriteBytesFileRaw](#writebytesfileraw)

### AddHelpRow

```csharp
private void AddHelpRow(
    ConsoleTable tbl,
    string noun,
    string defVerb,
    string verbs
)
```

Appends one help summary row.

| Parameter | Description |
| --- | --- |
| `tbl` | Target table. |
| `noun` | Noun literal. |
| `defVerb` | Default verb literal. |
| `verbs` | Verb list literal. |

### AddKvBytes

```csharp
private void AddKvBytes(ConsoleTable tbl, string key, ulong bytes)
```

Appends a human-readable byte-quantity key-value pair row to &lt;paramref name="tbl"/&gt;.

| Parameter | Description |
| --- | --- |
| `tbl` | Target table. |
| `key` | Key literal. |
| `bytes` | Byte count. |

### AddKvHex

```csharp
private void AddKvHex(ConsoleTable tbl, string key, ulong val, int digits)
```

Appends a 0x-prefixed fixed-width hex key-value pair row to &lt;paramref name="tbl"/&gt;.

| Parameter | Description |
| --- | --- |
| `tbl` | Target table. |
| `key` | Key literal. |
| `val` | Value to format. |
| `digits` | Hex digit width. |

### AddKvLiteral

```csharp
private void AddKvLiteral(ConsoleTable tbl, string key, string val)
```

Appends a literal key-value pair row to &lt;paramref name="tbl"/&gt;.

| Parameter | Description |
| --- | --- |
| `tbl` | Target table. |
| `key` | Key literal. |
| `val` | Value literal. |

### AddKvSlice

```csharp
private void AddKvSlice(
    ConsoleTable tbl,
    string key,
    byte[] buf,
    int off,
    int len
)
```

Appends a slice key-value pair row to &lt;paramref name="tbl"/&gt;.

| Parameter | Description |
| --- | --- |
| `tbl` | Target table. |
| `key` | Key literal. |
| `buf` | Value byte buffer. |
| `off` | Starting offset. |
| `len` | Byte length. |

### AddKvU64

```csharp
private void AddKvU64(ConsoleTable tbl, string key, ulong val)
```

Appends a base-10 unsigned 64-bit key-value pair row to &lt;paramref name="tbl"/&gt;.

| Parameter | Description |
| --- | --- |
| `tbl` | Target table. |
| `key` | Key literal. |
| `val` | Unsigned integer value. |

### AddKvUtcTimestamp

```csharp
private void AddKvUtcTimestamp(ConsoleTable tbl, string key, ulong unixSec)
```

Appends an ISO-8601 UTC timestamp row or "unsynced" when &lt;paramref name="unixSec"/&gt; is zero.

| Parameter | Description |
| --- | --- |
| `tbl` | Target key-value table. |
| `key` | Key label. |
| `unixSec` | Unix UTC seconds, or 0 when unsynchronized. |

### AppendInodeTimestamps

```csharp
private void AppendInodeTimestamps(ConsoleTable tbl, uint ino)
```

Queries BasaltFS v2 created and modified UTC timestamps for &lt;paramref name="ino"/&gt; and appends rows to &lt;paramref name="tbl"/&gt;.

| Parameter | Description |
| --- | --- |
| `tbl` | Target key-value table. |
| `ino` | Target inode identifier. |

### BuildNormalizedTargetPath

```csharp
private void BuildNormalizedTargetPath(
    byte[] src,
    int off,
    int len,
    byte[] dst,
    out int outLen
)
```

Resolves a relative or absolute path token against &lt;see cref="CwdPath"/&gt; into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `src` | Source line buffer. |
| `off` | Path token offset. |
| `len` | Path token length. |
| `dst` | Destination path buffer (256 bytes). |
| `outLen` | Receives written normalized path length. |

### DescribePciClass

```csharp
private string DescribePciClass(uint cls24)
```

Returns a human-readable class label for a 24-bit PCI Class/Subclass/ProgIf code.

| Parameter | Description |
| --- | --- |
| `cls24` | 24-bit PCI class code. |

**Returns** Concise device class string literal.

### EnsurePkgsDirectory

```csharp
private uint EnsurePkgsDirectory()
```

Ensures `/pkgs` exists in the BasaltFS root directory and returns its inode ID.

**Returns** Non-zero inode identifier for `/pkgs`, or 0 on failure.

### ExecuteCap

```csharp
private void ExecuteCap(byte[] line, ParsedCommandStage st, ConsoleTable result)
```

Executes the `cap` noun (`list`, `create`, `attenuate`, `revoke`).

| Parameter | Description |
| --- | --- |
| `line` | Input ASCII buffer. |
| `st` | Parsed stage. |
| `result` | Output table. |

### ExecuteDevice

```csharp
private void ExecuteDevice(
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes the `device` noun (`list`, `inspect`).

| Parameter | Description |
| --- | --- |
| `line` | Input ASCII buffer. |
| `st` | Parsed stage. |
| `result` | Output table. |

### ExecuteFile

```csharp
private void ExecuteFile(byte[] line, ParsedCommandStage st, ConsoleTable result)
```

Executes the `file` noun (`list`, `cd`, `read`, `write`, `mkdir`, `copy`, `move`, `remove`, `hash`).

| Parameter | Description |
| --- | --- |
| `line` | Input ASCII buffer. |
| `st` | Parsed stage. |
| `result` | Output table. |

### ExecuteHelp

```csharp
private void ExecuteHelp(byte[] line, ParsedCommandStage st, ConsoleTable result)
```

Executes `help [noun]` emitting concise reference documentation.

| Parameter | Description |
| --- | --- |
| `line` | Input ASCII buffer. |
| `st` | Parsed stage. |
| `result` | Output table. |

### ExecuteService

```csharp
private void ExecuteService(
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes the `service` noun (`list`, `inspect`, `start`, `stop`, `restart`).

| Parameter | Description |
| --- | --- |
| `line` | Input ASCII buffer. |
| `st` | Parsed stage. |
| `result` | Output table. |

### ExecuteSystem

```csharp
private void ExecuteSystem(
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes the `system` noun (`status`, `audit`, `memory`, `cpus`, `reboot`, `halt`).

| Parameter | Description |
| --- | --- |
| `line` | Input ASCII buffer. |
| `st` | Parsed stage. |
| `result` | Output table. |

### ExecuteTask

```csharp
private void ExecuteTask(byte[] line, ParsedCommandStage st, ConsoleTable result)
```

Executes the `task` noun (`list`, `run`, `inspect`, `stop`).

| Parameter | Description |
| --- | --- |
| `line` | Input ASCII buffer. |
| `st` | Parsed stage. |
| `result` | Output table. |

### ExecuteVolume

```csharp
private void ExecuteVolume(
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes the `volume` noun (`status`, `sync`, `format`).

| Parameter | Description |
| --- | --- |
| `line` | Input ASCII buffer. |
| `st` | Parsed stage. |
| `result` | Output table. |

### ExecuteVolumeList

```csharp
private void ExecuteVolumeList(ConsoleTable result)
```

Executes `volume list`, displaying the root `/` volume and all active `/volumes/<label>` mounts via `FsOpListMounts`.

| Parameter | Description |
| --- | --- |
| `result` | Output structured table. |

### ExecuteVolumeMount

```csharp
private void ExecuteVolumeMount(
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `volume mount <label> [backend:usb\|ahci\|nvme] [fstype:auto\|basaltfs\|fat32] [ro:true]`.

| Parameter | Description |
| --- | --- |
| `line` | Input command line buffer. |
| `st` | Parsed command stage. |
| `result` | Output text or error result. |

### ExecuteVolumeUnmount

```csharp
private void ExecuteVolumeUnmount(
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `volume unmount <label>`, flushing and detaching a mounted volume under `/volumes/<label>`.

| Parameter | Description |
| --- | --- |
| `line` | Input command line buffer. |
| `st` | Parsed command stage. |
| `result` | Output text or error result. |

### ExecuteWindow

```csharp
private void ExecuteWindow(
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes the `window` noun (`list`, `focus`, `move`, `resize`, `close`, `open`).

| Parameter | Description |
| --- | --- |
| `line` | Input ASCII buffer. |
| `st` | Parsed stage. |
| `result` | Output table. |

### FindCapSlot

```csharp
private int FindCapSlot(ulong idVal)
```

Finds the active capability slot matching &lt;paramref name="idVal"/&gt;.

| Parameter | Description |
| --- | --- |
| `idVal` | Capability numeric ID. |

**Returns** Slot index or -1.

### FormatBdf

```csharp
private void FormatBdf(byte[] dst, ref int len, int cap, ushort bdf)
```

Formats a 16-bit PCI Bus/Device/Function requester identifier as `bb:dd.f`.

| Parameter | Description |
| --- | --- |
| `dst` | Target byte buffer. |
| `len` | Current length updated in place. |
| `cap` | Buffer capacity. |
| `bdf` | Packed 16-bit PCI BDF. |

### FormatEntropySources

```csharp
private string FormatEntropySources(uint flags)
```

Maps a BasaltBootPlatformExt entropy source bitmask to a concise human-readable description.

| Parameter | Description |
| --- | --- |
| `flags` | Hardware entropy source bitmask. |

**Returns** Static descriptive label.

### LookupChildEntry

```csharp
private bool LookupChildEntry(
    uint dirInode,
    ulong name0,
    ulong name1,
    out uint outInode,
    out uint outKind,
    out ulong outByteLen
)
```

Looks up one direct child entry by inline name inside directory &lt;paramref name="dirInode"/&gt;.

| Parameter | Description |
| --- | --- |
| `dirInode` | Directory inode to list. |
| `name0` | First 8-byte name chunk. |
| `name1` | Second 8-byte name chunk. |
| `outInode` | Receives matching inode ID. |
| `outKind` | Receives inode kind (1=dir, 2=file). |
| `outByteLen` | Receives file byte length. |

**Returns** True when a matching child exists.

### ReadLeadingRangeVmo

```csharp
private bool ReadLeadingRangeVmo(
    uint fileInode,
    ulong maxBytes,
    out ulong outVmo,
    out ulong outBytesRead,
    out ulong outTotalBytes,
    out ulong outHash
)
```

Reads up to &lt;paramref name="maxBytes"/&gt; from offset 0 of file &lt;paramref name="fileInode"/&gt; via FsOpReadRange into a newly allocated VMO handle.

| Parameter | Description |
| --- | --- |
| `fileInode` | Target regular file inode identifier. |
| `maxBytes` | Maximum leading bytes to read (up to 4096). |
| `outVmo` | Receives caller-owned VMO handle containing the read bytes. |
| `outBytesRead` | Receives actual byte count copied into &lt;paramref name="outVmo"/&gt;. |
| `outTotalBytes` | Receives total file byte length. |
| `outHash` | Receives the file's 64-bit FNV-1a digest. |

**Returns** True when FsOpReadRange succeeded cleanly.

### ReapExitedTasks

```csharp
private void ReapExitedTasks()
```

Reaps any background user Pico-tasks whose main thread has already exited.

### SeedStagedFile

```csharp
private void SeedStagedFile(uint dirInode, string fileName, int stageSlot)
```

Seeds one staged boot binary into BasaltFS directory &lt;paramref name="dirInode"/&gt;.

| Parameter | Description |
| --- | --- |
| `dirInode` | Target parent directory inode. |
| `fileName` | Filename literal (max 16 chars). |
| `stageSlot` | Index into &lt;see cref="_stageVmos"/&gt;. |

### StopTaskSlot

```csharp
private void StopTaskSlot(int slot)
```

Stops and reclaims all resources for tracked user task &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based task slot index. |

### TryOpenWithDeclarativeHandler

```csharp
private bool TryOpenWithDeclarativeHandler(
    uint fileInode,
    uint fmtCode,
    ulong totalBytes,
    ConsoleTable result
)
```

Resolves an installed declarative media-type handler via `DirOpPkgResolveHandler` and inspects the target file via an attenuated single-file read-only VMO (stripping write, grant, and transfer rights).

| Parameter | Description |
| --- | --- |
| `fileInode` | Target BasaltFS regular file inode. |
| `fmtCode` | Detected `FileFormatInspector` format code. |
| `totalBytes` | Total file byte length. |
| `result` | Output key-value table populated when a handler package is installed. |

**Returns** True when an installed declarative handler processed the file.

### UpdateCwdPathString

```csharp
private void UpdateCwdPathString(byte[] line, int off, int len, uint targetInode)
```

Updates &lt;see cref="CwdPath"/&gt; after a successful directory change.

| Parameter | Description |
| --- | --- |
| `line` | Input command buffer. |
| `off` | Path token offset. |
| `len` | Path token length. |
| `targetInode` | Resolved directory inode. |

### WriteBytesFile

```csharp
private bool WriteBytesFile(
    uint dirInode,
    string fileName,
    byte[] data,
    int off,
    int len
)
```

Writes an ASCII slice into a new or replaced BasaltFS file by literal name.

| Parameter | Description |
| --- | --- |
| `dirInode` | Parent directory inode. |
| `fileName` | Filename literal. |
| `data` | Source byte array. |
| `off` | Offset into &lt;paramref name="data"/&gt;. |
| `len` | Byte length to write. |

**Returns** True on success.

### WriteBytesFileRaw

```csharp
private bool WriteBytesFileRaw(
    uint dirInode,
    ulong n0,
    ulong n1,
    byte[] data,
    int off,
    int len
)
```

Writes an ASCII slice into BasaltFS under (&lt;paramref name="dirInode"/&gt;, &lt;paramref name="n0"/&gt;, &lt;paramref name="n1"/&gt;).

| Parameter | Description |
| --- | --- |
| `dirInode` | Parent directory inode. |
| `n0` | First 8-byte name chunk. |
| `n1` | Second 8-byte name chunk. |
| `data` | Source byte array. |
| `off` | Starting offset. |
| `len` | Byte length. |

**Returns** True on success.
