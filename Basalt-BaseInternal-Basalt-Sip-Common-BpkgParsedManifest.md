[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.BaseInternal](https://github.com/obselate/Basalt/wiki/Basalt-BaseInternal)

# `Basalt.Sip.Common.BpkgParsedManifest`

**Declared access** `public`

Parsed metadata and signature header fields extracted from a validated `.bpkg` v2 archive.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `AutoStart` | `uint` | Non-zero when the package requests automatic activation on boot and install. |
| `Capabilities` | `uint` | Static capability bitmask (`BpkgProtocol.Cap*`). |
| `CertExpiresUnixSec` | `ulong` | Tier-1 release key expiration UNIX timestamp parsed from `signature.sig`. |
| `CompAutoStarts` | `uint[]` | Per-component auto-start flags (0 or 1). |
| `CompCaps` | `uint[]` | Per-component static capability bitmasks (`BpkgProtocol.Cap*`). |
| `CompEntryArm64` | `byte[]` | Per-component ARM64 relative PE32+ entry paths (4 \* 64-byte stride). |
| `CompEntryArm64Lens` | `int[]` | Valid byte lengths for each entry in &lt;see cref="CompEntryArm64"/&gt;. |
| `CompEntryX64` | `byte[]` | Per-component x86_64 relative PE32+ entry paths (4 \* 64-byte stride). |
| `CompEntryX64Lens` | `int[]` | Valid byte lengths for each entry in &lt;see cref="CompEntryX64"/&gt;. |
| `CompKinds` | `uint[]` | Per-component kind codes (`KindService`, `KindApp`, or `KindFsDriver`). |
| `CompServiceTags` | `ulong[]` | Per-component 8-byte ASCII service tags (0 for non-service components). |
| `ComponentCount` | `int` | Number of isolated components parsed from `components[]` (0 for single-component packages, 1..4 for bundles). |
| `EntryArm64` | `byte[]` | Relative path inside the bundle for the ARM64 PE32+ executable. |
| `EntryArm64Len` | `int` | Valid byte length of &lt;see cref="EntryArm64"/&gt;. |
| `EntryX64` | `byte[]` | Relative path inside the bundle for the x86_64 PE32+ executable. |
| `EntryX64Len` | `int` | Valid byte length of &lt;see cref="EntryX64"/&gt;. |
| `FileCount` | `uint` | Number of files in the `.bpkg` archive directory. |
| `Id` | `byte[]` | Normalized lowercase ASCII package identifier (`<publisher>.<name>`). |
| `IdLen` | `int` | Valid byte length of &lt;see cref="Id"/&gt;. |
| `Kind` | `uint` | Package kind code (`KindService`, `KindApp`, or `KindFsDriver`). |
| `ManifestEntryIdx` | `int` | Directory entry index of `manifest.json`, or -1. |
| `MediaFormatCount` | `int` | Number of valid entries in &lt;see cref="MediaFormats"/&gt;. |
| `MediaFormats` | `uint[]` | Up to 4 declared `FileFormatInspector` format codes handled by this package. |
| `PayloadRootHash` | `byte[]` | 64-byte verified `PayloadRootShake256` read from the archive header. |
| `Publisher` | `byte[]` | Normalized lowercase ASCII publisher prefix extracted before the dot in &lt;see cref="Id"/&gt;. |
| `PublisherLen` | `int` | Valid byte length of &lt;see cref="Publisher"/&gt;. |
| `RequiresCount` | `int` | Number of valid required dependency entries parsed from `requires[]`. |
| `RequiresIds` | `byte[]` | Packed normalized ASCII package IDs listed in `requires[]` (up to 4 entries, 48-byte stride). |
| `RequiresLens` | `int[]` | Valid byte lengths for each entry in &lt;see cref="RequiresIds"/&gt;. |
| `ServiceTag` | `ulong` | 8-byte little-endian ASCII service tag when &lt;see cref="Kind"/&gt; == `KindService`, else 0. |
| `SigEntryIdx` | `int` | Directory entry index of `signature.sig`, or -1. |
| `SigFileOffset` | `ulong` | Data byte offset of `signature.sig` inside the archive. |
| `SigFlags` | `uint` | Signature header flags parsed from `signature.sig`. |
| `SignerFingerprint64` | `ulong` | 64-bit truncated SHAKE256 fingerprint of the signer's combined 2,649-byte hybrid public key. |
| `Tier` | `uint` | Signing tier parsed from `signature.sig` (`1`, `2`, or `3`). |
| `TimestampUnixSec` | `ulong` | Build or release snapshot UNIX timestamp parsed from `signature.sig`. |
| `Version` | `byte[]` | Semantic version string (`major.minor.patch`). |
| `VersionLen` | `int` | Valid byte length of &lt;see cref="Version"/&gt;. |

### Constructor

```csharp
public BpkgParsedManifest()
```

Initializes an empty parsed `.bpkg` manifest container.

### Reset

```csharp
public void Reset()
```

Resets all parsed manifest fields to zero/empty defaults.
