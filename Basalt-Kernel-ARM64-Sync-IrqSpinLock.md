[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Sync.IrqSpinLock`

**Declared access** `internal`

Provides IRQ-saving FIFO ticket spinlock acquisition with runtime lock-order verification and IPI shootdown polling.

## Internal members

[Acquire](#acquire) / [AcquireWithIrqsDisabled](#acquirewithirqsdisabled) / [AcquireWithIrqsDisabled (2)](#acquirewithirqsdisabled-2) / [ReleaseWithIrqsDisabled](#releasewithirqsdisabled) / [ReleaseWithIrqsDisabled (2)](#releasewithirqsdisabled-2) / [Release](#release) / [AcquirePairCanonical](#acquirepaircanonical) / [ReleasePairCanonical](#releasepaircanonical)

### Acquire

```csharp
internal static SpinLockToken Acquire(TicketSpinLock* lockObj, LockRank rank)
```

Disables local interrupts, verifies strict `rank` ordering, and acquires `lockObj`.

| Parameter | Description |
| --- | --- |
| `lockObj` | Pointer to the target [`TicketSpinLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-TicketSpinLock). |
| `rank` | Mandatory acquisition rank checked against currently held locks on this core. |

**Returns** A [`SpinLockToken`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-SpinLockToken) that must be passed to [`IrqSpinLock.Release`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-IrqSpinLock#release).

### AcquireWithIrqsDisabled

```csharp
internal static byte AcquireWithIrqsDisabled(
    TicketSpinLock* lockObj,
    LockRank rank
)
```

Acquires `lockObj` when local interrupts are already disabled by hardware SYSCALL entry.

| Parameter | Description |
| --- | --- |
| `lockObj` | Pointer to the target [`TicketSpinLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-TicketSpinLock). |
| `rank` | Mandatory acquisition rank checked against currently held locks on this core. |

**Returns** Prior held lock rank mask to pass to [`IrqSpinLock.ReleaseWithIrqsDisabled`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-IrqSpinLock#releasewithirqsdisabled).

### AcquireWithIrqsDisabled (2)

```csharp
internal static byte AcquireWithIrqsDisabled(
    TicketSpinLock* lockObj,
    LockRank rank,
    ref byte heldRankMask
)
```

Acquires `lockObj` with interrupts already disabled using a direct reference to the current core's rank mask.

| Parameter | Description |
| --- | --- |
| `lockObj` | Pointer to the target [`TicketSpinLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-TicketSpinLock). |
| `rank` | Mandatory acquisition rank checked against `heldRankMask`. |
| `heldRankMask` | Direct reference to the active core's held lock rank mask. |

**Returns** Prior held lock rank mask to pass to [`IrqSpinLock.ReleaseWithIrqsDisabled`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-IrqSpinLock#releasewithirqsdisabled-2).

### ReleaseWithIrqsDisabled

```csharp
internal static void ReleaseWithIrqsDisabled(
    TicketSpinLock* lockObj,
    byte previousRankMask
)
```

Releases `lockObj` acquired via [`IrqSpinLock.AcquireWithIrqsDisabled`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-IrqSpinLock#acquirewithirqsdisabled) without altering RFLAGS.IF.

| Parameter | Description |
| --- | --- |
| `lockObj` | Pointer to the held [`TicketSpinLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-TicketSpinLock). |
| `previousRankMask` | Prior held lock rank mask returned by [`IrqSpinLock.AcquireWithIrqsDisabled`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-IrqSpinLock#acquirewithirqsdisabled). |

### ReleaseWithIrqsDisabled (2)

```csharp
internal static void ReleaseWithIrqsDisabled(
    TicketSpinLock* lockObj,
    byte previousRankMask,
    ref byte heldRankMask
)
```

Releases `lockObj` acquired via [`IrqSpinLock.AcquireWithIrqsDisabled`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-IrqSpinLock#acquirewithirqsdisabled-2) using a direct rank mask reference.

| Parameter | Description |
| --- | --- |
| `lockObj` | Pointer to the held [`TicketSpinLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-TicketSpinLock). |
| `previousRankMask` | Prior held lock rank mask to restore. |
| `heldRankMask` | Direct reference to the active core's held lock rank mask. |

### Release

```csharp
internal static void Release(TicketSpinLock* lockObj, SpinLockToken token)
```

Releases `lockObj`, restores the prior held rank mask, and restores local interrupts.

| Parameter | Description |
| --- | --- |
| `lockObj` | Pointer to the held [`TicketSpinLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-TicketSpinLock). |
| `token` | Token returned by the matching [`IrqSpinLock.Acquire`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-IrqSpinLock#acquire) call. |

### AcquirePairCanonical

```csharp
internal static SpinLockToken AcquirePairCanonical(
    TicketSpinLock* first,
    TicketSpinLock* second,
    LockRank rank
)
```

Disables local interrupts, verifies monotonic `rank` and canonical address order, and acquires one or two peer locks at the same rank.

| Parameter | Description |
| --- | --- |
| `first` | Pointer to the lower-or-equal canonical [`TicketSpinLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-TicketSpinLock). |
| `second` | Pointer to the higher-or-equal canonical [`TicketSpinLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-TicketSpinLock). |
| `rank` | Mandatory acquisition rank checked against currently held locks on this core. |

**Returns** A [`SpinLockToken`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-SpinLockToken) that must be passed to [`IrqSpinLock.ReleasePairCanonical`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-IrqSpinLock#releasepaircanonical).

### ReleasePairCanonical

```csharp
internal static void ReleasePairCanonical(
    TicketSpinLock* first,
    TicketSpinLock* second,
    SpinLockToken token
)
```

Releases a canonical lock pair acquired by [`IrqSpinLock.AcquirePairCanonical`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-IrqSpinLock#acquirepaircanonical) and restores prior rank and IRQ state.

| Parameter | Description |
| --- | --- |
| `first` | Pointer to the lower-or-equal canonical [`TicketSpinLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-TicketSpinLock). |
| `second` | Pointer to the higher-or-equal canonical [`TicketSpinLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-TicketSpinLock). |
| `token` | Token returned by the matching [`IrqSpinLock.AcquirePairCanonical`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sync-IrqSpinLock#acquirepaircanonical) call. |
