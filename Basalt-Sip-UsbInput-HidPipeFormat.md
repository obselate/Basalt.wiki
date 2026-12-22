[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.UsbInput](https://github.com/obselate/Basalt/wiki/Basalt-Sip-UsbInput)

# `Basalt.Sip.UsbInput.HidPipeFormat`

**Declared access** `public`

Parsed or boot-configured bit layout describing one USB HID Interrupt IN keyboard or mouse report stream.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `ArrayBitOffset` | `uint` | Bit offset of the first 8-bit keyboard usage-code array element (for example 6KRO boot reports). |
| `ArrayCount` | `uint` | Number of 8-bit keyboard usage-code array elements (0 when absent, up to 16). |
| `BitmapBitCount` | `uint` | Number of 1-bit NKRO keyboard usage bitmap bits (0 when absent, up to 256). |
| `BitmapBitOffset` | `uint` | Bit offset of the first 1-bit NKRO keyboard usage bitmap entry. |
| `BitmapUsageMin` | `uint` | Starting HID Page 0x07 usage ID corresponding to bit 0 of the NKRO bitmap. |
| `ButtonBitCount` | `uint` | Number of mouse button bits (0..8). |
| `ButtonBitOffset` | `uint` | Bit offset of the mouse button bitmask (Usage Page 0x09). |
| `HasModBits` | `bool` | True when keyboard modifier bits (usages 0xE0..0xE7) are present at &lt;see cref="ModBitOffset"/&gt;. |
| `Kind` | `uint` | Logical HID pipe kind (0=unused, 1=keyboard, 2=mouse). |
| `ModBitOffset` | `uint` | Bit offset of the 8-bit keyboard modifier bitfield within the report payload. |
| `ReportId` | `uint` | Expected leading Report ID byte (1..255), or 0 when reports carry no Report ID prefix. |
| `WheelBitOffset` | `uint` | Bit offset of the signed relative mouse vertical scroll wheel field (Usage 0x38). |
| `WheelBitSize` | `uint` | Bit width of the signed relative mouse vertical scroll wheel field (0 when absent). |
| `XBitOffset` | `uint` | Bit offset of the signed relative mouse X delta field (Usage 0x30). |
| `XBitSize` | `uint` | Bit width of the signed relative mouse X delta field (8, 12, 16, or 32). |
| `YBitOffset` | `uint` | Bit offset of the signed relative mouse Y delta field (Usage 0x31). |
| `YBitSize` | `uint` | Bit width of the signed relative mouse Y delta field (8, 12, 16, or 32). |

### Constructor

```csharp
public HidPipeFormat()
```

Initializes a cleared &lt;see cref="HidPipeFormat"/&gt; descriptor.

### ConfigureBootKeyboard

```csharp
public void ConfigureBootKeyboard()
```

Configures this format for the standard 8-byte USB HID Boot Protocol Keyboard report.

### ConfigureBootMouse

```csharp
public void ConfigureBootMouse()
```

Configures this format for the standard 3-byte USB HID Boot Protocol Mouse report.

### Reset

```csharp
public void Reset()
```

Resets all format fields to unused defaults.
