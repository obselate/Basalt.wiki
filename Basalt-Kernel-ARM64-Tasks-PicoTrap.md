[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Tasks.PicoTrap`

**Declared access** `internal`

Validates Call 11 PicoTrapRegister requests and performs SMAP-clean Ring-0 to Ring-3 Pico-process SYSCALL reflection.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `SanitizedRflagsMask` | `ulong` | Safe Ring-3 RFLAGS bits preserved across SYSCALL and SYSRETQ (CF, PF, AF, ZF, SF, DF, OF, AC, ID). |
| `InitialUserRflags` | `ulong` | Baseline Ring-3 RFLAGS enabling hardware interrupts (IF=1, reserved bit 1 set, DF=0). |

[ValidateRegistration](#validateregistration) / [ValidateRegistrationAndResolve](#validateregistrationandresolve) / [TryReflectSyscallFast](#tryreflectsyscallfast) / [TryReflectSyscall](#tryreflectsyscall) / [TryReflectSyscallCached](#tryreflectsyscallcached)

### ValidateRegistration

```csharp
internal static KernelStatus ValidateRegistration(
    TaskFlags taskFlags,
    ulong taskPml4Phys,
    ulong trapHandlerRip,
    ulong trapFrameVaddr
)
```

Validates a thread's Call 11 (PicoTrapRegister) handler entry point and trap-frame VMO address.

| Parameter | Description |
| --- | --- |
| `taskFlags` | Calling task flags requiring [`TaskFlags.PicoProcess`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-TaskFlags). |
| `taskPml4Phys` | Physical address of the calling task PML4. |
| `trapHandlerRip` | User-executable Ring-3 trap handler instruction pointer. |
| `trapFrameVaddr` | 8-byte-aligned single-page user-writable virtual address of [`PicoTrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-PicoTrapFrame). |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) when valid, [`KernelStatus.AccessDenied`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) for non-Pico tasks, or [`KernelStatus.InvalidArgument`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus).

### ValidateRegistrationAndResolve

```csharp
internal static KernelStatus ValidateRegistrationAndResolve(
    TaskFlags taskFlags,
    ulong taskPml4Phys,
    ulong trapHandlerRip,
    ulong trapFrameVaddr,
    out ulong outFramePhys
)
```

Validates a Call 11 registration and resolves the physical address of [`PicoTrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-PicoTrapFrame) for immediate epoch caching.

| Parameter | Description |
| --- | --- |
| `taskFlags` | Calling task flags requiring [`TaskFlags.PicoProcess`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-TaskFlags). |
| `taskPml4Phys` | Physical address of the calling task PML4. |
| `trapHandlerRip` | User-executable Ring-3 trap handler instruction pointer. |
| `trapFrameVaddr` | 8-byte-aligned single-page user-writable virtual address of [`PicoTrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-PicoTrapFrame). |
| `outFramePhys` | Receives the validated physical address of `trapFrameVaddr` on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) when valid, [`KernelStatus.AccessDenied`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) for non-Pico tasks, or [`KernelStatus.InvalidArgument`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus).

### TryReflectSyscallFast

```csharp
internal static bool TryReflectSyscallFast(
    TaskFlags taskFlags,
    ulong taskPml4Phys,
    ulong currentTaskEpoch,
    ulong trapHandlerRip,
    ulong trapFrameVaddr,
    SyscallFrame* frame,
    ulong cachedEpoch,
    ulong cachedFramePhys,
    ulong cachedStackPage
)
```

Reflects a Pico-process SYSCALL using integer-only epoch-cache hit validation without touching vector registers while holding VmoLock.

| Parameter | Description |
| --- | --- |
| `taskFlags` | Calling task flags. |
| `taskPml4Phys` | Physical address of the calling task PML4. |
| `currentTaskEpoch` | Current per-task [`TaskControlBlock.Pml4MutationEpoch`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskControlBlock) read under VmoLock. |
| `trapHandlerRip` | Registered Ring-3 trap handler RIP. |
| `trapFrameVaddr` | Registered Ring-3 [`PicoTrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-PicoTrapFrame) virtual address. |
| `frame` | Active kernel [`SyscallFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-SyscallFrame) redirected to the handler on hit. |
| `cachedEpoch` | Per-thread cached [`TaskControlBlock.Pml4MutationEpoch`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskControlBlock). |
| `cachedFramePhys` | Per-thread cached physical address of [`PicoTrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-PicoTrapFrame). |
| `cachedStackPage` | Per-thread cached verified writable handler stack page index. |

**Returns** True when reflected cleanly on a cache hit, or false without mutating state when slow fallback is required.

### TryReflectSyscall

```csharp
internal static KernelStatus TryReflectSyscall(
    TaskFlags taskFlags,
    ulong taskPml4Phys,
    ulong trapHandlerRip,
    ulong trapFrameVaddr,
    SyscallFrame* frame
)
```

Reflects a non-trampoline Pico-process SYSCALL to the thread's registered Ring-3 handler while holding VmoLock.

| Parameter | Description |
| --- | --- |
| `taskFlags` | Calling task flags. |
| `taskPml4Phys` | Physical address of the calling task PML4. |
| `trapHandlerRip` | Registered Ring-3 trap handler RIP. |
| `trapFrameVaddr` | Registered Ring-3 [`PicoTrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-PicoTrapFrame) virtual address. |
| `frame` | Active kernel [`SyscallFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-SyscallFrame) redirected to the handler on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) when reflected, or a negative status code written into [`SyscallFrame.ReturnStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-SyscallFrame).

### TryReflectSyscallCached

```csharp
internal static KernelStatus TryReflectSyscallCached(
    TaskFlags taskFlags,
    ulong taskPml4Phys,
    ulong currentTaskEpoch,
    ulong trapHandlerRip,
    ulong trapFrameVaddr,
    SyscallFrame* frame,
    ref ulong cachedEpoch,
    ref ulong cachedFramePhys,
    ref ulong cachedStackPage
)
```

Reflects a non-trampoline Pico-process SYSCALL using epoch-validated PTE caching while holding VmoLock.

| Parameter | Description |
| --- | --- |
| `taskFlags` | Calling task flags. |
| `taskPml4Phys` | Physical address of the calling task PML4. |
| `currentTaskEpoch` | Current per-task [`TaskControlBlock.Pml4MutationEpoch`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskControlBlock) read under VmoLock. |
| `trapHandlerRip` | Registered Ring-3 trap handler RIP. |
| `trapFrameVaddr` | Registered Ring-3 [`PicoTrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-PicoTrapFrame) virtual address. |
| `frame` | Active kernel [`SyscallFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-SyscallFrame) redirected to the handler on success. |
| `cachedEpoch` | Per-thread cached [`TaskControlBlock.Pml4MutationEpoch`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskControlBlock). |
| `cachedFramePhys` | Per-thread cached physical address of [`PicoTrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-PicoTrapFrame). |
| `cachedStackPage` | Per-thread cached verified writable handler stack page index. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) when reflected, or a negative status code written into [`SyscallFrame.ReturnStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-SyscallFrame).
