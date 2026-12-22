[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Platform.GopFont8x16`

**Declared access** `internal`

Provides stateless 8x16 monochrome ASCII glyph bitmaps for bare-metal UEFI GOP status overlays with zero heap or static constructor overhead.

## Internal members

### GetGlyphHalf

```csharp
internal static ulong GetGlyphHalf(byte ascii, bool lowerHalf)
```

Returns eight packed bitmap rows for the upper or lower half of an 8x16 ASCII glyph.

| Parameter | Description |
| --- | --- |
| `ascii` | 7-bit ASCII character code. |
| `lowerHalf` | False for rows 0 through 7, or true for rows 8 through 15. |

**Returns** 64-bit packed row bitmask where byte 0 is the top row of the requested half and bit 7 is the leftmost pixel.
