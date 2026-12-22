[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Runtime.InteropServices.FieldOffsetAttribute`

**Declared access** `public`

Specifies the exact byte offset of a field within an explicit-layout struct.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `int` | Zero-based byte offset from the start of the enclosing structure. |

### Constructor

```csharp
public FieldOffsetAttribute(int offset)
```

Initializes a new instance of [`FieldOffsetAttribute`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-Runtime-InteropServices-FieldOffsetAttribute).

| Parameter | Description |
| --- | --- |
| `offset` | The byte offset of the field. |
