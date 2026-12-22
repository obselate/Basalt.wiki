[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Runtime.InteropServices.UnmanagedCallersOnlyAttribute`

**Declared access** `public`

Marks a static method as directly callable from unmanaged native code.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `CallConvs` | `Type[]` | Optional calling convention marker types. |
| `EntryPoint` | `string` | Optional exported native symbol name. |

### Constructor

```csharp
public UnmanagedCallersOnlyAttribute()
```

Initializes a new instance of [`UnmanagedCallersOnlyAttribute`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-Runtime-InteropServices-UnmanagedCallersOnlyAttribute).
