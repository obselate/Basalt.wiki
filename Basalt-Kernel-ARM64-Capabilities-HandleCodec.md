[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Capabilities.HandleCodec`

**Declared access** `internal`

Packs and unpacks 64-bit generational capability handle tokens.

## Internal members

[Pack](#pack) / [GetGeneration](#getgeneration) / [GetRights](#getrights) / [GetKind](#getkind) / [GetSlotIndex](#getslotindex)

### Pack

```csharp
internal static ulong Pack(
    uint generation,
    RightsMask rights,
    ObjectKind kind,
    uint slotIndex
)
```

Encodes generation, rights, object kind, and slot index into one 64-bit handle.

| Parameter | Description |
| --- | --- |
| `generation` | 32-bit slot generation counter. |
| `rights` | 8-bit rights bitmask. |
| `kind` | 4-bit object kind tag. |
| `slotIndex` | 20-bit per-task handle table index. |

**Returns** The packed 64-bit capability handle.

### GetGeneration

```csharp
internal static uint GetGeneration(ulong handle)
```

Extracts the 32-bit generation counter from a packed capability handle.

| Parameter | Description |
| --- | --- |
| `handle` | The packed 64-bit handle. |

**Returns** The encoded generation counter.

### GetRights

```csharp
internal static RightsMask GetRights(ulong handle)
```

Extracts the permission bitmask from a packed capability handle.

| Parameter | Description |
| --- | --- |
| `handle` | The packed 64-bit handle. |

**Returns** The encoded rights mask.

### GetKind

```csharp
internal static ObjectKind GetKind(ulong handle)
```

Extracts the object kind tag from a packed capability handle.

| Parameter | Description |
| --- | --- |
| `handle` | The packed 64-bit handle. |

**Returns** The encoded object kind.

### GetSlotIndex

```csharp
internal static uint GetSlotIndex(ulong handle)
```

Extracts the 20-bit per-task slot index from a packed capability handle.

| Parameter | Description |
| --- | --- |
| `handle` | The packed 64-bit handle. |

**Returns** The zero-based slot index.
