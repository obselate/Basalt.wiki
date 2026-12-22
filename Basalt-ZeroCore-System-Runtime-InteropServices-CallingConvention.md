[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Runtime.InteropServices.CallingConvention`

**Declared access** `public`

Specifies the native calling convention for imported functions.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Winapi` | `CallingConvention` | Platform default calling convention. |
| `Cdecl` | `CallingConvention` | Caller cleans the stack. |
| `StdCall` | `CallingConvention` | Callee cleans the stack. |
| `ThisCall` | `CallingConvention` | C++ member function calling convention. |
| `FastCall` | `CallingConvention` | Register-based fast calling convention. |
