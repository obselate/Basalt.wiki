[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `Internal.Runtime.CompilerHelpers.ThrowHelpers`

**Declared access** `public`

Provides deterministic fail-fast trap stubs for compiler-emitted exception throw helpers.

## Public members

[ThrowNullReferenceException](#thrownullreferenceexception) / [ThrowIndexOutOfRangeException](#throwindexoutofrangeexception) / [ThrowInvalidCastException](#throwinvalidcastexception) / [ThrowOverflowException](#throwoverflowexception) / [ThrowDivideByZeroException](#throwdividebyzeroexception) / [ThrowArrayTypeMismatchException](#throwarraytypemismatchexception) / [ThrowArgumentException](#throwargumentexception) / [ThrowArgumentOutOfRangeException](#throwargumentoutofrangeexception) / [ThrowNotSupportedException](#thrownotsupportedexception) / [ThrowPlatformNotSupportedException](#throwplatformnotsupportedexception) / [ThrowBadImageFormatException](#throwbadimageformatexception) / [ThrowTypeLoadException](#throwtypeloadexception) / [ThrowTypeLoadExceptionWithArgument](#throwtypeloadexceptionwithargument) / [ThrowMissingMethodException](#throwmissingmethodexception) / [ThrowMissingFieldException](#throwmissingfieldexception) / [ThrowInvalidProgramException](#throwinvalidprogramexception)

### ThrowNullReferenceException

```csharp
public static void ThrowNullReferenceException()
```

Halts execution on a null reference violation.

### ThrowIndexOutOfRangeException

```csharp
public static void ThrowIndexOutOfRangeException()
```

Halts execution on a bounds violation.

### ThrowInvalidCastException

```csharp
public static void ThrowInvalidCastException()
```

Halts execution on an invalid cast.

### ThrowOverflowException

```csharp
public static void ThrowOverflowException()
```

Halts execution on a checked arithmetic overflow.

### ThrowDivideByZeroException

```csharp
public static void ThrowDivideByZeroException()
```

Halts execution on integer division by zero.

### ThrowArrayTypeMismatchException

```csharp
public static void ThrowArrayTypeMismatchException()
```

Halts execution on an array element type mismatch.

### ThrowArgumentException

```csharp
public static void ThrowArgumentException()
```

Halts execution on an invalid argument.

### ThrowArgumentOutOfRangeException

```csharp
public static void ThrowArgumentOutOfRangeException()
```

Halts execution on an out-of-range argument.

### ThrowNotSupportedException

```csharp
public static void ThrowNotSupportedException()
```

Halts execution on an unsupported operation.

### ThrowPlatformNotSupportedException

```csharp
public static void ThrowPlatformNotSupportedException()
```

Halts execution on a platform-unsupported operation.

### ThrowBadImageFormatException

```csharp
public static void ThrowBadImageFormatException(ExceptionStringID id)
```

Halts execution on a bad image format diagnostic.

| Parameter | Description |
| --- | --- |
| `id` | Exception string identifier. |

### ThrowTypeLoadException

```csharp
public static void ThrowTypeLoadException(
    ExceptionStringID id,
    string className,
    string typeName
)
```

Halts execution on a type load failure.

| Parameter | Description |
| --- | --- |
| `id` | Exception string identifier. |
| `className` | Unresolved class name. |
| `typeName` | Unresolved type name. |

### ThrowTypeLoadExceptionWithArgument

```csharp
public static void ThrowTypeLoadExceptionWithArgument(
    ExceptionStringID id,
    string className,
    string typeName,
    string messageArg
)
```

Halts execution on a parameterized type load failure.

| Parameter | Description |
| --- | --- |
| `id` | Exception string identifier. |
| `className` | Unresolved class name. |
| `typeName` | Unresolved type name. |
| `messageArg` | Diagnostic argument string. |

### ThrowMissingMethodException

```csharp
public static void ThrowMissingMethodException(
    ExceptionStringID id,
    string methodName
)
```

Halts execution on a missing method diagnostic.

| Parameter | Description |
| --- | --- |
| `id` | Exception string identifier. |
| `methodName` | Missing method name. |

### ThrowMissingFieldException

```csharp
public static void ThrowMissingFieldException(
    ExceptionStringID id,
    string fieldName
)
```

Halts execution on a missing field diagnostic.

| Parameter | Description |
| --- | --- |
| `id` | Exception string identifier. |
| `fieldName` | Missing field name. |

### ThrowInvalidProgramException

```csharp
public static void ThrowInvalidProgramException(ExceptionStringID id)
```

Halts execution on an invalid program diagnostic.

| Parameter | Description |
| --- | --- |
| `id` | Exception string identifier. |

## Private members

### HaltForever

```csharp
private static void HaltForever()
```

Triggers a deterministic null-guard hardware page fault when an unrecoverable throw helper executes.
