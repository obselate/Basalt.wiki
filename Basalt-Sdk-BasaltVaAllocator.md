[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.BasaltVaAllocator`

**Declared access** `public`

Thread-safe coalescing Ring-3 virtual address allocator for SDK-managed VMO, ring, and BAR mappings.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `WindowBase` | `ulong` | Starting virtual address for SDK-managed Ring-3 mappings (disjoint from image, heap, and legacy manual windows). |
| `WindowLimit` | `ulong` | Exclusive upper virtual address bound of the SDK mapping window. |
| `DefaultAlignment` | `ulong` | Default alignment granularity for SDK virtual address allocations (64 KB). |

### Allocate

```csharp
public static ulong Allocate(ulong byteLength, ulong alignment)
```

Allocates a page-aligned virtual address region of at least `byteLength` bytes.

| Parameter | Description |
| --- | --- |
| `byteLength` | Requested byte length (rounded up to 4 KB pages). |
| `alignment` | Power-of-two virtual address alignment (minimum 4 KB, default 64 KB). |

**Returns** Allocated virtual base address, or 0 if invalid or exhausted.

### Release

```csharp
public static void Release(ulong virtualBase, ulong byteLength)
```

Returns a previously unmapped virtual address region to the coalescing free-interval table.

| Parameter | Description |
| --- | --- |
| `virtualBase` | Base virtual address returned by [`BasaltVaAllocator.Allocate`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator#allocate). |
| `byteLength` | Original mapped byte length. |

### AlignUp

```csharp
public static ulong AlignUp(ulong value, ulong alignment)
```

Rounds `value` up to the nearest multiple of power-of-two `alignment` with overflow protection.

| Parameter | Description |
| --- | --- |
| `value` | Input unsigned value. |
| `alignment` | Power-of-two alignment boundary. |

**Returns** Aligned unsigned value, or 0 on overflow or invalid non-power-of-two alignment.

## Internal members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `CursorForHostTest` | `ulong` | `get` | Gets the current high-water allocation cursor (used by host unit tests). |

### ResetForHostTest

```csharp
internal static void ResetForHostTest()
```

Resets the allocator cursor, free-interval list, and enables lock bypass for isolated host CLR unit tests.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `InitialFreeCapacity` | `int` | Initial capacity of the dynamically growable sorted free-interval arrays. |
| `_lock` | `uint` | CAS spinlock word serializing concurrent Ring-3 allocations and releases. |
| `_bypassNativeLock` | `bool` | Host-CLR test flag bypassing P/Invoke CAS primitives when sip_abi is absent. |
| `_cursor` | `ulong` | Current monotonic high-water allocation cursor inside [`BasaltVaAllocator.WindowBase`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator)..[`BasaltVaAllocator.WindowLimit`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator). |
| `_freeBases` | `ulong[]` | Sorted starting addresses of freed virtual address intervals. |
| `_freeSizes` | `ulong[]` | Byte lengths matching each interval in [`BasaltVaAllocator._freeBases`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator). |
| `_freeCount` | `int` | Number of active coalesced free intervals. |

[AcquireLock](#acquirelock) / [AcquireLockNative](#acquirelocknative) / [ReleaseLock](#releaselock) / [ReleaseLockNative](#releaselocknative) / [InsertCoalesced](#insertcoalesced) / [InsertFreeAt](#insertfreeat) / [RemoveFreeAt](#removefreeat)

### AcquireLock

```csharp
private static void AcquireLock()
```

Acquires the Ring-3 CAS spinlock unless bypassed in host CLR unit tests.

### AcquireLockNative

```csharp
private static void AcquireLockNative()
```

Acquires the Ring-3 CAS spinlock via `sip_abi` atomic primitives.

### ReleaseLock

```csharp
private static void ReleaseLock()
```

Releases the Ring-3 CAS spinlock with memory fencing unless bypassed in host CLR unit tests.

### ReleaseLockNative

```csharp
private static void ReleaseLockNative()
```

Releases the Ring-3 CAS spinlock via `sip_abi` memory fencing.

### InsertCoalesced

```csharp
private static void InsertCoalesced(ulong baseAddr, ulong size)
```

Inserts a freed interval in sorted order, rejecting duplicates/overlaps, coalescing neighbors, and shrinking [`BasaltVaAllocator._cursor`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator) when possible.

| Parameter | Description |
| --- | --- |
| `baseAddr` | Interval starting virtual address. |
| `size` | Interval length in bytes. |

### InsertFreeAt

```csharp
private static void InsertFreeAt(int index, ulong baseAddr, ulong size)
```

Inserts a free interval entry at `index`, growing backing arrays if needed.

| Parameter | Description |
| --- | --- |
| `index` | Insertion index in \[0, _freeCount\]. |
| `baseAddr` | Interval starting address. |
| `size` | Interval byte length. |

### RemoveFreeAt

```csharp
private static void RemoveFreeAt(int index)
```

Removes the free interval at `index` while keeping the arrays sorted.

| Parameter | Description |
| --- | --- |
| `index` | Valid index in \[0, _freeCount - 1\]. |
