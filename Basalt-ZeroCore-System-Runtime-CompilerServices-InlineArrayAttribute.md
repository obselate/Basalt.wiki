[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Runtime.CompilerServices.InlineArrayAttribute`

**Declared access** `public`

Marks a single-field struct as a fixed-length inline array.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `Length` | `int` | `get` | Gets the fixed element count of the inline array. |

### Constructor

```csharp
public InlineArrayAttribute(int length)
```

Initializes a new instance of [`InlineArrayAttribute`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-Runtime-CompilerServices-InlineArrayAttribute).

| Parameter | Description |
| --- | --- |
| `length` | The number of contiguous elements. |
