[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.TextBuf`

**Declared access** `public`

Zero-allocation ASCII byte-buffer formatting, comparison, and numeric parsing helpers for the interactive console.

## Public members

[AppendByte](#appendbyte) / [AppendHexFixed](#appendhexfixed) / [AppendHumanBytes](#appendhumanbytes) / [AppendLiteral](#appendliteral) / [AppendName16](#appendname16) / [AppendSlice](#appendslice) / [AppendTag8](#appendtag8) / [AppendU64](#appendu64) / [CompareIgnoreCase](#compareignorecase) / [ContainsIgnoreCase](#containsignorecase) / [EncodeName16](#encodename16) / [EncodeUpperTag8](#encodeuppertag8) / [EqualsIgnoreCase](#equalsignorecase) / [LiteralStartsWith](#literalstartswith) / [SliceEqualsIgnoreCase](#sliceequalsignorecase) / [ToLower](#tolower) / [TryParseBool](#tryparsebool) / [TryParseSizeOrU64](#tryparsesizeoru64)

### AppendByte

```csharp
public static void AppendByte(byte[] dst, ref int len, int cap, byte ch)
```

Appends a single ASCII byte to &lt;paramref name="dst"/&gt; if capacity allows.

| Parameter | Description |
| --- | --- |
| `dst` | Target byte array. |
| `len` | Current valid length updated in place. |
| `cap` | Maximum byte capacity of &lt;paramref name="dst"/&gt;. |
| `ch` | Byte value to append. |

### AppendHexFixed

```csharp
public static void AppendHexFixed(
    byte[] dst,
    ref int len,
    int cap,
    ulong value,
    int digits
)
```

Appends an unsigned 64-bit integer formatted as fixed-width uppercase hexadecimal without prefix.

| Parameter | Description |
| --- | --- |
| `dst` | Target byte array. |
| `len` | Current valid length updated in place. |
| `cap` | Maximum byte capacity of &lt;paramref name="dst"/&gt;. |
| `value` | Unsigned integer to format. |
| `digits` | Number of hex digits to emit (1..16). |

### AppendHumanBytes

```csharp
public static void AppendHumanBytes(byte[] dst, ref int len, int cap, ulong bytes)
```

Appends a human-readable byte quantity using B, KB, MB, or GB units.

| Parameter | Description |
| --- | --- |
| `dst` | Target byte array. |
| `len` | Current valid length updated in place. |
| `cap` | Maximum byte capacity of &lt;paramref name="dst"/&gt;. |
| `bytes` | Byte count to format. |

### AppendLiteral

```csharp
public static void AppendLiteral(byte[] dst, ref int len, int cap, string lit)
```

Appends a frozen NativeAOT literal string to &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Target byte array. |
| `len` | Current valid length updated in place. |
| `cap` | Maximum byte capacity of &lt;paramref name="dst"/&gt;. |
| `lit` | Literal string to append. |

### AppendName16

```csharp
public static void AppendName16(
    byte[] dst,
    ref int len,
    int cap,
    ulong name0,
    ulong name1
)
```

Appends a 16-byte inline BasaltFS filename stored across &lt;paramref name="name0"/&gt; and &lt;paramref name="name1"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Target byte array. |
| `len` | Current valid length updated in place. |
| `cap` | Maximum byte capacity of &lt;paramref name="dst"/&gt;. |
| `name0` | First 8-byte little-endian ASCII chunk. |
| `name1` | Second 8-byte little-endian ASCII chunk. |

### AppendSlice

```csharp
public static void AppendSlice(
    byte[] dst,
    ref int len,
    int cap,
    byte[] src,
    int srcOff,
    int srcLen
)
```

Appends a slice from &lt;paramref name="src"/&gt; into &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Target byte array. |
| `len` | Current valid length updated in place. |
| `cap` | Maximum byte capacity of &lt;paramref name="dst"/&gt;. |
| `src` | Source byte array. |
| `srcOff` | Starting offset in &lt;paramref name="src"/&gt;. |
| `srcLen` | Number of bytes to copy. |

### AppendTag8

```csharp
public static void AppendTag8(byte[] dst, ref int len, int cap, ulong tag)
```

Appends an 8-byte little-endian ASCII service or image tag stopping at the first zero byte.

| Parameter | Description |
| --- | --- |
| `dst` | Target byte array. |
| `len` | Current valid length updated in place. |
| `cap` | Maximum byte capacity of &lt;paramref name="dst"/&gt;. |
| `tag` | Packed 8-byte ASCII tag. |

### AppendU64

```csharp
public static void AppendU64(byte[] dst, ref int len, int cap, ulong value)
```

Appends an unsigned 64-bit integer formatted in base 10.

| Parameter | Description |
| --- | --- |
| `dst` | Target byte array. |
| `len` | Current valid length updated in place. |
| `cap` | Maximum byte capacity of &lt;paramref name="dst"/&gt;. |
| `value` | Unsigned integer to format. |

### CompareIgnoreCase

```csharp
public static int CompareIgnoreCase(
    byte[] a,
    int aOff,
    int aLen,
    byte[] b,
    int bOff,
    int bLen
)
```

Compares two ASCII slices lexicographically using case-folded ordering.

| Parameter | Description |
| --- | --- |
| `a` | First byte array. |
| `aOff` | First slice offset. |
| `aLen` | First slice length. |
| `b` | Second byte array. |
| `bOff` | Second slice offset. |
| `bLen` | Second slice length. |

**Returns** Negative when a less than b, 0 when equal, positive when a greater than b.

### ContainsIgnoreCase

```csharp
public static bool ContainsIgnoreCase(
    byte[] hay,
    int hayOff,
    int hayLen,
    byte[] needle,
    int needleOff,
    int needleLen
)
```

Tests whether haystack slice contains needle slice case-insensitively.

| Parameter | Description |
| --- | --- |
| `hay` | Haystack byte array. |
| `hayOff` | Starting offset in haystack. |
| `hayLen` | Haystack length. |
| `needle` | Needle byte array. |
| `needleOff` | Starting offset in needle. |
| `needleLen` | Needle length. |

**Returns** True when needle appears inside haystack.

### EncodeName16

```csharp
public static bool EncodeName16(
    byte[] src,
    int off,
    int length,
    out ulong outName0,
    out ulong outName1
)
```

Encodes up to 16 ASCII bytes from a slice into a BasaltFS (name0, name1) inline pair.

| Parameter | Description |
| --- | --- |
| `src` | Source ASCII byte array. |
| `off` | Starting offset in &lt;paramref name="src"/&gt;. |
| `length` | Number of bytes to encode. |
| `outName0` | Receives first 8-byte little-endian chunk. |
| `outName1` | Receives second 8-byte little-endian chunk. |

**Returns** True when length is within 1..16 bytes.

### EncodeUpperTag8

```csharp
public static ulong EncodeUpperTag8(byte[] src, int off, int length)
```

Encodes up to 8 ASCII bytes from a slice into an uppercase 8-byte service tag.

| Parameter | Description |
| --- | --- |
| `src` | Source ASCII byte array. |
| `off` | Starting offset in &lt;paramref name="src"/&gt;. |
| `length` | Number of bytes to encode. |

**Returns** Packed 8-byte uppercase ASCII tag, or 0 if invalid.

### EqualsIgnoreCase

```csharp
public static bool EqualsIgnoreCase(byte[] buf, int off, int length, string lit)
```

Tests case-insensitive equality between an ASCII slice and a frozen string literal.

| Parameter | Description |
| --- | --- |
| `buf` | Source byte array. |
| `off` | Starting byte offset. |
| `length` | Slice byte length. |
| `lit` | Literal string to compare against. |

**Returns** True when lengths and case-folded ASCII bytes match.

### LiteralStartsWith

```csharp
public static bool LiteralStartsWith(string lit, byte[] buf, int off, int length)
```

Tests whether literal &lt;paramref name="lit"/&gt; starts with case-folded slice &lt;paramref name="buf"/&gt;.

| Parameter | Description |
| --- | --- |
| `lit` | Candidate literal string. |
| `buf` | Prefix byte array. |
| `off` | Starting offset in &lt;paramref name="buf"/&gt;. |
| `length` | Prefix byte length. |

**Returns** True when &lt;paramref name="lit"/&gt; begins with the prefix.

### SliceEqualsIgnoreCase

```csharp
public static bool SliceEqualsIgnoreCase(
    byte[] a,
    int aOff,
    int aLen,
    byte[] b,
    int bOff,
    int bLen
)
```

Tests case-insensitive equality between two ASCII slices.

| Parameter | Description |
| --- | --- |
| `a` | First byte array. |
| `aOff` | Starting offset in &lt;paramref name="a"/&gt;. |
| `aLen` | Length of first slice. |
| `b` | Second byte array. |
| `bOff` | Starting offset in &lt;paramref name="b"/&gt;. |
| `bLen` | Length of second slice. |

**Returns** True when lengths and case-folded ASCII bytes match.

### ToLower

```csharp
public static byte ToLower(byte c)
```

Returns the lowercase ASCII equivalent of &lt;paramref name="c"/&gt; when it is in A..Z.

| Parameter | Description |
| --- | --- |
| `c` | Input ASCII byte. |

**Returns** Lowercase ASCII byte.

### TryParseBool

```csharp
public static bool TryParseBool(
    byte[] buf,
    int off,
    int length,
    out bool outValue
)
```

Parses a boolean keyword ("true"/"yes"/"1" or "false"/"no"/"0").

| Parameter | Description |
| --- | --- |
| `buf` | Source byte array. |
| `off` | Starting offset. |
| `length` | Slice byte length. |
| `outValue` | Receives parsed boolean value. |

**Returns** True when the slice was a valid boolean literal.

### TryParseSizeOrU64

```csharp
public static bool TryParseSizeOrU64(
    byte[] buf,
    int off,
    int length,
    out ulong outValue
)
```

Parses an unsigned decimal, 0x-prefixed hex, or byte-unit (b/kb/mb/gb) literal into a 64-bit unsigned integer.

| Parameter | Description |
| --- | --- |
| `buf` | Source byte array. |
| `off` | Starting offset. |
| `length` | Slice byte length. |
| `outValue` | Receives parsed 64-bit integer value. |

**Returns** True when the slice was a valid typed numeric value.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_u64Tmp` | `byte[]` | Reusable digit reversal buffer for zero-allocation base-10 formatting. |
