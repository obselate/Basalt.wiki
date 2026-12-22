[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Fs](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Fs)

# `Basalt.Sip.Fs.FsProgram`

**Declared access** `public`

Ring-3 G# BasaltFS v2 filesystem service multiplexing dynamically scaled capability-scoped client sessions over an O(1) Event Port, zero-copy VMO rings, and BLK.\*.

## Public members

### Main

```csharp
public static void Main(ulong childBootEp, ulong reserved)
```

Primary SIP entry point invoked by SipStart with the Supervisor bootstrap control channel in slot 0.

| Parameter | Description |
| --- | --- |
| `childBootEp` | Packed Supervisor control channel endpoint handle. |
| `reserved` | Unused secondary entry argument. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `ClientRingBase` | `ulong` | Virtual base address for mapped client 4 KB filesystem session rings (up to 256 slots = 1 MB). |
| `CtrlRingBase` | `ulong` | Virtual base address for the 4 KB Supervisor control session ring. |
| `DirRingBase` | `ulong` | Virtual base address for the 4 KB Supervisor capability directory ring. |
| `InitialClients` | `int` | Initial client session table capacity allocated on SipHeap. |
| `KeyCategoryMask` | `ulong` | High-order bitmask isolating Event Port correlation key categories. |
| `KeyClientBase` | `ulong` | High-order Event Port correlation key prefix identifying client slots. |
| `KeyCtrl` | `ulong` | Event Port correlation key identifying the Supervisor control endpoint. |
| `MaxScaledClients` | `int` | Maximum scaled concurrent filesystem client sessions. |
| `PortCapacity` | `ulong` | Power-of-two packet capacity of the Event Port ring VMO. |
| `PortRingBytes` | `ulong` | Byte size of the Event Port ring VMO (256 packets). |
| `PortRingVaddr` | `ulong` | Virtual base address for the 8 KB Event Port ring VMO. |
| `_clientCap` | `int` | Current dynamically scaled client session table capacity. |
| `_portEp` | `ulong` | Consumer-side Event Port endpoint handle. |
| `_portWakeEp` | `ulong` | Peer-side Event Port endpoint handle kept alive for port lifetime. |

