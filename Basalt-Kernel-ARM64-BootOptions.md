[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.BootOptions`

**Declared access** `internal`

Parses ASCII and UTF-16 key-value boot configuration text without heap allocations.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `DefaultSeed` | `ulong` | Default deterministic 64-bit seed used when no seed key is provided. |
| `DefaultRootImageTag` | `ulong` | Default 8-byte ASCII image tag for SUPERVISOR.EXE. |

### CreateDefault

```csharp
internal static BootConfig CreateDefault()
```

Creates a [`BootConfig`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-BootConfig) populated with production boot defaults.

**Returns** The default boot configuration structure.

### ParseAscii

```csharp
internal static bool ParseAscii(
    byte* data,
    int length,
    BootConfigSource source,
    ref BootConfig config
)
```

Parses ASCII key-value pairs into `config`.

| Parameter | Description |
| --- | --- |
| `data` | Pointer to the ASCII input buffer. |
| `length` | Number of bytes in `data`. |
| `source` | Configuration source tag recorded when at least one known option is parsed. |
| `config` | Configuration structure updated in place. |

**Returns** True if at least one recognized key-value pair was applied.

### ParseUtf16

```csharp
internal static bool ParseUtf16(
    char* data,
    int charCount,
    BootConfigSource source,
    ref BootConfig config
)
```

Parses UTF-16 key-value pairs such as UEFI LoadOptions into `config`.

| Parameter | Description |
| --- | --- |
| `data` | Pointer to the UTF-16 character buffer. |
| `charCount` | Number of UTF-16 code units in `data`. |
| `source` | Configuration source tag recorded when at least one known option is parsed. |
| `config` | Configuration structure updated in place. |

**Returns** True if at least one recognized key-value pair was applied.

### PackImageStemTag

```csharp
internal static ulong PackImageStemTag(byte* ptr, int len)
```

Packs up to 8 uppercase ASCII stem characters from an image name into a little-endian 64-bit tag.

| Parameter | Description |
| --- | --- |
| `ptr` | Pointer to the ASCII image name or stem. |
| `len` | Length of the ASCII slice in bytes. |

**Returns** Packed 64-bit image tag, or 0 if invalid.

## Private members

[IsSpace](#isspace) / [ToLowerAscii](#tolowerascii) / [EqualsIgnoreCase](#equalsignorecase) / [TryParseU64](#tryparseu64) / [ApplyAsciiToken](#applyasciitoken)

### IsSpace

```csharp
private static bool IsSpace(char c)
```

Checks whether a character acts as a token delimiter.

| Parameter | Description |
| --- | --- |
| `c` | The character to test. |

**Returns** True for ASCII whitespace characters.

### ToLowerAscii

```csharp
private static byte ToLowerAscii(byte b)
```

Converts an uppercase ASCII letter to lowercase.

| Parameter | Description |
| --- | --- |
| `b` | The ASCII byte. |

**Returns** The lowercase ASCII byte.

### EqualsIgnoreCase

```csharp
private static bool EqualsIgnoreCase(byte* ptr, int len, string literal)
```

Performs a case-insensitive comparison between an ASCII buffer slice and a literal string.

| Parameter | Description |
| --- | --- |
| `ptr` | Pointer to the ASCII slice. |
| `len` | Length of the ASCII slice in bytes. |
| `literal` | Expected lowercase literal. |

**Returns** True if the slice matches `literal`.

### TryParseU64

```csharp
private static bool TryParseU64(byte* ptr, int len, out ulong value)
```

Parses an unsigned 64-bit integer from decimal or hexadecimal ASCII text.

| Parameter | Description |
| --- | --- |
| `ptr` | Pointer to the numeric text. |
| `len` | Length of the numeric text in bytes. |
| `value` | Receives the parsed integer value. |

**Returns** True if the slice is a valid unsigned 64-bit integer.

### ApplyAsciiToken

```csharp
private static bool ApplyAsciiToken(
    byte* token,
    int length,
    ref BootConfig config
)
```

Applies a single key-value token to `config`.

| Parameter | Description |
| --- | --- |
| `token` | Pointer to the token bytes. |
| `length` | Byte length of the token. |
| `config` | Configuration structure updated when recognized. |

**Returns** True if the token matched a recognized configuration key and valid value.
