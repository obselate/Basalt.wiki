[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Runtime.CompilerServices.RefSafetyRulesAttribute`

**Declared access** `public`

Records the C# ref safety rule version emitted by the compiler on the module.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `Version` | `int` | `get` | Gets the ref safety ruleset version number. |

### Constructor

```csharp
public RefSafetyRulesAttribute(int version)
```

Initializes a new instance of [`RefSafetyRulesAttribute`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-Runtime-CompilerServices-RefSafetyRulesAttribute).

| Parameter | Description |
| --- | --- |
| `version` | The compiler ref safety rules version. |