[AcceptClient](#acceptclient) / [CleanupBootstrap](#cleanupbootstrap) / [CloseClient](#closeclient) / [DispatchFsOp](#dispatchfsop) / [GrowU32Array](#growu32array) / [GrowU64Array](#growu64array) / [InstallAcceptedClient](#installacceptedclient) / [IsClientClosed](#isclientclosed) / [IsInodeAddressedOp](#isinodeaddressedop) / [ReapClosedClients](#reapclosedclients)

### AcceptClient

```csharp
private static int AcceptClient(
    ulong ctrlEp,
    uint scopedRoot,
    uint sessionRights,
    ref ulong[] clientEp,
    ref ulong[] clientRingVmo,
    ref uint[] clientRootInode,
    ref uint[] clientRights
)
```

Receives a linearly transferred client FS session endpoint and ring VMO grant from Supervisor and installs it into a free slot.

| Parameter | Description |
| --- | --- |
| `ctrlEp` | Supervisor control channel endpoint handle. |
| `scopedRoot` | Locked subtree root directory inode for the new session. |
| `sessionRights` | Capability rights bitmask for the new session. |
| `clientEp` | Active client endpoint table. |
| `clientRingVmo` | Active client ring VMO grant table. |
| `clientRootInode` | Per-session locked subtree root inode table. |
| `clientRights` | Per-session capability rights table. |

**Returns** RpcOk on success, or negative RPC status.

### CleanupBootstrap

```csharp
private static void CleanupBootstrap(
    ulong failEp,
    ulong ctrlRingVmo,
    ulong dirEp,
    ulong dirRingVmo,
    ulong portRingVmo,
    ulong failCode
)
```

Releases bootstrap mappings and handles cleanly, optionally reporting a startup error code.

| Parameter | Description |
| --- | --- |
| `failEp` | Non-zero control endpoint to signal on startup failure, or 0 on orderly shutdown. |
| `ctrlRingVmo` | Derived control ring VMO handle. |
| `dirEp` | Supervisor directory channel endpoint handle. |
| `dirRingVmo` | Derived directory ring VMO handle. |
| `portRingVmo` | 8 KB Event Port ring VMO handle. |
| `failCode` | Failure code written to CtrlRingBase + 0x20 when &lt;paramref name="failEp"/&gt; is non-zero. |

### CloseClient

```csharp
private static void CloseClient(
    int slot,
    ulong[] clientEp,
    ulong[] clientRingVmo,
    uint[] clientRootInode,
    uint[] clientRights
)
```

Unmaps and closes one disconnected client session slot.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based client session slot index. |
| `clientEp` | Active client endpoint table. |
| `clientRingVmo` | Active client ring VMO grant table. |
| `clientRootInode` | Per-session locked subtree root table. |
| `clientRights` | Per-session rights bitmask table. |

### DispatchFsOp

```csharp
private static int DispatchFsOp(
    BasaltFsVolume volume,
    VolumeMountTable mounts,
    int slot,
    ref ulong[] clientEp,
    ref ulong[] clientRingVmo,
    ref uint[] clientRootInode,
    ref uint[] clientRights,
    ulong ringAddr,
    uint opCode,
    uint flags,
    ulong arg0,
    ulong arg1,
    ulong arg2,
    ulong name0,
    ulong name1,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Dispatches one BasaltFS v2 client RPC while strictly enforcing the caller session's subtree root inode, multi-volume routing, and capability rights mask.

| Parameter | Description |
| --- | --- |
| `volume` | Mounted root BasaltFS v2 volume manager. |
| `mounts` | Active multi-volume mount table for `/volumes/<label>`. |
| `slot` | Caller client session slot index (0..31). |
| `clientEp` | Active client endpoint handle table. |
| `clientRingVmo` | Active client ring VMO table. |
| `clientRootInode` | Per-session locked subtree root directory inode table. |
| `clientRights` | Per-session capability rights bitmask table. |
| `ringAddr` | Mapped 4 KB virtual base address of the caller's session ring. |
| `opCode` | Filesystem operation code. |
| `flags` | Request flags bitmask. |
| `arg0` | First request argument word. |
| `arg1` | Second request argument word. |
| `arg2` | Third request argument word. |
| `name0` | Inline chunk 0 or ring path byte offset. |
| `name1` | Inline chunk 1 or ring path byte length. |
| `outR0` | Receives response Res0. |
| `outR1` | Receives response Res1. |
| `outR2` | Receives response Res2. |
| `outR3` | Receives response Res3. |

**Returns** Signed RPC status code.

### GrowU32Array

```csharp
private static uint[] GrowU32Array(uint[] oldArr, int oldLen, int newLen)
```

Reallocates a `uint32[]` table on SipHeap from &lt;paramref name="oldLen"/&gt; to &lt;paramref name="newLen"/&gt; and releases the old buffer.

| Parameter | Description |
| --- | --- |
| `oldArr` | Existing source array. |
| `oldLen` | Element count to copy. |
| `newLen` | New capacity. |

**Returns** Newly allocated SipHeap array.

### GrowU64Array

```csharp
private static ulong[] GrowU64Array(ulong[] oldArr, int oldLen, int newLen)
```

Reallocates a `uint64[]` table on SipHeap from &lt;paramref name="oldLen"/&gt; to &lt;paramref name="newLen"/&gt; and releases the old buffer.

| Parameter | Description |
| --- | --- |
| `oldArr` | Existing source array. |
| `oldLen` | Element count to copy. |
| `newLen` | New capacity. |

**Returns** Newly allocated SipHeap array.

### InstallAcceptedClient

```csharp
private static int InstallAcceptedClient(
    ulong ep,
    ulong ringVmo,
    uint scopedRoot,
    uint sessionRights,
    ref ulong[] clientEp,
    ref ulong[] clientRingVmo,
    ref uint[] clientRootInode,
    ref uint[] clientRights
)
```

Maps an accepted client session ring VMO into an unused or dynamically grown session slot and binds it to the Event Port.

| Parameter | Description |
| --- | --- |
| `ep` | Client channel endpoint handle. |
| `ringVmo` | Client session ring VMO grant handle. |
| `scopedRoot` | Locked subtree root directory inode. |
| `sessionRights` | Capability rights bitmask. |
| `clientEp` | Active client endpoint table. |
| `clientRingVmo` | Active client ring VMO table. |
| `clientRootInode` | Per-session locked subtree root table. |
| `clientRights` | Per-session rights bitmask table. |

**Returns** RpcOk on success, or negative RPC status.

### IsClientClosed

```csharp
private static bool IsClientClosed(ulong ep)
```

Reports whether client channel &lt;paramref name="ep"/&gt; has observed PeerClosed, draining any stale doorbell signal first.

| Parameter | Description |
| --- | --- |
| `ep` | Active server-side client channel endpoint handle. |

**Returns** True when the peer endpoint is closed and no transferred handle remains queued.

### IsInodeAddressedOp

```csharp
private static bool IsInodeAddressedOp(uint opCode)
```

Reports whether &lt;paramref name="opCode"/&gt; addresses a directory or file inode in Arg0.

| Parameter | Description |
| --- | --- |
| `opCode` | Filesystem RPC opcode. |

**Returns** True when Arg0 carries a target inode number rather than a volume control parameter.

### ReapClosedClients

```csharp
private static void ReapClosedClients(
    BasaltFsVolume volume,
    VolumeMountTable mounts,
    int callerSlot,
    ulong[] clientEp,
    ulong[] clientRingVmo,
    uint[] clientRootInode,
    uint[] clientRights
)
```

Reaps every other client session whose peer endpoint is already closed so unmount busy checks never observe stale slots.

| Parameter | Description |
| --- | --- |
| `volume` | Primary BasaltFS v2 volume instance. |
| `mounts` | Mounted secondary volume table. |
| `callerSlot` | Active client slot currently dispatching FsOpUnmountVolume. |
| `clientEp` | Active client endpoint table. |
| `clientRingVmo` | Active client session ring VMO table. |
| `clientRootInode` | Per-client subtree root inode table. |
| `clientRights` | Per-client scoped rights table. |
