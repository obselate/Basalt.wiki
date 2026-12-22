[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Tasks.SyscallDispatcher`

**Declared access** `internal`

Dispatches the sealed Ring-3 15-call capability ABI with origin checks, lifecycle teardown, and stop/freeze gating.

## Internal members

### SyscallFastDispatch

```csharp
internal static int SyscallFastDispatch(SyscallFrame* frame, CpuLocalData* cpu)
```

Zero-XMM native fast-path entry point invoked by boot_trap.S before saving caller XMM0..XMM5 lanes.

| Parameter | Description |
| --- | --- |
| `frame` | Pointer to the saved GPR [`SyscallFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-SyscallFrame) on this core's kernel syscall stack. |
| `cpu` | Pointer to this core's [`CpuLocalData`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-CpuLocalData) loaded directly from gs:\[0x00\]. |

**Returns** 1 when the syscall completed cleanly and boot_trap.S may SYSRETQ immediately without touching XMM0..XMM5, or 0 to fall back to [`SyscallDispatcher.SyscallDispatch`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-SyscallDispatcher#syscalldispatch).

### SyscallDispatch

```csharp
internal static void SyscallDispatch(SyscallFrame* frame)
```

Native entry point invoked from boot_trap.S on every Ring-3 SYSCALL instruction.

| Parameter | Description |
| --- | --- |
| `frame` | Pointer to the saved [`SyscallFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-SyscallFrame) on this core's kernel syscall stack. |

## Private members

### UnwindIfTaskStoppedOrFrozen

```csharp
private static void UnwindIfTaskStoppedOrFrozen(
    TaskControlBlock* caller,
    ThreadControlBlock* thread,
    SyscallFrame* frame,
    bool allowResched
)
```

Validates `caller` state and deferred Ring-0 preemption before returning to Ring 3, unwinding immediately if stopped, frozen, or preempted.

| Parameter | Description |
| --- | --- |
| `caller` | Active task control block. |
| `thread` | Active thread control block. |
| `frame` | Active syscall register frame. |
| `allowResched` | True to honor deferred timer or reschedule preemption before returning to Ring 3. |
