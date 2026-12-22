[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Runtime.RuntimeExportAttribute`

**Declared access** `public`

Exports a managed method with a fixed native linker symbol name for NativeAOT.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `EntryPoint` | `string` | Native linker symbol name exported for the method. |

### Constructor

```csharp
public RuntimeExportAttribute(string entry)
```

Initializes a new instance of [`RuntimeExportAttribute`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-Runtime-RuntimeExportAttribute).

| Parameter | Description |
| --- | --- |
| `entry` | The native symbol name to export. |
