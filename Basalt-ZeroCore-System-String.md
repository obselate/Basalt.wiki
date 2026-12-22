[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.String`

**Declared access** `public`

Represents an immutable sequence of UTF-16 code units stored as a frozen NativeAOT literal.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `Length` | `int` | `get` | Gets the number of UTF-16 code units directly from the NativeAOT string header preceding the pinned first character. |
| `FirstChar` | `char` | `get` | Gets the first UTF-16 code unit stored in the string header. |
| `Chars[index]` | `char` | `get` | Gets the UTF-16 code unit at zero-based `index`. `index` Zero-based character index. Returns The UTF-16 character at `index`. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_stringLength` | `int` | Number of UTF-16 code units in the string layout header. |
| `_firstChar` | `char` | First UTF-16 code unit in the string payload. |

### Constructor

```csharp
private String(int length, char firstChar)
```

Initializes a string layout placeholder instance.

| Parameter | Description |
| --- | --- |
| `length` | The UTF-16 character length. |
| `firstChar` | The first UTF-16 code unit. |
