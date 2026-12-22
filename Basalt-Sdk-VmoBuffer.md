[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.VmoBuffer`

**Declared access** `public`

Safe Ring-3 wrapper managing a Basalt Virtual Memory Object handle, optional virtual mapping window, and deterministic cleanup.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `Handle` | `ulong` | `get` | Gets the packed 64-bit VMO capability handle, or 0 after disposal. |
| `MappedAddress` | `ulong` | `get` | Gets the currently mapped Ring-3 virtual base address, or 0 when unmapped. |
| `ByteLength` | `ulong` | `get` | Gets the page-aligned byte capacity of this VMO. |
| `IsMapped` | `bool` | `get` | Gets a value indicating whether the VMO is currently mapped into the calling task. |

[Create](#create) / [CreateAndMap](#createandmap) / [FromHandle](#fromhandle) / [Map](#map) / [Protect](#protect) / [Unmap](#unmap) / [Grant](#grant) / [GrantReadOnly](#grantreadonly) / [GrantReadWrite](#grantreadwrite) / [Clear](#clear) / [Write](#write) / [WriteBytes](#writebytes) / [Read](#read) / [ReadBytes](#readbytes) / [ReadUInt32](#readuint32) / [WriteUInt32](#writeuint32) / [ReadUInt64](#readuint64) / [WriteUInt64](#writeuint64) / [Dispose](#dispose)

### Create

```csharp
public static BasaltStatus Create(ulong byteLength, out VmoBuffer buffer)
```

Allocates a new zero-filled VMO rounded up to 4 KB pages.

| Parameter | Description |
| --- | --- |
| `byteLength` | Requested byte length (must be non-zero). |
| `buffer` | Receives the created [`VmoBuffer`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-VmoBuffer) on success, or null on failure. |

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) returned by Call 0.

### CreateAndMap

```csharp
public static BasaltStatus CreateAndMap(
    ulong byteLength,
    ulong virtualAddressHint,
    MapProt prot,
    out VmoBuffer buffer
)
```

Allocates and immediately maps a new zero-filled VMO at `virtualAddressHint`.

| Parameter | Description |
| --- | --- |
| `byteLength` | Requested byte length rounded up to 4 KB pages. |
| `virtualAddressHint` | 4 KB-aligned target Ring-3 virtual base address. |
| `prot` | Initial W^X mapping protection flags. |
| `buffer` | Receives the created and mapped [`VmoBuffer`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-VmoBuffer) on success, or null on failure. |

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) code.

### FromHandle

```csharp
public static VmoBuffer FromHandle(
    ulong handle,
    ulong byteLength,
    bool ownsHandle
)
```

Wraps an externally received VMO capability handle.

| Parameter | Description |
| --- | --- |
| `handle` | Packed 64-bit VMO capability handle. |
| `byteLength` | Known byte length rounded up to 4 KB pages. |
| `ownsHandle` | True when [`VmoBuffer.Dispose`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-VmoBuffer#dispose) should revoke `handle`. |

**Returns** A new [`VmoBuffer`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-VmoBuffer) wrapping `handle`.

### Map

```csharp
public BasaltStatus Map(ulong virtualAddressHint, MapProt prot)
```

Maps the full VMO into the calling task at `virtualAddressHint` with `prot`.

| Parameter | Description |
| --- | --- |
| `virtualAddressHint` | 4 KB-aligned target virtual address. |
| `prot` | W^X mapping protection mask. |

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) returned by Call 1.

### Protect

```csharp
public BasaltStatus Protect(MapProt prot)
```

Updates W^X page protections in-place on the active mapping.

| Parameter | Description |
| --- | --- |
| `prot` | Replacement W^X protection flags. |

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) returned by Call 1.

### Unmap

```csharp
public BasaltStatus Unmap()
```

Unmaps the active virtual view while keeping the underlying VMO handle alive.

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) code.

### Grant

```csharp
public BasaltStatus Grant(CapRights rights, out ulong derivedHandle)
```

Derives a monotonically attenuated grant handle with `rights`.

| Parameter | Description |
| --- | --- |
| `rights` | Restricted capability rights bitmask. |
| `derivedHandle` | Receives the attenuated VMO handle on success. |

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) returned by Call 2.

### GrantReadOnly

```csharp
public BasaltStatus GrantReadOnly(out ulong derivedHandle)
```

Derives a transferable read-only mappable grant handle for zero-copy IPC sharing.

| Parameter | Description |
| --- | --- |
| `derivedHandle` | Receives the read-only attenuated grant handle. |

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) code.

### GrantReadWrite

```csharp
public BasaltStatus GrantReadWrite(out ulong derivedHandle)
```

Derives a transferable read-write mappable grant handle for IPC output buffers.

| Parameter | Description |
| --- | --- |
| `derivedHandle` | Receives the read-write attenuated grant handle. |

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) code.

### Clear

```csharp
public void Clear()
```

Zero-fills the entire mapped VMO region and issues a memory fence.

### Write

```csharp
public bool Write(ulong vmoOffset, ReadOnlySpan<byte> source)
```

Copies bytes from `source` into the mapped VMO starting at `vmoOffset`.

| Parameter | Description |
| --- | --- |
| `vmoOffset` | Destination byte offset inside this VMO. |
| `source` | Source read-only byte span. |

**Returns** True when the write fit within the mapped VMO bounds.

### WriteBytes

```csharp
public bool WriteBytes(
    ulong vmoOffset,
    byte[] source,
    int sourceOffset,
    int count
)
```

Copies a slice from `source` into the mapped VMO starting at `vmoOffset`.

| Parameter | Description |
| --- | --- |
| `vmoOffset` | Destination byte offset inside this VMO. |
| `source` | Source byte array. |
| `sourceOffset` | Starting index inside `source`. |
| `count` | Number of bytes to copy. |

**Returns** True when the write fit within both array and VMO bounds.

### Read

```csharp
public bool Read(ulong vmoOffset, Span<byte> destination)
```

Copies bytes from the mapped VMO starting at `vmoOffset` into `destination`.

| Parameter | Description |
| --- | --- |
| `vmoOffset` | Source byte offset inside this VMO. |
| `destination` | Target mutable byte span. |

**Returns** True when the read fit within the mapped VMO bounds.

### ReadBytes

```csharp
public bool ReadBytes(
    ulong vmoOffset,
    byte[] destination,
    int destOffset,
    int count
)
```

Copies bytes from the mapped VMO starting at `vmoOffset` into a slice of `destination`.

| Parameter | Description |
| --- | --- |
| `vmoOffset` | Source byte offset inside this VMO. |
| `destination` | Target byte array. |
| `destOffset` | Starting index inside `destination`. |
| `count` | Number of bytes to copy. |

**Returns** True when the read fit within both array and VMO bounds.

### ReadUInt32

```csharp
public uint ReadUInt32(ulong vmoOffset)
```

Reads a 32-bit unsigned integer at `vmoOffset`.

| Parameter | Description |
| --- | --- |
| `vmoOffset` | 4-byte-aligned offset inside this VMO. |

**Returns** Loaded 32-bit value, or 0 if out of range.

### WriteUInt32

```csharp
public void WriteUInt32(ulong vmoOffset, uint value)
```

Writes a 32-bit unsigned integer at `vmoOffset`.

| Parameter | Description |
| --- | --- |
| `vmoOffset` | 4-byte-aligned offset inside this VMO. |
| `value` | Value to write. |

### ReadUInt64

```csharp
public ulong ReadUInt64(ulong vmoOffset)
```

Reads a 64-bit unsigned integer at `vmoOffset`.

| Parameter | Description |
| --- | --- |
| `vmoOffset` | 8-byte-aligned offset inside this VMO. |

**Returns** Loaded 64-bit value, or 0 if out of range.

### WriteUInt64

```csharp
public void WriteUInt64(ulong vmoOffset, ulong value)
```

Writes a 64-bit unsigned integer at `vmoOffset`.

| Parameter | Description |
| --- | --- |
| `vmoOffset` | 8-byte-aligned offset inside this VMO. |
| `value` | Value to write. |

### Dispose

```csharp
public void Dispose()
```

Unmaps any active virtual view and revokes the owned VMO capability handle.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_handle` | `ulong` | Packed 64-bit VMO capability handle owned or borrowed by this buffer. |
| `_mappedAddress` | `ulong` | Mapped Ring-3 virtual base address, or 0 when unmapped. |
| `_byteLength` | `ulong` | Page-aligned byte length of the VMO. |
| `_ownsHandle` | `bool` | True when this instance owns [`VmoBuffer._handle`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-VmoBuffer) and must revoke it on disposal. |

### Constructor

```csharp
private VmoBuffer(ulong handle, ulong byteLength, bool ownsHandle)
```

Initializes a new wrapper around an existing VMO handle.

| Parameter | Description |
| --- | --- |
| `handle` | Packed 64-bit VMO capability handle. |
| `byteLength` | Page-aligned byte length of the VMO. |
| `ownsHandle` | True when disposing this wrapper should close the handle. |

### AlignUp4K

```csharp
private static ulong AlignUp4K(ulong size)
```

Rounds `size` up to the nearest 4 KB page boundary.

| Parameter | Description |
| --- | --- |
| `size` | Raw byte size. |

**Returns** Page-aligned byte size (at least 4096).
