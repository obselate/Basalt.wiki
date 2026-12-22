[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.BasaltPackageSummary`

**Declared access** `public`

Installed package metadata record decoded from a 128-byte `DirOpPkgList` wire entry.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `WireRecordBytes` | `ulong` | Byte stride of one serialized `DirOpPkgList` entry. |
| `Tier` | `uint` | Package signing tier (`1`=official, `2`=publisher, `3`=local dev). |
| `Kind` | `uint` | Package kind (`1`=service, `2`=app, `3`=fs driver, `4`=bundle). |
| `ServiceTag` | `ulong` | Primary 8-byte ASCII service tag for service packages, or 0. |
| `Capabilities` | `PackageCapability` | Static capability bitmask granted to the package. |
| `AutoStart` | `bool` | True when the package auto-starts on boot and install. |
| `SignerFingerprint64` | `ulong` | Truncated 64-bit SHAKE256 signer public key fingerprint. |
| `ServiceOnline` | `bool` | True when a service package currently reports healthy status. |
| `IdLength` | `int` | Valid byte length of the ASCII package identifier. |
| `VersionLength` | `int` | Valid byte length of the ASCII version string. |

### Constructor

```csharp
public BasaltPackageSummary(
    uint tier,
    uint kind,
    ulong serviceTag,
    PackageCapability capabilities,
    bool autoStart,
    ulong signerFingerprint64,
    bool serviceOnline,
    int idLength,
    int versionLength,
    ulong id0,
    ulong id1,
    ulong id2,
    ulong id3,
    ulong id4,
    ulong id5
)
```

Initializes a decoded installed package summary record.

| Parameter | Description |
| --- | --- |
| `tier` | Signing tier identifier. |
| `kind` | Package kind code. |
| `serviceTag` | Primary 8-byte ASCII service tag, or 0. |
| `capabilities` | Granted package capability bitmask. |
| `autoStart` | True when auto-start is enabled. |
| `signerFingerprint64` | 64-bit signer key fingerprint. |
| `serviceOnline` | True when the package service is healthy. |
| `idLength` | Byte length of the package ID. |
| `versionLength` | Byte length of the version string. |
| `id0` | ID bytes 0..7. |
| `id1` | ID bytes 8..15. |
| `id2` | ID bytes 16..23. |
| `id3` | ID bytes 24..31. |
| `id4` | ID bytes 32..39. |
| `id5` | ID bytes 40..47. |

### ReadFromMemory

```csharp
public static BasaltPackageSummary ReadFromMemory(ulong recordAddr)
```

Decodes one 128-byte `DirOpPkgList` record from readable Ring-3 virtual memory.

| Parameter | Description |
| --- | --- |
| `recordAddr` | Virtual base address of the 128-byte record. |

**Returns** Decoded [`BasaltPackageSummary`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltPackageSummary).

### IdEquals

```csharp
public bool IdEquals(string expected)
```

Compares the decoded package identifier against an ASCII string literal without heap allocation.

| Parameter | Description |
| --- | --- |
| `expected` | Expected lowercase ASCII package identifier. |

**Returns** True when the package ID matches exactly.

### CopyIdAscii

```csharp
public int CopyIdAscii(byte[] destination, int offset, int maxLength)
```

Copies the decoded ASCII package identifier into `destination`.

| Parameter | Description |
| --- | --- |
| `destination` | Target byte array. |
| `offset` | Starting write index. |
| `maxLength` | Maximum bytes to copy. |

**Returns** Exact bytes written.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_id0` | `ulong` | Raw 48-byte inline ASCII package identifier storage. |
| `_id1` | `ulong` | Second 8-byte chunk of the package identifier. |
| `_id2` | `ulong` | Third 8-byte chunk of the package identifier. |
| `_id3` | `ulong` | Fourth 8-byte chunk of the package identifier. |
| `_id4` | `ulong` | Fifth 8-byte chunk of the package identifier. |
| `_id5` | `ulong` | Sixth 8-byte chunk of the package identifier. |

### GetIdByte

```csharp
private byte GetIdByte(int index)
```

Returns the `index`-th byte of the inline 48-byte package ID.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based byte index (`0..47`). |

**Returns** ASCII byte value.
