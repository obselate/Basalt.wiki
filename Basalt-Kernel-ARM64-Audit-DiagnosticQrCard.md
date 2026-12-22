[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Audit.DiagnosticQrCard`

**Declared access** `internal`

Renders HiDPI UEFI GOP diagnostic cards with embedded scannable Version 4-L QR codes for fatal boot faults and hardware compatibility summaries.

## Internal members

### RenderFatalCard

```csharp
internal static void RenderFatalCard(
    string stageLabel,
    ulong statusWord,
    ulong detailWord
)
```

Renders a high-contrast red diagnostic card and scannable Version-4 QR code for a fatal Ring-0 boot or root failure.

| Parameter | Description |
| --- | --- |
| `stageLabel` | Short uppercase ASCII stage failure label. |
| `statusWord` | Primary 64-bit diagnostic status or fault code. |
| `detailWord` | Secondary 64-bit diagnostic detail code. |

### RenderHardwareCompatCard

```csharp
internal static void RenderHardwareCompatCard(
    uint compatFlagsMask,
    ulong verifiedImages
)
```

Renders a green read-only Hardware Compatibility Summary card with an embedded Version-4 QR code on the GOP framebuffer.

| Parameter | Description |
| --- | --- |
| `compatFlagsMask` | Bitmask of verified hardware probes (bit 0=NVMe, bit 1=AHCI, bit 2=xHCI, bit 3=NET, bit 4=GOP, bit 5=SecBoot). |
| `verifiedImages` | Count of verified staged Base OS PE32+ images. |

## Private members

### DrawAsciiPayloadLine

```csharp
private static void DrawAsciiPayloadLine(
    uint x,
    uint y,
    byte* ascii,
    int len,
    uint fg,
    uint bg,
    uint scale
)
```

Draws a single ASCII byte buffer onto the GOP framebuffer using [`GopConsole.DrawChar`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Platform-GopConsole#drawchar).

| Parameter | Description |
| --- | --- |
| `x` | Left pixel coordinate. |
| `y` | Top pixel coordinate. |
| `ascii` | Pointer to ASCII bytes. |
| `len` | Number of ASCII bytes. |
| `fg` | Foreground BGRA color. |
| `bg` | Background BGRA color. |
| `scale` | Integer glyph scale. |

### DrawQrMatrix

```csharp
private static void DrawQrMatrix(
    uint left,
    uint top,
    uint modPx,
    uint quietMods,
    in QrMatrix33 matrix
)
```

Renders a Version 4 QR matrix with a solid white quiet zone onto the GOP framebuffer.

| Parameter | Description |
| --- | --- |
| `left` | Left pixel coordinate of the quiet zone. |
| `top` | Top pixel coordinate of the quiet zone. |
| `modPx` | Pixel width and height per QR module. |
| `quietMods` | Quiet-zone border width in modules (typically 4). |
| `matrix` | Encoded 33x33 QR matrix. |
