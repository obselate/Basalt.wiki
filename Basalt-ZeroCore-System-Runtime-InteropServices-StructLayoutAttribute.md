[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Runtime.InteropServices.StructLayoutAttribute`

**Declared access** `public`

Controls physical field layout and packing for unmanaged structures.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `LayoutKind` | Layout strategy applied to the type. |
| `Pack` | `int` | Field alignment packing boundary in bytes. |
| `Size` | `int` | Minimum total size of the type in bytes. |
| `CharSet` | `CharSet` | Character encoding applied to string fields. |

### Constructor

```csharp
public StructLayoutAttribute(LayoutKind layoutKind)
```

Initializes a new instance of [`StructLayoutAttribute`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-Runtime-InteropServices-StructLayoutAttribute).

| Parameter | Description |
| --- | --- |
| `layoutKind` | The layout strategy to apply. |
