[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Runtime.TypeCast`

**Declared access** `public`

Provides allocation-free runtime type checking, safe casting, and reference array store helpers for NativeAOT.

## Public members

[GetObjectMethodTable](#getobjectmethodtable) / [IsInstanceOfClass](#isinstanceofclass) / [IsInstanceOfInterface](#isinstanceofinterface) / [IsInstanceOfAny](#isinstanceofany) / [IsInstanceOfArray](#isinstanceofarray) / [CheckCastArray](#checkcastarray) / [CheckCastClass](#checkcastclass) / [CheckCastClassSpecial](#checkcastclassspecial) / [CheckCastAny](#checkcastany) / [CheckCastInterface](#checkcastinterface) / [StelemRef](#stelemref) / [StelemRef_Helper](#stelemref_helper) / [LdelemaRef](#ldelemaref)

### GetObjectMethodTable

```csharp
public static MethodTable* GetObjectMethodTable(object obj)
```

Extracts the runtime [`MethodTable`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-Internal-Runtime-MethodTable) pointer from a non-null managed object.

| Parameter | Description |
| --- | --- |
| `obj` | Non-null managed object reference. |

**Returns** Pointer to the object's MethodTable header.

### IsInstanceOfClass

```csharp
public static object IsInstanceOfClass(MethodTable* targetType, object obj)
```

Tests whether `obj` is an instance of class `targetType` by walking the base chain.

| Parameter | Description |
| --- | --- |
| `targetType` | Target class MethodTable pointer. |
| `obj` | Candidate object reference (may be null). |

**Returns** `obj` when assignable, or null otherwise.

### IsInstanceOfInterface

```csharp
public static object IsInstanceOfInterface(MethodTable* targetType, object obj)
```

Tests whether `obj` implements interface `targetType`.

| Parameter | Description |
| --- | --- |
| `targetType` | Target interface MethodTable pointer. |
| `obj` | Candidate object reference (may be null). |

**Returns** `obj` when the object implements `targetType`, or null otherwise.

### IsInstanceOfAny

```csharp
public static object IsInstanceOfAny(MethodTable* targetType, object obj)
```

Tests whether `obj` is assignable to any class, array, or interface `targetType`.

| Parameter | Description |
| --- | --- |
| `targetType` | Target MethodTable pointer. |
| `obj` | Candidate object reference (may be null). |

**Returns** `obj` when assignable, or null otherwise.

### IsInstanceOfArray

```csharp
public static object IsInstanceOfArray(MethodTable* targetType, object obj)
```

Tests whether `obj` is an array assignable to `targetType`.

| Parameter | Description |
| --- | --- |
| `targetType` | Target array MethodTable pointer. |
| `obj` | Candidate object reference (may be null). |

**Returns** `obj` when assignable, or null otherwise.

### CheckCastArray

```csharp
public static object CheckCastArray(MethodTable* targetType, object obj)
```

Casts `obj` to array type `targetType`, trapping on mismatch for non-null objects.

| Parameter | Description |
| --- | --- |
| `targetType` | Target array MethodTable pointer. |
| `obj` | Source object reference. |

**Returns** `obj` when null or assignable.

### CheckCastClass

```csharp
public static object CheckCastClass(MethodTable* targetType, object obj)
```

Casts `obj` to class `targetType`, trapping on mismatch for non-null objects.

| Parameter | Description |
| --- | --- |
| `targetType` | Target class MethodTable pointer. |
| `obj` | Source object reference. |

**Returns** `obj` when null or assignable.

### CheckCastClassSpecial

```csharp
public static object CheckCastClassSpecial(MethodTable* targetType, object obj)
```

Casts `obj` to class `targetType` using the .NET 11 special cast helper signature.

| Parameter | Description |
| --- | --- |
| `targetType` | Target class MethodTable pointer. |
| `obj` | Source object reference. |

**Returns** `obj` when null or assignable.

### CheckCastAny

```csharp
public static object CheckCastAny(MethodTable* targetType, object obj)
```

Casts `obj` to any class or interface `targetType`.

| Parameter | Description |
| --- | --- |
| `targetType` | Target MethodTable pointer. |
| `obj` | Source object reference. |

**Returns** `obj` when null or assignable.

### CheckCastInterface

```csharp
public static object CheckCastInterface(MethodTable* targetType, object obj)
```

Casts `obj` to interface `targetType`.

| Parameter | Description |
| --- | --- |
| `targetType` | Target interface MethodTable pointer. |
| `obj` | Source object reference. |

**Returns** `obj` when null or implementing `targetType`.

### StelemRef

```csharp
public static void StelemRef(object[] array, nint index, object obj)
```

Performs a bounds-checked and type-checked reference array element store.

| Parameter | Description |
| --- | --- |
| `array` | Target reference array instance. |
| `index` | Zero-based element index. |
| `obj` | Reference value to store (may be null). |

### StelemRef_Helper

```csharp
public static void StelemRef_Helper(
    ref object element,
    MethodTable* elementType,
    object obj
)
```

Performs a type-checked reference store into an already-indexed array element slot.

| Parameter | Description |
| --- | --- |
| `element` | Managed reference to the target array element slot. |
| `elementType` | Expected array element MethodTable pointer. |
| `obj` | Reference value to store (may be null). |

### LdelemaRef

```csharp
public static object@ LdelemaRef(object[] array, nint index, MethodTable* type)
```

Returns a type-checked managed reference to an element of a reference array.

| Parameter | Description |
| --- | --- |
| `array` | Target reference array instance. |
| `index` | Zero-based element index. |
| `type` | Expected element MethodTable pointer. |

**Returns** Managed reference to the requested array slot.

## Private members

### AreTypesAssignable

```csharp
private static bool AreTypesAssignable(MethodTable* srcMt, MethodTable* dstMt)
```

Determines whether runtime type `srcMt` is assignable to `dstMt`.

| Parameter | Description |
| --- | --- |
| `srcMt` | Concrete source object MethodTable pointer. |
| `dstMt` | Target class, interface, or array MethodTable pointer. |

**Returns** True when `srcMt` is assignable to `dstMt`.
