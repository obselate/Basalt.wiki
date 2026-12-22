[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `Internal.Runtime.CompilerHelpers.StartupCodeHelpers`

**Declared access** `internal`

Provides startup helper hooks recognized by the NativeAOT compiler.

## Internal members

### RunModuleInitializers

```csharp
internal static void RunModuleInitializers()
```

No-op module initializer hook because Ring-0 initialization is driven explicitly from EfiMain.
