[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `Basalt.ZeroCore.QrCodeV4`

**Declared access** `public`

Pure-integer, zero-allocation ISO/IEC 18004 Version 4-L Byte-mode QR Code encoder (33x33 modules, 80 data + 20 GF(256) Reed-Solomon ECC codewords).

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `MaxPayloadBytes` | `int` | Maximum payload byte length encodable in a Version 4-L Byte-mode QR Code (78 bytes). |
| `DataCodewordCount` | `int` | Number of data codewords in Version 4 ECC Level L (80). |
| `EccCodewordCount` | `int` | Number of Reed-Solomon ECC codewords in Version 4 ECC Level L (20). |
| `TotalCodewordCount` | `int` | Total codeword count in Version 4 ECC Level L (100). |

### Encode

```csharp
public static bool Encode(byte* payload, int length, out QrMatrix33 matrix)
```

Encodes up to 78 payload bytes into a scannable Version 4-L QR Code matrix using mask pattern 0.

| Parameter | Description |
| --- | --- |
| `payload` | Pointer to raw ASCII or UTF-8 payload bytes. |
| `length` | Payload byte length (clamped to 0..78). |
| `matrix` | Receives the encoded 33x33 dark/light module matrix. |

**Returns** True when encoding completed cleanly.

### BuildCodewords

```csharp
public static void BuildCodewords(byte* payload, int length, byte* codewordsOut)
```

Builds the 100 Version 4-L codewords (80 Byte-mode padded data codewords followed by 20 GF(256) Reed-Solomon ECC codewords).

| Parameter | Description |
| --- | --- |
| `payload` | Pointer to input payload bytes. |
| `length` | Payload byte length (0..78). |
| `codewordsOut` | Destination 100-byte codeword buffer. |

### GetModule

```csharp
public static bool GetModule(in QrMatrix33 matrix, int x, int y)
```

Returns whether module (`x`, `y`) is dark in `matrix`.

| Parameter | Description |
| --- | --- |
| `matrix` | Encoded Version 4 QR matrix. |
| `x` | Zero-based horizontal module coordinate (0..32). |
| `y` | Zero-based vertical module coordinate (0..32). |

**Returns** True when the module is dark (black), or false when light or out of bounds.

### GfMul

```csharp
public static byte GfMul(byte a, byte b)
```

Multiplies two elements in GF(256) modulo the QR primitive polynomial 0x11D.

| Parameter | Description |
| --- | --- |
| `a` | First field element. |
| `b` | Second field element. |

**Returns** Product in GF(256).

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `GfPrimitivePoly` | `int` | GF(256) irreducible primitive polynomial x^8 + x^4 + x^3 + x^2 + 1 (0x11D). |

[ComputeReedSolomonEcc](#computereedsolomonecc) / [AppendBits](#appendbits) / [SetBit](#setbit) / [GetBit](#getbit) / [SetFunc](#setfunc) / [PlaceFunctionPatterns](#placefunctionpatterns) / [PlaceFinderWithSeparator](#placefinderwithseparator) / [PlaceDataAndApplyMask0](#placedataandapplymask0) / [WriteFormatInfoLevelLMask0](#writeformatinfolevellmask0)

### ComputeReedSolomonEcc

```csharp
private static void ComputeReedSolomonEcc(
    byte* data,
    int dataLen,
    byte* eccOut,
    int eccLen
)
```

Computes `eccLen` Reed-Solomon parity bytes over `data` in GF(256).

| Parameter | Description |
| --- | --- |
| `data` | Pointer to input data codewords. |
| `dataLen` | Number of input data codewords. |
| `eccOut` | Destination buffer receiving `eccLen` parity codewords. |
| `eccLen` | Number of ECC parity codewords (1..32). |

### AppendBits

```csharp
private static void AppendBits(
    byte* buf,
    ref int bitPos,
    uint value,
    int bitCount
)
```

Appends `bitCount` most-significant bits of `value` into `buf`.

| Parameter | Description |
| --- | --- |
| `buf` | Destination big-endian bit stream buffer. |
| `bitPos` | Running bit offset incremented by `bitCount`. |
| `value` | Bit field value. |
| `bitCount` | Number of bits to emit. |

### SetBit

```csharp
private static void SetBit(byte* bits, int x, int y, bool dark)
```

Sets a single module bit inside a 137-byte 33x33 packed bitmap.

| Parameter | Description |
| --- | --- |
| `bits` | 137-byte bitmap buffer. |
| `x` | Horizontal coordinate (0..32). |
| `y` | Vertical coordinate (0..32). |
| `dark` | True to set bit to 1, false to clear to 0. |

### GetBit

```csharp
private static bool GetBit(byte* bits, int x, int y)
```

Reads a single module bit from a 137-byte 33x33 packed bitmap.

| Parameter | Description |
| --- | --- |
| `bits` | 137-byte bitmap buffer. |
| `x` | Horizontal coordinate (0..32). |
| `y` | Vertical coordinate (0..32). |

**Returns** True when the bit is set.

### SetFunc

```csharp
private static void SetFunc(byte* bits, byte* isFunc, int x, int y, bool dark)
```

Places a function-pattern module and marks it occupied in `isFunc`.

| Parameter | Description |
| --- | --- |
| `bits` | Module color bitmap. |
| `isFunc` | Function-module occupancy bitmap. |
| `x` | Horizontal coordinate (0..32). |
| `y` | Vertical coordinate (0..32). |
| `dark` | True for dark module, false for light module. |

### PlaceFunctionPatterns

```csharp
private static void PlaceFunctionPatterns(byte* bits, byte* isFunc)
```

Draws all Version 4 finder, separator, timing, alignment, dark, and reserved format modules.

| Parameter | Description |
| --- | --- |
| `bits` | Module color bitmap. |
| `isFunc` | Function-module occupancy bitmap. |

### PlaceFinderWithSeparator

```csharp
private static void PlaceFinderWithSeparator(
    byte* bits,
    byte* isFunc,
    int left,
    int top
)
```

Places one 7x7 finder pattern plus its 1-module white separator border.

| Parameter | Description |
| --- | --- |
| `bits` | Module color bitmap. |
| `isFunc` | Function-module occupancy bitmap. |
| `left` | Leftmost finder X coordinate. |
| `top` | Topmost finder Y coordinate. |

### PlaceDataAndApplyMask0

```csharp
private static void PlaceDataAndApplyMask0(
    byte* bits,
    byte* isFunc,
    byte* codewords
)
```

Places the 800 codeword bits plus 7 remainder zero bits in ISO/IEC 18004 zigzag order and applies mask 0.

| Parameter | Description |
| --- | --- |
| `bits` | Module color bitmap. |
| `isFunc` | Function-module occupancy bitmap. |
| `codewords` | 100-byte codeword array. |

### WriteFormatInfoLevelLMask0

```csharp
private static void WriteFormatInfoLevelLMask0(byte* bits)
```

Computes and writes the 15-bit BCH(15,5) format information for ECC Level L and Mask 0 into both redundant copies.

| Parameter | Description |
| --- | --- |
| `bits` | Module color bitmap. |
