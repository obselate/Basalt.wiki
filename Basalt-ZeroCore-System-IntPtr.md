[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.IntPtr`

**Declared access** `public`

Represents a platform-sized signed pointer or handle.

## Public members

### Constructor

```csharp
public IntPtr(void* value)
```

Initializes a new instance of [`IntPtr`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-IntPtr) from an unmanaged pointer.

| Parameter | Description |
| --- | --- |
| `value` | The raw pointer address. |

### Constructor (2)

```csharp
public IntPtr(long value)
```

Initializes a new instance of [`IntPtr`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-IntPtr) from a 64-bit signed integer.

| Parameter | Description |
| --- | --- |
| `value` | The signed integer address. |

### ToPointer

```csharp
public void* ToPointer()
```

Converts this instance to an unmanaged pointer.

**Returns** The underlying raw pointer value.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_value` | `void*` | Stores the raw pointer value. |
