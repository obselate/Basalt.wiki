[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.CpuMask`

**Declared access** `internal`

Represents a multi-word logical processor bitmask supporting up to 1,024 CPUs with zero-XMM integer operations.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `MaxCpus` | `int` | Maximum number of logical processors representable in one bitmask. |
| `WordCount` | `int` | Number of 64-bit bitmask words backing [`CpuMask.MaxCpus`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuMask) logical processors. |
| `Words` | `CpuMask.<Words>e__FixedBuffer` | Sixteen 64-bit bitmask words covering logical processors 0 through 1023. |

[ActiveWordCount](#activewordcount) / [Clear](#clear) / [SetAllOnline](#setallonline) / [AtomicSet](#atomicset) / [AtomicClear](#atomicclear) / [AtomicTest](#atomictest) / [Test](#test) / [IsEmptyFenced](#isemptyfenced) / [IsAnySet](#isanyset) / [OrFencedInto](#orfencedinto) / [HasAnyOtherCpuFenced](#hasanyothercpufenced)

### ActiveWordCount

```csharp
internal static int ActiveWordCount(uint cpuCount)
```

Computes the active 64-bit word count covering `cpuCount` logical processors.

| Parameter | Description |
| --- | --- |
| `cpuCount` | Online logical processor count. |

**Returns** Word count in the inclusive range 1 to [`CpuMask.WordCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuMask).

### Clear

```csharp
internal static void Clear(CpuMask* mask, int wordCount)
```

Clears `wordCount` words of `mask` using an explicit integer loop with zero XMM registers.

| Parameter | Description |
| --- | --- |
| `mask` | Target CPU bitmask. |
| `wordCount` | Number of 64-bit words to clear. |

### SetAllOnline

```csharp
internal static void SetAllOnline(CpuMask* mask, uint cpuCount)
```

Sets bits 0 through `cpuCount` minus one in `mask`.

| Parameter | Description |
| --- | --- |
| `mask` | Target CPU bitmask. |
| `cpuCount` | Number of logical processors to mark present. |

### AtomicSet

```csharp
internal static void AtomicSet(CpuMask* mask, uint cpuId)
```

Atomically sets the bit corresponding to `cpuId`.

| Parameter | Description |
| --- | --- |
| `mask` | Target CPU bitmask. |
| `cpuId` | Zero-based logical processor identifier. |

### AtomicClear

```csharp
internal static void AtomicClear(CpuMask* mask, uint cpuId)
```

Atomically clears the bit corresponding to `cpuId`.

| Parameter | Description |
| --- | --- |
| `mask` | Target CPU bitmask. |
| `cpuId` | Zero-based logical processor identifier. |

### AtomicTest

```csharp
internal static bool AtomicTest(CpuMask* mask, uint cpuId)
```

Atomically tests whether the bit for `cpuId` is set using acquire semantics.

| Parameter | Description |
| --- | --- |
| `mask` | Source CPU bitmask. |
| `cpuId` | Zero-based logical processor identifier. |

**Returns** True when the processor bit is set.

### Test

```csharp
internal static bool Test(CpuMask* mask, uint cpuId)
```

Tests whether the bit for `cpuId` is set in a local snapshot.

| Parameter | Description |
| --- | --- |
| `mask` | Source CPU bitmask snapshot. |
| `cpuId` | Zero-based logical processor identifier. |

**Returns** True when the processor bit is set.

### IsEmptyFenced

```csharp
internal static bool IsEmptyFenced(CpuMask* mask, int wordCount)
```

Performs a fenced read across `wordCount` words and returns true when every bit is zero.

| Parameter | Description |
| --- | --- |
| `mask` | Source CPU bitmask. |
| `wordCount` | Number of active words to inspect. |

**Returns** True when no processor bit is set.

### IsAnySet

```csharp
internal static bool IsAnySet(CpuMask* mask, int wordCount)
```

Reports whether any active word in a local snapshot contains a set bit.

| Parameter | Description |
| --- | --- |
| `mask` | Source CPU bitmask snapshot. |
| `wordCount` | Number of active words to inspect. |

**Returns** True when at least one processor bit is set.

### OrFencedInto

```csharp
internal static void OrFencedInto(CpuMask* dst, CpuMask* src, int wordCount)
```

Fenced-reads `src` and ORs all active words into `dst`.

| Parameter | Description |
| --- | --- |
| `dst` | Destination cumulative bitmask. |
| `src` | Source atomic bitmask. |
| `wordCount` | Number of active words to merge. |

### HasAnyOtherCpuFenced

```csharp
internal static bool HasAnyOtherCpuFenced(
    CpuMask* mask,
    uint excludeCpuId,
    int wordCount
)
```

Performs a fenced read across `wordCount` words and reports whether any CPU other than `excludeCpuId` is set.

| Parameter | Description |
| --- | --- |
| `mask` | Source atomic CPU bitmask. |
| `excludeCpuId` | Logical processor index excluded from the check, or [`CpuMask.MaxCpus`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuMask) to exclude none. |
| `wordCount` | Number of active words to inspect. |

**Returns** True when at least one other logical processor bit is set.
