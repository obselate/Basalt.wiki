[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.BaseInternal](https://github.com/obselate/Basalt/wiki/Basalt-BaseInternal)

# `Basalt.Sip.Common.KeyboardLayouts`

**Declared access** `public`

Built-in USB HID Usage Page 0x07 keyboard layout tables supporting US, UK, DE, FR, Colemak, and Dvorak mappings.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `LayoutColemak` | `uint` | Layout identifier for US Colemak. |
| `LayoutCount` | `uint` | Total number of built-in keyboard layout tables. |
| `LayoutDe` | `uint` | Layout identifier for German QWERTZ. |
| `LayoutDvorak` | `uint` | Layout identifier for US Dvorak. |
| `LayoutFr` | `uint` | Layout identifier for French AZERTY. |
| `LayoutUk` | `uint` | Layout identifier for UK QWERTY. |
| `LayoutUs` | `uint` | Layout identifier for US QWERTY. |

### GetDescription

```csharp
public static string GetDescription(uint layoutId)
```

Returns a human-readable layout description for &lt;paramref name="layoutId"/&gt;.

| Parameter | Description |
| --- | --- |
| `layoutId` | Keyboard layout identifier (`0..5`). |

**Returns** Static layout description literal.

### GetName

```csharp
public static string GetName(uint layoutId)
```

Returns the short lowercase identifier name for &lt;paramref name="layoutId"/&gt;.

| Parameter | Description |
| --- | --- |
| `layoutId` | Keyboard layout identifier (`0..5`). |

**Returns** Static layout identifier literal.

### ParseName

```csharp
public static int ParseName(byte[] buf, int off, int len)
```

Parses a case-insensitive ASCII layout name slice into a layout identifier (`0..5`), or returns `-1` when unknown.

| Parameter | Description |
| --- | --- |
| `buf` | Source ASCII buffer. |
| `off` | Starting byte offset. |
| `len` | Byte length to match. |

**Returns** Layout identifier (`0..5`), or `-1` when unrecognized.

### TranslateHidUsage

```csharp
public static uint TranslateHidUsage(uint layoutId, uint usage, bool shifted)
```

Translates a USB HID Keyboard Usage ID (Page 0x07) using &lt;paramref name="layoutId"/&gt; into an ASCII byte or special navigation key code.

| Parameter | Description |
| --- | --- |
| `layoutId` | Active keyboard layout identifier (`0..5`). |
| `usage` | USB HID usage code (Page 0x07). |
| `shifted` | True when Left or Right Shift is held. |

**Returns** Printable ASCII byte, control key, special key code (0x101..0x109), or 0 for unmapped usages.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_colemakAlpha` | `byte[]` | Lowercase letter table for Colemak indexed by HID usage minus 0x04 (`a`..`z`). |
| `_dvorakAlpha` | `byte[]` | Lowercase letter table for Dvorak indexed by HID usage minus 0x04 (`a`..`z`). |
| `_dvorakAlphaShift` | `byte[]` | Shifted symbol table for Dvorak letter keys indexed by HID usage minus 0x04 (`a`..`z`). |

[MatchesLower](#matcheslower) / [TranslateColemak](#translatecolemak) / [TranslateCommonControlAndNav](#translatecommoncontrolandnav) / [TranslateDe](#translatede) / [TranslateDvorak](#translatedvorak) / [TranslateFr](#translatefr) / [TranslateUk](#translateuk) / [TranslateUs](#translateus)

### MatchesLower

```csharp
private static bool MatchesLower(byte[] buf, int off, int len, string lit)
```

Performs a case-insensitive ASCII comparison between a buffer slice and a lowercase literal.

| Parameter | Description |
| --- | --- |
| `buf` | Source ASCII buffer. |
| `off` | Starting offset. |
| `len` | Slice byte length. |
| `lit` | Expected lowercase literal. |

**Returns** True when lengths and ASCII characters match ignoring case.

### TranslateColemak

```csharp
private static uint TranslateColemak(uint usage, bool shifted)
```

Translates printable HID usages according to US Colemak.

| Parameter | Description |
| --- | --- |
| `usage` | USB HID usage code. |
| `shifted` | True when Shift is held. |

**Returns** Printable ASCII byte, or 0 when unmapped.

### TranslateCommonControlAndNav

```csharp
private static uint TranslateCommonControlAndNav(uint usage)
```

Translates layout-independent Enter, Escape, Backspace, Tab, Space, navigation keys, and numeric keypad usages.

| Parameter | Description |
| --- | --- |
| `usage` | USB HID usage code (Page 0x07). |

**Returns** Control byte, navigation key code, keypad ASCII byte, or 0 if layout-dependent.

### TranslateDe

```csharp
private static uint TranslateDe(uint usage, bool shifted)
```

Translates printable HID usages according to German QWERTZ (ASCII subset).

| Parameter | Description |
| --- | --- |
| `usage` | USB HID usage code. |
| `shifted` | True when Shift is held. |

**Returns** Printable ASCII byte, or 0 when unmapped.

### TranslateDvorak

```csharp
private static uint TranslateDvorak(uint usage, bool shifted)
```

Translates printable HID usages according to US Dvorak.

| Parameter | Description |
| --- | --- |
| `usage` | USB HID usage code. |
| `shifted` | True when Shift is held. |

**Returns** Printable ASCII byte, or 0 when unmapped.

### TranslateFr

```csharp
private static uint TranslateFr(uint usage, bool shifted)
```

Translates printable HID usages according to French AZERTY (ASCII subset).

| Parameter | Description |
| --- | --- |
| `usage` | USB HID usage code. |
| `shifted` | True when Shift is held. |

**Returns** Printable ASCII byte, or 0 when unmapped.

### TranslateUk

```csharp
private static uint TranslateUk(uint usage, bool shifted)
```

Translates printable HID usages according to UK ISO QWERTY.

| Parameter | Description |
| --- | --- |
| `usage` | USB HID usage code. |
| `shifted` | True when Shift is held. |

**Returns** Printable ASCII byte, or 0 when unmapped.

### TranslateUs

```csharp
private static uint TranslateUs(uint usage, bool shifted)
```

Translates printable HID usages according to US QWERTY.

| Parameter | Description |
| --- | --- |
| `usage` | USB HID usage code. |
| `shifted` | True when Shift is held. |

**Returns** Printable ASCII byte, or 0 when unmapped.
