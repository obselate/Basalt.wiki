[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.Driver.DmaPool`

**Declared access** `public`

Manages a dynamically growable, IOVA-recycling pool of owned [`DmaBuffer`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-DmaBuffer) arenas and external VMO DMA bindings.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `Count` | `int` | `get` | Gets the number of active owned DMA buffers managed by this pool. |
| `ExternalCount` | `int` | `get` | Gets the number of active external VMO DMA bindings tracked by this pool. |

| Field | Type | Description |
| --- | --- | --- |
| `DefaultIovaBase` | `ulong` | Default non-4GB-crossing IOVA arena starting address (256 MB mark). |
| `MaxIovaLimit` | `ulong` | Exclusive upper IOVA limit enforced by the pool allocator (1 TB). |

[Constructor](#constructor) / [Allocate](#allocate) / [Free](#free) / [BindExternal](#bindexternal) / [UnbindExternal](#unbindexternal) / [Dispose](#dispose)

### Constructor

```csharp
public DmaPool(PcieDevice device, ulong iovaBase)
```

Initializes a DMA arena pool bound to `device`.

| Parameter | Description |
| --- | --- |
| `device` | Acquired PCIe device. |
| `iovaBase` | Starting IOVA base (default 256 MB, non-4GB-crossing). |

### Allocate

```csharp
public BasaltStatus Allocate(
    ulong byteLength,
    DmaRights rights,
    out DmaBuffer buffer,
    ulong iovaAlignment
)
```

Allocates and binds a new DMA arena with automatic recycled or high-water IOVA placement.

| Parameter | Description |
| --- | --- |
| `byteLength` | Requested DMA arena byte length. |
| `rights` | Hardware IOMMU DMA access rights. |
| `buffer` | Receives the bound [`DmaBuffer`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-DmaBuffer) on success, or null. |
| `iovaAlignment` | Power-of-two IOVA alignment (&gt;= 4 KB, default 1 MB, raised to 2 MB for arenas &gt;= 2 MB). |

**Returns** Kernel status code (`BasaltStatus.Ok` on success).

### Free

```csharp
public bool Free(DmaBuffer buffer)
```

Unbinds and disposes a previously allocated [`DmaBuffer`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-DmaBuffer) and recycles its IOVA range.

| Parameter | Description |
| --- | --- |
| `buffer` | Buffer owned by this pool. |

**Returns** True when the buffer was found, disposed, and recycled.

### BindExternal

```csharp
public BasaltStatus BindExternal(
    ulong vmoHandle,
    ulong byteLength,
    DmaRights rights,
    out ulong iova,
    ulong iovaAlignment
)
```

Binds an externally owned VMO handle into the device IOMMU domain and tracks its IOVA for recycling.

| Parameter | Description |
| --- | --- |
| `vmoHandle` | Caller-owned VMO capability handle. |
| `byteLength` | Byte length of the VMO mapping. |
| `rights` | Hardware IOMMU DMA rights. |
| `iova` | Receives the assigned non-overlapping IOVA. |
| `iovaAlignment` | Power-of-two IOVA alignment (&gt;= 4 KB, default 64 KB). |

**Returns** Kernel status code (`BasaltStatus.Ok` on success).

### UnbindExternal

```csharp
public bool UnbindExternal(ulong vmoHandle, ulong iova)
```

Unbinds a previously registered external VMO binding and recycles its IOVA range.

| Parameter | Description |
| --- | --- |
| `vmoHandle` | External VMO handle passed to [`DmaPool.BindExternal`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-DmaPool#bindexternal). |
| `iova` | Assigned IOVA returned by [`DmaPool.BindExternal`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-DmaPool#bindexternal). |

**Returns** True when the external binding was found, unbound, and recycled.

### Dispose

```csharp
public void Dispose()
```

Synchronously unbinds all external VMO bindings and disposes all owned DMA arenas managed by this pool.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `InitialCapacity` | `int` | Initial capacity of dynamically growable buffer, external-binding, and free-interval tables. |
| `_device` | `PcieDevice` | Target PCIe device owning the IOMMU domain. |
| `_iovaBase` | `ulong` | Starting IOVA base preserved for top-cursor clamping. |
| `_buffers` | `DmaBuffer[]` | Dynamically growable array of owned bound DMA buffers. |
| `_count` | `int` | Active count of buffers stored in [`DmaPool._buffers`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-DmaPool). |
| `_extVmos` | `ulong[]` | Externally owned VMO handles bound into the device IOMMU. |
| `_extIovas` | `ulong[]` | IOVA bases matching [`DmaPool._extVmos`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-DmaPool). |
| `_extLens` | `ulong[]` | Page-aligned byte lengths matching [`DmaPool._extVmos`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-DmaPool). |
| `_extCount` | `int` | Active count of externally bound VMO records. |
| `_freeIovaBases` | `ulong[]` | Sorted starting addresses of recycled IOVA intervals. |
| `_freeIovaSizes` | `ulong[]` | Byte lengths matching [`DmaPool._freeIovaBases`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-DmaPool). |
| `_freeIovaCount` | `int` | Active count of coalesced recycled IOVA intervals. |
| `_nextIova` | `ulong` | Next high-water IOVA allocation cursor. |

[BindExternalCore](#bindexternalcore) / [TryValidateAlignment](#tryvalidatealignment) / [TryAllocIova](#tryallociova) / [FreeIova](#freeiova) / [InsertFreeIovaAt](#insertfreeiovaat) / [RemoveFreeIovaAt](#removefreeiovaat)

### BindExternalCore

```csharp
private BasaltStatus BindExternalCore(
    ulong vmoHandle,
    ulong alignedLen,
    ulong align,
    DmaRights rights,
    out ulong iova
)
```

Allocates an IOVA and binds a validated external VMO handle into the device IOMMU domain.

| Parameter | Description |
| --- | --- |
| `vmoHandle` | Caller-owned VMO capability handle. |
| `alignedLen` | Page-aligned byte length. |
| `align` | Effective power-of-two IOVA alignment. |
| `rights` | Non-zero hardware IOMMU DMA rights. |
| `iova` | Receives the assigned non-overlapping IOVA. |

**Returns** Kernel status code (`BasaltStatus.Ok` on success).

### TryValidateAlignment

```csharp
private static bool TryValidateAlignment(
    ulong byteLength,
    ulong iovaAlignment,
    out ulong alignedLen,
    out ulong effectiveAlign
)
```

Validates byte length and power-of-two IOVA alignment with overflow checks.

| Parameter | Description |
| --- | --- |
| `byteLength` | Requested byte length. |
| `iovaAlignment` | Requested alignment boundary. |
| `alignedLen` | Receives page-rounded byte length. |
| `effectiveAlign` | Receives effective power-of-two alignment. |

**Returns** True when both values are valid and non-overflowing.

### TryAllocIova

```csharp
private bool TryAllocIova(ulong alignedLen, ulong align, out ulong iova)
```

Allocates a non-overlapping aligned IOVA range from the recycled free list or high-water cursor.

| Parameter | Description |
| --- | --- |
| `alignedLen` | Page-aligned byte length. |
| `align` | Power-of-two alignment boundary. |
| `iova` | Receives the assigned IOVA. |

**Returns** True when an IOVA range was assigned cleanly.

### FreeIova

```csharp
private void FreeIova(ulong baseIova, ulong size)
```

Returns a freed IOVA range to the sorted coalescing free list and shrinks [`DmaPool._nextIova`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-DmaPool) when adjacent.

| Parameter | Description |
| --- | --- |
| `baseIova` | Starting IOVA of the freed interval. |
| `size` | Length in bytes of the freed interval. |

### InsertFreeIovaAt

```csharp
private void InsertFreeIovaAt(int index, ulong baseIova, ulong size)
```

Inserts one recycled IOVA interval into the sorted arrays, growing capacity as needed.

| Parameter | Description |
| --- | --- |
| `index` | Insertion index. |
| `baseIova` | Interval starting address. |
| `size` | Interval length in bytes. |

### RemoveFreeIovaAt

```csharp
private void RemoveFreeIovaAt(int index)
```

Removes one recycled IOVA interval from the sorted arrays.

| Parameter | Description |
| --- | --- |
| `index` | Valid index in \[0, _freeIovaCount - 1\]. |
