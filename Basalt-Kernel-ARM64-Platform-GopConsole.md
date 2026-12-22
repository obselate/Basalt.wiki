[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Platform.GopConsole`

**Declared access** `internal`

Captures the UEFI Graphics Output Protocol linear framebuffer for early boot status banners.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `FrameBufferBase` | `ulong` | Active virtual or physical base address of the UEFI linear framebuffer. |
| `PhysicalBase` | `ulong` | Immutable physical base address of the UEFI linear framebuffer captured prior to higher-half rebase. |
| `FrameBufferSize` | `ulong` | Total byte size of the UEFI linear framebuffer. |
| `Width` | `uint` | Visible horizontal resolution in pixels. |
| `Height` | `uint` | Visible vertical resolution in pixels. |
| `Stride` | `uint` | Scanline stride in 32-bit pixels. |
| `PixelFormat` | `uint` | UEFI GOP pixel format enumeration value captured from EFI_GRAPHICS_OUTPUT_MODE_INFORMATION. |

[Initialize](#initialize) / [RebaseToHigherHalf](#rebasetohigherhalf) / [FillBanner](#fillbanner) / [FillRect](#fillrect) / [DrawChar](#drawchar) / [DrawText](#drawtext) / [DrawHex](#drawhex) / [RenderBootFailureSummary](#renderbootfailuresummary)

### Initialize

```csharp
internal static bool Initialize(EfiSystemTable* systemTable)
```

Queries UEFI ConsoleOutHandle then LocateProtocol for GOP and validates framebuffer geometry before ExitBootServices.

| Parameter | Description |
| --- | --- |
| `systemTable` | Pointer to the UEFI system table. |

**Returns** True when a valid linear 32-bit pixel framebuffer was discovered.

### RebaseToHigherHalf

```csharp
internal static void RebaseToHigherHalf(ulong higherHalfBase)
```

Rebases the framebuffer pointer into the kernel higher-half direct physical map.

| Parameter | Description |
| --- | --- |
| `higherHalfBase` | Higher-half direct physical map base address. |

### FillBanner

```csharp
internal static void FillBanner(uint bgraColor, uint heightRows)
```

Draws a solid horizontal status banner at the top of the linear framebuffer.

| Parameter | Description |
| --- | --- |
| `bgraColor` | 32-bit BGRA pixel value. |
| `heightRows` | Number of pixel rows to fill from the top edge. |

### FillRect

```csharp
internal static void FillRect(
    uint x,
    uint y,
    uint width,
    uint height,
    uint bgraColor
)
```

Fills a clipped rectangle in the UEFI linear framebuffer.

| Parameter | Description |
| --- | --- |
| `x` | Left pixel coordinate. |
| `y` | Top pixel coordinate. |
| `width` | Rectangle width in pixels. |
| `height` | Rectangle height in pixels. |
| `bgraColor` | 32-bit BGRA fill color. |

### DrawChar

```csharp
internal static void DrawChar(
    uint x,
    uint y,
    byte ascii,
    uint fgBgra,
    uint bgBgra,
    uint scale
)
```

Draws one scaled 8x16 ASCII glyph at pixel coordinates (`x`, `y`).

| Parameter | Description |
| --- | --- |
| `x` | Left pixel coordinate. |
| `y` | Top pixel coordinate. |
| `ascii` | 7-bit ASCII character byte. |
| `fgBgra` | Foreground 32-bit BGRA color. |
| `bgBgra` | Background 32-bit BGRA color. |
| `scale` | Integer pixel scaling factor (1 or 2). |

### DrawText

```csharp
internal static uint DrawText(
    uint x,
    uint y,
    string text,
    uint fgBgra,
    uint bgBgra,
    uint scale
)
```

Draws an ASCII string and returns the updated horizontal pixel cursor.

| Parameter | Description |
| --- | --- |
| `x` | Starting left pixel coordinate. |
| `y` | Top pixel coordinate. |
| `text` | ASCII string to draw. |
| `fgBgra` | Foreground 32-bit BGRA color. |
| `bgBgra` | Background 32-bit BGRA color. |
| `scale` | Integer pixel scaling factor. |

**Returns** Updated horizontal pixel coordinate after the last glyph.

### DrawHex

```csharp
internal static uint DrawHex(
    uint x,
    uint y,
    ulong value,
    uint fgBgra,
    uint bgBgra,
    uint scale
)
```

Draws an unsigned 64-bit integer in uppercase hexadecimal with 0x prefix.

| Parameter | Description |
| --- | --- |
| `x` | Starting left pixel coordinate. |
| `y` | Top pixel coordinate. |
| `value` | Unsigned integer to format. |
| `fgBgra` | Foreground 32-bit BGRA color. |
| `bgBgra` | Background 32-bit BGRA color. |
| `scale` | Integer pixel scaling factor. |

**Returns** Updated horizontal pixel coordinate after the last hex digit.

### RenderBootFailureSummary

```csharp
internal static void RenderBootFailureSummary(
    string stageLabel,
    ulong statusWord,
    ulong detailWord
)
```

Renders a high-contrast boot failure diagnostic card with an embedded Version-4 QR code near the top of the GOP framebuffer.

| Parameter | Description |
| --- | --- |
| `stageLabel` | Short uppercase stage failure label. |
| `statusWord` | Primary status or diagnostic code. |
| `detailWord` | Secondary subsystem diagnostic code. |

## Private members

### TryAdoptGopInterface

```csharp
private static bool TryAdoptGopInterface(void* iface)
```

Validates a candidate UEFI GOP interface and adopts its linear framebuffer geometry when safe.

| Parameter | Description |
| --- | --- |
| `iface` | Raw protocol interface pointer returned by HandleProtocol or LocateProtocol. |

**Returns** True when the GOP mode exposes a bounded linear 32-bit framebuffer.

### PackNativeColor

```csharp
private static uint PackNativeColor(uint bgraColor)
```

Converts a 32-bit BGRA color into the active UEFI GOP native pixel layout.

| Parameter | Description |
| --- | --- |
| `bgraColor` | 32-bit BGRA pixel color. |

**Returns** 32-bit pixel value formatted for the active GOP framebuffer.
