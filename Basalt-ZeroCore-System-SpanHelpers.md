[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.SpanHelpers`

**Declared access** `internal`

Provides span memory primitives referenced directly by the NativeAOT compiler.

## Internal members

### Memmove

```csharp
internal static void Memmove(ref byte dest, ref byte src, nuint len)
```

Copies bytes between potentially overlapping span buffers.

| Parameter | Description |
| --- | --- |
| `dest` | First destination byte. |
| `src` | First source byte. |
| `len` | Number of bytes to copy. |

### ClearWithoutReferences

```csharp
internal static void ClearWithoutReferences(ref byte b, nuint byteLength)
```

Clears unmanaged memory without managed object references.

| Parameter | Description |
| --- | --- |
| `b` | First byte to clear. |
| `byteLength` | Number of bytes to clear. |

### ClearWithReferences

```csharp
internal static void ClearWithReferences(ref nint ip, nuint pointerSizeLength)
```

Clears pointer-sized slots in zero-GC storage.

| Parameter | Description |
| --- | --- |
| `ip` | First pointer-sized slot to clear. |
| `pointerSizeLength` | Number of pointer-sized slots to zero. |

### Fill

```csharp
internal static void Fill(ref byte refData, nuint numBytes, byte value)
```

Fills a contiguous byte range with a constant byte value.

| Parameter | Description |
| --- | --- |
| `refData` | First byte to fill. |
| `numBytes` | Number of bytes to fill. |
| `value` | Byte value written to each slot. |
