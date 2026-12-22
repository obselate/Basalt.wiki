[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.Driver.GopFramebuffer`

**Declared access** `public`

Safe Ring-3 wrapper around a leased UEFI GOP linear framebuffer VMO acquired from `SUP.DIR`.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `Handle` | `ulong` | `get` | Gets the leased GOP framebuffer VMO handle, or 0 when disposed. |
| `PhysicalBase` | `ulong` | `get` | Gets the physical base address of the UEFI GOP linear framebuffer. |
| `ByteLength` | `ulong` | `get` | Gets the page-rounded byte length of the GOP framebuffer VMO. |
| `Width` | `uint` | `get` | Gets the visible horizontal resolution in pixels. |
| `Height` | `uint` | `get` | Gets the visible vertical resolution in pixels. |
| `PixelsPerScanLine` | `uint` | `get` | Gets the scanline stride in 32-bit pixels. |
| `PixelFormat` | `uint` | `get` | Gets the UEFI GOP pixel format identifier (0=RGBX, 1=BGRX). |
| `MappedAddress` | `ulong` | `get` | Gets the mapped Ring-3 virtual base address, or 0 when unmapped. |

### TryAcquire

```csharp
public static int TryAcquire(
    ServiceSession directory,
    out GopFramebuffer framebuffer
)
```

Requests a `pci.display`-gated attenuated GOP framebuffer VMO lease from `SUP.DIR`.

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` session. |
| `framebuffer` | Receives the acquired [`GopFramebuffer`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-GopFramebuffer) on success, or null. |

**Returns** Signed RPC status code (0 on success).

### Map

```csharp
public BasaltStatus Map(out ulong mappedAddress, ulong virtualBase)
```

Maps the leased GOP framebuffer read-write into Ring 3.

| Parameter | Description |
| --- | --- |
| `mappedAddress` | Receives the mapped virtual base address. |
| `virtualBase` | Optional explicit 4 KB-aligned virtual base (0 allocates automatically). |

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) code.

### Dispose

```csharp
public void Dispose()
```

Unmaps the framebuffer, releases its virtual address window if owned, and closes the derived VMO handle.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `LargeMappingAlignment` | `ulong` | 2 MB superpage alignment threshold for linear framebuffer mappings. |
| `_vmoHandle` | `ulong` | Leased RW+Map+Transfer GOP framebuffer VMO handle. |
| `_mappedAddress` | `ulong` | Mapped Ring-3 virtual base address, or 0 when unmapped. |
| `_ownsVa` | `bool` | True when disposing must release [`GopFramebuffer._mappedAddress`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Driver-GopFramebuffer) to [`BasaltVaAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltVaAllocator). |

### Constructor

```csharp
private GopFramebuffer(
    ulong vmoHandle,
    ulong physicalBase,
    ulong byteLength,
    uint width,
    uint height,
    uint pixelsPerScanLine,
    uint pixelFormat
)
```

Initializes an acquired GOP framebuffer descriptor.

| Parameter | Description |
| --- | --- |
| `vmoHandle` | Leased GOP VMO handle. |
| `physicalBase` | Framebuffer physical base address. |
| `byteLength` | Page-rounded framebuffer byte length. |
| `width` | Visible width in pixels. |
| `height` | Visible height in pixels. |
| `pixelsPerScanLine` | Scanline stride in 32-bit pixels. |
| `pixelFormat` | UEFI GOP pixel format value. |
