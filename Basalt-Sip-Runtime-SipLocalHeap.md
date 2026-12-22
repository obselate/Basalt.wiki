[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sip.Runtime](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Runtime)

# `Basalt.Sip.Runtime.SipLocalHeap`

**Declared access** `internal`

VMO-backed per-SIP arena and segregated free-list allocator with zero background GC threads and O(1) task-restart reclamation.

## Internal members

[MemoryFence](#memoryfence) / [MemZero](#memzero) / [MemCopy](#memcopy) / [Initialize](#initialize) / [AllocZeroed](#alloczeroed) / [Release](#release) / [GetLiveBytes](#getlivebytes) / [GetSegmentCount](#getsegmentcount)

### MemoryFence

```csharp
internal static void MemoryFence()
```

Direct P/Invoke to memory fence in sip_abi.S.

### MemZero

```csharp
internal static void MemZero(void* dst, ulong byteLen)
```

Direct P/Invoke to fast REP STOSB memory zeroing in sip_abi.S.

| Parameter | Description |
| --- | --- |
| `dst` | Destination virtual address. |
| `byteLen` | Number of bytes to zero. |

### MemCopy

```csharp
internal static void MemCopy(void* dst, void* src, ulong byteLen)
```

Direct P/Invoke to fast REP MOVSB memory copy in sip_abi.S.

| Parameter | Description |
| --- | --- |
| `dst` | Destination virtual address. |
| `src` | Source virtual address. |
| `byteLen` | Number of bytes to copy. |

### Initialize

```csharp
internal static void Initialize()
```

Initializes heap cursors cleanly without eagerly mapping any VMO segments.

### AllocZeroed

```csharp
internal static byte* AllocZeroed(ulong payloadBytes)
```

Allocates a zero-initialized, 8-byte-aligned heap block of at least `payloadBytes` bytes.

| Parameter | Description |
| --- | --- |
| `payloadBytes` | Requested payload length in bytes. |

**Returns** Pointer to zero-initialized payload storage, or null on out-of-memory.

### Release

```csharp
internal static void Release(void* ptr)
```

Releases a previously allocated heap block back to its segregated free list or unmaps its dedicated large VMO.

| Parameter | Description |
| --- | --- |
| `ptr` | Payload pointer returned by [`SipLocalHeap.AllocZeroed`](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Runtime-SipLocalHeap#alloczeroed) (or a frozen static pointer, which is ignored safely). |

### GetLiveBytes

```csharp
internal static ulong GetLiveBytes()
```

Returns the current count of live allocated bytes across the per-SIP heap.

**Returns** Current live bytes.

### GetSegmentCount

```csharp
internal static ulong GetSegmentCount()
```

Returns the number of 256 KB VMO segments currently mapped by the per-SIP heap.

**Returns** Mapped segment count.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `LiveMagic` | `uint` | Magic tag marking an active heap allocation. |
| `FreeMagic` | `uint` | Magic tag marking a recycled or freed heap block. |
| `SegregatedClassCount` | `int` | Number of segregated power-of-two size classes (32..65536 bytes). |
| `ClassLargeVmo` | `uint` | Size class code for large (&gt; 64 KB) dedicated-VMO blocks. |
| `MaxLargeFreeEntries` | `int` | Maximum number of coalesced free VA intervals stored in the 4 KB large-VMO metadata page. |
| `SegmentArenaBase` | `ulong` | Virtual base address reserved for 256 KB per-SIP heap VMO segments. |
| `SegmentBytes` | `ulong` | Byte size of each lazily mapped heap VMO segment (256 KB = 64 pages). |
| `MaxSegments` | `ulong` | Maximum number of lazily mapped 256 KB segments per SIP matching the 16 GB arena (0x40_0000_0000..0x44_0000_0000). |
| `LargeMetaBase` | `ulong` | Virtual base address reserved for the 4 KB large-VMO free-interval metadata page. |
| `LargeArenaBase` | `ulong` | Virtual base address reserved for large (&gt; 64 KB) dedicated-VMO heap blocks. |
| `LargeArenaLimit` | `ulong` | Exclusive upper virtual address bound of the large dedicated-VMO heap arena (16 GB). |
| `Page4K` | `ulong` | Standard 4 KB page size. |
| `_heapLock` | `uint` | CAS spinlock word serializing multi-thread SIP heap allocations and releases. |
| `_segmentCount` | `ulong` | Number of 256 KB heap VMO segments mapped so far. |
| `_bumpCursor` | `ulong` | Current bump cursor inside the active 256 KB segment. |
| `_bumpLimit` | `ulong` | Exclusive end address of the active 256 KB segment. |
| `_largeCursor` | `ulong` | Next virtual address for large (&gt; 64 KB) dedicated VMO mappings. |
| `_largeFreeTable` | `ulong` | Mapped virtual base address of the 4 KB large-VMO free-interval table, or 0 until initialized. |
| `_largeFreeCount` | `int` | Number of active sorted entries inside [`SipLocalHeap._largeFreeTable`](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Runtime-SipLocalHeap). |
| `_liveBytes` | `ulong` | Current live allocated bytes tracked across active heap blocks. |
| `_freeLists` | `FreeListHeads12` | Segregated free-list heads for power-of-two block sizes 32 through 65536 bytes. |

[Syscall6](#syscall6) / [AtomicCmpXchgU32](#atomiccmpxchgu32) / [SpinPause](#spinpause) / [AcquireLock](#acquirelock) / [ReleaseLock](#releaselock) / [SelectSizeClass](#selectsizeclass) / [AllocFromSizeClassLocked](#allocfromsizeclasslocked) / [EnsureLargeFreeTableLocked](#ensurelargefreetablelocked) / [ReserveLargeVaIntervalLocked](#reservelargevaintervallocked) / [ReleaseLargeVaIntervalLocked](#releaselargevaintervallocked) / [AllocLargeVmoLocked](#alloclargevmolocked) / [BumpAllocLocked](#bumpalloclocked) / [MapNextSegmentLocked](#mapnextsegmentlocked)

### Syscall6

```csharp
private static long Syscall6(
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

Direct P/Invoke to the Ring-3 6-argument capability syscall stub in sip_abi.S.

| Parameter | Description |
| --- | --- |
| `callId` | Capability syscall identifier (0..14). |
| `arg0` | First argument. |
| `arg1` | Second argument. |
| `arg2` | Third argument. |
| `arg3` | Fourth argument. |
| `arg4` | Fifth argument. |
| `arg5` | Sixth argument. |
| `out0` | Primary output value. |
| `out1` | Secondary output value. |

**Returns** Signed KernelStatus code.

### AtomicCmpXchgU32

```csharp
private static uint AtomicCmpXchgU32(uint* addr, uint expected, uint desired)
```

Direct P/Invoke to atomic 32-bit compare-exchange in sip_abi.S.

| Parameter | Description |
| --- | --- |
| `addr` | Target 32-bit word address. |
| `expected` | Expected prior value. |
| `desired` | Replacement value. |

**Returns** Prior value observed at `addr`.

### SpinPause

```csharp
private static void SpinPause()
```

Direct P/Invoke to pause instruction in sip_abi.S.

### AcquireLock

```csharp
private static void AcquireLock()
```

Acquires the per-SIP heap CAS spinlock.

### ReleaseLock

```csharp
private static void ReleaseLock()
```

Releases the per-SIP heap CAS spinlock with full memory ordering.

### SelectSizeClass

```csharp
private static uint SelectSizeClass(ulong totalBytes, out ulong classBytes)
```

Maps a requested total block size onto segregated size class 0..11 (32..65536 bytes).

| Parameter | Description |
| --- | --- |
| `totalBytes` | Total size including the 16-byte header. |
| `classBytes` | Receives the exact power-of-two class byte size. |

**Returns** Zero-based size class index (0..11).

### AllocFromSizeClassLocked

```csharp
private static byte* AllocFromSizeClassLocked(uint sizeClass, ulong classBytes)
```

Allocates a zeroed block from segregated size class `sizeClass` while holding [`SipLocalHeap._heapLock`](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Runtime-SipLocalHeap).

| Parameter | Description |
| --- | --- |
| `sizeClass` | Size class index (0..11). |
| `classBytes` | Exact byte size of the class including 16-byte header. |

**Returns** Zeroed payload pointer, or null on OOM.

### EnsureLargeFreeTableLocked

```csharp
private static bool EnsureLargeFreeTableLocked()
```

Maps the 4 KB large-VMO free-interval metadata page lazily while holding [`SipLocalHeap._heapLock`](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Runtime-SipLocalHeap).

**Returns** True when [`SipLocalHeap._largeFreeTable`](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Runtime-SipLocalHeap) is mapped and ready.

### ReserveLargeVaIntervalLocked

```csharp
private static ulong ReserveLargeVaIntervalLocked(ulong vmoBytes)
```

Reserves a page-aligned virtual address window from the coalesced free-interval table or tail cursor.

| Parameter | Description |
| --- | --- |
| `vmoBytes` | Page-aligned byte length required. |

**Returns** Reserved virtual base address, or 0 when the 16 GB arena is exhausted.

### ReleaseLargeVaIntervalLocked

```csharp
private static void ReleaseLargeVaIntervalLocked(ulong baseVa, ulong length)
```

Returns an unmapped large-VMO virtual address range to the tail cursor or coalesced free-interval table.

| Parameter | Description |
| --- | --- |
| `baseVa` | Page-aligned starting virtual address. |
| `length` | Page-aligned byte length released. |

### AllocLargeVmoLocked

```csharp
private static byte* AllocLargeVmoLocked(ulong alignedPayload)
```

Allocates a large (&gt; 64 KB) zeroed block backed by a dedicated VMO while holding [`SipLocalHeap._heapLock`](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Runtime-SipLocalHeap).

| Parameter | Description |
| --- | --- |
| `alignedPayload` | 8-byte-aligned payload length. |

**Returns** Zeroed payload pointer, or null on OOM.

### BumpAllocLocked

```csharp
private static ulong BumpAllocLocked(ulong bytes)
```

Bump-allocates `bytes` from the active 256 KB VMO segment, mapping a fresh segment if needed.

| Parameter | Description |
| --- | --- |
| `bytes` | 8-byte-aligned byte count to carve. |

**Returns** Base virtual address of the carved zero-initialized block, or 0 on OOM.

### MapNextSegmentLocked

```csharp
private static bool MapNextSegmentLocked()
```

Allocates and maps one fresh zero-filled 256 KB VMO segment via Calls 0 and 1.

**Returns** True when the new segment was mapped and activated.
