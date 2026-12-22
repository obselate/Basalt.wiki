[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.BaseInternal](https://github.com/obselate/Basalt/wiki/Basalt-BaseInternal)

# `Basalt.Sip.Common.BpkgProtocol`

**Declared access** `public`

Shared `.bpkg` v2 container constants, hybrid cofactored Ed448 + ML-DSA-87 (`BSLTSIG2`) trust anchor, capability flags, and SUP.DIR package RPC opcodes.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `ArchiveMagic` | `ulong` | Leading 8-byte ASCII magic identifying a Basalt `.bpkg` archive ("BSLTBPKG"). |
| `ArchiveVersion` | `uint` | Current `.bpkg` container format version (v2, zero BSLTSIG1 fallback). |
| `CallerCapPrivileged` | `uint` | Bit 31 in `CtrlOpAcceptClient` arg0 indicating a trusted Supervisor or privileged Base OS caller. |
| `CapCodegenWx` | `uint` | Capability bit gating strict W^X RW-to-RX JIT code generation transitions. |
| `CapFsDriver` | `uint` | Capability bit marking a Ring-3 pluggable filesystem driver package. |
| `CapNetClient` | `uint` | Capability bit granting brokered client sessions to `NET.IP`. |
| `CapPciComms` | `uint` | Capability bit granting unclaimed PCI communication and serial-bus controller access (classes 0x07 and non-xHCI 0x0C). |
| `CapPciDisplay` | `uint` | Capability bit granting brokered display GPU capsule access (`GPU.VK`). |
| `CapPciNetwork` | `uint` | Capability bit granting PCI network controller class access. |
| `CapStorageApp` | `uint` | Capability bit granting scoped ReadWrite access exclusively to `/apps/<publisher>.<name>/`. |
| `CapSysShell` | `uint` | Capability bit granting desktop shell access to package listing, app launch, service listing, and power control via SUP.DIR. |
| `CapUiWindow` | `uint` | Capability bit granting brokered client sessions to `UI.COMP`. |
| `CapUsbBlock` | `uint` | Capability bit granting brokered client sessions to `BLK.USB`. |
| `CapUsbHid` | `uint` | Capability bit granting brokered client sessions to `HID.IN`. |
| `DirEntryBytes` | `ulong` | Byte length of one `.bpkg` v2 directory entry record. |
| `DirOpAcquireGopFramebuffer` | `uint` | Filtered SUP.DIR opcode leasing an attenuated RW+Map+Transfer handle to the UEFI GOP framebuffer for `pci.display` or privileged callers. |
| `DirOpAcquirePciDevice` | `uint` | Filtered SUP.DIR opcode leasing an unclaimed PCIe DeviceCap matching the caller's granted `pci.*` capability and class or vendor filter. |
| `DirOpAttachNetLink` | `uint` | Filtered SUP.DIR opcode attaching a 128 KB shared-memory L2 Ethernet packet-ring bridge on NET.EXE for an authorized `pci.network` package. |
| `DirOpOpenPkgRoot` | `uint` | Filtered SUP.DIR opcode opening a read-only subtree-locked FS.ROOT session rooted at the calling package's own `/pkgs/<id>/` directory. |
| `DirOpPkgInfo` | `uint` | SUP.DIR opcode retrieving detailed grant and runtime telemetry for one package ID into a caller output VMO grant. |
| `DirOpPkgInstall` | `uint` | SUP.DIR opcode verifying and installing or upgrading a caller-transferred `.bpkg` VMO grant. |
| `DirOpPkgList` | `uint` | SUP.DIR opcode listing installed packages into a caller-transferred 4 KB output VMO grant. |
| `DirOpPkgPackLocal` | `uint` | SUP.DIR opcode signing and packing a local executable VMO into a Tier-3 `.bpkg` using `/system/keys/local-dev.seed`. |
| `DirOpPkgRemove` | `uint` | SUP.DIR opcode stopping, revoking, and removing an installed package by ID in the ring path buffer. |
| `DirOpPkgResolveHandler` | `uint` | SUP.DIR opcode resolving an installed declarative media-type handler package for a `FileFormatInspector` format code. |
| `DirOpPkgRunApp` | `uint` | SUP.DIR opcode launching an installed foreground native `KindApp` PE32+ package with an 8 KB stdio VMO, resource quota, and filtered capabilities. |
| `DirOpQueryPciDeviceBars` | `uint` | Filtered SUP.DIR opcode returning all six BAR sizes, prefetchable mask, physical bases, and MSI-X metadata for a leased PCIe device. |
| `Ed448KeyBytes` | `int` | Byte length of an RFC 8032 Ed448 private seed or compressed public key (57 bytes). |
| `Ed448SigBytes` | `int` | Byte length of an RFC 8032 Ed448 signature (114 bytes). |
| `EntryFlagExecutable` | `ushort` | Directory entry flag marking an executable PE32+ image file. |
| `EntryFlagSignature` | `ushort` | Directory entry flag marking the mandatory `signature.sig` trailer file. |
| `GrantRecordBytes` | `ulong` | Fixed byte length of one `/system/services/<id>.grant` metadata record. |
| `GrantRecordMagic` | `ulong` | Leading 8-byte ASCII magic identifying a persisted `/system/services/<id>.grant` record ("PKGGRNT1"). |
| `HeaderBytes` | `ulong` | Byte length of the fixed `.bpkg` v2 binary header (96 bytes including 64-byte SHAKE256-512 root). |
| `HybridPubKeyBytes` | `int` | Combined byte length of a hybrid public key pair (57-byte Ed448 + 2,592-byte ML-DSA-87 = 2,649 bytes). |
| `KindApp` | `uint` | Package kind code for a user application or media-type handler. |
| `KindBundle` | `uint` | Package kind code for a multi-component bundle whose components launch in isolated Ring-3 tasks. |
| `KindFsDriver` | `uint` | Package kind code for an unprivileged Ring-3 filesystem driver. |
| `KindService` | `uint` | Package kind code for a supervised Ring-3 background service. |
| `KvFaultGuardMagic` | `ulong` | Controlled guard magic for `KvOpInjectFault`. |
| `KvOpCheckNetConnect` | `uint` | Sample `SVC.KV` RPC opcode attempting a brokered `NET.IP` connection through Supervisor to test capability enforcement. |
| `KvOpCheckNetLinkAttach` | `uint` | Sample `SVC.KV` RPC opcode exercising filtered `DirOpAttachNetLink` capability gating and external L2 Ethernet ring attachment on NET.EXE. |
| `KvOpCheckPciLease` | `uint` | Sample `SVC.KV` RPC opcode exercising filtered `DirOpAcquirePciDevice` capability gating and optional live DeviceCap lease holding. |
| `KvOpCheckPkgRootRead` | `uint` | Sample `SVC.KV` RPC opcode verifying read-only `DirOpOpenPkgRoot` access to `assets/kv-asset.txt` and write denial. |
| `KvOpGetRecord` | `uint` | Sample `SVC.KV` RPC opcode reading back the persisted 8-byte key and 8-byte value from scoped `/apps/<id>/data/kv.bin`. |
| `KvOpInjectFault` | `uint` | Sample `SVC.KV` RPC opcode triggering a controlled page fault when `arg0 == 0xFA017UL` to verify live respawn from BasaltFS. |
| `KvOpPutRecord` | `uint` | Sample `SVC.KV` RPC opcode persisting an 8-byte key and 8-byte value into scoped `/apps/<id>/data/kv.bin`. |
| `KvOpQueryInfo` | `uint` | Sample `SVC.KV` RPC opcode returning service version, scoped storage readiness, and write count. |
| `LocalDevSeedBytes` | `int` | Byte length of the persisted local-dev combined private seed (`Ed448Seed[57] \|\| MlDsa87Seed[32]`). |
| `MaxArchiveBytes` | `ulong` | Maximum total `.bpkg` archive byte length supported for streamed verification and extraction (32 MB). |
| `MaxArchiveFiles` | `uint` | Maximum number of file entries permitted inside a single `.bpkg` archive. |
| `MaxBundleComponents` | `int` | Maximum isolated components permitted inside one multi-component `.bpkg` bundle. |
| `MaxCatalogBytes` | `ulong` | Maximum signed remote package catalog `.bpkg` byte length (256 KB). |
| `MaxOtaBundleBytes` | `ulong` | Maximum signed Tier-1 Base OS OTA `.bpkg` release bundle byte length (16 MB). |
| `MaxPackageRequires` | `int` | Maximum declared package dependencies permitted in `requires[]`. |
| `MaxPathBytes` | `int` | Maximum normalized relative UTF-8 path byte length inside a `.bpkg` directory entry. |
| `PkgFlagAllowMissingDeps` | `uint` | Flag on `DirOpPkgInstall` permitting staged installation before declared `requires[]` packages are present. |
| `PkgFlagApproveCapDiff` | `uint` | Flag on `DirOpPkgInstall` explicitly approving newly added capabilities during an upgrade. |
| `PkgFlagPurgeAppData` | `uint` | Flag on `DirOpPkgRemove` requesting removal of `/apps/<id>/` mutable app data in addition to `/pkgs/<id>/`. |
| `PkgListRecordBytes` | `ulong` | Byte length of one `DirOpPkgList` summary record returned in the caller output VMO. |
| `RootAnchorBytes` | `int` | Byte length of the 64-byte SHAKE256-512 payload root and Tier-1 Offline Root anchor. |
| `RpcErrPkgBadArchive` | `int` | RPC error code indicating a malformed `.bpkg` header, path traversal, duplicate entry, or SHAKE256 digest mismatch. |
| `RpcErrPkgBadSignature` | `int` | RPC error code indicating an invalid Ed448 or ML-DSA-87 signature, unsupported legacy format, or delegation certificate error. |
| `RpcErrPkgCapEscalation` | `int` | RPC error code indicating a package upgrade requested new capabilities not approved by `PkgFlagApproveCapDiff`. |
| `RpcErrPkgInvalidManifest` | `int` | RPC error code indicating an invalid `manifest.json` schema, unknown capability, or missing host architecture binary. |
| `RpcErrPkgMissingDep` | `int` | RPC error code indicating one or more required packages listed in `requires[]` are not currently installed. |
| `RpcErrPkgNamespaceReserved` | `int` | RPC error code indicating an unauthorized package attempted to claim a reserved namespace (`basalt.*` or `local.*`). |
| `RpcErrPkgPublisherPinMismatch` | `int` | RPC error code indicating a Tier-2 publisher key mismatch without a valid signed key rotation certificate. |
| `RpcErrPkgRollback` | `int` | RPC error code indicating a Tier-1 official package timestamp is older than `/system/keys/tier1.stamp` or past certificate expiry. |
| `ServiceTagSvcKv` | `ulong` | 8-byte little-endian ASCII service tag for the sample packaged key-value service (`SVC.KV`). |
| `SigFlagHasRotationCert` | `uint` | Signature header flag indicating the delegation block carries a signed publisher key rotation certificate. |
| `SigOffCertEdPub` | `ulong` | Byte offset inside `signature.sig` of the 57-byte delegating or rotating Ed448 public key. |
| `SigOffCertEdSig` | `ulong` | Byte offset inside `signature.sig` of the 114-byte delegation or rotation Ed448 signature. |
| `SigOffCertMlDsaPub` | `ulong` | Byte offset inside `signature.sig` of the 2,592-byte delegating or rotating ML-DSA-87 public key. |
| `SigOffCertMlDsaSig` | `ulong` | Byte offset inside `signature.sig` of the 4,627-byte delegation or rotation ML-DSA-87 signature. |
| `SigOffPkgEdSig` | `ulong` | Byte offset inside `signature.sig` of the 114-byte package Ed448 signature. |
| `SigOffPkgMlDsaSig` | `ulong` | Byte offset inside `signature.sig` of the 4,627-byte package ML-DSA-87 signature. |
| `SigOffSignerEdPub` | `ulong` | Byte offset inside `signature.sig` of the 57-byte signer Ed448 public key. |
| `SigOffSignerMlDsaPub` | `ulong` | Byte offset inside `signature.sig` of the 2,592-byte signer ML-DSA-87 public key. |
| `SignatureFileBytes` | `ulong` | Fixed byte length of `signature.sig` (14,848 bytes). |
| `SignatureMagic` | `ulong` | Leading 8-byte ASCII magic identifying a Basalt hybrid v2 signature block ("BSLTSIG2"). |
| `Tier1RootAnchor0` | `ulong` | Word 0 (bytes 0..7) of the pinned SHAKE256-512 trust anchor over Tier-1 Offline Root `Ed448Pub[57] \|\| MlDsa87Pub[2592]`. |
| `Tier1RootAnchor1` | `ulong` | Word 1 (bytes 8..15) of the pinned SHAKE256-512 trust anchor over Tier-1 Offline Root `Ed448Pub[57] \|\| MlDsa87Pub[2592]`. |
| `Tier1RootAnchor2` | `ulong` | Word 2 (bytes 16..23) of the pinned SHAKE256-512 trust anchor over Tier-1 Offline Root `Ed448Pub[57] \|\| MlDsa87Pub[2592]`. |
| `Tier1RootAnchor3` | `ulong` | Word 3 (bytes 24..31) of the pinned SHAKE256-512 trust anchor over Tier-1 Offline Root `Ed448Pub[57] \|\| MlDsa87Pub[2592]`. |
| `Tier1RootAnchor4` | `ulong` | Word 4 (bytes 32..39) of the pinned SHAKE256-512 trust anchor over Tier-1 Offline Root `Ed448Pub[57] \|\| MlDsa87Pub[2592]`. |
| `Tier1RootAnchor5` | `ulong` | Word 5 (bytes 40..47) of the pinned SHAKE256-512 trust anchor over Tier-1 Offline Root `Ed448Pub[57] \|\| MlDsa87Pub[2592]`. |
| `Tier1RootAnchor6` | `ulong` | Word 6 (bytes 48..55) of the pinned SHAKE256-512 trust anchor over Tier-1 Offline Root `Ed448Pub[57] \|\| MlDsa87Pub[2592]`. |
| `Tier1RootAnchor7` | `ulong` | Word 7 (bytes 56..63) of the pinned SHAKE256-512 trust anchor over Tier-1 Offline Root `Ed448Pub[57] \|\| MlDsa87Pub[2592]`. |
| `TierLocalDev` | `uint` | Signing tier 3: local machine developer key persisted in `/system/keys/local-dev.*` for `local.*` packages. |
| `TierOfficialRelease` | `uint` | Signing tier 1: official `basalt.*` package signed by a release key certified by the offline root key. |
| `TierPublisher` | `uint` | Signing tier 2: decentralized third-party publisher key pinned in `/system/keys/pub-<publisher>.key`. |

[IsBaseReservedServiceTag](#isbasereservedservicetag) / [IsReservedServiceTag](#isreservedservicetag) / [ReadU64Le](#readu64le) / [WriteTier1RootAnchor](#writetier1rootanchor) / [WriteU64Le](#writeu64le)

### IsBaseReservedServiceTag

```csharp
public static bool IsBaseReservedServiceTag(ulong serviceTag)
```

Returns true when &lt;paramref name="serviceTag"/&gt; collides with a non-delegable Base OS service tag.

| Parameter | Description |
| --- | --- |
| `serviceTag` | 8-byte little-endian ASCII service tag. |

**Returns** True when the tag belongs to a Base OS service.

### IsReservedServiceTag

```csharp
public static bool IsReservedServiceTag(ulong serviceTag)
```

Returns true when &lt;paramref name="serviceTag"/&gt; collides with a reserved Base OS or official platform service tag.

| Parameter | Description |
| --- | --- |
| `serviceTag` | 8-byte little-endian ASCII service tag. |

**Returns** True when the tag is reserved by the Base OS or official desktop stack.

### ReadU64Le

```csharp
public static ulong ReadU64Le(byte[] src, int off)
```

Reads a 64-bit unsigned integer in little-endian byte order from &lt;paramref name="src"/&gt; at &lt;paramref name="off"/&gt;.

| Parameter | Description |
| --- | --- |
| `src` | Source byte array. |
| `off` | Starting byte offset. |

**Returns** Decoded 64-bit unsigned value.

### WriteTier1RootAnchor

```csharp
public static void WriteTier1RootAnchor(byte[] dst)
```

Writes the 64-byte Tier-1 Offline Root SHAKE256-512 trust anchor into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Destination byte array with at least 64 bytes. |

### WriteU64Le

```csharp
public static void WriteU64Le(byte[] dst, int off, ulong v)
```

Writes a 64-bit unsigned integer in little-endian byte order into &lt;paramref name="dst"/&gt; at &lt;paramref name="off"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Destination byte array. |
| `off` | Starting byte offset. |
| `v` | 64-bit unsigned value. |
