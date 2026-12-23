[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sip.Common.SipServiceProtocol`

**Declared access** `public`

Shared zero-copy IPC session ring layouts, service tags, RPC opcodes, and capability-transfer helpers for Ring-3 SIPs.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `ImageTagSupervisor` | `ulong` | 8-byte little-endian ASCII image tag for SUPERVISOR.EXE. |
| `ImageTagNvme` | `ulong` | 8-byte little-endian ASCII image tag for NVME.EXE. |
| `ImageTagAhci` | `ulong` | 8-byte little-endian ASCII image tag for AHCI.EXE. |
| `ImageTagFs` | `ulong` | 8-byte little-endian ASCII image tag for FS.EXE. |
| `ImageTagConsole` | `ulong` | 8-byte little-endian ASCII image tag for CONSOLE.EXE. |
| `ServiceTagSupDir` | `ulong` | 8-byte little-endian ASCII service tag for Supervisor capability directory (SUP.DIR). |
| `ServiceTagBlockNvme` | `ulong` | 8-byte little-endian ASCII service tag for the Ring-3 NVMe block driver (BLK.NVME). |
| `ServiceTagBlockAhci` | `ulong` | 8-byte little-endian ASCII service tag for the Ring-3 PCIe AHCI SATA block driver (BLK.AHCI). |
| `ServiceTagBlockUsb` | `ulong` | 8-byte little-endian ASCII service tag for the Ring-3 USB Mass Storage block driver (BLK.USB). |
| `ServiceTagNetUsb` | `ulong` | 8-byte little-endian ASCII service tag for the Ring-3 USB Ethernet packet bridge (NET.USB). |
| `ServiceTagFsRoot` | `ulong` | 8-byte little-endian ASCII service tag for the root BasaltFS service (FS.ROOT). |
| `SessionRingMagic` | `ulong` | Magic signature validating an initialized 4 KB SPSC session ring VMO. |
| `RingSlotMask` | `uint` | Ring slot mask for 16-entry power-of-two request and response rings. |
| `ReqSlotsOffset` | `ulong` | Byte offset to the 16-slot 64-byte request ring inside a 4 KB session ring VMO. |
| `RespSlotsOffset` | `ulong` | Byte offset to the 16-slot 64-byte response ring inside a 4 KB session ring VMO. |
| `SlotStride` | `ulong` | Byte size of one request or response ring slot. |
| `RpcOk` | `int` | RPC status code indicating success. |
| `RpcDeferred` | `int` | Sentinel status returned by a service handler when the reply will be sent asynchronously later via `TrySendReply`. |
| `RpcErrInvalid` | `int` | RPC status code indicating invalid arguments or malformed request. |
| `RpcErrNotFound` | `int` | RPC status code indicating target object or service was not found. |
| `RpcErrDenied` | `int` | RPC status code indicating permission or capability denial. |
| `RpcErrExists` | `int` | RPC status code indicating an object with the requested name already exists. |
| `RpcErrNoSpace` | `int` | RPC status code indicating out of memory, table slots, or disk blocks. |
| `RpcErrPeerClosed` | `int` | RPC status code indicating the peer service endpoint closed or crashed. |
| `RpcErrIo` | `int` | RPC status code indicating an underlying hardware or DMA I/O error. |
| `RpcErrTooLarge` | `int` | RPC status code indicating a payload exceeds the single-VMO whole-file limit and requires streaming range I/O. |
| `RpcErrUnsupportedFormat` | `int` | RPC status code indicating an unrecognized or unsupported volume or file format. |
| `RpcErrDnsNotFound` | `int` | RPC status code indicating a DNS query returned NXDOMAIN or no matching address records. |
| `RpcErrTlsUntrustedCert` | `int` | RPC status code indicating TLS certificate signature or trust anchor verification failed. |
| `RpcErrTlsHostnameMismatch` | `int` | RPC status code indicating TLS certificate SAN hostname verification failed. |
| `RpcErrTlsHandshakeFailed` | `int` | RPC status code indicating a TLS 1.3 protocol handshake or AEAD record verification failure. |
| `RpcErrTlsCertExpired` | `int` | RPC status code indicating an X.509 certificate notBefore/notAfter validity window check failed against UTC wall-clock time. |
| `RpcErrTlsDowngrade` | `int` | RPC status code indicating an HTTPS redirect attempted an insecure downgrade to plaintext HTTP. |
| `RpcErrTooManyRedirects` | `int` | RPC status code indicating an HTTP redirect chain exceeded the bounded hop limit. |
| `RpcErrBusy` | `int` | RPC status code indicating a non-reentrant Supervisor operation is currently in progress. |
| `RpcErrNoEntropy` | `int` | RPC status code indicating required hardware entropy is unavailable for key generation or TLS. |
| `RpcErrKeyPersistFailed` | `int` | RPC status code indicating local credential generation or persistence failed. |
| `DirOpConnect` | `uint` | Directory opcode requesting brokered peer-to-peer connection to a registered service tag. |
| `DirOpListServices` | `uint` | Directory opcode enumerating registered service descriptors into a caller-transferred output VMO. |
| `DirOpServiceControl` | `uint` | Directory opcode requesting Supervisor to start (1), stop (2), or restart (3) a named service tag. |
| `DirOpSystemControl` | `uint` | Directory opcode requesting Supervisor to execute a Ring-0 system audit (1), reboot (2), or halt (3). |
| `DirOpPkgList` | `uint` | Directory opcode listing installed `.bpkg` packages into a caller-transferred output VMO. |
| `DirOpPkgRunApp` | `uint` | Directory opcode launching an installed foreground native `KindApp` package with an 8 KB stdio VMO. |
| `DirFlagRunAppDetached` | `uint` | `DirOpPkgRunApp` request flag launching a detached concurrent `KindApp` without blocking Supervisor or requiring a caller stdio VMO. |
| `SysCtrlAudit` | `ulong` | System control command executing a Ring-0 system audit. |
| `SysCtrlReboot` | `ulong` | System control command requesting system reboot. |
| `SysCtrlHalt` | `ulong` | System control command requesting system halt. |
| `SysCtrlQueryUtcClock` | `ulong` | Read-only system control command querying Supervisor's monotonic UTC wall clock anchor. |
| `DirOpOpenPkgRoot` | `uint` | Filtered SUP.DIR opcode opening a read-only subtree-locked FS.ROOT session rooted at the calling package directory `/pkgs/<id>/`. |
| `DirOpAcquirePciDevice` | `uint` | Filtered SUP.DIR opcode leasing an unclaimed PCIe DeviceCap matching the caller granted `pci.*` capability and class or vendor filter. |
| `DirOpAttachNetLink` | `uint` | Filtered SUP.DIR opcode attaching a 128 KB shared-memory L2 Ethernet packet-ring bridge on NET.EXE for an authorized `pci.network` package. |
| `DirOpQueryPciDeviceBars` | `uint` | Filtered SUP.DIR opcode returning all six BAR sizes, prefetchable mask, physical bases, and MSI-X metadata for a leased PCIe device. |
| `DirOpAcquireGopFramebuffer` | `uint` | Filtered SUP.DIR opcode leasing an attenuated RW+Map+Transfer handle to the UEFI GOP framebuffer for `pci.display` or privileged callers. |
| `CallerCapPrivileged` | `uint` | Bit 31 in `CtrlOpAcceptClient` arg0 indicating a trusted Supervisor or privileged Base OS caller. |
| `DirOpConnectAdminBlock` | `uint` | Privileged console directory opcode requesting an admin provisioning block session on BLK.NVME, BLK.AHCI, or BLK.USB. |
| `DirOpGetBootImageVmo` | `uint` | Privileged console directory opcode granting a read-only leaf VMO for the staged kernel EFI binary (arg0=0) or a Base SIP image tag. |
| `DirOpConsoleSerialIo` | `uint` | Privileged console directory opcode transmitting optional serial echo bytes and draining non-blocking UART RX bytes via Ring 0. |
| `CtrlFlagAdminProvision` | `uint` | Control request flag authorizing non-destructive raw disk inspection and ESP/BasaltFS provisioning on an accepted block session. |
| `CtrlFlagReadOnlyCompat` | `uint` | Control request flag enforcing read-only physical disk lockout during hardware compatibility mode. |
| `BootFlagHardwareCompat` | `byte` | BootFlags bit 5 indicating read-only hardware compatibility mode (profile=hwcheck). |
| `CtrlOpAcceptClient` | `uint` | Supervisor control opcode forwarding a linearly transferred client session endpoint and ring VMO to a service. |
| `CtrlOpAcceptBlockClient` | `uint` | Supervisor control opcode forwarding a linearly transferred BLK.USB client session endpoint and ring VMO to XHCI.EXE. |
| `CtrlOpAcceptNetClient` | `uint` | Supervisor control opcode forwarding a linearly transferred NET.USB packet bridge endpoint and 128 KB ring VMO to XHCI.EXE. |
| `CtrlOpShutdown` | `uint` | Supervisor control opcode instructing a service to unbind hardware resources and exit cleanly. |
| `BlkOpQueryGeometry` | `uint` | Block ring opcode querying namespace block count, block size, max pages, and serial word. |
| `BlkOpRegisterBuffer` | `uint` | Block ring opcode binding a client-transferred VMO grant into the hardware IOMMU SLPT. |
| `BlkOpUnregisterBuffer` | `uint` | Block ring opcode unbinding a previously registered DMA buffer slot and closing its handle. |
| `BlkOpReadBlocks` | `uint` | Block ring opcode performing zero-copy DMA read from LBAs into a registered VMO buffer. |
| `BlkOpWriteBlocks` | `uint` | Block ring opcode performing zero-copy DMA write from a registered VMO buffer to LBAs. |
| `BlkOpFlush` | `uint` | Block ring opcode issuing Flush when volatile write cache is enabled. |
| `BlkOpQueryDiskLayout` | `uint` | Admin provisioning block opcode returning total physical disk sectors, foreign partition count, visible BasaltFS sectors, and serial word. |
| `BlkOpReadDiskRaw` | `uint` | Admin provisioning block opcode reading raw physical disk sectors into a registered client DMA buffer. |
| `BlkOpWriteDiskProvision` | `uint` | Admin provisioning block opcode writing raw physical sectors strictly outside pre-existing foreign GPT partitions. |
| `BlkOpFlushDiskRaw` | `uint` | Admin provisioning block opcode flushing raw physical disk caches after provisioning writes. |
| `BlkOpRebindBasaltPartition` | `uint` | Admin provisioning block opcode rescanning the disk GPT to bind a newly created BasaltFS partition extent. |
| `BlkOpAuthorizeErase` | `uint` | Admin provisioning block opcode explicitly authorizing whole-disk erase when Arg0 matches EraseDiskConfirmMagic and Arg1 matches total sectors. |
| `EraseDiskConfirmMagic` | `ulong` | Guard magic required in Arg0 of BlkOpAuthorizeErase to unlock partition table writes on non-blank non-GPT disks. |
| `DiskLayoutUnreadable` | `uint` | Driver layout classification indicating a read failure or unsupported logical sector size. |
| `DiskLayoutBlank` | `uint` | Driver layout classification indicating both the first 1 MB and last 1 MB are entirely zero. |
| `DiskLayoutGpt` | `uint` | Driver layout classification indicating a valid protective MBR and verified GPT with safe trailing metadata. |
| `DiskLayoutMbr` | `uint` | Driver layout classification indicating an MBR partition table without a protective 0xEE entry. |
| `DiskLayoutGptBad` | `uint` | Driver layout classification indicating a damaged, unsupported, or unsafe GPT layout. |
| `DiskLayoutData` | `uint` | Driver layout classification indicating non-zero unpartitioned data or whole-disk filesystem contents. |
| `BlkOpInjectCrashForTest` | `uint` | Controlled fault-injection opcode triggering deterministic driver crash for supervised respawn verification. |
| `CrashInjectMagic` | `ulong` | Guard magic required in Arg0 of BlkOpInjectCrashForTest to authorize controlled crash injection. |
| `EspPartitionGuidLow` | `ulong` | Low 64 bits of the standard UEFI EFI System Partition GPT type GUID. |
| `EspPartitionGuidHigh` | `ulong` | High 64 bits of the standard UEFI EFI System Partition GPT type GUID. |
| `BasaltFsPartitionGuidLow` | `ulong` | Low 64 bits of the dedicated BasaltFS GPT partition type GUID. |
| `BasaltFsPartitionGuidHigh` | `ulong` | High 64 bits of the dedicated BasaltFS GPT partition type GUID. |
| `GptHeaderMagic` | `ulong` | Standard 8-byte UEFI GPT header signature ("EFI PART"). |
| `BasaltFsSuperblockMagic` | `ulong` | BasaltFS committed superblock magic identifying a dedicated Basalt volume on block 0 or block 1. |
| `RamDiskBytes` | `ulong` | Byte size of the persistent supervisor-owned RAM-disk fallback VMO (64 MB). |
| `RamDiskSerialMagic` | `ulong` | Default 8-byte ASCII serial identifier reported when NVME.EXE runs on the RAM-disk fallback ("BRAMDISK"). |
| `HeldVolumeSerialMagic` | `ulong` | 8-byte ASCII serial identifier reported by FS.EXE when an unrecognized physical BasaltFS volume was left untouched and temporary memory storage is active ("HELDDISK"). |
| `FsOpStatVolume` | `uint` | BasaltFS opcode querying volume block counts, live inode count, and committed superblock generation. |
| `FsOpMkdir` | `uint` | BasaltFS opcode creating a subdirectory under a parent directory inode. |
| `FsOpWriteFile` | `uint` | BasaltFS opcode creating or overwriting a file from a caller-transferred read-only VMO grant. |
| `FsOpReadFileRoVmo` | `uint` | BasaltFS opcode opening a file and returning a zero-copy attenuated read-only page-cache VMO grant. |
| `FsOpListDir` | `uint` | BasaltFS opcode listing typed 96-byte directory entry records into a caller-transferred output VMO grant. |
| `FsOpRemountFromDisk` | `uint` | BasaltFS opcode dropping cached page VMOs and remounting volume metadata from block storage. |
| `FsOpUnlink` | `uint` | BasaltFS opcode deleting a regular file under a parent directory inode and freeing its disk blocks. |
| `FsOpRmdir` | `uint` | BasaltFS opcode deleting an empty directory under a parent directory inode. |
| `FsOpRename` | `uint` | BasaltFS opcode atomically renaming or moving a file or directory inode to a new parent and name. |
| `FsOpFormatVolume` | `uint` | BasaltFS opcode formatting a fresh BasaltFS volume on the active block backend when authorized with FormatConfirmMagic. |
| `FsOpQueryBackend` | `uint` | BasaltFS opcode querying the active block backend service tag, capacity, used blocks, and hardware serial word. |
| `FormatConfirmMagic` | `ulong` | Confirmation guard magic required in Arg0 of FsOpFormatVolume ("FORMATOK"). |
| `FsOpOpenScopedSession` | `uint` | BasaltFS opcode minting a subtree-locked attenuated client session over transferred (serverEp, serverRingGrant). |
| `FsOpLookupPath` | `uint` | BasaltFS opcode resolving a relative or absolute UTF-8 path against a base directory inode inside FS.EXE. |
| `FsOpStatEntry` | `uint` | BasaltFS opcode querying inode kind, byte length, content hash, and parent inode identifier. |
| `FsOpListDirUtf8` | `uint` | BasaltFS opcode listing variable-length 8-byte-aligned UTF-8 directory entries with pagination cursor into an output VMO. |
| `FsOpOpenWriteStream` | `uint` | BasaltFS opcode opening a chunked multi-GB write stream under a parent directory for a leaf UTF-8 filename. |
| `FsOpWriteStreamChunk` | `uint` | BasaltFS opcode appending up to 4 MB of chunk bytes from a caller VMO grant to an active write stream. |
| `FsOpCommitWriteStream` | `uint` | BasaltFS opcode atomically committing a write stream to its directory entry and persisting A/B CoW metadata. |
| `FsOpReadRange` | `uint` | BasaltFS opcode reading up to 4 MB from an arbitrary byte offset of a regular file into a caller writable VMO grant. |
| `FsOpSyncVolume` | `uint` | BasaltFS opcode flushing any pending deferred-sync Copy-on-Write transaction atomically to disk. |
| `FsOpSetAllocGroupHint` | `uint` | Admin-only BasaltFS opcode setting the allocation group rover hint and returning the mounted allocation group count. |
| `FsOpQueryTimestamps` | `uint` | BasaltFS opcode querying 40-bit createdUtcSec and modifiedUtcSec timestamps for an inode inside the caller subtree. |
| `FsOpSetUtcClock` | `uint` | Admin-only BasaltFS opcode updating the resident FS.EXE UTC wall clock anchor after an SNTP network sync. |
| `FsOpMountVolume` | `uint` | Admin-only FS.ROOT opcode mounting a secondary BasaltFS, read-only FAT32, or external KindFsDriver volume at `/volumes/<label>`. |
| `FsOpUnmountVolume` | `uint` | Admin-only FS.ROOT opcode flushing and unmounting a previously mounted volume at `/volumes/<label>`. |
| `FsOpListMounts` | `uint` | FS.ROOT opcode enumerating active mounted volumes under `/volumes/<label>` into a caller-transferred output VMO grant. |
| `FsOpAbortWriteStream` | `uint` | BasaltFS opcode aborting an uncommitted chunked write stream and reclaiming its deferred extents. |
| `FsFlagMountReadOnly` | `uint` | Request flag requesting a read-only mount on `FsOpMountVolume`. |
| `FsFlagMountRamVmo` | `uint` | Request flag indicating `FsOpMountVolume` carries a caller-transferred RAM block device VMO. |
| `MountFsKindAuto` | `uint` | Mount filesystem kind selector requesting automatic superblock/BPB probing. |
| `MountFsKindBasaltFs` | `uint` | Mount filesystem kind selector for a secondary `BasaltFS` volume. |
| `MountFsKindFat32` | `uint` | Mount filesystem kind selector for a read-only `FAT32` volume. |
| `MountFsKindExternal` | `uint` | Mount filesystem kind selector for an external Ring-3 `KindFsDriver` session endpoint. |
| `MountedInodeBit` | `uint` | Bit 30 set on synthetic inode identifiers routed to a secondary mounted volume slot under `/volumes/<label>`. |
| `MountRecordBytes` | `ulong` | Fixed byte stride of one mount descriptor record returned by `FsOpListMounts` (64 bytes). |
| `PlatformExtCtrlRingOffset` | `ulong` | Byte offset inside NET.EXE and FS.EXE control rings where Supervisor stages a 128-byte BasaltBootPlatformExt copy prior to launch. |
| `FsOpSimulatePowerLoss` | `uint` | Controlled admin-only fault-injection opcode simulating mid-commit power loss tearing and disk remount recovery. |
| `FsFlagRingPath` | `uint` | Request flag indicating Name0 holds the session-ring byte offset (&gt;= 0x840) and Name1 holds the UTF-8 path byte length. |
| `FsFlagNoSync` | `uint` | Request flag deferring immediate superblock flush so batched Copy-on-Write updates commit on FsOpSyncVolume or checkpoint. |
| `FsFlagCreateExclusive` | `uint` | Request flag rejecting file creation when an entry with the same name already exists in the parent directory. |
| `FsFlagReplaceExisting` | `uint` | Request flag permitting atomic regular-file replacement during FsOpRename when destination is an existing regular file. |
| `RingPathOffset` | `ulong` | Byte offset inside each 4 KB SPSC session ring VMO reserved for zero-extra-VMO UTF-8 path arguments (+0x840..+0xFFF). |
| `RingPathMaxBytes` | `uint` | Maximum byte length of a UTF-8 path stored inside the upper region of a 4 KB session ring VMO. |
| `MaxUtf8NameBytes` | `uint` | Maximum byte length of one validated UTF-8 filename component in BasaltFS. |
| `FsSessionRightRead` | `uint` | Scoped FS session right permitting read, lookup, stat, and directory listing inside the session subtree. |
| `FsSessionRightWrite` | `uint` | Scoped FS session right permitting file creation, mutation, rename, unlink, and mkdir inside the session subtree. |
| `FsSessionRightAdmin` | `uint` | Scoped FS session right permitting volume format, remount, protected system writes, and admin fault-injection gates. |
| `FsSessionRightsAll` | `uint` | Full root FS session rights bitmask (Read \| Write \| Admin). |

[EncodeMountedInode](#encodemountedinode) / [IsMountedInode](#ismountedinode) / [DecodeMountedSlot](#decodemountedslot) / [DecodeMountedLocalInode](#decodemountedlocalinode) / [ReadU64Le](#readu64le) / [WriteU64Le](#writeu64le) / [InitSessionRing](#initsessionring) / [SendRequestAndSignal](#sendrequestandsignal) / [CallSessionBlocking](#callsessionblocking) / [AwaitResponseBlocking](#awaitresponseblocking) / [TryPopResponse](#trypopresponse) / [TryPopRequest](#trypoprequest) / [PushResponseAndSignal](#pushresponseandsignal) / [SendHandleBlocking](#sendhandleblocking) / [TryRecvHandleNonBlocking](#tryrecvhandlenonblocking) / [RecvHandleBlocking](#recvhandleblocking) / [ComputeFnv1a64](#computefnv1a64) / [ComputeFnv1a64Continue](#computefnv1a64continue) / [WriteRingPathSlice](#writeringpathslice) / [WriteRingPathMemory](#writeringpathmemory) / [IsValidUtf8Name](#isvalidutf8name) / [WriteInlineName16](#writeinlinename16) / [MeasureInlineName16](#measureinlinename16)

### EncodeMountedInode

```csharp
public static uint EncodeMountedInode(int slot, uint localInode)
```

Encodes a zero-based mount slot index (`0..3`) and 24-bit local inode into a routed mounted inode identifier.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based mount table slot index (`0..3`). |
| `localInode` | Local inode identifier inside the mounted volume (`1..0xFFFFFF`). |

**Returns** Routed 32-bit inode identifier with [`SipServiceProtocol.MountedInodeBit`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-SipServiceProtocol) set.

### IsMountedInode

```csharp
public static bool IsMountedInode(uint inodeId)
```

Returns true when `inodeId` belongs to a secondary mounted volume under `/volumes/<label>`.

| Parameter | Description |
| --- | --- |
| `inodeId` | Candidate 32-bit inode identifier. |

**Returns** True when [`SipServiceProtocol.MountedInodeBit`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-SipServiceProtocol) is set.

### DecodeMountedSlot

```csharp
public static int DecodeMountedSlot(uint inodeId)
```

Extracts the zero-based mount slot index (`0..3`) from a routed mounted inode identifier, or -1 if invalid.

| Parameter | Description |
| --- | --- |
| `inodeId` | Routed 32-bit inode identifier. |

**Returns** Zero-based mount slot index (`0..3`), or -1 if not a valid mounted inode.

### DecodeMountedLocalInode

```csharp
public static uint DecodeMountedLocalInode(uint inodeId)
```

Extracts the 24-bit local inode identifier from a routed mounted inode identifier.

| Parameter | Description |
| --- | --- |
| `inodeId` | Routed 32-bit inode identifier. |

**Returns** Local 24-bit inode identifier.

### ReadU64Le

```csharp
public static ulong ReadU64Le(byte[] buf, int off)
```

Reads a little-endian 64-bit unsigned integer from `buf` at `off`.

| Parameter | Description |
| --- | --- |
| `buf` | Source byte array. |
| `off` | Zero-based starting byte offset. |

**Returns** Decoded 64-bit unsigned integer.

### WriteU64Le

```csharp
public static void WriteU64Le(byte[] buf, int off, ulong val)
```

Writes a little-endian 64-bit unsigned integer into `buf` at `off`.

| Parameter | Description |
| --- | --- |
| `buf` | Destination byte array. |
| `off` | Zero-based starting byte offset. |
| `val` | 64-bit unsigned integer to write. |

### InitSessionRing

```csharp
public static void InitSessionRing(ulong ringVaddr, uint serverEpoch)
```

Initializes a 4 KB SPSC session ring VMO header and clears its sequence cursors.

| Parameter | Description |
| --- | --- |
| `ringVaddr` | Mapped 4 KB virtual base address of the session ring VMO. |
| `serverEpoch` | Initial server epoch counter stored in the ring header. |

### SendRequestAndSignal

```csharp
public static int SendRequestAndSignal(
    ulong ep,
    ulong ringVaddr,
    uint opCode,
    uint flags,
    ulong reqId,
    ulong arg0,
    ulong arg1,
    ulong arg2,
    ulong arg3,
    ulong name0,
    ulong name1
)
```

Enqueues one request slot into `ringVaddr` and signals `ep` without waiting for the response.

| Parameter | Description |
| --- | --- |
| `ep` | Client channel endpoint handle. |
| `ringVaddr` | Mapped 4 KB session ring virtual base address. |
| `opCode` | Request operation identifier. |
| `flags` | Request flags bitmask. |
| `reqId` | Caller-assigned correlation identifier. |
| `arg0` | First 64-bit argument word. |
| `arg1` | Second 64-bit argument word. |
| `arg2` | Third 64-bit argument word. |
| `arg3` | Fourth 64-bit argument word. |
| `name0` | First 8-byte inline ASCII name chunk. |
| `name1` | Second 8-byte inline ASCII name chunk. |

**Returns** RpcOk when enqueued and signaled, or an explicit negative RPC error code.

### CallSessionBlocking

```csharp
public static int CallSessionBlocking(
    ulong ep,
    ulong ringVaddr,
    uint opCode,
    uint flags,
    ulong reqId,
    ulong arg0,
    ulong arg1,
    ulong arg2,
    ulong arg3,
    ulong name0,
    ulong name1,
    out ulong outRes0,
    out ulong outRes1,
    out ulong outRes2,
    out ulong outRes3
)
```

Enqueues one request slot into `ringVaddr`, signals `ep`, and awaits the matching response.

| Parameter | Description |
| --- | --- |
| `ep` | Client channel endpoint handle. |
| `ringVaddr` | Mapped 4 KB session ring virtual base address. |
| `opCode` | Request operation identifier. |
| `flags` | Request flags bitmask. |
| `reqId` | Caller-assigned correlation identifier. |
| `arg0` | First 64-bit argument word. |
| `arg1` | Second 64-bit argument word. |
| `arg2` | Third 64-bit argument word. |
| `arg3` | Fourth 64-bit argument word. |
| `name0` | First 8-byte inline ASCII name chunk. |
| `name1` | Second 8-byte inline ASCII name chunk. |
| `outRes0` | Receives response Res0 word. |
| `outRes1` | Receives response Res1 word. |
| `outRes2` | Receives response Res2 word. |
| `outRes3` | Receives response Res3 word. |

**Returns** Signed RPC status code, or RpcErrPeerClosed (-10) if the peer closed or faulted.

### AwaitResponseBlocking

```csharp
public static int AwaitResponseBlocking(
    ulong ep,
    ulong ringVaddr,
    ulong expectedReqId,
    out ulong outRes0,
    out ulong outRes1,
    out ulong outRes2,
    out ulong outRes3
)
```

Blocks on `ep` until the next response slot is published in `ringVaddr`.

| Parameter | Description |
| --- | --- |
| `ep` | Client channel endpoint handle. |
| `ringVaddr` | Mapped 4 KB session ring virtual base address. |
| `expectedReqId` | Expected response correlation identifier. |
| `outRes0` | Receives response Res0 word. |
| `outRes1` | Receives response Res1 word. |
| `outRes2` | Receives response Res2 word. |
| `outRes3` | Receives response Res3 word. |

**Returns** Signed RPC status code, or RpcErrPeerClosed (-10) if the peer closed before responding.

### TryPopResponse

```csharp
public static bool TryPopResponse(
    ulong ringVaddr,
    out int outStatus,
    out ulong outReqId,
    out ulong outRes0,
    out ulong outRes1,
    out ulong outRes2,
    out ulong outRes3
)
```

Attempts to dequeue one completed response slot from `ringVaddr` without blocking.

| Parameter | Description |
| --- | --- |
| `ringVaddr` | Mapped 4 KB session ring virtual base address. |
| `outStatus` | Receives the signed RPC status code. |
| `outReqId` | Receives the response correlation identifier. |
| `outRes0` | Receives Res0. |
| `outRes1` | Receives Res1. |
| `outRes2` | Receives Res2. |
| `outRes3` | Receives Res3. |

**Returns** True when a pending response was dequeued and RespReadSeq advanced.

### TryPopRequest

```csharp
public static bool TryPopRequest(
    ulong ringVaddr,
    out uint outOpCode,
    out uint outFlags,
    out ulong outReqId,
    out ulong outArg0,
    out ulong outArg1,
    out ulong outArg2,
    out ulong outArg3,
    out ulong outName0,
    out ulong outName1
)
```

Attempts to dequeue one unread request slot from `ringVaddr`.

| Parameter | Description |
| --- | --- |
| `ringVaddr` | Mapped 4 KB session ring virtual base address. |
| `outOpCode` | Receives the request opcode. |
| `outFlags` | Receives the request flags. |
| `outReqId` | Receives the request correlation identifier. |
| `outArg0` | Receives Arg0. |
| `outArg1` | Receives Arg1. |
| `outArg2` | Receives Arg2. |
| `outArg3` | Receives Arg3. |
| `outName0` | Receives inline ASCII Name0. |
| `outName1` | Receives inline ASCII Name1. |

**Returns** True when a pending request was dequeued and ReqReadSeq advanced.

### PushResponseAndSignal

```csharp
public static bool PushResponseAndSignal(
    ulong ep,
    ulong ringVaddr,
    int status,
    ulong reqId,
    ulong res0,
    ulong res1,
    ulong res2,
    ulong res3
)
```

Enqueues one response slot into `ringVaddr` and signals `ep`.

| Parameter | Description |
| --- | --- |
| `ep` | Server channel endpoint handle. |
| `ringVaddr` | Mapped 4 KB session ring virtual base address. |
| `status` | Signed RPC status code. |
| `reqId` | Correlation identifier copied from the request. |
| `res0` | Primary result word. |
| `res1` | Secondary result word. |
| `res2` | Third result word. |
| `res3` | Fourth result word. |

**Returns** True when the response was published cleanly.

### SendHandleBlocking

```csharp
public static bool SendHandleBlocking(ulong ep, ulong handle)
```

Linearly transfers one capability handle over `ep`, yielding while the inbox is full or busy.

| Parameter | Description |
| --- | --- |
| `ep` | Sender channel endpoint handle. |
| `handle` | Packed 64-bit capability handle to transfer linearly. |

**Returns** True when the linear transfer succeeded.

### TryRecvHandleNonBlocking

```csharp
public static bool TryRecvHandleNonBlocking(ulong ep, out ulong outHandle)
```

Receives one linearly transferred capability handle from `ep` without blocking an untrusted client channel indefinitely.

| Parameter | Description |
| --- | --- |
| `ep` | Receiver channel endpoint handle. |
| `outHandle` | Receives the non-zero transferred capability handle. |

**Returns** True when a handle was already queued in the endpoint inbox.

### RecvHandleBlocking

```csharp
public static bool RecvHandleBlocking(ulong ep, out ulong outHandle)
```

Receives one linearly transferred capability handle from `ep`, blocking via WaitSetWait if empty.

| Parameter | Description |
| --- | --- |
| `ep` | Receiver channel endpoint handle. |
| `outHandle` | Receives the non-zero transferred capability handle. |

**Returns** True when a handle was received before peer closure.

### ComputeFnv1a64

```csharp
public static ulong ComputeFnv1a64(ulong vaddr, ulong byteLen)
```

Computes a deterministic 64-bit FNV-1a digest over `byteLen` bytes starting at `vaddr`.

| Parameter | Description |
| --- | --- |
| `vaddr` | Mapped readable Ring-3 virtual base address. |
| `byteLen` | Exact number of bytes to hash. |

**Returns** 64-bit FNV-1a content hash.

### ComputeFnv1a64Continue

```csharp
public static ulong ComputeFnv1a64Continue(ulong seed, ulong vaddr, ulong byteLen)
```

Continues a streaming 64-bit FNV-1a digest from `seed` over `byteLen` bytes at `vaddr`.

| Parameter | Description |
| --- | --- |
| `seed` | Running 64-bit FNV-1a state. |
| `vaddr` | Mapped readable Ring-3 virtual base address. |
| `byteLen` | Exact number of bytes to fold into the digest. |

**Returns** Updated 64-bit FNV-1a content hash.

### WriteRingPathSlice

```csharp
public static bool WriteRingPathSlice(
    ulong ringVaddr,
    byte[] src,
    int off,
    int len
)
```

Copies a UTF-8 path slice into the upper path area of a 4 KB SPSC session ring VMO.

| Parameter | Description |
| --- | --- |
| `ringVaddr` | Mapped 4 KB client session ring virtual base address. |
| `src` | Source byte array containing UTF-8 path bytes. |
| `off` | Starting offset inside `src`. |
| `len` | Byte length to copy (1..1024). |

**Returns** True when the slice fit inside the ring path buffer and was written cleanly.

### WriteRingPathMemory

```csharp
public static bool WriteRingPathMemory(
    ulong ringVaddr,
    ulong srcVaddr,
    uint byteLen
)
```

Copies a UTF-8 path from mapped Ring-3 memory into the upper path area of a 4 KB SPSC session ring VMO.

| Parameter | Description |
| --- | --- |
| `ringVaddr` | Mapped 4 KB client session ring virtual base address. |
| `srcVaddr` | Readable Ring-3 source address. |
| `byteLen` | Byte length to copy (1..1024). |

**Returns** True when the bytes fit inside the ring path buffer and were copied cleanly.

### IsValidUtf8Name

```csharp
public static bool IsValidUtf8Name(ulong vaddr, uint byteLen)
```

Validates one BasaltFS UTF-8 filename component (1..255 bytes, no NUL, no '/', not '.' or '..', and strictly well-formed UTF-8).

| Parameter | Description |
| --- | --- |
| `vaddr` | Mapped readable virtual base address of the filename bytes. |
| `byteLen` | Exact byte length of the filename component. |

**Returns** True when the byte sequence is a legal BasaltFS component name.

### WriteInlineName16

```csharp
public static void WriteInlineName16(ulong dstVaddr, ulong name0, ulong name1)
```

Encodes two 8-byte ASCII name chunks into a 16-byte buffer at `dstVaddr`.

| Parameter | Description |
| --- | --- |
| `dstVaddr` | Writable Ring-3 destination address (at least 16 bytes). |
| `name0` | First 8-byte little-endian ASCII chunk. |
| `name1` | Second 8-byte little-endian ASCII chunk. |

### MeasureInlineName16

```csharp
public static uint MeasureInlineName16(ulong name0, ulong name1)
```

Computes the non-null ASCII length of a 16-byte inline name encoded in `name0` and `name1`.

| Parameter | Description |
| --- | --- |
| `name0` | First 8-byte little-endian ASCII chunk. |
| `name1` | Second 8-byte little-endian ASCII chunk. |

**Returns** Character count in the range 0..16.
