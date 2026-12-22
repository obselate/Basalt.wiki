[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.TrapFrame`

**Declared access** `internal`

Represents the saved general-purpose register and CPU interrupt frame layout pushed by boot_trap.S.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Rax` | `ulong` | Saved RAX register. |
| `Rcx` | `ulong` | Saved RCX register. |
| `Rdx` | `ulong` | Saved RDX register. |
| `Rbx` | `ulong` | Saved RBX register. |
| `Rbp` | `ulong` | Saved RBP register. |
| `Rsi` | `ulong` | Saved RSI register. |
| `Rdi` | `ulong` | Saved RDI register. |
| `R8` | `ulong` | Saved R8 register. |
| `R9` | `ulong` | Saved R9 register. |
| `R10` | `ulong` | Saved R10 register. |
| `R11` | `ulong` | Saved R11 register. |
| `R12` | `ulong` | Saved R12 register. |
| `R13` | `ulong` | Saved R13 register. |
| `R14` | `ulong` | Saved R14 register. |
| `R15` | `ulong` | Saved R15 register. |
| `Vector` | `ulong` | Hardware interrupt or exception vector number (0..255). |
| `ErrorCode` | `ulong` | CPU-pushed hardware error code, or 0 for exceptions without an error code. |
| `Rip` | `ulong` | Faulting or interrupted instruction pointer. |
| `Cs` | `ulong` | Code segment selector at the time of the trap. |
| `Rflags` | `ulong` | RFLAGS register saved by the CPU. |
| `Rsp` | `ulong` | Stack pointer saved by the CPU. |
| `Ss` | `ulong` | Stack segment selector saved by the CPU. |
