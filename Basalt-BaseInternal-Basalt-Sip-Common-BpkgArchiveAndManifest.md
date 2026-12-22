[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.BaseInternal](https://github.com/obselate/Basalt/wiki/Basalt-BaseInternal)

# `Basalt.Sip.Common.BpkgArchiveAndManifest`

**Declared access** `public`

Zero-recursion `.bpkg` v2 archive validator, strict fixed-schema `manifest.json` parser, hybrid cofactored Ed448 + ML-DSA-87 (`BSLTSIG2`) verifier, and local dev bundle packer.

## Public members

[BuildLocalDevArchive](#buildlocaldevarchive) / [CopySignerHybridPub](#copysignerhybridpub) / [FindEntryByPath](#findentrybypath) / [FormatCapabilitiesCsv](#formatcapabilitiescsv) / [ParseCapabilityFlag](#parsecapabilityflag) / [ParseManifestBytes](#parsemanifestbytes) / [ParseMediaTypeCode](#parsemediatypecode) / [Prewarm](#prewarm) / [ReadHybridPubFromSig](#readhybridpubfromsig) / [SliceEqualsLiteral](#sliceequalsliteral) / [ValidateAndSplitPackageId](#validateandsplitpackageid) / [ValidateArchiveAndManifest](#validatearchiveandmanifest) / [VerifyHybridSignature](#verifyhybridsignature)

### BuildLocalDevArchive

```csharp
public static int BuildLocalDevArchive(
    ulong exeBaseAddr,
    ulong exeBytes,
    ushort hostMachine,
    byte[] pkgId,
    int pkgIdLen,
    uint kind,
    ulong serviceTag,
    uint capsMask,
    byte[] edSeed57,
    byte[] mlSeed32,
    byte[] localPub2649,
    ulong timestampSec,
    ulong outBaseAddr,
    ulong outMaxBytes,
    out ulong outTotalBytes
)
```

Packs and signs a local developer PE32+ executable into a deterministic Tier-3 `.bpkg` v2 archive in &lt;paramref name="outBaseAddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `exeBaseAddr` | Mapped readable virtual address of the input PE32+ executable. |
| `exeBytes` | Exact byte length of the input PE32+ executable. |
| `hostMachine` | PE32+ machine code (`0x8664` for x64, `0xAA64` for ARM64). |
| `pkgId` | Normalized `local.<name>` ASCII buffer. |
| `pkgIdLen` | Byte length of &lt;paramref name="pkgId"/&gt;. |
| `kind` | Package kind (`KindService` or `KindApp`). |
| `serviceTag` | Optional 8-byte ASCII service tag when &lt;paramref name="kind"/&gt; == `KindService`. |
| `capsMask` | Requested static capability bitmask. |
| `edSeed57` | 57-byte local-dev Ed448 private seed. |
| `mlSeed32` | 32-byte local-dev ML-DSA-87 private seed. |
| `localPub2649` | Precomputed 2,649-byte local-dev hybrid public key. |
| `timestampSec` | Build UNIX timestamp recorded in `signature.sig`. |
| `outBaseAddr` | Mapped writable destination buffer for the output `.bpkg` archive (at least 4 MB). |
| `outMaxBytes` | Maximum writable bytes at &lt;paramref name="outBaseAddr"/&gt;. |
| `outTotalBytes` | Receives the exact byte length of the generated `.bpkg` archive. |

**Returns** RpcOk on success, or an explicit negative `RpcErrPkg*` error code.

### CopySignerHybridPub

```csharp
public static void CopySignerHybridPub(
    ulong baseAddr,
    ulong sigFileOffset,
    byte[] dst2649
)
```

Copies the 2,649-byte signer hybrid public key (`Ed448[57] \|\| MlDsa87[2592]`) from a validated `.bpkg` v2 archive into &lt;paramref name="dst2649"/&gt;.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Mapped readable virtual base address of the `.bpkg` archive. |
| `sigFileOffset` | Byte offset of `signature.sig` inside the archive. |
| `dst2649` | Destination 2,649-byte buffer. |

### FindEntryByPath

```csharp
public static int FindEntryByPath(
    ulong baseAddr,
    uint fileCount,
    byte[] path,
    int pathLen
)
```

Finds a directory entry index matching &lt;paramref name="path"/&gt; inside a validated `.bpkg` archive, or returns -1.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Mapped readable virtual base address of the `.bpkg` archive. |
| `fileCount` | Number of entries in the archive directory. |
| `path` | Relative path bytes to search for. |
| `pathLen` | Byte length of &lt;paramref name="path"/&gt;. |

**Returns** Matching directory entry index, or -1 if absent.

### FormatCapabilitiesCsv

```csharp
public static void FormatCapabilitiesCsv(
    uint capsMask,
    byte[] dst,
    ref int len,
    int maxLen
)
```

Formats a capability bitmask as a comma-separated ASCII list into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `capsMask` | Static capability bitmask (`BpkgProtocol.Cap*`). |
| `dst` | Destination ASCII byte buffer. |
| `len` | Current length updated in place. |
| `maxLen` | Maximum capacity of &lt;paramref name="dst"/&gt;. |

### ParseCapabilityFlag

```csharp
public static uint ParseCapabilityFlag(byte[] buf, int off, int len)
```

Parses a capability name token into its `BpkgProtocol.Cap*` bitmask flag, or 0 when unrecognized.

| Parameter | Description |
| --- | --- |
| `buf` | Source ASCII buffer. |
| `off` | Starting offset of capability name. |
| `len` | Byte length of capability name. |

**Returns** Single capability bit flag, or 0 when unknown.

### ParseManifestBytes

```csharp
public static int ParseManifestBytes(
    byte[] json,
    int len,
    BpkgParsedManifest parsed
)
```

Parses a standalone UTF-8 `manifest.json` buffer (such as an installed `/pkgs/<id>/manifest.json`) into &lt;paramref name="parsed"/&gt;.

| Parameter | Description |
| --- | --- |
| `json` | Raw UTF-8 JSON bytes. |
| `len` | Byte length of &lt;paramref name="json"/&gt;. |
| `parsed` | Destination &lt;see cref="BpkgParsedManifest"/&gt; reset and populated on success. |

**Returns** RpcOk when valid, or `RpcErrPkgInvalidManifest`.

### ParseMediaTypeCode

```csharp
public static uint ParseMediaTypeCode(byte[] buf, int off, int len)
```

Parses a MIME media-type string into its `FileFormatInspector` format code, or 0 when unrecognized.

| Parameter | Description |
| --- | --- |
| `buf` | Source ASCII buffer. |
| `off` | Starting offset of media type. |
| `len` | Byte length of media type. |

**Returns** Format code (1=text/plain, 9=image/png, 10=image/jpeg, 11=image/qoi, 12=application/pdf), or 0.

### Prewarm

```csharp
public static void Prewarm()
```

Initializes all static buffers and underlying SHAKE256/Ed448/ML-DSA-87 tables before baseline audits.

### ReadHybridPubFromSig

```csharp
public static void ReadHybridPubFromSig(
    ulong sigBase,
    ulong edOff,
    ulong mlOff,
    byte[] dst2649
)
```

Reads an 8-byte-aligned Ed448 + ML-DSA-87 hybrid public key pair from mapped `signature.sig` into a contiguous 2,649-byte buffer.

| Parameter | Description |
| --- | --- |
| `sigBase` | Mapped virtual base address of `signature.sig`. |
| `edOff` | Byte offset of the 57-byte Ed448 public key inside `signature.sig`. |
| `mlOff` | Byte offset of the 2,592-byte ML-DSA-87 public key inside `signature.sig`. |
| `dst2649` | Destination 2,649-byte hybrid public key buffer. |

### SliceEqualsLiteral

```csharp
public static bool SliceEqualsLiteral(byte[] buf, int off, int len, string lit)
```

Compares a byte array slice with an ASCII string literal.

| Parameter | Description |
| --- | --- |
| `buf` | Source byte array. |
| `off` | Starting offset. |
| `len` | Slice byte length. |
| `lit` | ASCII literal to match. |

**Returns** True when lengths and bytes match exactly.

### ValidateAndSplitPackageId

```csharp
public static bool ValidateAndSplitPackageId(
    byte[] id,
    int idLen,
    byte[] outPub,
    out int outPubLen
)
```

Validates a normalized `<publisher>.<name>` package ID (lowercase `[a-z0-9-]`, single dot) and extracts the publisher prefix.

| Parameter | Description |
| --- | --- |
| `id` | Package ID byte array. |
| `idLen` | Byte length of &lt;paramref name="id"/&gt;. |
| `outPub` | Destination publisher prefix buffer (32 bytes). |
| `outPubLen` | Receives publisher byte length. |

**Returns** True when the package ID is valid.

### ValidateArchiveAndManifest

```csharp
public static int ValidateArchiveAndManifest(
    ulong baseAddr,
    ulong totalBytes,
    BpkgParsedManifest parsed
)
```

Validates a mapped `.bpkg` v2 archive's header, paths, non-overlapping bounds, per-file SHAKE256 digests, canonical 64-byte root digest, and `manifest.json`.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Mapped readable virtual base address of the `.bpkg` VMO. |
| `totalBytes` | Exact valid byte length of the `.bpkg` archive. |
| `parsed` | Destination &lt;see cref="BpkgParsedManifest"/&gt; populated on success. |

**Returns** RpcOk on valid archive and manifest, or an explicit negative `RpcErrPkg*` error code.

### VerifyHybridSignature

```csharp
public static int VerifyHybridSignature(
    ulong baseAddr,
    BpkgParsedManifest parsed,
    ulong minTier1Stamp,
    bool hasPinnedPub,
    byte[] pinnedPub2649,
    bool hasLocalDevPub,
    byte[] localDevPub2649,
    out bool outRotatedPub
)
```

Verifies BOTH cofactored Ed448 and ML-DSA-87 (`BSLTSIG2`) signatures plus namespace, Tier-1 root delegation/rollback, Tier-2 publisher pinning/rotation, or Tier-3 local-dev key match.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Mapped readable virtual base address of the validated `.bpkg` archive. |
| `parsed` | Validated &lt;see cref="BpkgParsedManifest"/&gt; populated by &lt;see cref="ValidateArchiveAndManifest"/&gt;. |
| `minTier1Stamp` | Stored minimum Tier-1 anti-rollback timestamp from `/system/keys/tier1.stamp`. |
| `hasPinnedPub` | True when a 2,649-byte pinned publisher key exists in `/system/keys/pub-<publisher>.key`. |
| `pinnedPub2649` | Pinned 2,649-byte publisher hybrid public key (when &lt;paramref name="hasPinnedPub"/&gt; is true). |
| `hasLocalDevPub` | True when this machine's 2,649-byte local-dev public key is available. |
| `localDevPub2649` | Local-dev 2,649-byte hybrid public key (when &lt;paramref name="hasLocalDevPub"/&gt; is true). |
| `outRotatedPub` | Receives true when a valid Tier-2 key rotation certificate authorized updating the pinned publisher key. |

**Returns** RpcOk when both Ed448 and ML-DSA-87 trust chains verified, or an explicit negative `RpcErrPkg*` error code.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_certPub` | `byte[]` | Reusable 2,649-byte delegating or rotating hybrid public key staging buffer. |
| `_edSig` | `byte[]` | Reusable 114-byte Ed448 signature staging buffer. |
| `_hashTmp` | `byte[]` | Reusable 64-byte SHAKE256 digest buffer. |
| `_hashTmp2` | `byte[]` | Reusable 64-byte secondary SHAKE256 digest buffer. |
| `_manifestBuf` | `byte[]` | Reusable 4,096-byte `manifest.json` text staging buffer. |
| `_mlSig` | `byte[]` | Reusable 4,627-byte ML-DSA-87 signature staging buffer. |
| `_pathA` | `byte[]` | Reusable 64-byte path comparison buffer A. |
| `_pathB` | `byte[]` | Reusable 64-byte path comparison buffer B. |
| `_ready` | `bool` | True once static buffers and underlying crypto tables have been prewarmed. |
| `_rootAnchor` | `byte[]` | Reusable 64-byte Tier-1 Offline Root SHAKE256-512 anchor buffer. |
| `_rootRec` | `byte[]` | Reusable 104-byte directory-hash record staging buffer (`Path[64] \|\| Len[8] \|\| Shake256[32]`). |
| `_sigMsg` | `byte[]` | Reusable 2,752-byte signed message staging buffer for package, delegation, and rotation messages. |
| `_signerPub` | `byte[]` | Reusable 2,649-byte signer hybrid public key staging buffer (`Ed448[57] \|\| MlDsa87[2592]`). |
| `_sortIdx` | `int[]` | Reusable sorted index table for canonical `PayloadRootShake256` computation (up to 64 files). |
| `_tokBuf` | `byte[]` | Reusable 64-byte JSON token key/value staging buffer. |

[AppendCapsJsonArray](#appendcapsjsonarray) / [AppendCsvItem](#appendcsvitem) / [AppendJsonCapItem](#appendjsoncapitem) / [AppendJsonLiteral](#appendjsonliteral) / [AppendJsonSlice](#appendjsonslice) / [AppendLiteralBounded](#appendliteralbounded) / [AppendTag8](#appendtag8) / [BuildPackageSignMessage](#buildpackagesignmessage) / [BuildTier1CertMessage](#buildtier1certmessage) / [BuildTier2RotateMessage](#buildtier2rotatemessage) / [CompareEntryPaths](#compareentrypaths) / [EntryPathEqualsLiteral](#entrypathequalsliteral) / [HashDirEntryForRoot](#hashdirentryforroot) / [IsDotSegment](#isdotsegment) / [PackTag8](#packtag8) / [ParseManifestJson](#parsemanifestjson) / [ReadCapabilitiesArray](#readcapabilitiesarray) / [ReadComponentsArray](#readcomponentsarray) / [ReadJsonBool](#readjsonbool) / [ReadJsonString](#readjsonstring) / [ReadMediaTypesArray](#readmediatypesarray) / [ReadMemBytes](#readmembytes) / [ReadRequiresArray](#readrequiresarray) / [ReadSingleComponentObject](#readsinglecomponentobject) / [SkipJsonScalar](#skipjsonscalar) / [SkipWs](#skipws) / [SliceStartsWithLiteral](#slicestartswithliteral) / [SlicesEqual](#slicesequal) / [ValidateNormalizedEntryPath](#validatenormalizedentrypath) / [WriteDirEntry](#writedirentry) / [WriteMemBytes](#writemembytes)

### AppendCapsJsonArray

```csharp
private static void AppendCapsJsonArray(byte[] dst, ref int pos, uint capsMask)
```

Appends quoted JSON capability entries for every set bit in &lt;paramref name="capsMask"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Destination JSON buffer. |
| `pos` | Current byte length updated in place. |
| `capsMask` | Static capability bitmask. |

### AppendCsvItem

```csharp
private static void AppendCsvItem(
    byte[] dst,
    ref int len,
    int maxLen,
    ref bool first,
    string name
)
```

Appends one comma-separated capability name into a bounded ASCII buffer.

| Parameter | Description |
| --- | --- |
| `dst` | Destination ASCII buffer. |
| `len` | Current byte length updated in place. |
| `maxLen` | Maximum byte capacity of &lt;paramref name="dst"/&gt;. |
| `first` | First-item flag updated to false. |
| `name` | Capability name literal. |

### AppendJsonCapItem

```csharp
private static void AppendJsonCapItem(
    byte[] dst,
    ref int pos,
    ref bool first,
    string name
)
```

Appends one quoted JSON array element separated by a comma when not first.

| Parameter | Description |
| --- | --- |
| `dst` | Destination JSON buffer. |
| `pos` | Current byte length updated in place. |
| `first` | First-item flag updated to false. |
| `name` | Capability name literal. |

### AppendJsonLiteral

```csharp
private static void AppendJsonLiteral(byte[] dst, ref int pos, string lit)
```

Appends an ASCII literal into a 4 KB JSON staging buffer.

| Parameter | Description |
| --- | --- |
| `dst` | Destination buffer. |
| `pos` | Current byte length updated in place. |
| `lit` | ASCII literal to append. |

### AppendJsonSlice

```csharp
private static void AppendJsonSlice(
    byte[] dst,
    ref int pos,
    byte[] src,
    int off,
    int len
)
```

Appends a byte slice into a 4 KB JSON staging buffer.

| Parameter | Description |
| --- | --- |
| `dst` | Destination buffer. |
| `pos` | Current byte length updated in place. |
| `src` | Source byte array. |
| `off` | Starting offset in &lt;paramref name="src"/&gt;. |
| `len` | Byte length to append. |

### AppendLiteralBounded

```csharp
private static void AppendLiteralBounded(
    byte[] dst,
    ref int len,
    int maxLen,
    string lit
)
```

Appends an ASCII literal into a bounded buffer.

| Parameter | Description |
| --- | --- |
| `dst` | Destination byte array. |
| `len` | Current length updated in place. |
| `maxLen` | Maximum buffer capacity. |
| `lit` | ASCII literal to append. |

### AppendTag8

```csharp
private static void AppendTag8(byte[] dst, ref int pos, ulong tag)
```

Appends an 8-byte little-endian ASCII service tag into a JSON staging buffer.

| Parameter | Description |
| --- | --- |
| `dst` | Destination buffer. |
| `pos` | Current byte length updated in place. |
| `tag` | 8-byte ASCII service tag. |

### BuildPackageSignMessage

```csharp
private static int BuildPackageSignMessage(
    uint tier,
    ulong timestampSec,
    byte[] rootHash64,
    byte[] dst
)
```

Builds the canonical 95-byte v2 package signing payload `"Basalt-BPKG-Sig-v2\0" \|\| Tier[4] \|\| Timestamp[8] \|\| PayloadRootHash[64]`.

| Parameter | Description |
| --- | --- |
| `tier` | Signing tier code. |
| `timestampSec` | Snapshot or build UNIX timestamp. |
| `rootHash64` | 64-byte `PayloadRootShake256`. |
| `dst` | Destination message buffer. |

**Returns** Exact byte length (95).

### BuildTier1CertMessage

```csharp
private static int BuildTier1CertMessage(
    ulong certExpiresSec,
    byte[] releasePub2649,
    byte[] dst
)
```

Builds the canonical 2,681-byte Tier-1 Offline Root delegation message over the release key and expiry timestamp.

| Parameter | Description |
| --- | --- |
| `certExpiresSec` | Release certificate expiry UNIX timestamp. |
| `releasePub2649` | 2,649-byte release hybrid public key. |
| `dst` | Destination message buffer. |

**Returns** Exact byte length (2,681).

### BuildTier2RotateMessage

```csharp
private static int BuildTier2RotateMessage(
    byte[] publisher,
    int pubLen,
    byte[] newPub2649,
    byte[] dst
)
```

Builds the canonical 2,705-byte Tier-2 publisher key rotation message signed by the previous pinned key.

| Parameter | Description |
| --- | --- |
| `publisher` | Publisher ASCII byte buffer. |
| `pubLen` | Byte length of &lt;paramref name="publisher"/&gt;. |
| `newPub2649` | 2,649-byte replacement hybrid public key. |
| `dst` | Destination message buffer. |

**Returns** Exact byte length (2,705).

### CompareEntryPaths

```csharp
private static int CompareEntryPaths(ulong aAddr, ulong bAddr)
```

Compares two 64-byte NUL-padded `.bpkg` directory entry paths lexicographically by unsigned byte order.

| Parameter | Description |
| --- | --- |
| `aAddr` | Mapped address of first 64-byte path. |
| `bAddr` | Mapped address of second 64-byte path. |

**Returns** Negative if a &lt; b, 0 if equal, positive if a &gt; b.

### EntryPathEqualsLiteral

```csharp
private static bool EntryPathEqualsLiteral(
    ulong pathAddr,
    int pathLen,
    string lit
)
```

Returns true when a mapped directory entry path equals ASCII literal &lt;paramref name="lit"/&gt;.

| Parameter | Description |
| --- | --- |
| `pathAddr` | Mapped address of path bytes. |
| `pathLen` | Declared path byte length. |
| `lit` | ASCII literal string. |

**Returns** True when lengths and bytes match exactly.

### HashDirEntryForRoot

```csharp
private static void HashDirEntryForRoot(ulong entAddr)
```

Absorbs one mapped `.bpkg` directory entry into the active streaming SHAKE256 payload-root digest.

| Parameter | Description |
| --- | --- |
| `entAddr` | Mapped address of the 128-byte directory entry. |

### IsDotSegment

```csharp
private static bool IsDotSegment(ulong pathAddr, int off, int len)
```

Returns true when segment `[off..off+len)` equals `.` or `..`.

| Parameter | Description |
| --- | --- |
| `pathAddr` | Base address of the path slot. |
| `off` | Segment starting offset. |
| `len` | Segment byte length. |

**Returns** True for `.` or `..`.

### PackTag8

```csharp
private static ulong PackTag8(byte[] src, int len)
```

Packs up to 8 ASCII bytes into a little-endian 64-bit service tag.

| Parameter | Description |
| --- | --- |
| `src` | Source ASCII buffer. |
| `len` | Byte length (0..8). |

**Returns** Packed 64-bit tag.

### ParseManifestJson

```csharp
private static int ParseManifestJson(
    byte[] json,
    int len,
    BpkgParsedManifest parsed
)
```

Validates a fixed-schema `manifest.json` buffer and populates &lt;paramref name="parsed"/&gt;.

| Parameter | Description |
| --- | --- |
| `json` | Raw UTF-8 JSON bytes. |
| `len` | Byte length of &lt;paramref name="json"/&gt;. |
| `parsed` | Destination &lt;see cref="BpkgParsedManifest"/&gt;. |

**Returns** RpcOk when the manifest is well-formed and complete, or `RpcErrPkgInvalidManifest`.

### ReadCapabilitiesArray

```csharp
private static bool ReadCapabilitiesArray(
    byte[] json,
    int len,
    ref int pos,
    out uint outMask
)
```

Parses a JSON string array of static capability names into a bitmask, rejecting any unknown capability name.

| Parameter | Description |
| --- | --- |
| `json` | JSON byte buffer. |
| `len` | Total length of &lt;paramref name="json"/&gt;. |
| `pos` | Cursor offset updated past closing bracket. |
| `outMask` | Receives OR-combined capability bitmask. |

**Returns** True when the array syntax and every capability string were valid.

### ReadComponentsArray

```csharp
private static bool ReadComponentsArray(
    byte[] json,
    int len,
    ref int pos,
    BpkgParsedManifest parsed
)
```

Parses a JSON array of up to 4 isolated component objects inside a multi-component bundle manifest.

| Parameter | Description |
| --- | --- |
| `json` | JSON byte buffer. |
| `len` | Total length of &lt;paramref name="json"/&gt;. |
| `pos` | Cursor offset updated past closing bracket. |
| `parsed` | Destination &lt;see cref="BpkgParsedManifest"/&gt;. |

**Returns** True when every component object was valid.

### ReadJsonBool

```csharp
private static bool ReadJsonBool(
    byte[] json,
    int len,
    ref int pos,
    out bool outVal
)
```

Reads a JSON boolean literal (`true` or `false`).

| Parameter | Description |
| --- | --- |
| `json` | JSON byte buffer. |
| `len` | Total length of &lt;paramref name="json"/&gt;. |
| `pos` | Cursor offset updated past literal. |
| `outVal` | Receives parsed boolean value. |

**Returns** True when `true` or `false` was matched.

### ReadJsonString

```csharp
private static bool ReadJsonString(
    byte[] json,
    int len,
    ref int pos,
    byte[] dst,
    int maxLen,
    out int outLen
)
```

Reads a bounded plain ASCII/UTF-8 JSON string token without control characters into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `json` | JSON byte buffer. |
| `len` | Total length of &lt;paramref name="json"/&gt;. |
| `pos` | Cursor offset updated past closing quote. |
| `dst` | Destination byte buffer. |
| `maxLen` | Maximum bytes writable to &lt;paramref name="dst"/&gt;. |
| `outLen` | Receives decoded string byte length. |

**Returns** True when a valid JSON string was read.

### ReadMediaTypesArray

```csharp
private static bool ReadMediaTypesArray(
    byte[] json,
    int len,
    ref int pos,
    uint[] outFmts,
    out int outCount
)
```

Parses a JSON string array of up to 4 handled MIME media types into `FileFormatInspector` format codes.

| Parameter | Description |
| --- | --- |
| `json` | JSON byte buffer. |
| `len` | Total length of &lt;paramref name="json"/&gt;. |
| `pos` | Cursor offset updated past closing bracket. |
| `outFmts` | Destination 4-element format code array. |
| `outCount` | Receives number of recognized media types parsed. |

**Returns** True when the array syntax was valid.

### ReadMemBytes

```csharp
private static void ReadMemBytes(ulong srcAddr, byte[] dst, int dstOff, int len)
```

Copies &lt;paramref name="len"/&gt; bytes from mapped virtual memory into a managed byte array.

| Parameter | Description |
| --- | --- |
| `srcAddr` | Mapped readable virtual address. |
| `dst` | Destination byte array. |
| `dstOff` | Starting offset in &lt;paramref name="dst"/&gt;. |
| `len` | Byte count to copy. |

### ReadRequiresArray

```csharp
private static bool ReadRequiresArray(
    byte[] json,
    int len,
    ref int pos,
    BpkgParsedManifest parsed
)
```

Parses a JSON string array of up to 4 required `<publisher>.<name>` package identifiers into &lt;paramref name="parsed"/&gt;.

| Parameter | Description |
| --- | --- |
| `json` | JSON byte buffer. |
| `len` | Total length of &lt;paramref name="json"/&gt;. |
| `pos` | Cursor offset updated past closing bracket. |
| `parsed` | Destination &lt;see cref="BpkgParsedManifest"/&gt;. |

**Returns** True when the array syntax and every package ID were valid.

### ReadSingleComponentObject

```csharp
private static bool ReadSingleComponentObject(
    byte[] json,
    int len,
    ref int pos,
    BpkgParsedManifest parsed,
    int idx
)
```

Parses one JSON object describing a single isolated component inside `components[]`.

| Parameter | Description |
| --- | --- |
| `json` | JSON byte buffer. |
| `len` | Total length of &lt;paramref name="json"/&gt;. |
| `pos` | Cursor offset updated past closing brace. |
| `parsed` | Destination &lt;see cref="BpkgParsedManifest"/&gt;. |
| `idx` | Zero-based component index (0..3). |

**Returns** True when the component object was well-formed.

### SkipJsonScalar

```csharp
private static bool SkipJsonScalar(byte[] json, int len, ref int pos)
```

Skips one unknown scalar JSON value (string, boolean, number, or null) during forward-compatible manifest parsing.

| Parameter | Description |
| --- | --- |
| `json` | JSON byte buffer. |
| `len` | Total length of &lt;paramref name="json"/&gt;. |
| `pos` | Cursor offset updated past scalar. |

**Returns** True when a bounded scalar was skipped.

### SkipWs

```csharp
private static void SkipWs(byte[] json, int len, ref int pos)
```

Advances &lt;paramref name="pos"/&gt; past JSON whitespace bytes.

| Parameter | Description |
| --- | --- |
| `json` | JSON byte buffer. |
| `len` | Total length of &lt;paramref name="json"/&gt;. |
| `pos` | Cursor offset updated in place. |

### SliceStartsWithLiteral

```csharp
private static bool SliceStartsWithLiteral(byte[] buf, int len, string lit)
```

Returns true when &lt;paramref name="buf"/&gt; starts with ASCII prefix &lt;paramref name="lit"/&gt;.

| Parameter | Description |
| --- | --- |
| `buf` | Source byte array. |
| `len` | Valid length of &lt;paramref name="buf"/&gt;. |
| `lit` | ASCII prefix literal. |

**Returns** True when &lt;paramref name="buf"/&gt; begins with &lt;paramref name="lit"/&gt;.

### SlicesEqual

```csharp
private static bool SlicesEqual(byte[] a, int aOff, byte[] b, int bOff, int len)
```

Compares two byte array slices of identical length &lt;paramref name="len"/&gt;.

| Parameter | Description |
| --- | --- |
| `a` | First byte buffer. |
| `aOff` | Starting offset in &lt;paramref name="a"/&gt;. |
| `b` | Second byte buffer. |
| `bOff` | Starting offset in &lt;paramref name="b"/&gt;. |
| `len` | Byte length to compare. |

**Returns** True when all &lt;paramref name="len"/&gt; bytes match.

### ValidateNormalizedEntryPath

```csharp
private static bool ValidateNormalizedEntryPath(ulong pathAddr, int pathLen)
```

Validates one `.bpkg` directory entry's 64-byte NUL-padded normalized relative UTF-8 path against traversal and malformed syntax.

| Parameter | Description |
| --- | --- |
| `pathAddr` | Mapped readable virtual address of the 64-byte path slot. |
| `pathLen` | Declared path byte length (1..63). |

**Returns** True when the path is strictly normalized and traversal-free.

### WriteDirEntry

```csharp
private static void WriteDirEntry(
    ulong entAddr,
    ulong dataOff,
    ulong dataLen,
    byte[] hash32,
    string pathLit,
    ushort flags
)
```

Writes one 128-byte `.bpkg` directory entry into mapped memory at &lt;paramref name="entAddr"/&gt;.

| Parameter | Description |
| --- | --- |
| `entAddr` | Destination virtual address of the 128-byte directory entry. |
| `dataOff` | Byte offset of file data inside the archive. |
| `dataLen` | Byte length of file data. |
| `hash32` | 32-byte SHAKE256 digest of file data. |
| `pathLit` | Normalized ASCII path literal. |
| `flags` | Directory entry flags. |

### WriteMemBytes

```csharp
private static void WriteMemBytes(ulong dstAddr, byte[] src, int srcOff, int len)
```

Copies &lt;paramref name="len"/&gt; bytes from a managed byte array into mapped virtual memory.

| Parameter | Description |
| --- | --- |
| `dstAddr` | Mapped writable virtual address. |
| `src` | Source byte array. |
| `srcOff` | Starting offset in &lt;paramref name="src"/&gt;. |
| `len` | Byte count to copy. |
