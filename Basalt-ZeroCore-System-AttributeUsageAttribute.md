[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.AttributeUsageAttribute`

**Declared access** `public`

Specifies usage rules for a custom attribute class.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `ValidOn` | `AttributeTargets` | `get` | Gets the bitmask of valid metadata targets. |
| `AllowMultiple` | `bool` | `get, set` | Gets or sets a value indicating whether multiple instances can be applied to one element. |
| `Inherited` | `bool` | `get, set` | Gets or sets a value indicating whether derived types inherit the attribute. |

### Constructor

```csharp
public AttributeUsageAttribute(AttributeTargets validOn)
```

Initializes a new instance of [`AttributeUsageAttribute`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-AttributeUsageAttribute).

| Parameter | Description |
| --- | --- |
| `validOn` | Bitmask of metadata targets that accept the attribute. |
