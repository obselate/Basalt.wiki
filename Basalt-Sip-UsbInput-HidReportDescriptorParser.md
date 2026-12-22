[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.UsbInput](https://github.com/obselate/Basalt/wiki/Basalt-Sip-UsbInput)

# `Basalt.Sip.UsbInput.HidReportDescriptorParser`

**Declared access** `public`

Parses USB HID 1.11 Report Descriptors into deterministic keyboard (6KRO/NKRO) and mouse (8/12/16-bit relative) bit layouts.

## Public members

### ReadSignedBits

```csharp
public static int ReadSignedBits(
    ulong bufAddr,
    uint byteLen,
    uint bitOffset,
    uint bitCount
)
```

Reads a signed two's-complement little-endian bitfield of &lt;paramref name="bitCount"/&gt; bits at &lt;paramref name="bitOffset"/&gt; from a HID report buffer.

| Parameter | Description |
| --- | --- |
| `bufAddr` | Mapped DMA virtual address of the HID report buffer. |
| `byteLen` | Valid transferred byte length of the report. |
| `bitOffset` | Zero-based starting bit offset. |
| `bitCount` | Number of bits to read (1..32). |

**Returns** Sign-extended 32-bit integer value, or 0 when out of bounds.

### ReadUnsignedBits

```csharp
public static uint ReadUnsignedBits(
    ulong bufAddr,
    uint byteLen,
    uint bitOffset,
    uint bitCount
)
```

Reads an unsigned little-endian bitfield of &lt;paramref name="bitCount"/&gt; bits at &lt;paramref name="bitOffset"/&gt; from a HID report buffer.

| Parameter | Description |
| --- | --- |
| `bufAddr` | Mapped DMA virtual address of the HID report buffer. |
| `byteLen` | Valid transferred byte length of the report. |
| `bitOffset` | Zero-based starting bit offset. |
| `bitCount` | Number of bits to read (1..32). |

**Returns** Extracted unsigned integer value, or 0 when out of bounds.

### TryParse

```csharp
public static bool TryParse(ulong descAddr, uint descLen, HidPipeFormat outFmt)
```

Parses a USB HID Report Descriptor at &lt;paramref name="descAddr"/&gt; into &lt;paramref name="outFmt"/&gt;.

| Parameter | Description |
| --- | --- |
| `descAddr` | Mapped virtual address of the fetched HID Report Descriptor bytes. |
| `descLen` | Byte length of the HID Report Descriptor. |
| `outFmt` | Target format object populated on success. |

**Returns** True when a supported Keyboard or Mouse Application Collection was parsed.
