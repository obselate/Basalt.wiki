[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.DesktopFont`

**Declared access** `public`

Stateless HiDPI 8x16 monochrome bitmap font and clipped rectangle renderer for BGRA8888 desktop window surfaces.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `GlyphHeight` | `uint` | Base glyph cell height in logical pixels at 1x scale. |
| `GlyphWidth` | `uint` | Base glyph cell width in logical pixels at 1x scale. |

[DrawBorder](#drawborder) / [DrawBuf](#drawbuf) / [DrawChar](#drawchar) / [DrawLiteral](#drawliteral) / [FillRect](#fillrect)

### DrawBorder

```csharp
public static void DrawBorder(
    ulong bufBase,
    uint surfW,
    uint surfH,
    uint rx,
    uint ry,
    uint rw,
    uint rh,
    uint thickness,
    uint argb
)
```

Draws a clipped hollow border rectangle in a BGRA8888 surface buffer.

| Parameter | Description |
| --- | --- |
| `bufBase` | Mapped virtual base address of the window swapchain surface. |
| `surfW` | Surface width in pixels. |
| `surfH` | Surface height in pixels. |
| `rx` | Rectangle left coordinate in pixels. |
| `ry` | Rectangle top coordinate in pixels. |
| `rw` | Rectangle width in pixels. |
| `rh` | Rectangle height in pixels. |
| `thickness` | Border stroke thickness in pixels. |
| `argb` | Packed 0xAARRGGBB border color. |

### DrawBuf

```csharp
public static int DrawBuf(
    ulong bufBase,
    uint surfW,
    uint surfH,
    uint px,
    uint py,
    byte[] text,
    int offset,
    int length,
    uint scale,
    uint fgArgb,
    int maxCols
)
```

Draws an ASCII slice from a byte buffer without allocations, clipping cleanly at &lt;paramref name="maxCols"/&gt;.

| Parameter | Description |
| --- | --- |
| `bufBase` | Mapped virtual base address of the window swapchain surface. |
| `surfW` | Surface width in pixels. |
| `surfH` | Surface height in pixels. |
| `px` | Starting X coordinate in pixels. |
| `py` | Starting Y coordinate in pixels. |
| `text` | Source ASCII byte array. |
| `offset` | Starting byte offset in &lt;paramref name="text"/&gt;. |
| `length` | Number of ASCII bytes to render. |
| `scale` | Integer HiDPI pixel scale (1 or 2). |
| `fgArgb` | Foreground 0xAARRGGBB color. |
| `maxCols` | Maximum glyph columns to draw before clipping. |

**Returns** Number of glyph columns drawn.

### DrawChar

```csharp
public static void DrawChar(
    ulong bufBase,
    uint surfW,
    uint surfH,
    uint px,
    uint py,
    byte ch,
    uint scale,
    uint fgArgb
)
```

Draws a single scaled 8x16 ASCII glyph at (&lt;paramref name="px"/&gt;, &lt;paramref name="py"/&gt;) with transparent background.

| Parameter | Description |
| --- | --- |
| `bufBase` | Mapped virtual base address of the window swapchain surface. |
| `surfW` | Surface width in pixels. |
| `surfH` | Surface height in pixels. |
| `px` | Left pixel coordinate. |
| `py` | Top pixel coordinate. |
| `ch` | ASCII byte code (0x20..0x7E). |
| `scale` | Integer HiDPI pixel scale (1 or 2). |
| `fgArgb` | Foreground 0xAARRGGBB color. |

### DrawLiteral

```csharp
public static uint DrawLiteral(
    ulong bufBase,
    uint surfW,
    uint surfH,
    uint px,
    uint py,
    string text,
    uint scale,
    uint fgArgb
)
```

Draws a frozen NativeAOT literal string directly onto a BGRA8888 surface buffer.

| Parameter | Description |
| --- | --- |
| `bufBase` | Mapped virtual base address of the window swapchain surface. |
| `surfW` | Surface width in pixels. |
| `surfH` | Surface height in pixels. |
| `px` | Starting X coordinate in pixels. |
| `py` | Starting Y coordinate in pixels. |
| `text` | Frozen string literal to draw. |
| `scale` | Integer HiDPI pixel scale (1 or 2). |
| `fgArgb` | Foreground 0xAARRGGBB color. |

**Returns** Ending X pixel coordinate after the drawn string.

### FillRect

```csharp
public static void FillRect(
    ulong bufBase,
    uint surfW,
    uint surfH,
    uint rx,
    uint ry,
    uint rw,
    uint rh,
    uint argb
)
```

Fills a clipped solid rectangle in a BGRA8888 surface buffer.

| Parameter | Description |
| --- | --- |
| `bufBase` | Mapped virtual base address of the window swapchain surface. |
| `surfW` | Surface width in pixels. |
| `surfH` | Surface height in pixels. |
| `rx` | Rectangle left coordinate in pixels. |
| `ry` | Rectangle top coordinate in pixels. |
| `rw` | Rectangle width in pixels. |
| `rh` | Rectangle height in pixels. |
| `argb` | Packed 0xAARRGGBB color written to every covered pixel. |

## Private members

### GlyphBottom64

```csharp
private static ulong GlyphBottom64(byte ch)
```

Returns rows 8..15 of the 8x16 bitmap for printable ASCII code &lt;paramref name="ch"/&gt;.

| Parameter | Description |
| --- | --- |
| `ch` | Printable ASCII byte (0x21..0x7E). |

**Returns** Packed 8-byte bitmap for the bottom half of the glyph.

### GlyphTop64

```csharp
private static ulong GlyphTop64(byte ch)
```

Returns rows 0..7 of the 8x16 bitmap for printable ASCII code &lt;paramref name="ch"/&gt;.

| Parameter | Description |
| --- | --- |
| `ch` | Printable ASCII byte (0x21..0x7E). |

**Returns** Packed 8-byte bitmap for the top half of the glyph.

### Pack8

```csharp
private static ulong Pack8(
    ulong r0,
    ulong r1,
    ulong r2,
    ulong r3,
    ulong r4,
    ulong r5,
    ulong r6,
    ulong r7
)
```

Packs 8 glyph scanline rows (0..7) into one 64-bit little-endian bitmap word.

| Parameter | Description |
| --- | --- |
| `r0` | Top row byte. |
| `r1` | Row 1 byte. |
| `r2` | Row 2 byte. |
| `r3` | Row 3 byte. |
| `r4` | Row 4 byte. |
| `r5` | Row 5 byte. |
| `r6` | Row 6 byte. |
| `r7` | Row 7 byte. |

**Returns** Packed 64-bit bitmap word.
