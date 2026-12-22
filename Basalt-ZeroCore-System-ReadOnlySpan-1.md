[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.ReadOnlySpan<T>`

**Declared access** `public`

Represents a contiguous, read-only memory view over unmanaged elements.

**Type parameter** `T` The unmanaged element type.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `Length` | `int` | `get` | Gets the number of elements in the span. |
| `Item[index]` | `T@` | `get` | Gets a bounds-checked read-only reference to the element at the specified zero-based index. `index` Zero-based element index. Returns A read-only reference to the indexed element. |

[Constructor](#constructor) / [Constructor (2)](#constructor-2) / [Slice](#slice) / [Slice (2)](#slice-2) / [CopyTo](#copyto)

### Constructor

```csharp
public ReadOnlySpan(T* pointer, int length)
```

Initializes a new [`ReadOnlySpan`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-ReadOnlySpan-1) over raw unmanaged memory.

| Parameter | Description |
| --- | --- |
| `pointer` | Pointer to the first element. |
| `length` | Number of elements in the span. |

### Constructor (2)

```csharp
public ReadOnlySpan(void* pointer, int length)
```

Initializes a new [`ReadOnlySpan`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-ReadOnlySpan-1) over raw untyped unmanaged memory matching the BCL constructor signature.

| Parameter | Description |
| --- | --- |
| `pointer` | Untyped pointer to the first element. |
| `length` | Number of elements in the span. |

### Slice

```csharp
public ReadOnlySpan<T> Slice(int start)
```

Returns a bounds-checked read-only sub-span beginning at `start`.

| Parameter | Description |
| --- | --- |
| `start` | Zero-based starting element index. |

**Returns** A read-only slice from `start` through the end of this span.

### Slice (2)

```csharp
public ReadOnlySpan<T> Slice(int start, int length)
```

Returns a bounds-checked read-only sub-span beginning at `start` with `length` elements.

| Parameter | Description |
| --- | --- |
| `start` | Zero-based starting element index. |
| `length` | Number of elements in the resulting slice. |

**Returns** The requested read-only slice.

### CopyTo

```csharp
public void CopyTo(Span<T> destination)
```

Copies all elements of this read-only span into `destination`.

| Parameter | Description |
| --- | --- |
| `destination` | Target mutable span with length at least [`ReadOnlySpan.Length`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-ReadOnlySpan-1). |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_pointer` | `T*` | Pointer to the first element of the read-only span. |
| `_length` | `int` | Number of elements accessible through the read-only span. |
