[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk.Abi](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi)

# `Basalt.Sip.Common.SipAbi`

**Declared access** `public`

Inlined compatibility facade exposing [`BasaltAbi`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltAbi) constants and syscalls to existing Ring-3 G# SIPs.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `NoDeadline` | `ulong` | Infinite wait timeout sentinel matching TicklessPolicy.NoDeadline. |
| `WaitAny` | `ulong` | WaitMode value waking as soon as any single handle signals. |
| `WaitAll` | `ulong` | WaitMode value waking only when every handle is simultaneously signaled. |
| `WaitPortBind` | `ulong` | WaitMode value binding or updating a watched handle on a Channel-backed Event Port. |
| `WaitPortUnbind` | `ulong` | WaitMode value unbinding a watched handle (or all handles when 0) from an Event Port. |
| `PortEventReadable` | `uint` | Event Port flag indicating a channel received a signal, handle transfer, or fault record. |
| `PortEventPeerClosed` | `uint` | Event Port flag indicating a watched channel peer closed or IRQ event disabled. |
| `PortEventIrq` | `uint` | Event Port flag indicating a watched IrqEvent fired. |
| `PortEventThreadExited` | `uint` | Event Port flag indicating a watched Thread exited or froze. |
| `PortEventHandleMoved` | `uint` | Event Port flag indicating a watched handle was linearly moved away. |
| `PortEventRevoked` | `uint` | Event Port flag indicating a watched handle was closed or revoked. |
| `PortRingHeaderBytes` | `ulong` | Byte offset inside an Event Port ring VMO where packet slot 0 begins. |
| `PortPacketStride` | `ulong` | Byte stride of one Event Port packet slot. |
| `ProtRead` | `ulong` | MapProt bitmask for read-only non-executable user mappings. |
| `ProtNone` | `ulong` | MapProt value selectively unmapping an existing VMO view. |
| `ProtReadWrite` | `ulong` | MapProt bitmask for read-write non-executable user mappings. |
| `ProtReadExec` | `ulong` | MapProt bitmask for read-execute non-writable user mappings. |
| `ProtReplace` | `ulong` | MapProt flag replacing protections in-place on an existing matching VMO mapping. |
| `RightsRead` | `ulong` | Capability right bit permitting read access. |
| `RightsWrite` | `ulong` | Capability right bit permitting write access. |
| `RightsExecute` | `ulong` | Capability right bit permitting execute access. |
| `RightsMap` | `ulong` | Capability right bit permitting virtual mapping. |
| `RightsGrant` | `ulong` | Capability right bit permitting attenuated grant derivation. |
| `RightsTransfer` | `ulong` | Capability right bit permitting linear IPC handle transfer. |
| `RightsManage` | `ulong` | Capability right bit permitting authoritative revocation and administration. |
| `TaskFlagFreezeOnFault` | `ulong` | TaskFlags bit suspending a task on fault for inspection. |
| `TaskFlagPicoProcess` | `ulong` | TaskFlags bit creating a Stage 4 Pico-process container. |
| `TaskFlagBootstrapChannel` | `ulong` | TaskFlags bit atomically moving a bootstrap channel endpoint into slot 0 of the new child task. |
| `TaskFlagFaultTag` | `ulong` | TaskFlags bit binding a caller-supplied 64-bit launch correlation tag to child FaultRecords. |
| `TaskFlagResourceQuota` | `ulong` | TaskFlags bit applying inescapable hierarchical subtree frame, handle, and thread quotas encoded in Arg4 and Arg5. |
| `DmaNone` | `ulong` | DmaRights value selectively unbinding a single VMO IOVA mapping via Call 12. |
| `DmaRead` | `ulong` | DmaRights bitmask permitting hardware DMA reads from bound VMO pages. |
| `DmaWrite` | `ulong` | DmaRights bitmask permitting hardware DMA writes into bound VMO pages. |
| `DmaReadWrite` | `ulong` | DmaRights bitmask permitting bidirectional hardware DMA access to bound VMO pages. |
| `StatusHardwareError` | `long` | KernelStatus code returned when hardware IOMMU synchronous completion times out or fails. |
| `BootInfoMagic` | `ulong` | Magic signature identifying the read-only Basalt Boot Info v1 handoff VMO. |
| `ThreadExitMagic` | `ulong` | Explicit Call 8 sentinel terminating the calling thread cleanly. |
| `IrqVectorLegacyMsi` | `ulong` | Call 14 IrqBindEvent sentinel selecting kernel-mediated IOMMU-remapped PCI MSI instead of MSI-X on dual-capability devices. |

