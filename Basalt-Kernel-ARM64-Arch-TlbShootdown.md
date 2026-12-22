[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.TlbShootdown`

**Declared access** `internal`

Implements hardware Inner-Shareable TLB invalidation across up to 1,024 ARM64 processors using TLBI VAALE1IS and VMALLE1IS.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `CompletedIpiAcks` | `ulong` | Cumulative count of remote CPU TLB invalidations completed across all broadcast shootdown rounds. |
| `ShootdownRounds` | `ulong` | Cumulative count of TLB shootdown rounds initiated. |

### ServicePendingIfTargeted

```csharp
internal static void ServicePendingIfTargeted()
```

No-op hook retained for spin-loop contract compatibility because ARMv8 TLBI IS broadcasts complete in hardware.

### HandleIpi

```csharp
internal static void HandleIpi()
```

No-op hook retained for interrupt dispatcher compatibility on ARM64.

### Shootdown

```csharp
internal static void Shootdown(
    CpuMask* activeCpuMask,
    ulong vaddr,
    bool fullFlush,
    uint pageCount
)
```

Executes an Inner-Shareable broadcast TLB invalidation covering the local core and all remote online cores in `activeCpuMask`.

| Parameter | Description |
| --- | --- |
| `activeCpuMask` | Multi-word bitmask of logical CPUs holding the affected address space, or null to target all online cores. |
| `vaddr` | Starting virtual address invalidated when `fullFlush` is false. |
| `fullFlush` | True to invalidate all EL1/EL0 TLB entries across the Inner Shareable domain. |
| `pageCount` | Number of contiguous 4 KB pages invalidated when `fullFlush` is false. |
