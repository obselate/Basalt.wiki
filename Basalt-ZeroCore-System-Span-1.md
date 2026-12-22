[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Span<T>`

**Declared access** `public`

Represents a contiguous, bounds-tracked mutable memory view over unmanaged elements.

**Type parameter** `T` The unmanaged element type.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `Length` | `int` | `get` | Gets the number of elements in the span. |
| `Item[index]` | `T@` | `get` | Gets a bounds-checked mutable reference to the element at the specified zero-based index. `index` Zero-based element index. Returns A reference to the indexed element. |

[Constructor](#constructor) / [Constructor (2)](#constructor-2) / [Slice](#slice) / [Slice (2)](#slice-2) / [Clear](#clear) / [Fill](#fill) / [CopyTo](#copyto)

### Constructor

```csharp
public Span(T* pointer, int length)
```

Initializes a new [`Span`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-Span-1) over raw unmanaged memory.

| Parameter | Description |
| --- | --- |
| `pointer` | Pointer to the first element. |
| `length` | Number of elements in the span. |

### Constructor (2)

```csharp
public Span(void* pointer, int length)
```

Initializes a new [`Span`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-Span-1) over raw untyped unmanaged memory matching the BCL constructor signature.

| Parameter | Description |
| --- | --- |
| `pointer` | Untyped pointer to the first element. |
| `length` | Number of elements in the span. |

### Slice

```csharp
public Span<T> Slice(int start)
```

Returns a bounds-checked sub-span beginning at `start`.

| Parameter | Description |
| --- | --- |
| `start` | Zero-based starting element index. |

**Returns** A slice from `start` through the end of this span.

### Slice (2)

```csharp
public Span<T> Slice(int start, int length)
```

Returns a bounds-checked sub-span beginning at `start` with `length` elements.

| Parameter | Description |
| --- | --- |
| `start` | Zero-based starting element index. |
| `length` | Number of elements in the resulting slice. |

**Returns** The requested slice.

### Clear

```csharp
public void Clear()
```

Zero-fills every byte backing this span.

### Fill

```csharp
public void Fill(T value)
```

Fills every element in this span with `value`.

| Parameter | Description |
| --- | --- |
| `value` | Element value written to every slot. |

### CopyTo

```csharp
public void CopyTo(Span<T> destination)
```

Copies all elements of this span into `destination`.

| Parameter | Description |
| --- | --- |
| `destination` | Target span with length at least [`Span.Length`](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore-System-Span-1). |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_pointer` | `T*` | Pointer to the first element of the span. |
| `_length` | `int` | Number of elements accessible through the span. |
