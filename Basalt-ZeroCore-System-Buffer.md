[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Buffer`

**Declared access** `public`

Provides overlap-safe block copy and zeroing routines required by NativeAOT code generation.

## Internal members

### Memmove

```csharp
internal static void Memmove(ref byte dest, ref byte src, nuint len)
```

Copies `len` bytes from `src` to `dest`, handling overlapping ranges safely.

| Parameter | Description |
| --- | --- |
| `dest` | First destination byte. |
| `src` | First source byte. |
| `len` | Number of bytes to copy. |

### BulkMoveWithWriteBarrier

```csharp
internal static void BulkMoveWithWriteBarrier(
    ref byte destination,
    ref byte source,
    nuint byteCount
)
```

Performs a bulk byte copy without GC write barriers in the zero-GC kernel.

| Parameter | Description |
| --- | --- |
| `destination` | First destination byte. |
| `source` | First source byte. |
| `byteCount` | Number of bytes to move. |

### ZeroMemory

```csharp
internal static void ZeroMemory(ref byte b, nuint byteLength)
```

Zeroes `byteLength` contiguous bytes starting at `b`.

| Parameter | Description |
| --- | --- |
| `b` | First byte to clear. |
| `byteLength` | Number of bytes to zero. |
