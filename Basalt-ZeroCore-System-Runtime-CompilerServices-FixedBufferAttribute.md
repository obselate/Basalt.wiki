[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Runtime.CompilerServices.FixedBufferAttribute`

**Declared access** `public`

Metadata attribute emitted by C# for fixed-size buffer fields inside unsafe structs.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `ElementType` | `Type` | `get` | Gets the unmanaged element type stored in the buffer. |
| `Length` | `int` | `get` | Gets the number of elements in the fixed buffer. |

### Constructor

```csharp
public FixedBufferAttribute(Type elementType, int length)
```

Initializes a new instance of [`FixedBufferAttribute`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-Runtime-CompilerServices-FixedBufferAttribute).

| Parameter | Description |
| --- | --- |
| `elementType` | The element type of the buffer. |
| `length` | The fixed element count. |
