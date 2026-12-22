[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.TlbShootdown`

**Declared access** `internal`

Implements deadlock-free synchronous cross-core IPI TLB shootdowns across up to 1,024 CPUs.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `CompletedIpiAcks` | `ulong` | Cumulative count of remote CPU acknowledgements completed across all cross-core shootdown rounds. |
| `ShootdownRounds` | `ulong` | Cumulative count of cross-core shootdown rounds initiated. |

### ServicePendingIfTargeted

```csharp
internal static void ServicePendingIfTargeted()
```

Checks whether this core has a pending shootdown bit and immediately flushes its local TLB if targeted.

### HandleIpi

```csharp
internal static void HandleIpi()
```

Handles an incoming [`LocalApic.VectorTlbShootdown`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-X86-64-LocalApic) IPI on the target core with IF already clear.

### Shootdown

```csharp
internal static void Shootdown(
    CpuMask* activeCpuMask,
    ulong vaddr,
    bool fullFlush,
    uint pageCount
)
```

Flushes the local TLB and synchronously invalidates every remote online core present in `activeCpuMask`.

| Parameter | Description |
| --- | --- |
| `activeCpuMask` | Multi-word bitmask of logical CPUs holding the affected address space, or null to target all online cores. |
| `vaddr` | Starting virtual address invalidated when `fullFlush` is false. |
| `fullFlush` | True to reload CR3 across all targeted cores. |
| `pageCount` | Number of contiguous 4 KB pages to invalidate when `fullFlush` is false. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_busy` | `uint` | Atomic serialization guard ensuring one active cross-core shootdown round at a time. |
| `_pendingCpuMask` | `CpuMask` | Multi-word bitmask of logical CPUs that must still flush their local TLB before the current shootdown completes. |
| `_targetVaddr` | `ulong` | Starting virtual page address for range INVLPG or INVPCID shootdowns. |
| `_targetPageCount` | `uint` | Number of contiguous 4 KB pages to invalidate starting at [`TlbShootdown._targetVaddr`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-TlbShootdown). |
| `_fullFlush` | `uint` | Non-zero when remote cores must reload CR3 rather than executing range invalidations. |

### FlushLocalTlbForShootdown

```csharp
private static void FlushLocalTlbForShootdown(
    CpuLocalData* cpu,
    ulong vaddr,
    uint pageCount,
    bool fullFlush
)
```

Flushes local TLB entries on the executing processor honoring PCID, INVPCID, range invalidation, and paired KPTI user roots.

| Parameter | Description |
| --- | --- |
| `cpu` | Executing processor's [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64-Arch-CpuLocalData) slot, or null during early boot. |
| `vaddr` | Starting virtual address when `fullFlush` is false. |
| `pageCount` | Number of contiguous 4 KB pages to invalidate when `fullFlush` is false. |
| `fullFlush` | True to invalidate all non-global contexts on this processor. |

### ServicePendingNoIrqToggle

```csharp
private static void ServicePendingNoIrqToggle()
```

Services a pending shootdown bit for this core assuming maskable interrupts are already disabled.
