[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Runtime.CompilerServices.Unsafe`

**Declared access** `public`

Provides compiler-intrinsic raw pointer and reference reinterpretation primitives.

## Public members

[AsRef](#asref) / [AsPointer](#aspointer) / [SizeOf](#sizeof) / [As](#as) / [As (2)](#as-2)

### AsRef

```csharp
public static T@ AsRef<T>(void* source)
```

Reinterprets a raw unmanaged pointer as a managed reference to `T`.

| Parameter | Description |
| --- | --- |
| `T` | The target value type. |
| `source` | The raw memory address. |

**Returns** A managed reference pointing to `source`.

### AsPointer

```csharp
public static void* AsPointer<T>(ref T value)
```

Obtains the raw memory address of a managed reference.

| Parameter | Description |
| --- | --- |
| `T` | The referenced value type. |
| `value` | The reference whose address is retrieved. |

**Returns** An unmanaged pointer to `value`.

### SizeOf

```csharp
public static int SizeOf<T>()
```

Returns the unmanaged byte size of `T`.

| Parameter | Description |
| --- | --- |
| `T` | The type whose size is queried. |

**Returns** The size of `T` in bytes.

### As

```csharp
public static T As<T>(object o)
```

Reinterprets a managed object reference as `T` without runtime type checking.

| Parameter | Description |
| --- | --- |
| `T` | Destination reference type. |
| `o` | Source object reference. |

**Returns** The reinterpreted object reference.

### As (2)

```csharp
public static TTo@ As<TFrom, TTo>(ref TFrom source)
```

Reinterprets a managed reference from `TFrom` to `TTo`.

| Parameter | Description |
| --- | --- |
| `TFrom` | Source element type. |
| `TTo` | Destination element type. |
| `source` | Reference to reinterpret. |

**Returns** The reinterpreted managed reference.
