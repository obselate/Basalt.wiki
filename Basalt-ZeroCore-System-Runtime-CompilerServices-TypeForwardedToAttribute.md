[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Runtime.CompilerServices.TypeForwardedToAttribute`

**Declared access** `public`

Forwards a type reference from a facade assembly to its defining core assembly.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `Destination` | `Type` | `get` | Gets the destination type in the target assembly. |

### Constructor

```csharp
public TypeForwardedToAttribute(Type destination)
```

Initializes a new instance of [`TypeForwardedToAttribute`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-Runtime-CompilerServices-TypeForwardedToAttribute).

| Parameter | Description |
| --- | --- |
| `destination` | The type to forward to its defining assembly. |
