[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Runtime.CompilerServices.MethodImplOptions`

**Declared access** `public`

Defines code generation and inlining hints for methods.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Unmanaged` | `MethodImplOptions` | Method is implemented in unmanaged code. |
| `NoInlining` | `MethodImplOptions` | Prevents the compiler from inlining the method. |
| `NoOptimization` | `MethodImplOptions` | Disables compiler optimizations for the method. |
| `AggressiveInlining` | `MethodImplOptions` | Requests aggressive inlining where profitable. |
| `AggressiveOptimization` | `MethodImplOptions` | Requests aggressive optimization for the method. |
| `InternalCall` | `MethodImplOptions` | Method is an internal runtime call. |
