[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Memory.PhysicalAllocatorUefiInit`

**Declared access** `internal`

Populates [`PhysicalAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator) with boot-proportional dynamic bitmaps from the UEFI memory map after ExitBootServices.

## Internal members

### Initialize

```csharp
internal static bool Initialize(
    byte* memMapBuffer,
    nuint memMapSize,
    nuint descriptorSize
)
```

Parses firmware descriptors, carves boot-proportional free/seen/quarantined bitmaps, reserves kernel and stack ranges, and activates physical frame allocation.

| Parameter | Description |
| --- | --- |
| `memMapBuffer` | Pointer to the captured UEFI memory map byte buffer. |
| `memMapSize` | Valid byte length of `memMapBuffer`. |
| `descriptorSize` | Stride in bytes between consecutive [`EfiMemoryDescriptor`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Uefi-EfiMemoryDescriptor) entries. |

**Returns** True when at least 1,024 usable physical 4 KB frames are available.

## Private members

### FindBitmapPlacement

```csharp
private static ulong FindBitmapPlacement(
    byte* memMapBuffer,
    nuint descCount,
    nuint descriptorSize,
    ulong requiredBytes,
    ulong imageBase,
    ulong imageEnd,
    ulong stackLow,
    ulong stackHigh,
    ulong fbBase,
    ulong fbEnd,
    bool preferBelow4GB
)
```

Finds a 4 KB-aligned contiguous conventional RAM span of `requiredBytes` disjoint from the kernel image, boot stack, and framebuffer.

| Parameter | Description |
| --- | --- |
| `memMapBuffer` | Captured UEFI memory map bytes. |
| `descCount` | Number of memory descriptors. |
| `descriptorSize` | Stride in bytes between descriptors. |
| `requiredBytes` | Contiguous byte length required for all three dynamic bitmaps. |
| `imageBase` | Kernel image inclusive start physical address. |
| `imageEnd` | Kernel image exclusive end physical address. |
| `stackLow` | Boot stack inclusive start physical address. |
| `stackHigh` | Boot stack exclusive end physical address. |
| `fbBase` | GOP framebuffer inclusive start physical address, or 0. |
| `fbEnd` | GOP framebuffer exclusive end physical address, or 0. |
| `preferBelow4GB` | True to restrict placement below 4 GB on the first pass. |

**Returns** 4 KB-aligned physical base address, or 0 if no span fits.

### RangesOverlap

```csharp
private static bool RangesOverlap(
    ulong aStart,
    ulong aEnd,
    ulong bStart,
    ulong bEnd
)
```

Reports whether two half-open physical byte intervals overlap.

| Parameter | Description |
| --- | --- |
| `aStart` | First range inclusive start. |
| `aEnd` | First range exclusive end. |
| `bStart` | Second range inclusive start. |
| `bEnd` | Second range exclusive end. |

**Returns** True when the ranges intersect.
