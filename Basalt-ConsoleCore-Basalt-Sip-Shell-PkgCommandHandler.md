[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.PkgCommandHandler`

**Declared access** `public`

Executes the Basalt Console `pkg` noun (`list`, `info`, `install`, `upgrade`, `remove`, `verify`, `pack`, `keys`, `run`) against Supervisor's signed `.bpkg` service host.

## Public members

### DownloadHttpsBpkg

```csharp
public static bool DownloadHttpsBpkg(
    CommandExecutor exec,
    byte[] line,
    int uOff,
    int uLen,
    ConsoleTable result,
    out ulong outVmo,
    out ulong outBytes
)
```

Downloads a `.bpkg` archive (up to 32 MB) over streamed TLS 1.3 HTTPS via NET.IP directly into a freshly allocated VMO.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `line` | Source command line buffer. |
| `uOff` | URL starting offset. |
| `uLen` | URL byte length. |
| `result` | Error output table populated on failure. |
| `outVmo` | Receives root VMO handle holding the downloaded `.bpkg` bytes. |
| `outBytes` | Receives exact downloaded byte length. |

**Returns** True on HTTP 200 verified TLS 1.3 download.

### Execute

```csharp
public static void Execute(
    CommandExecutor exec,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes the `pkg` noun (`list`, `info`, `install`, `upgrade`, `remove`, `verify`, `pack`, `keys`, `run`).

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor providing SUP.DIR, FS.ROOT, and path resolution helpers. |
| `line` | Input ASCII command line buffer. |
| `st` | Parsed command stage. |
| `result` | Reusable output table populated with structured package metadata or diagnostics. |

### TryLoadSystemCaBundle

```csharp
public static bool TryLoadSystemCaBundle(
    CommandExecutor exec,
    ulong netEp,
    ulong netRingVaddr
)
```

Loads `/system/keys/ca-bundle.der` into NET.IP's WebPKI trust store when present on BasaltFS.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `netEp` | Connected NET.IP client session endpoint. |
| `netRingVaddr` | Mapped 4 KB session ring virtual base address for &lt;paramref name="netEp"/&gt;. |

**Returns** True when a DER CA bundle was found and loaded.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `MaxHttpsBpkgBytes` | `ulong` | Maximum HTTPS `.bpkg` download size in the interactive console (32 MB, matching `BpkgProtocol.MaxArchiveBytes`). |
| `MaxLocalPackBytes` | `ulong` | Maximum local developer `.bpkg` pack buffer size (2 MB, matching `PackageServiceHost.HandlePkgPackLocal`). |
| `PkgDlDestMapBase` | `ulong` | Temporary 32 MB destination window for assembling streamed HTTPS `.bpkg` downloads. |
| `PkgNetRingVaddr` | `ulong` | Ephemeral 4 KB NET.IP session ring virtual base for `pkg install\|upgrade\|sync https://...`. |
| `PkgScratchVaddr` | `ulong` | Temporary 32 KB scratch window for reading `DirOpPkgList` (up to 256 packages) and `DirOpPkgInfo` output VMOs. |
| `PkgStdioMapBase` | `ulong` | Temporary 8 KB scratch window for mapping `KindApp` shared stdio VMOs during `pkg run`. |
| `PkgStreamChunkBase` | `ulong` | Temporary 256 KB streaming chunk VMO window for `NetOpHttpsStreamRead`. |
| `PkgVerifyMapBase` | `ulong` | Temporary 32 MB window for mapping `.bpkg` archives during `pkg verify` and `pkg sync`. |
| `StreamChunkBytes` | `ulong` | Streaming HTTPS chunk byte size (256 KB). |
| `_emptyPub` | `byte[]` | Reusable empty 2,649-byte key buffer for standalone archive signature inspection. |
| `_verifyParsed` | `BpkgParsedManifest` | Reusable parsed manifest container for `pkg verify`. |

[AddKvHex](#addkvhex) / [AddKvLiteral](#addkvliteral) / [AddKvSlice](#addkvslice) / [AddKvU64](#addkvu64) / [ApplyPendingCatalogTransaction](#applypendingcatalogtransaction) / [CloseNetSession](#closenetsession) / [ComputeCatalogCrc32](#computecatalogcrc32) / [ExecuteInfo](#executeinfo) / [ExecuteInstallOrUpgrade](#executeinstallorupgrade) / [ExecuteKeys](#executekeys) / [ExecuteList](#executelist) / [ExecutePack](#executepack) / [ExecuteRemove](#executeremove) / [ExecuteRun](#executerun) / [ExecuteSearch](#executesearch) / [ExecuteSync](#executesync) / [ExecuteVerify](#executeverify) / [FormatInstallError](#formatinstallerror) / [FsRenameChildByName](#fsrenamechildbyname) / [FsSyncVolume](#fssyncvolume) / [FsUnlinkChild](#fsunlinkchild) / [IsValidGitHubSegment](#isvalidgithubsegment) / [KindLabel](#kindlabel) / [LookupChildInode](#lookupchildinode) / [LookupOrMkdirPath](#lookupormkdirpath) / [ParseCatalogTsvLine](#parsecatalogtsvline) / [ParseHttpsUrl](#parsehttpsurl) / [PersistCatalogIndexAndStamp](#persistcatalogindexandstamp) / [ReadCatalogIndexVmo](#readcatalogindexvmo) / [ReadCatalogStampSec](#readcatalogstampsec) / [ReadMemSlice](#readmemslice) / [RecoverPendingCatalogTransaction](#recoverpendingcatalogtransaction) / [ResolveCatalogPackageUrl](#resolvecatalogpackageurl) / [SliceContainsIgnoreCase](#slicecontainsignorecase) / [SlicesEqualIgnoreCase](#slicesequalignorecase) / [TierLabel](#tierlabel) / [TryResolveGitHubPackageUrl](#tryresolvegithubpackageurl)

### AddKvHex

```csharp
private static void AddKvHex(
    ConsoleTable table,
    string key,
    ulong val,
    int digits
)
```

Appends a `0x`-prefixed fixed-width hex key-value row into &lt;paramref name="table"/&gt;.

| Parameter | Description |
| --- | --- |
| `table` | Destination key-value table. |
| `key` | Field name literal. |
| `val` | Unsigned 64-bit value. |
| `digits` | Hex digit count. |

### AddKvLiteral

```csharp
private static void AddKvLiteral(ConsoleTable table, string key, string val)
```

Appends a literal key-value row into &lt;paramref name="table"/&gt;.

| Parameter | Description |
| --- | --- |
| `table` | Destination key-value table. |
| `key` | Field name literal. |
| `val` | Value literal. |

### AddKvSlice

```csharp
private static void AddKvSlice(
    ConsoleTable table,
    string key,
    byte[] buf,
    int off,
    int len
)
```

Appends a byte-slice key-value row into &lt;paramref name="table"/&gt;.

| Parameter | Description |
| --- | --- |
| `table` | Destination key-value table. |
| `key` | Field name literal. |
| `buf` | Source ASCII buffer. |
| `off` | Starting offset. |
| `len` | Byte length. |

### AddKvU64

```csharp
private static void AddKvU64(ConsoleTable table, string key, ulong val)
```

Appends an unsigned integer key-value row into &lt;paramref name="table"/&gt;.

| Parameter | Description |
| --- | --- |
| `table` | Destination key-value table. |
| `key` | Field name literal. |
| `val` | Unsigned 64-bit value. |

### ApplyPendingCatalogTransaction

```csharp
private static bool ApplyPendingCatalogTransaction(
    CommandExecutor exec,
    uint catDir,
    uint keysDir
)
```

Applies a committed catalog transaction by atomically renaming `index.tsv.tmp` and `catalog.stamp.tmp` and clearing `.cattx.bin`.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `catDir` | Inode ID of `/system/catalog`. |
| `keysDir` | Inode ID of `/system/keys`. |

**Returns** True when both files were promoted and synced cleanly.

### CloseNetSession

```csharp
private static void CloseNetSession(ulong netEp, ulong netRingVmo)
```

Closes an ephemeral NET.IP session endpoint and unmaps its 4 KB ring VMO.

| Parameter | Description |
| --- | --- |
| `netEp` | NET.IP client endpoint handle. |
| `netRingVmo` | NET.IP client ring VMO handle. |

### ComputeCatalogCrc32

```csharp
private static uint ComputeCatalogCrc32(byte[] buf, int len)
```

Computes IEEE 802.3 CRC-32 over &lt;paramref name="len"/&gt; bytes in &lt;paramref name="buf"/&gt;.

| Parameter | Description |
| --- | --- |
| `buf` | Source byte array. |
| `len` | Exact byte length to checksum. |

**Returns** Computed 32-bit CRC-32 value.

### ExecuteInfo

```csharp
private static void ExecuteInfo(
    CommandExecutor exec,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `pkg info <id>` displaying grant metadata, hybrid signer fingerprint, capabilities, and active service telemetry.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `line` | Input command line buffer. |
| `st` | Parsed command stage. |
| `result` | Output key-value table. |

### ExecuteInstallOrUpgrade

```csharp
private static void ExecuteInstallOrUpgrade(
    CommandExecutor exec,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `pkg install\|upgrade <path\|https://url\|gh:owner/repo[@tag][/asset]> [approve:caps]`, fetching over TLS 1.3 when given an HTTPS or GitHub release specifier and installing via `DirOpPkgInstall`.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `line` | Input command line buffer. |
| `st` | Parsed command stage. |
| `result` | Output key-value table or explicit verification error. |

### ExecuteKeys

```csharp
private static void ExecuteKeys(CommandExecutor exec, ConsoleTable result)
```

Executes `pkg keys` listing trusted root, local-dev, anti-rollback stamp, and pinned publisher keys in `/system/keys`.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `result` | Output directory table. |

### ExecuteList

```csharp
private static void ExecuteList(CommandExecutor exec, ConsoleTable result)
```

Executes `pkg list` querying Supervisor's installed package registry via `DirOpPkgList`.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `result` | Output structured table. |

### ExecutePack

```csharp
private static void ExecutePack(
    CommandExecutor exec,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `pkg pack <exe-path> id:<local.name> [kind:app\|service] [tag:SVC.TAG] [caps:storage.app] out:<bpkg-path>` using Supervisor's local developer key.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `line` | Input command line buffer. |
| `st` | Parsed command stage. |
| `result` | Output key-value table. |

### ExecuteRemove

```csharp
private static void ExecuteRemove(
    CommandExecutor exec,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `pkg remove <id> [purge:data]` stopping and removing the installed package via `DirOpPkgRemove`.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `line` | Input command line buffer. |
| `st` | Parsed command stage. |
| `result` | Output text or error. |

### ExecuteRun

```csharp
private static void ExecuteRun(
    CommandExecutor exec,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `pkg run <publisher.name> [args...]` launching an installed foreground native `KindApp` with an 8 KB stdio VMO.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `line` | Input command line buffer. |
| `st` | Parsed command stage carrying the package ID and trailing CLI arguments. |
| `result` | Output text or error result populated with captured stdout or fault diagnostics. |

### ExecuteSearch

```csharp
private static void ExecuteSearch(
    CommandExecutor exec,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `pkg search [query]` querying the verified local catalog cache `/system/catalog/index.tsv`.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `line` | Input command line buffer. |
| `st` | Parsed command stage. |
| `result` | Output structured search result table. |

### ExecuteSync

```csharp
private static void ExecuteSync(
    CommandExecutor exec,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `pkg sync [https://...]` downloading a Tier-1 signed `catalog.bpkg` over TLS 1.3, verifying `BSLTSIG1` Ed448 + ML-DSA-87 and anti-rollback stamp, and persisting `/system/catalog/index.tsv`.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `line` | Input command line buffer. |
| `st` | Parsed command stage. |
| `result` | Output key-value sync summary or error. |

### ExecuteVerify

```csharp
private static void ExecuteVerify(
    CommandExecutor exec,
    byte[] line,
    ParsedCommandStage st,
    ConsoleTable result
)
```

Executes `pkg verify <path>` checking `.bpkg` archive SHAKE256 digests, manifest schema, and hybrid Ed448 + ML-DSA-87 (`BSLTSIG1`) signatures without installing.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `line` | Input command line buffer. |
| `st` | Parsed command stage. |
| `result` | Output key-value verification report. |

### FormatInstallError

```csharp
private static void FormatInstallError(
    int rpcSt,
    uint addedCaps,
    ConsoleTable result
)
```

Populates a clear diagnostic error message for any `RpcErrPkg*` status code, listing newly requested capabilities on escalation blocks.

| Parameter | Description |
| --- | --- |
| `rpcSt` | Negative RPC error status returned by Supervisor. |
| `addedCaps` | Newly requested unapproved capability bitmask when `rpcSt == RpcErrPkgCapEscalation`. |
| `result` | Output error table. |

### FsRenameChildByName

```csharp
private static bool FsRenameChildByName(
    CommandExecutor exec,
    uint dirIno,
    string srcName,
    string dstName
)
```

Atomically renames &lt;paramref name="srcName"/&gt; to &lt;paramref name="dstName"/&gt; inside &lt;paramref name="dirIno"/&gt; replacing any existing regular file.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `dirIno` | Parent directory inode ID. |
| `srcName` | Existing source filename. |
| `dstName` | Destination filename. |

**Returns** True on success.

### FsSyncVolume

```csharp
private static bool FsSyncVolume(CommandExecutor exec)
```

Flushes BasaltFS pending transactions cleanly to disk.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |

**Returns** True when FsOpSyncVolume succeeded.

### FsUnlinkChild

```csharp
private static bool FsUnlinkChild(CommandExecutor exec, uint dirIno, string name)
```

Unlinks &lt;paramref name="name"/&gt; under &lt;paramref name="dirIno"/&gt; if present.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `dirIno` | Parent directory inode ID. |
| `name` | Filename literal to remove. |

**Returns** True on success.

### IsValidGitHubSegment

```csharp
private static bool IsValidGitHubSegment(
    byte[] buf,
    int off,
    int len,
    int maxLen,
    bool allowDotPlus
)
```

Validates one ASCII segment inside a GitHub `owner/repo[@tag][/asset]` reference, rejecting traversal and special URL characters.

| Parameter | Description |
| --- | --- |
| `buf` | Input ASCII buffer. |
| `off` | Segment starting byte offset. |
| `len` | Segment byte length. |
| `maxLen` | Maximum allowed segment length. |
| `allowDotPlus` | True to permit `.`, `_`, and `+` in addition to alphanumeric and `-`. |

**Returns** True when every byte is allowed and the segment is not `.` or `..`.

### KindLabel

```csharp
private static string KindLabel(uint kind)
```

Returns a concise ASCII label for a package kind code.

| Parameter | Description |
| --- | --- |
| `kind` | Package kind code. |

**Returns** Label string (`service`, `app`, `fs`, or `unknown`).

### LookupChildInode

```csharp
private static uint LookupChildInode(
    CommandExecutor exec,
    uint parentIno,
    string name
)
```

Looks up a child entry inode inside &lt;paramref name="parentIno"/&gt; without creating it.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `parentIno` | Parent directory inode ID. |
| `name` | Child filename literal. |

**Returns** Inode ID when present, or 0.

### LookupOrMkdirPath

```csharp
private static uint LookupOrMkdirPath(
    CommandExecutor exec,
    uint parentIno,
    string name
)
```

Looks up or creates a child subdirectory named &lt;paramref name="name"/&gt; under &lt;paramref name="parentIno"/&gt;.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `parentIno` | Parent directory inode. |
| `name` | Subdirectory name literal. |

**Returns** Directory inode ID, or 0 on error.

### ParseCatalogTsvLine

```csharp
private static int ParseCatalogTsvLine(
    byte[] buf,
    int len,
    int[] outOffs,
    int[] outLens
)
```

Splits a tab-separated catalog TSV line into up to 6 field offset/length pairs.

| Parameter | Description |
| --- | --- |
| `buf` | Line byte buffer. |
| `len` | Line byte length. |
| `outOffs` | Destination field start offset array (length 6). |
| `outLens` | Destination field length array (length 6). |

**Returns** Number of parsed tab-separated fields.

### ParseHttpsUrl

```csharp
private static bool ParseHttpsUrl(
    byte[] line,
    int off,
    int len,
    out int outHostOff,
    out int outHostLen,
    out ushort outPort,
    out int outPathOff,
    out int outPathLen
)
```

Parses `https://<host>[:port][/path]` into host slice, port, and path slice.

| Parameter | Description |
| --- | --- |
| `line` | Source ASCII buffer. |
| `off` | Starting offset of URL. |
| `len` | Byte length of URL. |
| `outHostOff` | Receives host slice offset. |
| `outHostLen` | Receives host slice length. |
| `outPort` | Receives TCP port (default 443). |
| `outPathOff` | Receives path slice offset. |
| `outPathLen` | Receives path slice length. |

**Returns** True when the URL is valid HTTPS syntax.

### PersistCatalogIndexAndStamp

```csharp
private static bool PersistCatalogIndexAndStamp(
    CommandExecutor exec,
    ulong tsvAddr,
    ulong tsvLen,
    ulong stampSec
)
```

Persists verified catalog TSV bytes to `/system/catalog/index.tsv` and `/system/keys/catalog.stamp` via a CRC-32-protected transaction journal.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `tsvAddr` | Mapped readable address of `assets/catalog.tsv`. |
| `tsvLen` | Exact byte length of `assets/catalog.tsv`. |
| `stampSec` | Verified Tier-1 snapshot UNIX timestamp. |

**Returns** True when both files and the transaction commit completed durably.

### ReadCatalogIndexVmo

```csharp
private static bool ReadCatalogIndexVmo(
    CommandExecutor exec,
    out ulong outVmo,
    out ulong outBytes
)
```

Opens `/system/catalog/index.tsv` as a read-only VMO handle from FS.ROOT.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `outVmo` | Receives read-only VMO handle. |
| `outBytes` | Receives exact file byte length. |

**Returns** True when present and readable.

### ReadCatalogStampSec

```csharp
private static ulong ReadCatalogStampSec(CommandExecutor exec)
```

Reads the monotonic 8-byte catalog anti-rollback timestamp from `/system/keys/catalog.stamp` (returns 0 if absent).

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |

**Returns** Persisted UNIX timestamp in seconds, or 0.

### ReadMemSlice

```csharp
private static void ReadMemSlice(ulong srcAddr, byte[] dst, int len, int maxLen)
```

Copies up to &lt;paramref name="len"/&gt; bytes (clamped to &lt;paramref name="maxLen"/&gt;) from mapped memory into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `srcAddr` | Mapped readable virtual address. |
| `dst` | Destination byte buffer. |
| `len` | Requested byte length. |
| `maxLen` | Maximum safe byte count. |

### RecoverPendingCatalogTransaction

```csharp
private static void RecoverPendingCatalogTransaction(CommandExecutor exec)
```

Replays a committed `/system/catalog/.cattx.bin` record or removes stray pre-commit catalog `.tmp` files.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |

### ResolveCatalogPackageUrl

```csharp
private static bool ResolveCatalogPackageUrl(
    CommandExecutor exec,
    byte[] idBuf,
    int idOff,
    int idLen,
    byte[] outUrlBuf,
    out int outUrlLen
)
```

Resolves a `<publisher>.<name>` package ID against `/system/catalog/index.tsv` into a full `https://pkg.basalt.os/...` URL.

| Parameter | Description |
| --- | --- |
| `exec` | Owning CommandExecutor. |
| `idBuf` | Source buffer containing the package ID. |
| `idOff` | Starting offset of package ID. |
| `idLen` | Byte length of package ID. |
| `outUrlBuf` | Destination buffer receiving the resolved `https://` URL. |
| `outUrlLen` | Receives resolved URL byte length. |

**Returns** True when the package ID was found in the synced catalog.

### SliceContainsIgnoreCase

```csharp
private static bool SliceContainsIgnoreCase(
    byte[] hay,
    int hOff,
    int hLen,
    byte[] needle,
    int nOff,
    int nLen
)
```

Case-insensitively checks whether slice &lt;paramref name="hay"/&gt; contains &lt;paramref name="needle"/&gt;.

| Parameter | Description |
| --- | --- |
| `hay` | Haystack buffer. |
| `hOff` | Haystack offset. |
| `hLen` | Haystack length. |
| `needle` | Needle buffer. |
| `nOff` | Needle offset. |
| `nLen` | Needle length. |

**Returns** True when found.

### SlicesEqualIgnoreCase

```csharp
private static bool SlicesEqualIgnoreCase(
    byte[] a,
    int aOff,
    int aLen,
    byte[] b,
    int bOff,
    int bLen
)
```

Case-insensitively checks exact equality of two byte slices.

| Parameter | Description |
| --- | --- |
| `a` | First buffer. |
| `aOff` | Offset in &lt;paramref name="a"/&gt;. |
| `aLen` | Length in &lt;paramref name="a"/&gt;. |
| `b` | Second buffer. |
| `bOff` | Offset in &lt;paramref name="b"/&gt;. |
| `bLen` | Length in &lt;paramref name="b"/&gt;. |

**Returns** True when equal ignoring ASCII case.

### TierLabel

```csharp
private static string TierLabel(uint tier)
```

Returns a concise ASCII label for a package signing tier code.

| Parameter | Description |
| --- | --- |
| `tier` | Signing tier code. |

**Returns** Label string (`tier1-official`, `tier2-publisher`, `tier3-local`, or `unknown`).

### TryResolveGitHubPackageUrl

```csharp
private static bool TryResolveGitHubPackageUrl(
    byte[] line,
    int off,
    int len,
    byte[] outUrlBuf,
    out int outUrlLen
)
```

Resolves a `gh:<owner>/<repo>[@<tag>][/<asset>]` or `github:<owner>/<repo>[@<tag>][/<asset>]` shorthand into a canonical GitHub Releases `https://github.com/...` URL.

| Parameter | Description |
| --- | --- |
| `line` | Input command line buffer. |
| `off` | Starting offset of the GitHub reference token. |
| `len` | Byte length of the GitHub reference token. |
| `outUrlBuf` | Destination buffer (at least 512 bytes) receiving the resolved HTTPS URL. |
| `outUrlLen` | Receives exact byte length written to &lt;paramref name="outUrlBuf"/&gt;. |

**Returns** True when the GitHub reference was valid and resolved cleanly.
