[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Runtime.CompilerServices.MethodImplAttribute`

**Declared access** `public`

Applies [`MethodImplOptions`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-Runtime-CompilerServices-MethodImplOptions) flags to a method or constructor.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `MethodImplOptions` | The requested method implementation options. |

### Constructor

```csharp
public MethodImplAttribute(MethodImplOptions methodImplOptions)
```

Initializes a new instance of [`MethodImplAttribute`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-Runtime-CompilerServices-MethodImplAttribute).

| Parameter | Description |
| --- | --- |
| `methodImplOptions` | The code generation hint flags. |
