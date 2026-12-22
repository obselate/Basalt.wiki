[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.UIntPtr`

**Declared access** `public`

Represents a platform-sized unsigned pointer or handle.

## Public members

### Constructor

```csharp
public UIntPtr(void* value)
```

Initializes a new instance of [`UIntPtr`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-UIntPtr) from an unmanaged pointer.

| Parameter | Description |
| --- | --- |
| `value` | The raw pointer address. |

### Constructor (2)

```csharp
public UIntPtr(ulong value)
```

Initializes a new instance of [`UIntPtr`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-UIntPtr) from a 64-bit unsigned integer.

| Parameter | Description |
| --- | --- |
| `value` | The unsigned integer address. |

### ToPointer

```csharp
public void* ToPointer()
```

Converts this instance to an unmanaged pointer.

**Returns** The underlying raw pointer value.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_value` | `void*` | Stores the raw unsigned pointer value. |
