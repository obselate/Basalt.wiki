[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.TrapFrame`

**Declared access** `internal`

Represents the saved ARM64 general-purpose and exception register frame pushed by boot_trap_arm64.S (304 bytes).

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `X0` | `ulong` | Saved X0 register. |
| `X1` | `ulong` | Saved X1 register. |
| `X2` | `ulong` | Saved X2 register. |
| `X3` | `ulong` | Saved X3 register. |
| `X4` | `ulong` | Saved X4 register. |
| `X5` | `ulong` | Saved X5 register. |
| `X6` | `ulong` | Saved X6 register. |
| `X7` | `ulong` | Saved X7 register. |
| `X8` | `ulong` | Saved X8 register. |
| `X9` | `ulong` | Saved X9 register. |
| `X10` | `ulong` | Saved X10 register. |
| `X11` | `ulong` | Saved X11 register. |
| `X12` | `ulong` | Saved X12 register. |
| `X13` | `ulong` | Saved X13 register. |
| `X14` | `ulong` | Saved X14 register. |
| `X15` | `ulong` | Saved X15 register. |
| `X16` | `ulong` | Saved X16 register. |
| `X17` | `ulong` | Saved X17 register. |
| `X18` | `ulong` | Saved X18 platform register. |
| `X19` | `ulong` | Saved X19 callee-saved register. |
| `X20` | `ulong` | Saved X20 callee-saved register. |
| `X21` | `ulong` | Saved X21 callee-saved register. |
| `X22` | `ulong` | Saved X22 callee-saved register. |
| `X23` | `ulong` | Saved X23 callee-saved register. |
| `X24` | `ulong` | Saved X24 callee-saved register. |
| `X25` | `ulong` | Saved X25 callee-saved register. |
| `X26` | `ulong` | Saved X26 callee-saved register. |
| `X27` | `ulong` | Saved X27 callee-saved register. |
| `X28` | `ulong` | Saved X28 callee-saved register. |
| `X29` | `ulong` | Saved X29 frame pointer register. |
| `X30` | `ulong` | Saved X30 link register. |
| `SpEl0` | `ulong` | Saved EL0 stack pointer (SP_EL0). |
| `Elr` | `ulong` | Saved exception link register (ELR_EL1). |
| `Spsr` | `ulong` | Saved program status register (SPSR_EL1). |
| `Esr` | `ulong` | Captured exception syndrome register (ESR_EL1). |
| `Far` | `ulong` | Captured fault address register (FAR_EL1). |
| `Vector` | `ulong` | Normalized trap vector identifier supplied by the vector table entry. |
| `Padding` | `ulong` | 16-byte alignment padding. |