[Syscall6](#syscall6) / [FastRingSignal](#fastringsignal) / [FastChannelPoll](#fastchannelpoll) / [ReadU64](#readu64) / [WriteU64](#writeu64) / [ReadU32](#readu32) / [WriteU32](#writeu32) / [ReadU16](#readu16) / [WriteU16](#writeu16) / [ReadU8](#readu8) / [WriteU8](#writeu8) / [AtomicAddU64](#atomicaddu64) / [AtomicCmpXchgU32](#atomiccmpxchgu32) / [MemCopy](#memcopy) / [MemZero](#memzero) / [MemSet](#memset) / [FillU32](#fillu32) / [MemCompare](#memcompare) / [HeapReleaseRaw](#heapreleaseraw) / [HeapGetLiveBytes](#heapgetlivebytes) / [HeapGetSegmentCount](#heapgetsegmentcount) / [SpinPause](#spinpause) / [MemoryFence](#memoryfence) / [ReadTsc](#readtsc) / [TryCpuRandom64](#trycpurandom64) / [Aes128EncryptBlockHw](#aes128encryptblockhw) / [ZeroVectorRegs](#zerovectorregs) / [VmoCreate](#vmocreate) / [VmoMap](#vmomap) / [CapGrant](#capgrant) / [VmoGrant](#vmogrant) / [VmoUnmap](#vmounmap) / [VmoProtect](#vmoprotect) / [CapRevoke](#caprevoke) / [TaskCreate](#taskcreate) / [TaskCreateWithQuota](#taskcreatewithquota) / [TaskCreateWithBootstrap](#taskcreatewithbootstrap) / [TaskCreateWithBootstrapAndQuota](#taskcreatewithbootstrapandquota) / [PicoTrapRegister](#picotrapregister) / [ChannelCreate](#channelcreate) / [RingSignal](#ringsignal) / [HandleTransferSend](#handletransfersend) / [HandleTransferRecv](#handletransferrecv) / [ThreadSpawn](#threadspawn) / [ThreadYield](#threadyield) / [WaitSetWait](#waitsetwait) / [PortBind](#portbind) / [PortUnbind](#portunbind) / [IommuBindVmo](#iommubindvmo) / [IommuUnbindVmo](#iommuunbindvmo) / [MmioMapBar](#mmiomapbar) / [IrqBindEvent](#irqbindevent)

### Syscall6

```csharp
public static long Syscall6(
    ulong callId,
    ulong arg0,
    ulong arg1,
    ulong arg2,
    ulong arg3,
    ulong arg4,
    ulong arg5,
    out ulong out0,
    out ulong out1
)
```

Invokes a Ring-0 capability syscall through the sealed trampoline page.

| Parameter | Description |
| --- | --- |
| `callId` | Capability syscall identifier (0 to 14). |
| `arg0` | First syscall argument. |
| `arg1` | Second syscall argument. |
| `arg2` | Third syscall argument. |
| `arg3` | Fourth syscall argument. |
| `arg4` | Fifth syscall argument. |
| `arg5` | Sixth syscall argument. |
| `out0` | Receives primary output value. |
| `out1` | Receives secondary output value. |

**Returns** Signed KernelStatus code.

### FastRingSignal

```csharp
public static long FastRingSignal(ulong endpointHandle)
```

Invokes Call 5 RingSignal directly through the sealed trampoline.

| Parameter | Description |
| --- | --- |
| `endpointHandle` | Sender channel endpoint handle. |

**Returns** Signed KernelStatus code.

### FastChannelPoll

```csharp
public static long FastChannelPoll(ulong endpointHandle)
```

Invokes Call 9 non-blocking inline single-channel WaitSetWait directly through the sealed trampoline.

| Parameter | Description |
| --- | --- |
| `endpointHandle` | Channel endpoint handle to poll. |

**Returns** Signed KernelStatus code.

### ReadU64

```csharp
public static ulong ReadU64(ulong addr)
```

Performs a volatile 64-bit load from a mapped VMO virtual address.

| Parameter | Description |
| --- | --- |
| `addr` | 8-byte-aligned Ring-3 virtual address. |

**Returns** 64-bit value loaded from memory.

### WriteU64

```csharp
public static void WriteU64(ulong addr, ulong value)
```

Performs a volatile 64-bit store to a mapped VMO virtual address.

| Parameter | Description |
| --- | --- |
| `addr` | 8-byte-aligned Ring-3 virtual address. |
| `value` | 64-bit value to store. |

### ReadU32

```csharp
public static uint ReadU32(ulong addr)
```

Performs a volatile 32-bit load from a mapped VMO virtual address.

| Parameter | Description |
| --- | --- |
| `addr` | 4-byte-aligned Ring-3 virtual address. |

**Returns** 32-bit value loaded from memory.

### WriteU32

```csharp
public static void WriteU32(ulong addr, uint value)
```

Performs a volatile 32-bit store to a mapped VMO virtual address.

| Parameter | Description |
| --- | --- |
| `addr` | 4-byte-aligned Ring-3 virtual address. |
| `value` | 32-bit value to store. |

### ReadU16

```csharp
public static ushort ReadU16(ulong addr)
```

Performs a volatile 16-bit load from a mapped VMO virtual address.

| Parameter | Description |
| --- | --- |
| `addr` | 2-byte-aligned Ring-3 virtual address. |

**Returns** 16-bit value loaded from memory.

### WriteU16

```csharp
public static void WriteU16(ulong addr, ushort value)
```

Performs a volatile 16-bit store to a mapped VMO virtual address.

| Parameter | Description |
| --- | --- |
| `addr` | 2-byte-aligned Ring-3 virtual address. |
| `value` | 16-bit value to store. |

### ReadU8

```csharp
public static byte ReadU8(ulong addr)
```

Performs a volatile 8-bit load from a mapped VMO virtual address.

| Parameter | Description |
| --- | --- |
| `addr` | Ring-3 virtual address. |

**Returns** Byte loaded from memory.

### WriteU8

```csharp
public static void WriteU8(ulong addr, byte value)
```

Performs a volatile 8-bit store to a mapped VMO virtual address.

| Parameter | Description |
| --- | --- |
| `addr` | Ring-3 virtual address. |
| `value` | Byte value to store. |

### AtomicAddU64

```csharp
public static ulong AtomicAddU64(ulong addr, ulong delta)
```

Atomically adds a 64-bit integer at `addr` and returns the prior value.

| Parameter | Description |
| --- | --- |
| `addr` | 8-byte-aligned Ring-3 virtual address. |
| `delta` | Signed-compatible unsigned addend. |

**Returns** Previous 64-bit value before addition.

### AtomicCmpXchgU32

```csharp
public static uint AtomicCmpXchgU32(ulong addr, uint expected, uint desired)
```

Atomically compares and exchanges a 32-bit integer at `addr`.

| Parameter | Description |
| --- | --- |
| `addr` | 4-byte-aligned Ring-3 virtual address. |
| `expected` | Expected prior 32-bit value. |
| `desired` | Replacement 32-bit value. |

**Returns** Prior 32-bit value observed at `addr`.

### MemCopy

```csharp
public static void MemCopy(ulong dst, ulong src, ulong byteLen)
```

Copies `byteLen` bytes from `src` to `dst`.

| Parameter | Description |
| --- | --- |
| `dst` | Destination Ring-3 virtual address. |
| `src` | Source Ring-3 virtual address. |
| `byteLen` | Number of bytes to copy. |

### MemZero

```csharp
public static void MemZero(ulong dst, ulong byteLen)
```

Zeroes `byteLen` bytes starting at `dst`.

| Parameter | Description |
| --- | --- |
| `dst` | Destination Ring-3 virtual address. |
| `byteLen` | Number of bytes to zero. |

### MemSet

```csharp
public static void MemSet(ulong dst, byte value, ulong byteLen)
```

Fills `byteLen` bytes starting at `dst` with `value`.

| Parameter | Description |
| --- | --- |
| `dst` | Destination Ring-3 virtual address. |
| `value` | Byte value to write. |
| `byteLen` | Number of bytes to fill. |

### FillU32

```csharp
public static void FillU32(ulong dst, uint value, ulong count)
```

Fills `count` 32-bit pixels starting at `dst` with `value`.

| Parameter | Description |
| --- | --- |
| `dst` | 4-byte-aligned destination Ring-3 virtual address. |
| `value` | 32-bit pixel value to replicate. |
| `count` | Number of 32-bit words to fill. |

### MemCompare

```csharp
public static long MemCompare(ulong a, ulong b, ulong byteLen)
```

Compares `byteLen` bytes between `a` and `b`.

| Parameter | Description |
| --- | --- |
| `a` | First Ring-3 virtual address. |
| `b` | Second Ring-3 virtual address. |
| `byteLen` | Number of bytes to compare. |

**Returns** Zero when equal, negative when a is less than b, or positive when a is greater than b.

### HeapReleaseRaw

```csharp
public static void HeapReleaseRaw(ulong addr)
```

Recycles a heap allocation given its raw virtual address back to its segregated free list.

| Parameter | Description |
| --- | --- |
| `addr` | Raw object header address returned by the per-SIP heap. |

### HeapGetLiveBytes

```csharp
public static ulong HeapGetLiveBytes()
```

Returns the current live byte count allocated across the per-SIP local heap.

**Returns** Active live heap bytes.

### HeapGetSegmentCount

```csharp
public static ulong HeapGetSegmentCount()
```

Returns the number of 256 KB VMO segments mapped by the per-SIP local heap.

**Returns** Mapped 256 KB heap segment count.

### SpinPause

```csharp
public static void SpinPause()
```

Emits a CPU PAUSE or YIELD hint inside brief spin-wait loops.

### MemoryFence

```csharp
public static void MemoryFence()
```

Executes a full hardware memory fence ordering shared-ring loads and stores.

### ReadTsc

```csharp
public static ulong ReadTsc()
```

Reads the serialized 64-bit hardware Time Stamp Counter.

**Returns** Current 64-bit TSC tick count.

### TryCpuRandom64

```csharp
public static uint TryCpuRandom64(ulong allowFlags, out ulong value)
```

Attempts to sample one 64-bit hardware random word via CPU RNG gated by `allowFlags`.

| Parameter | Description |
| --- | --- |
| `allowFlags` | Entropy source flags published in BasaltBootPlatformExt. |
| `value` | Receives the sampled 64-bit hardware random word on success. |

**Returns** Non-zero when hardware entropy was produced, or 0 when unavailable.

### Aes128EncryptBlockHw

```csharp
public static uint Aes128EncryptBlockHw(
    ulong cpuFeatureFlags,
    ref byte rk0,
    ref byte in0,
    ref byte out0
)
```

Encrypts one 16-byte AES-128 block using read-only RX-branched hardware AES and zeroes vector registers.

| Parameter | Description |
| --- | --- |
| `cpuFeatureFlags` | Read-only CPU crypto feature flags from BasaltBootPlatformExt. |
| `rk0` | Reference to byte 0 of the 176-byte expanded AES-128 round-key buffer. |
| `in0` | Reference to byte 0 of the 16-byte input block. |
| `out0` | Reference to byte 0 of the 16-byte output block. |

**Returns** 1 when hardware AES encrypted the block, or 0 for software fallback.

### ZeroVectorRegs

```csharp
public static void ZeroVectorRegs(ulong cpuFeatureFlags)
```

Immediately zeroes volatile Ring-3 SIMD vector registers.

| Parameter | Description |
| --- | --- |
| `cpuFeatureFlags` | Read-only CPU crypto feature flags from BasaltBootPlatformExt. |

### VmoCreate

```csharp
public static long VmoCreate(ulong byteLength, out ulong vmoHandle)
```

Allocates a zero-filled Virtual Memory Object (Call 0).

| Parameter | Description |
| --- | --- |
| `byteLength` | Requested size in bytes rounded up to 4 KB pages. |
| `vmoHandle` | Receives the created 64-bit capability handle. |

**Returns** Signed KernelStatus code.

### VmoMap

```csharp
public static long VmoMap(
    ulong taskHandle,
    ulong vmoHandle,
    ulong vaddrHint,
    ulong offset,
    ulong length,
    ulong prot,
    out ulong mappedVaddr
)
```

Maps a Virtual Memory Object slice into a task address space (Call 1).

| Parameter | Description |
| --- | --- |
| `taskHandle` | Target task handle, or 0 for the calling task. |
| `vmoHandle` | Capability handle to the VMO. |
| `vaddrHint` | Target 4 KB-aligned Ring-3 virtual address. |
| `offset` | Page-aligned byte offset into the VMO. |
| `length` | Page-aligned byte length to map. |
| `prot` | Page protection mask enforcing W^X. |
| `mappedVaddr` | Receives the mapped virtual address. |

**Returns** Signed KernelStatus code.

### CapGrant

```csharp
public static long CapGrant(
    ulong sourceHandle,
    ulong restrictedRights,
    out ulong derivedHandle
)
```

Derives a monotonically attenuated VMO or exclusive revocable DeviceCap handle (Call 2).

| Parameter | Description |
| --- | --- |
| `sourceHandle` | Source VMO or root DeviceCap capability handle with Grant rights. |
| `restrictedRights` | Subset of source rights to encode in the derived handle. |
| `derivedHandle` | Receives the attenuated handle on success. |

**Returns** Signed KernelStatus code.

### VmoGrant

```csharp
public static long VmoGrant(
    ulong vmoHandle,
    ulong restrictedRights,
    out ulong derivedHandle
)
```

Derives a monotonically attenuated VMO capability handle (Call 2).

| Parameter | Description |
| --- | --- |
| `vmoHandle` | Source VMO capability handle with Grant rights. |
| `restrictedRights` | Subset of source rights to encode in the derived handle. |
| `derivedHandle` | Receives the attenuated VMO handle on success. |

**Returns** Signed KernelStatus code.

### VmoUnmap

```csharp
public static long VmoUnmap(
    ulong taskHandle,
    ulong vmoHandle,
    ulong vaddr,
    ulong offset,
    ulong length
)
```

Selectively unmaps an exact or subrange virtual mapping of a VMO (Call 1 with MapProt.None).

| Parameter | Description |
| --- | --- |
| `taskHandle` | Target task handle, or 0 for the calling task. |
| `vmoHandle` | Capability handle to the VMO. |
| `vaddr` | 4 KB-aligned Ring-3 virtual start address. |
| `offset` | 4 KB-aligned VMO byte offset. |
| `length` | 4 KB-aligned byte length to unmap. |

**Returns** Signed KernelStatus code.

### VmoProtect

```csharp
public static long VmoProtect(
    ulong taskHandle,
    ulong vmoHandle,
    ulong vaddr,
    ulong offset,
    ulong length,
    ulong prot
)
```

Updates W^X page protections in-place on an existing matching VMO mapping (Call 1 with MapProt.Replace).

| Parameter | Description |
| --- | --- |
| `taskHandle` | Target task handle, or 0 for the calling task. |
| `vmoHandle` | Capability handle to the VMO. |
| `vaddr` | 4 KB-aligned Ring-3 virtual start address. |
| `offset` | 4 KB-aligned VMO byte offset. |
| `length` | 4 KB-aligned byte length to reprotect. |
| `prot` | Target W^X protection mask. |

**Returns** Signed KernelStatus code.

### CapRevoke

```csharp
public static long CapRevoke(ulong handle, ulong flags)
```

Revokes derived VMO or DeviceCap leases or closes a capability handle (Call 3).

| Parameter | Description |
| --- | --- |
| `handle` | Capability handle to revoke or close. |
| `flags` | 0 to revoke derived grants or close channel/thread/task handles, 1 to close a VMO or root DeviceCap handle. |

**Returns** Signed KernelStatus code.

### TaskCreate

```csharp
public static long TaskCreate(
    ulong taskFlags,
    ulong faultEndpointHandle,
    out ulong taskHandle
)
```

Creates an isolated Ring-3 SIP or Pico-process task optionally bound to a supervisor fault channel (Call 10).

| Parameter | Description |
| --- | --- |
| `taskFlags` | TaskFlags bitmask. |
| `faultEndpointHandle` | Optional supervisor fault channel endpoint handle, or 0. |
| `taskHandle` | Receives the newly created Task capability handle. |

**Returns** Signed KernelStatus code.

### TaskCreateWithQuota

```csharp
public static long TaskCreateWithQuota(
    ulong taskFlags,
    ulong faultEndpointHandle,
    ulong maxFrames,
    ulong maxHandles,
    ulong maxThreads,
    out ulong taskHandle
)
```

Creates an isolated child task bound to a hierarchical subtree frame, handle, and thread quota (Call 10).

| Parameter | Description |
| --- | --- |
| `taskFlags` | TaskFlags bitmask combined with TaskFlagResourceQuota. |
| `faultEndpointHandle` | Optional validated supervisor fault channel endpoint handle, or 0. |
| `maxFrames` | Maximum 4 KB physical frames permitted across the child and all its descendants. |
| `maxHandles` | Maximum simultaneous live capability handles across the subtree. |
| `maxThreads` | Maximum simultaneous live threads across the subtree. |
| `taskHandle` | Receives the newly created Task capability handle. |

**Returns** Signed KernelStatus code.

### TaskCreateWithBootstrap

```csharp
public static long TaskCreateWithBootstrap(
    ulong taskFlags,
    ulong faultEndpointHandle,
    ulong bootstrapEndpointHandle,
    ulong faultTag,
    out ulong taskHandle,
    out ulong childBootstrapHandle
)
```

Creates an isolated child task with optional atomic bootstrap channel handoff and launch correlation tag (Call 10).

| Parameter | Description |
| --- | --- |
| `taskFlags` | TaskFlags bitmask. |
| `faultEndpointHandle` | Optional validated supervisor fault channel endpoint handle, or 0. |
| `bootstrapEndpointHandle` | Channel endpoint moved atomically into child slot 0 when BootstrapChannel is set. |
| `faultTag` | Non-zero 64-bit launch correlation tag when FaultTag is set. |
| `taskHandle` | Receives the parent packed Task capability handle. |
| `childBootstrapHandle` | Receives the child-local packed Channel handle at slot 0. |

**Returns** Signed KernelStatus code.

### TaskCreateWithBootstrapAndQuota

```csharp
public static long TaskCreateWithBootstrapAndQuota(
    ulong taskFlags,
    ulong faultEndpointHandle,
    ulong bootstrapEndpointHandle,
    ulong faultTag,
    ulong maxFrames,
    ulong maxHandles,
    ulong maxThreads,
    out ulong taskHandle,
    out ulong childBootstrapHandle
)
```

Creates an isolated child task combining atomic bootstrap channel handoff, fault correlation tag, and hierarchical subtree resource quotas (Call 10).

| Parameter | Description |
| --- | --- |
| `taskFlags` | TaskFlags bitmask. |
| `faultEndpointHandle` | Optional validated supervisor fault channel endpoint handle, or 0. |
| `bootstrapEndpointHandle` | Channel endpoint moved atomically into child slot 0. |
| `faultTag` | Non-zero 64-bit launch correlation tag. |
| `maxFrames` | Maximum 4 KB physical frames permitted across the child subtree. |
| `maxHandles` | Maximum simultaneous live capability handles across the child subtree. |
| `maxThreads` | Maximum simultaneous live threads across the child subtree. |
| `taskHandle` | Receives the parent packed Task capability handle. |
| `childBootstrapHandle` | Receives the child-local packed Channel handle at slot 0. |

**Returns** Signed KernelStatus code.

### PicoTrapRegister

```csharp
public static long PicoTrapRegister(ulong trapHandlerRip, ulong trapFrameVaddr)
```

Registers a per-thread Ring-3 Pico-process syscall trap handler and VMO trap-frame address (Call 11).

| Parameter | Description |
| --- | --- |
| `trapHandlerRip` | User-executable Ring-3 trap handler instruction pointer. |
| `trapFrameVaddr` | Single-page user-writable PicoTrapFrame virtual address. |

**Returns** Signed KernelStatus code.

### ChannelCreate

```csharp
public static long ChannelCreate(
    ulong ringVmoHandle,
    ulong capacityPow2,
    out ulong endpointA,
    out ulong endpointB
)
```

Creates a bidirectional zero-copy IPC channel bound to a ring VMO (Call 4).

| Parameter | Description |
| --- | --- |
| `ringVmoHandle` | VMO handle backing the shared memory ring. |
| `capacityPow2` | Power-of-two ring slot count. |
| `endpointA` | Receives endpoint A capability handle. |
| `endpointB` | Receives endpoint B capability handle. |

**Returns** Signed KernelStatus code.

### RingSignal

```csharp
public static long RingSignal(ulong endpointHandle)
```

Signals the peer endpoint of an IPC channel and wakes blocked waiters (Call 5).

| Parameter | Description |
| --- | --- |
| `endpointHandle` | Sender channel endpoint handle. |

**Returns** Signed KernelStatus code.

### HandleTransferSend

```csharp
public static long HandleTransferSend(
    ulong endpointHandle,
    ulong handleToMove,
    out ulong slotToken
)
```

Linearly moves a capability handle to the peer task over a channel (Call 6 send).

| Parameter | Description |
| --- | --- |
| `endpointHandle` | Sender channel endpoint handle. |
| `handleToMove` | Capability handle to transfer linearly. |
| `slotToken` | Receives the destination slot index. |

**Returns** Signed KernelStatus code.

### HandleTransferRecv

```csharp
public static long HandleTransferRecv(
    ulong endpointHandle,
    out ulong receivedHandle
)
```

Dequeues the oldest linearly transferred capability handle on an endpoint (Call 6 receive).

| Parameter | Description |
| --- | --- |
| `endpointHandle` | Receiver channel endpoint handle. |
| `receivedHandle` | Receives the packed 64-bit capability handle. |

**Returns** Signed KernelStatus code.

### ThreadSpawn

```csharp
public static long ThreadSpawn(
    ulong taskHandle,
    ulong entryRip,
    ulong stackRsp,
    ulong arg0,
    out ulong threadHandle
)
```

Spawns a preemptive Ring-3 thread in a target task (Call 7).

| Parameter | Description |
| --- | --- |
| `taskHandle` | Target task capability handle, or 0 for the calling task. |
| `entryRip` | User-executable entry instruction pointer. |
| `stackRsp` | Optional explicit stack pointer, or 0 for a kernel guard-paged 16 KB stack. |
| `arg0` | Initial argument delivered to the spawned thread. |
| `threadHandle` | Receives the created thread capability handle. |

**Returns** Signed KernelStatus code.

### ThreadYield

```csharp
public static long ThreadYield()
```

Yields the current processor voluntarily (Call 8).

**Returns** Signed KernelStatus code.

### WaitSetWait

```csharp
public static long WaitSetWait(
    ulong waitVmoHandle,
    ulong offsetOrInlineHandle,
    ulong count,
    ulong mode,
    ulong timeoutTscDelta,
    out ulong signaledIndex
)
```

Waits on an inline single handle, a VMO handle array, or a pure deadline timer (Call 9).

| Parameter | Description |
| --- | --- |
| `waitVmoHandle` | VMO handle containing handle array, or 0 for inline single-handle mode. |
| `offsetOrInlineHandle` | Byte offset in VMO, or the single handle when waitVmoHandle is 0. |
| `count` | Number of handles in the wait set (0 to 16). |
| `mode` | WaitAny (0) or WaitAll (1). |
| `timeoutTscDelta` | Relative TSC tick timeout, 0 for poll, or NoDeadline for infinite wait. |
| `signaledIndex` | Receives the zero-based satisfied handle index on Ok. |

**Returns** Signed KernelStatus code.

### PortBind

```csharp
public static long PortBind(
    ulong portEndpoint,
    ulong watchedHandle,
    ulong eventMask,
    ulong userKey
)
```

Binds or updates `watchedHandle` on a Channel-backed Event Port via Call 9.

| Parameter | Description |
| --- | --- |
| `portEndpoint` | Channel endpoint acting as the destination Event Port. |
| `watchedHandle` | Channel, IrqEvent, or Thread handle to observe. |
| `eventMask` | Requested event bitmask, or 0 for default kind events. |
| `userKey` | Caller-supplied 64-bit correlation key echoed in packets. |

**Returns** Signed KernelStatus code.

### PortUnbind

```csharp
public static long PortUnbind(ulong portEndpoint, ulong watchedHandle)
```

Unbinds `watchedHandle` (or all handles when 0) from an Event Port via Call 9.

| Parameter | Description |
| --- | --- |
| `portEndpoint` | Channel endpoint acting as the destination Event Port. |
| `watchedHandle` | Previously bound handle to unbind, or 0 to unbind all handles. |

**Returns** Signed KernelStatus code.

### IommuBindVmo

```csharp
public static long IommuBindVmo(
    ulong deviceCapHandle,
    ulong vmoHandle,
    ulong iova,
    ulong dmaRights
)
```

Maps a VMO into a PCIe device hardware IOMMU Second-Level Page Table at `iova` (Call 12).

| Parameter | Description |
| --- | --- |
| `deviceCapHandle` | Exclusive DeviceCap capability handle with Map rights. |
| `vmoHandle` | VMO capability handle with Map and matching Read/Write rights. |
| `iova` | 4 KB-aligned non-zero target I/O virtual address. |
| `dmaRights` | Hardware DMA read/write permission mask. |

**Returns** Signed KernelStatus code.

### IommuUnbindVmo

```csharp
public static long IommuUnbindVmo(
    ulong deviceCapHandle,
    ulong vmoHandle,
    ulong iova
)
```

Selectively unbinds one active VMO-to-IOVA DMA mapping while preserving other device bindings (Call 12 with DmaNone).

| Parameter | Description |
| --- | --- |
| `deviceCapHandle` | Exclusive DeviceCap capability handle with Map rights. |
| `vmoHandle` | VMO capability handle bound at `iova`. |
| `iova` | 4 KB-aligned I/O virtual base address to unbind. |

**Returns** Signed KernelStatus code.

### MmioMapBar

```csharp
public static long MmioMapBar(
    ulong deviceCapHandle,
    ulong barIndex,
    ulong targetVaddr,
    out ulong mappedVaddr
)
```

Maps non-MSI-X pages of PCIe `barIndex` into the calling task as uncacheable RW+NX (Call 13).

| Parameter | Description |
| --- | --- |
| `deviceCapHandle` | Exclusive DeviceCap capability handle with Map rights. |
| `barIndex` | PCI BAR index (0 to 5). |
| `targetVaddr` | 4 KB-aligned Ring-3 virtual destination base address. |
| `mappedVaddr` | Receives the mapped Ring-3 virtual base address. |

**Returns** Signed KernelStatus code.

### IrqBindEvent

```csharp
public static long IrqBindEvent(
    ulong deviceCapHandle,
    ulong vectorIndex,
    out ulong irqEventHandle
)
```

Allocates an IOMMU IRTE slot, programs the kernel-mediated MSI-X table entry, and returns an IrqEvent handle (Call 14).

| Parameter | Description |
| --- | --- |
| `deviceCapHandle` | Exclusive DeviceCap capability handle with Manage rights. |
| `vectorIndex` | Zero-based PCIe MSI-X vector index. |
| `irqEventHandle` | Receives the packed 64-bit IrqEvent capability handle. |

**Returns** Signed KernelStatus code.
