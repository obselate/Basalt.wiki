[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `Internal.Runtime.CompilerHelpers.ClassConstructorRunner`

**Declared access** `public`

Executes NativeAOT lazy static class constructors (.cctor) exactly once on first static access.

## Public members

### CheckStaticClassConstructionReturnNonGCStaticBase

```csharp
public static nint CheckStaticClassConstructionReturnNonGCStaticBase(
    ref StaticClassConstructionContext context,
    nint nonGcStaticBase
)
```

Runs the pending static constructor in `context` if needed and returns `nonGcStaticBase`.

| Parameter | Description |
| --- | --- |
| `context` | Per-type static constructor context in writable static data. |
| `nonGcStaticBase` | Address of the type's non-GC static data block. |

**Returns** `nonGcStaticBase` after ensuring the static constructor has run.

### CheckStaticClassConstructionReturnGCStaticBase

```csharp
public static object CheckStaticClassConstructionReturnGCStaticBase(
    ref StaticClassConstructionContext context,
    object gcStaticBase
)
```

Runs the pending static constructor in `context` if needed and returns `gcStaticBase`.

| Parameter | Description |
| --- | --- |
| `context` | Per-type static constructor context in writable static data. |
| `gcStaticBase` | Reference to the type's GC static data block. |

**Returns** `gcStaticBase` after ensuring the static constructor has run.

### CheckStaticClassConstructionReturnThreadStaticBase

```csharp
public static nint CheckStaticClassConstructionReturnThreadStaticBase(
    ref StaticClassConstructionContext context,
    nint threadStaticBase
)
```

Runs the pending static constructor in `context` if needed and returns `threadStaticBase`.

| Parameter | Description |
| --- | --- |
| `context` | Per-type static constructor context in writable static data. |
| `threadStaticBase` | Address of the thread-static data block. |

**Returns** `threadStaticBase` after ensuring the static constructor has run.

## Private members

### RunClassConstructor

```csharp
private static void RunClassConstructor(
    ref StaticClassConstructionContext context
)
```

Invokes the native static constructor pointer once and clears it prior to invocation to prevent re-entrancy loops.

| Parameter | Description |
| --- | --- |
| `context` | Per-type static constructor context. |
