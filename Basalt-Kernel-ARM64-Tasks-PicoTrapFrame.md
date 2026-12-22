[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Tasks.PicoTrapFrame`

**Declared access** `internal`

Represents the 160-byte Ring-3 VMO-mapped trap frame written by Ring 0 on every reflected Pico-process SYSCALL.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Rax` | `ulong` | Guest RAX value (foreign syscall number on trap entry, return value on resume). |
| `Rdx` | `ulong` | Guest RDX register value. |
| `Rcx` | `ulong` | Guest RCX value captured by hardware SYSCALL (equals return RIP). |
| `Rbx` | `ulong` | Guest RBX register value. |
| `Rbp` | `ulong` | Guest RBP register value. |
| `Rsi` | `ulong` | Guest RSI register value. |
| `Rdi` | `ulong` | Guest RDI register value. |
| `R8` | `ulong` | Guest R8 register value. |
| `R9` | `ulong` | Guest R9 register value. |
| `R10` | `ulong` | Guest R10 register value. |
| `R11` | `ulong` | Sanitized guest R11 register value (RFLAGS captured by hardware SYSCALL). |
| `R12` | `ulong` | Guest R12 register value. |
| `R13` | `ulong` | Guest R13 register value. |
| `R14` | `ulong` | Guest R14 register value. |
| `R15` | `ulong` | Guest R15 register value. |
| `GuestRip` | `ulong` | Guest instruction pointer immediately following the trapped SYSCALL instruction. |
| `GuestRsp` | `ulong` | Guest stack pointer captured at SYSCALL entry before switching to [`PicoTrapFrame.HandlerRsp`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-PicoTrapFrame). |
| `GuestRflags` | `ulong` | Sanitized guest RFLAGS preserved for user-space restoration. |
| `HandlerRsp` | `ulong` | 16-byte-aligned Ring-3 handler stack pointer loaded into RSP when reflecting a trap, or 0 to use guest RSP. |
| `ActiveFlag` | `uint` | Re-entrancy guard set to 1 by Ring 0 during reflection and cleared to 0 by the handler before resuming the guest. |
| `TrapCount` | `uint` | Monotonically incremented count of guest SYSCALL traps reflected through this frame. |
