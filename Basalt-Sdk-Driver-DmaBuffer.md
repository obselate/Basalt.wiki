[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.Driver.DmaBuffer`

**Declared access** `public`

Owns a physically backed DMA VMO mapped in Ring 3 and bound into a PCIe device's hardware IOMMU domain with guaranteed synchronous unbind on teardown.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `Handle` | `ulong` | `get` | Gets the underlying VMO capability handle, or 0 when disposed. |
| `VirtualAddress` | `ulong` | `get` | Gets the mapped Ring-3 virtual base address, or 0 when disposed. |
| `Iova` | `ulong` | `get` | Gets the hardware IOMMU DMA address (IOVA), or 0 when disposed. |
| `Length` | `ulong` | `get` | Gets the byte length of this DMA arena. |

### AllocateAndBind

```csharp
public static BasaltStatus AllocateAndBind(
    PcieDevice device,
    ulong byteLength,
    ulong iova,
    DmaRights rights,
    out DmaBuffer buffer,
    ulong virtualBase
)
```

Allocates a page-aligned DMA VMO, maps it read-write in Ring 3, and binds it into `device` at `iova`.

| Parameter | Description |
| --- | --- |
| `device` | Acquired PCIe device. |
| `byteLength` | Byte length (4 KB aligned, supports 2 MB superpage IOMMU mappings). |
| `iova` | Page-aligned target IOVA inside the device's IOMMU domain. |
| `rights` | IOMMU DMA access rights (typically `DmaRights.ReadWrite`). |
| `buffer` | Receives the bound [`DmaBuffer`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-DmaBuffer) on success, or null. |
| `virtualBase` | Optional explicit virtual base (0 allocates automatically via [`BasaltVaAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator)). |

**Returns** Kernel status code (`BasaltStatus.Ok` on success).

### WriteBytes

```csharp
public void WriteBytes(ulong offset, ReadOnlySpan<byte> source)
```

Copies bytes from `source` into this DMA buffer at `offset` and issues a memory fence.

| Parameter | Description |
| --- | --- |
| `offset` | Byte offset inside this DMA buffer. |
| `source` | Source byte span. |

### ReadBytes

```csharp
public void ReadBytes(ulong offset, Span<byte> destination)
```

Issues a memory fence and copies bytes from this DMA buffer at `offset` into `destination`.

| Parameter | Description |
| --- | --- |
| `offset` | Byte offset inside this DMA buffer. |
| `destination` | Destination mutable byte span. |

### Dispose

```csharp
public void Dispose()
```

Synchronously unbinds the IOVA from the hardware IOMMU, unmaps the VMO, and closes its handle.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_device` | `PcieDevice` | Owning PCIe device wrapper providing the live `DeviceCap` handle. |
| `_vmo` | `VmoBuffer` | Mapped Ring-3 VMO buffer wrapper. |
| `_iova` | `ulong` | Bound hardware IOMMU IOVA base address. |
| `_ownsVa` | `bool` | True when disposing must release the mapped virtual address to [`BasaltVaAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator). |

### Constructor

```csharp
private DmaBuffer(PcieDevice device, VmoBuffer vmo, ulong iova, bool ownsVa)
```

Initializes an IOMMU-bound DMA buffer.

| Parameter | Description |
| --- | --- |
| `device` | Owning [`PcieDevice`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-PcieDevice). |
| `vmo` | Mapped VMO buffer. |
| `iova` | Bound IOMMU IOVA. |
| `ownsVa` | True when virtual address was allocated by [`BasaltVaAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator). |

### AllocateAndBindCore

```csharp
private static BasaltStatus AllocateAndBindCore(
    PcieDevice device,
    ulong alignedLen,
    ulong iova,
    DmaRights rights,
    out DmaBuffer buffer,
    ulong virtualBase
)
```

Allocates, maps, zeroes, and IOMMU-binds a validated page-aligned DMA buffer.

| Parameter | Description |
| --- | --- |
| `device` | Acquired PCIe device. |
| `alignedLen` | Page-aligned non-zero byte length. |
| `iova` | Page-aligned target IOVA inside the device's IOMMU domain. |
| `rights` | Non-zero IOMMU DMA access rights. |
| `buffer` | Receives the bound [`DmaBuffer`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-DmaBuffer) on success, or null. |
| `virtualBase` | Optional explicit virtual base (0 allocates automatically via [`BasaltVaAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator)). |

**Returns** Kernel status code (`BasaltStatus.Ok` on success).
