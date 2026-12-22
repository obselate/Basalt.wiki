[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Runtime.InteropServices.DllImportAttribute`

**Declared access** `public`

Declares an external native symbol imported from an object file or library.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `string` | Module or library identifier. |
| `EntryPoint` | `string` | Native symbol name in the target module. |
| `CallingConvention` | `CallingConvention` | Calling convention of the native symbol. |
| `CharSet` | `CharSet` | Character set used for string parameters. |
| `ExactSpelling` | `bool` | True to disable entry point name mangling. |
| `SetLastError` | `bool` | True to capture platform error codes after invocation. |

### Constructor

```csharp
public DllImportAttribute(string dllName)
```

Initializes a new instance of [`DllImportAttribute`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-Runtime-InteropServices-DllImportAttribute).

| Parameter | Description |
| --- | --- |
| `dllName` | The module or library name. |
