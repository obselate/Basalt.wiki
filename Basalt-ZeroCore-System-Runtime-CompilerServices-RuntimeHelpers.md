[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Runtime.CompilerServices.RuntimeHelpers`

**Declared access** `public`

Provides low-level runtime layout helpers expected by the compiler.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `OffsetToStringData` | `int` | `get` | Gets the byte offset from a [`String`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-String) object reference to its first UTF-16 character. |

### IsReferenceOrContainsReferences

```csharp
public static bool IsReferenceOrContainsReferences<T>()
```

Reports whether `T` is or contains managed references, always false in Ring 0.

| Parameter | Description |
| --- | --- |
| `T` | The type being inspected. |

**Returns** Always false in the zero-GC kernel core library.
