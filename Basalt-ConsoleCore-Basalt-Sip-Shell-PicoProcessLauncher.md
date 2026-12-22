[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.PicoProcessLauncher`

**Declared access** `public`

Manages shared immutable PICOHOST.EXE section VMOs, BasaltFS v2 file staging, isolated Pico-process sandbox launches, and teardown.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `MaxPicoSections` | `int` | Maximum PE32+ sections tracked for PICOHOST.EXE shared immutable and per-sandbox writable mappings. |

[FsMkdir](#fsmkdir) / [FsReadRoVmo](#fsreadrovmo) / [FsWriteConfig16](#fswriteconfig16) / [FsWriteFromExistingVmo](#fswritefromexistingvmo) / [InitControlVmo](#initcontrolvmo) / [LaunchSharedPicoSandbox](#launchsharedpicosandbox) / [PrepareSharedPicoHostTemplate](#preparesharedpicohosttemplate) / [QueryCompositorForeignFrame](#querycompositorforeignframe) / [ReleaseSharedPicoHostTemplate](#releasesharedpicohosttemplate) / [TeardownSandbox](#teardownsandbox) / [WaitForCleanExit](#waitforcleanexit) / [WaitForControlStatus](#waitforcontrolstatus)

### FsMkdir

```csharp
public static bool FsMkdir(
    ShellContext ctx,
    uint parentInode,
    ulong name0,
    ulong name1,
    out uint outInode
)
```

Ensures one BasaltFS directory exists under &lt;paramref name="parentInode"/&gt; and returns its inode ID.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell execution context. |
| `parentInode` | Parent directory inode identifier. |
| `name0` | First 8-byte ASCII name chunk. |
| `name1` | Second 8-byte ASCII name chunk. |
| `outInode` | Receives the created or existing directory inode identifier. |

**Returns** True when the directory exists or was created via FsOpMkdir.

### FsReadRoVmo

```csharp
public static bool FsReadRoVmo(
    ShellContext ctx,
    uint inodeId,
    out ulong outRoVmo,
    out ulong outByteLen
)
```

Re-opens a persisted BasaltFS v2 file as a zero-copy attenuated read-only VMO grant via FsOpReadFileRoVmo.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell execution context. |
| `inodeId` | Persisted file inode identifier. |
| `outRoVmo` | Receives the zero-copy read-only VMO grant handle. |
| `outByteLen` | Receives the exact file byte length. |

**Returns** True when the file opened cleanly.

### FsWriteConfig16

```csharp
public static bool FsWriteConfig16(
    ShellContext ctx,
    uint dirInode,
    ulong name0,
    ulong name1,
    uint w0,
    uint w1,
    uint w2,
    uint w3,
    out uint outInode
)
```

Writes a 16-byte four-word binary configuration file into BasaltFS v2 under &lt;paramref name="dirInode"/&gt;.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell execution context. |
| `dirInode` | Target directory inode identifier. |
| `name0` | First 8-byte ASCII filename chunk. |
| `name1` | Second 8-byte ASCII filename chunk. |
| `w0` | First 32-bit word stored at offset 0. |
| `w1` | Second 32-bit word stored at offset 4. |
| `w2` | Third 32-bit word stored at offset 8. |
| `w3` | Fourth 32-bit word stored at offset 12. |
| `outInode` | Receives the created file inode identifier. |

**Returns** True when the file persisted cleanly.

### FsWriteFromExistingVmo

```csharp
public static bool FsWriteFromExistingVmo(
    ShellContext ctx,
    uint dirInode,
    ulong name0,
    ulong name1,
    ulong srcVmo,
    ulong byteLen,
    out uint outInode
)
```

Persists an existing read-only VMO image into BasaltFS v2 under &lt;paramref name="dirInode"/&gt; via FsOpWriteFile.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell execution context. |
| `dirInode` | Target parent directory inode identifier. |
| `name0` | First 8-byte ASCII filename chunk. |
| `name1` | Second 8-byte ASCII filename chunk. |
| `srcVmo` | Readable VMO handle with RightsGrant. |
| `byteLen` | Exact valid file byte length. |
| `outInode` | Receives the created file inode identifier. |

**Returns** True when FsOpWriteFile succeeded.

### InitControlVmo

```csharp
public static void InitControlVmo(
    ulong ctrlBase,
    ulong guestKind,
    ulong tscHz,
    ulong guestImgBytes,
    uint scopedRootInode,
    ulong winXY,
    ulong winWH,
    ulong winZOrder,
    ulong title0,
    ulong title1
)
```

Populates a 4 KB launcher control VMO with guest personality, window geometry, and magic signature.

| Parameter | Description |
| --- | --- |
| `ctrlBase` | Mapped writable virtual base address of the control VMO. |
| `guestKind` | Guest personality selector (1=Linux ELF64, 2=Win64 PE32+). |
| `tscHz` | Platform calibrated TSC frequency in Hz. |
| `guestImgBytes` | Exact byte length of the guest binary. |
| `scopedRootInode` | Capability-scoped BasaltFS v2 directory inode identifier. |
| `winXY` | Packed window origin ((y &lt;&lt; 32) \| x). |
| `winWH` | Packed window dimensions ((h &lt;&lt; 32) \| w). |
| `winZOrder` | Compositor Z-order priority. |
| `title0` | First 8-byte ASCII window title chunk. |
| `title1` | Second 8-byte ASCII window title chunk. |

### LaunchSharedPicoSandbox

```csharp
public static bool LaunchSharedPicoSandbox(
    ShellContext ctx,
    ulong launchTag,
    ulong ctrlVmo,
    ulong guestFsRoVmo,
    ulong[] privVmos,
    out ulong outTask,
    out ulong outThread,
    out ulong outBootEp,
    out ulong outBootRing
)
```

Creates one Pico-process sandbox mapping the shared RX/RO PICOHOST.EXE VMOs plus private RW .data VMOs and pre-brokers FS.ROOT, GPU.VK, and UI.COMP sessions with zero SUP.DIR access.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell execution context. |
| `launchTag` | Correlation tag bound to the child task. |
| `ctrlVmo` | Launcher-owned 4 KB control VMO handle. |
| `guestFsRoVmo` | Zero-copy read-only guest binary VMO from BasaltFS v2 (consumed on success). |
| `privVmos` | Output array receiving created private writable section VMOs. |
| `outTask` | Receives the child Task capability handle. |
| `outThread` | Receives the child main Thread capability handle. |
| `outBootEp` | Receives the parent end of the sandbox bootstrap/control channel. |
| `outBootRing` | Receives the backing ring VMO of the bootstrap channel. |

**Returns** True when the sandbox launched and received all 8 bootstrap capabilities cleanly.

### PrepareSharedPicoHostTemplate

```csharp
public static bool PrepareSharedPicoHostTemplate(
    ulong picoHostImgVmo,
    ulong picoHostImgBytes
)
```

Parses PICOHOST.EXE once and creates ONE shared immutable set of RX/RO section VMOs reused across all concurrent Pico-processes.

| Parameter | Description |
| --- | --- |
| `picoHostImgVmo` | Read-only derived VMO grant of PICOHOST.EXE. |
| `picoHostImgBytes` | Exact valid byte length of PICOHOST.EXE. |

**Returns** True when all immutable sections were staged once and writable section descriptors were recorded.

### QueryCompositorForeignFrame

```csharp
public static bool QueryCompositorForeignFrame(
    ShellContext ctx,
    ulong expectedWindows,
    out ulong outFrameHash
)
```

Connects briefly to UI.COMP while guest windows are active and verifies activeWindowCount == &lt;paramref name="expectedWindows"/&gt; and non-zero frame digest.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell execution context. |
| `expectedWindows` | Expected live compositor window count. |
| `outFrameHash` | Receives CompositorScene.LastFrameHash for the live desktop. |

**Returns** True when UI.COMP reported the expected active windows and a valid non-zero frame hash.

### ReleaseSharedPicoHostTemplate

```csharp
public static void ReleaseSharedPicoHostTemplate(
    ulong picoHostImgVmo,
    ulong picoHostImgBytes
)
```

Unmaps raw PICOHOST.EXE and destroys the shared immutable RX/RO section VMOs after all sandboxes exit.

| Parameter | Description |
| --- | --- |
| `picoHostImgVmo` | Read-only derived VMO grant of PICOHOST.EXE. |
| `picoHostImgBytes` | Exact valid byte length of PICOHOST.EXE. |

### TeardownSandbox

```csharp
public static void TeardownSandbox(
    ulong task,
    ulong thread,
    ulong bootEp,
    ulong bootRing,
    ulong[] privVmos
)
```

Destroys a sandbox thread, task, bootstrap channel, bootstrap ring, and private writable section VMOs cleanly.

| Parameter | Description |
| --- | --- |
| `task` | Child task capability handle, or 0. |
| `thread` | Child main thread capability handle, or 0. |
| `bootEp` | Parent bootstrap channel endpoint, or 0. |
| `bootRing` | Bootstrap channel backing ring VMO, or 0. |
| `privVmos` | Array of per-sandbox private writable section VMOs to destroy. |

### WaitForCleanExit

```csharp
public static bool WaitForCleanExit(ulong ctrlBase, ulong childThread)
```

Waits ticklessly until a console Pico-process exits and verifies clean lifecycle status 2 and exit code 0.

| Parameter | Description |
| --- | --- |
| `ctrlBase` | Mapped virtual base of the sandbox control VMO. |
| `childThread` | Sandbox main thread capability handle. |

**Returns** True when the guest exited with status 2 and GuestExitCode == 0.

### WaitForControlStatus

```csharp
public static bool WaitForControlStatus(
    ulong ctrlBase,
    ulong bootEp,
    ulong childThread
)
```

Waits ticklessly on a sandbox bootstrap channel until control status becomes non-zero or the sandbox thread exits prematurely.

| Parameter | Description |
| --- | --- |
| `ctrlBase` | Mapped virtual base of the sandbox control VMO. |
| `bootEp` | Parent bootstrap channel endpoint handle. |
| `childThread` | Sandbox main thread capability handle. |

**Returns** True when control status reached 1 (presented).

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `BrokerRingScratch` | `ulong` | Virtual mapping base for the temporary 4 KB scratch VMO used when initializing pre-brokered client session rings. |
| `CompQueryRingBase` | `ulong` | Virtual mapping base for the 4 KB shell-side UI.COMP query session ring. |
| `RawPicoBase` | `ulong` | Virtual mapping base for mapping raw PICOHOST.EXE read-only while constructing shared immutable section VMOs. |
| `SecScratchBase` | `ulong` | Virtual mapping base for temporarily populating shared and private PICOHOST.EXE section VMOs. |
| `SmallScratchBase` | `ulong` | Virtual mapping base for the 4 KB scratch VMO used to stage small guest config files. |
| `_picoEntryRip` | `ulong` | Entry instruction pointer of PICOHOST.EXE. |
| `_privCopyBytes` | `ulong[]` | Initialized byte counts of writable PICOHOST.EXE sections. |
| `_privCount` | `int` | Number of writable PICOHOST.EXE sections cloned per sandbox. |
| `_privMapBytes` | `ulong[]` | Page-rounded byte lengths of writable PICOHOST.EXE sections. |
| `_privRawOffs` | `ulong[]` | Raw file offsets of writable (.data) PICOHOST.EXE sections copied privately per sandbox. |
| `_privVirts` | `ulong[]` | Target virtual addresses of writable PICOHOST.EXE sections. |
| `_sharedBytes` | `ulong[]` | Page-rounded byte lengths for each shared immutable PICOHOST.EXE section. |
| `_sharedCount` | `int` | Number of prepared shared immutable PICOHOST.EXE sections. |
| `_sharedProts` | `ulong[]` | Basalt MapProt protection flags (ProtReadExec or ProtRead) for each shared immutable PICOHOST.EXE section. |
| `_sharedVirts` | `ulong[]` | Target virtual addresses for each shared immutable PICOHOST.EXE section. |
| `_sharedVmos` | `ulong[]` | Shared immutable (RX/RO) PICOHOST.EXE section VMO handles mapped concurrently into every Pico-process. |

### BrokerUnmappedServiceSession

```csharp
private static bool BrokerUnmappedServiceSession(
    ShellContext ctx,
    ulong serviceTag,
    out ulong outClientEp,
    out ulong outRingVmo
)
```

Brokers a service connection via SUP.DIR and unmaps the initialized 4 KB client ring from SHELL before transfer into a Pico-process.

| Parameter | Description |
| --- | --- |
| `ctx` | Active shell execution context. |
| `serviceTag` | Target service tag (FS.ROOT, GPU.VK, or UI.COMP). |
| `outClientEp` | Receives the client channel endpoint handle ready for linear transfer. |
| `outRingVmo` | Receives the unmapped client ring VMO handle ready for linear transfer. |

**Returns** True when the session connected and unmapped cleanly.

### RevokeOptionalPair

```csharp
private static void RevokeOptionalPair(ulong ep, ulong ringVmo)
```

Revokes an optional (endpoint, ringVmo) pair if non-zero during error cleanup.

| Parameter | Description |
| --- | --- |
| `ep` | Optional channel endpoint handle. |
| `ringVmo` | Optional ring VMO handle. |
