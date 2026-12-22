[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.Arm64.Arm64TrapDispatcher`

**Declared access** `internal`

Dispatches ARM64 EL1/EL0 synchronous exceptions and GICv3 IRQs (Generic Timer, SGIs, SMMUv3 SPI, and ITS LPIs).

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `ExternalInterruptCount` | `ulong` | Cumulative count of unexpected or spurious external interrupts observed. |

### SyncHandler

```csharp
internal static void SyncHandler(TrapFrame* frame, byte* savedFpSimd)
```

Handles non-SVC synchronous exceptions from EL0 and fatal synchronous traps from EL1.

| Parameter | Description |
| --- | --- |
| `frame` | Pointer to the 304-byte [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-TrapFrame) pushed by boot_trap_arm64.S. |
| `savedFpSimd` | Pointer to the 528-byte Q0..Q31+FPCR+FPSR state saved on entry. |

### IrqHandler

```csharp
internal static void IrqHandler(TrapFrame* frame, byte* savedFpSimd)
```

Handles all GICv3 Group-1 interrupts from EL0 and EL1 (Generic Timer PPI, Reschedule/Halt SGIs, SMMUv3 SPI, and ITS LPIs).

| Parameter | Description |
| --- | --- |
| `frame` | Pointer to the 304-byte [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-TrapFrame) pushed by boot_trap_arm64.S. |
| `savedFpSimd` | Pointer to the 528-byte Q0..Q31+FPCR+FPSR state saved on entry. |

## Private members

### NormalizeEl0FaultKind

```csharp
private static ulong NormalizeEl0FaultKind(uint ec)
```

Normalizes an ARM64 ESR_EL1 Exception Class from EL0 into Basalt's cross-architecture fault kind contract.

| Parameter | Description |
| --- | --- |
| `ec` | 6-bit ESR_EL1.EC exception class. |

**Returns** Normalized fault kind (14 for instruction/data aborts, 6 for illegal/unknown instruction, 13 for alignment/other).
