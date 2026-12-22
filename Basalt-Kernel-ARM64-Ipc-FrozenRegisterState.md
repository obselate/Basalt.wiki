[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Ipc.FrozenRegisterState`

**Declared access** `internal`

Stores the architecture-neutral 176-byte register payload embedded inside [`FrozenTaskSnapshot`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-FrozenTaskSnapshot).

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Rax` | `ulong` | Primary return register (x86_64 RAX, ARM64 X0). |
| `Rcx` | `ulong` | Counter or link register (x86_64 RCX, ARM64 X30). |
| `Rdx` | `ulong` | Secondary return register (x86_64 RDX, ARM64 X1). |
| `Rbx` | `ulong` | Callee-saved register 0 (x86_64 RBX, ARM64 X19). |
| `Rbp` | `ulong` | Frame pointer register (x86_64 RBP, ARM64 X29). |
| `Rsi` | `ulong` | Argument register 1 (x86_64 RSI, ARM64 X2). |
| `Rdi` | `ulong` | Argument register 0 (x86_64 RDI, ARM64 X3). |
| `R8` | `ulong` | General register 8 (x86_64 R8, ARM64 X4). |
| `R9` | `ulong` | General register 9 (x86_64 R9, ARM64 X5). |
| `R10` | `ulong` | General register 10 (x86_64 R10, ARM64 X6). |
| `R11` | `ulong` | General register 11 (x86_64 R11, ARM64 X7). |
| `R12` | `ulong` | Callee-saved register 1 (x86_64 R12, ARM64 X20). |
| `R13` | `ulong` | Callee-saved register 2 (x86_64 R13, ARM64 X21). |
| `R14` | `ulong` | Callee-saved register 3 (x86_64 R14, ARM64 X22). |
| `R15` | `ulong` | Callee-saved register 4 (x86_64 R15, ARM64 X23). |
| `Vector` | `ulong` | Normalized hardware exception vector or fault class. |
| `ErrorCode` | `ulong` | Hardware error code or exception syndrome value. |
| `Rip` | `ulong` | Faulting or interrupted instruction pointer (x86_64 RIP, ARM64 ELR_EL1). |
| `Cs` | `ulong` | Code segment selector (x86_64 CS) or 0 on ARM64. |
| `Rflags` | `ulong` | Processor status flags (x86_64 RFLAGS, ARM64 SPSR_EL1). |
| `Rsp` | `ulong` | User stack pointer (x86_64 RSP, ARM64 SP_EL0). |
| `Ss` | `ulong` | Stack segment selector (x86_64 SS) or 0 on ARM64. |
