[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Tasks.SyscallFrame`

**Declared access** `internal`

Represents the register frame populated by the SYSCALL entry stub in boot_trap.S.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `CallId` | `ulong` | Capability syscall number passed in RAX. |
| `Arg0` | `ulong` | Syscall argument 0 passed in RDI. |
| `Arg1` | `ulong` | Syscall argument 1 passed in RSI. |
| `Arg2` | `ulong` | Syscall argument 2 passed in RDX. |
| `Arg3` | `ulong` | Syscall argument 3 passed in R10. |
| `Arg4` | `ulong` | Syscall argument 4 passed in R8. |
| `Arg5` | `ulong` | Syscall argument 5 passed in R9. |
| `UserRip` | `ulong` | User return RIP captured in RCX by SYSCALL. |
| `UserRflags` | `ulong` | User RFLAGS captured in R11 by SYSCALL. |
| `UserRsp` | `ulong` | User stack pointer captured prior to switching to the kernel syscall stack. |
| `Rbx` | `ulong` | Saved Ring-3 RBX register. |
| `Rbp` | `ulong` | Saved Ring-3 RBP register. |
| `R12` | `ulong` | Saved Ring-3 R12 register. |
| `R13` | `ulong` | Saved Ring-3 R13 register. |
| `R14` | `ulong` | Saved Ring-3 R14 register. |
| `R15` | `ulong` | Saved Ring-3 R15 register. |
| `ReturnStatus` | `long` | Signed [`KernelStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) value returned to Ring 3 in RAX. |
| `OutValue0` | `ulong` | First output payload value returned to Ring 3 in RDX. |
| `OutValue1` | `ulong` | Second output payload value returned to Ring 3 in R8. |
| `Padding` | `ulong` | 16-byte stack alignment padding. |
| `SavedXmm0To5` | `SyscallFrame.<SavedXmm0To5>e__FixedBuffer` | Caller XMM0..XMM5 low 128-bit lanes preserved across Ring-0 SYSCALL execution. |
