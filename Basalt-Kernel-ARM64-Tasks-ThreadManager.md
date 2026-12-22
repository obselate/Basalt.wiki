[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Tasks.ThreadManager`

**Declared access** `internal`

Manages preemptive Ring-3 threads with IF=1, XSAVE/FXSAVE preservation, guard-paged internal stacks, and thread reaping.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `MaxThreads` | `int` | Dynamic boot-proportional power-of-two capacity of concurrent threads. |
| `NoStackVmo` | `uint` | Sentinel [`ThreadControlBlock.StackVmoId`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadControlBlock) value when no kernel-allocated stack VMO is owned. |
| `NoBitmapStackSlot` | `byte` | Sentinel [`ThreadControlBlock.StackSlotIndex`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadControlBlock) value when not occupying a per-task bitmap stack slot. |
| `InitialUserRflags` | `ulong` | Initial Ring-3 RFLAGS value enabling maskable hardware interrupts (IF=1, reserved bit 1 set). |
| `ThreadStackBytes` | `ulong` | Byte size of each thread's mapped user stack VMO (16 KB, 4 pages). |
| `StackWindowBase` | `ulong` | Virtual window base where per-thread guard-paged stacks are placed (4 GB - 64 KB window below the sealed trampoline). |
| `StackSlotStride` | `ulong` | Virtual address stride per thread stack slot (64 KB, including lower and upper unmapped guard pages). |
| `ThreadExitMagic` | `ulong` | Explicit Call 8 sentinel passed in RDI by Ring-3 thread stubs to terminate the current thread cleanly. |

[Reset](#reset) / [GetThreadSlot](#getthreadslot) / [GetThreadById](#getthreadbyid) / [PurgeTaskThreadsFromQueuesLocked](#purgetaskthreadsfromqueueslocked) / [FreezeTaskThreadsLocked](#freezetaskthreadslocked) / [CountActiveXsaveFramesLocked](#countactivexsaveframeslocked) / [CreateThread](#createthread) / [FinalizeExitedThread](#finalizeexitedthread) / [OnThreadHandleClosedLocked](#onthreadhandleclosedlocked) / [DestroyTaskThreadsLocked](#destroytaskthreadslocked) / [SpawnUserThread](#spawnuserthread) / [SpawnUserThread (2)](#spawnuserthread-2) / [SaveThreadExtendedState](#savethreadextendedstate) / [RunThread](#runthread) / [RunThread (2)](#runthread-2) / [PreemptFromInterrupt](#preemptfrominterrupt) / [HandleRing3Exception](#handlering3exception) / [RegisterPicoTrap](#registerpicotrap) / [PopulateSyscallResumeContext](#populatesyscallresumecontext)

### Reset

```csharp
internal static void Reset()
```

Clears all thread control blocks to the free state and initializes object generations to 1.

### GetThreadSlot

```csharp
internal static ThreadControlBlock* GetThreadSlot(int index)
```

Returns a pointer to the thread control block at zero-based slot `index`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based thread slot index (0 to [`ThreadManager.MaxThreads`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadManager) - 1). |

**Returns** Pointer to the [`ThreadControlBlock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadControlBlock) slot.

### GetThreadById

```csharp
internal static ThreadControlBlock* GetThreadById(uint threadId)
```

Looks up an active thread control block by its one-based thread identifier.

| Parameter | Description |
| --- | --- |
| `threadId` | One-based thread identifier. |

**Returns** Pointer to the matching [`ThreadControlBlock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadControlBlock), or null if invalid or free.

### PurgeTaskThreadsFromQueuesLocked

```csharp
internal static void PurgeTaskThreadsFromQueuesLocked(uint taskId)
```

Purges every thread belonging to `taskId` from all per-CPU scheduler runqueues.

| Parameter | Description |
| --- | --- |
| `taskId` | One-based owning task identifier. |

### FreezeTaskThreadsLocked

```csharp
internal static uint FreezeTaskThreadsLocked(uint taskId)
```

Transitions all non-free threads belonging to `taskId` to Frozen and cancels pending waits while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `taskId` | One-based owning task identifier. |

**Returns** Exact count of threads transitioned to or verified in Frozen state.

### CountActiveXsaveFramesLocked

```csharp
internal static ulong CountActiveXsaveFramesLocked()
```

Counts all 4 KB XSAVE physical frames currently owned by live threads while holding TaskLock.

**Returns** Exact number of active thread XSAVE frames.

### CreateThread

```csharp
internal static ThreadControlBlock* CreateThread(
    TaskControlBlock* task,
    ulong entryRip,
    ulong arg0,
    ulong arg1,
    ulong argR14
)
```

Creates a preemptive Ring-3 thread with IF=1, an initialized 4 KB XSAVE buffer, and a guard-paged internal 16 KB stack VMO.

| Parameter | Description |
| --- | --- |
| `task` | Owning Ring-3 task. |
| `entryRip` | Initial Ring-3 instruction pointer. |
| `arg0` | Initial RDI register value. |
| `arg1` | Initial RSI register value. |
| `argR14` | Initial R14 register value. |

**Returns** Pointer to the initialized [`ThreadControlBlock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadControlBlock), or null on allocation failure.

### FinalizeExitedThread

```csharp
internal static void FinalizeExitedThread(
    ThreadControlBlock* thread,
    uint expectedGeneration
)
```

Marks `thread` Exited, frees XSAVE and stack VMO frames, wakes thread waiters, and reaps immediately when unreferenced.

| Parameter | Description |
| --- | --- |
| `thread` | Thread that just unwound cleanly from [`ThreadManager.RunThread`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadManager#runthread-2). |
| `expectedGeneration` | Captured object generation preventing ABA corruption if destroyed concurrently. |

### OnThreadHandleClosedLocked

```csharp
internal static void OnThreadHandleClosedLocked(
    uint threadId,
    uint targetGeneration
)
```

Decrements a thread's handle reference count when a Thread capability handle is closed, reaping exited slots immediately.

| Parameter | Description |
| --- | --- |
| `threadId` | One-based thread identifier. |
| `targetGeneration` | Expected thread object generation captured by the handle slot. |

### DestroyTaskThreadsLocked

```csharp
internal static void DestroyTaskThreadsLocked(uint taskId)
```

Frees every thread control block and XSAVE buffer owned by `taskId` while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `taskId` | One-based identifier of the task being destroyed. |

### SpawnUserThread

```csharp
internal static KernelStatus SpawnUserThread(
    TaskControlBlock* caller,
    ulong taskHandle,
    ulong entryRip,
    ulong stackRsp,
    ulong arg0,
    out ulong outThreadHandle
)
```

Spawns a new preemptive Ring-3 thread in `taskHandle` (or `caller` when 0) and schedules it across SMP cores (Call 7).

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking ThreadSpawn. |
| `taskHandle` | Target task handle with Manage rights, or 0 for `caller` itself. |
| `entryRip` | Ring-3 entry instruction pointer mapped executable in the target address space. |
| `stackRsp` | Optional explicit Ring-3 stack pointer, or 0 to use the kernel-allocated guard-paged 16 KB stack VMO. |
| `arg0` | Initial RDI argument delivered to the spawned thread. |
| `outThreadHandle` | Receives the packed capability handle to the newly spawned thread. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### SpawnUserThread (2)

```csharp
internal static KernelStatus SpawnUserThread(
    TaskControlBlock* caller,
    ulong taskHandle,
    ulong entryRip,
    ulong stackRsp,
    ulong arg0,
    out ulong outThreadHandle,
    out uint spawnedThreadId,
    out uint spawnedThreadGen
)
```

Spawns a new preemptive Ring-3 thread in `taskHandle` (or `caller` when 0), returning its thread identifier and generation for direct-handoff scheduling.

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking ThreadSpawn. |
| `taskHandle` | Target task handle with Manage rights, or 0 for `caller` itself. |
| `entryRip` | Ring-3 entry instruction pointer mapped executable in the target address space. |
| `stackRsp` | Optional explicit Ring-3 stack pointer, or 0 to use the kernel-allocated guard-paged 16 KB stack VMO. |
| `arg0` | Initial RDI argument delivered to the spawned thread. |
| `outThreadHandle` | Receives the packed capability handle to the newly spawned thread. |
| `spawnedThreadId` | Receives the one-based thread identifier on success, or 0. |
| `spawnedThreadGen` | Receives the thread object generation on success, or 0. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### SaveThreadExtendedState

```csharp
internal static void SaveThreadExtendedState(
    ThreadControlBlock* thread,
    byte* savedXmm0To5
)
```

Saves extended SIMD and TLS state into `thread`.

| Parameter | Description |
| --- | --- |
| `thread` | Target thread receiving saved hardware state. |
| `savedXmm0To5` | Optional pointer to volatile SIMD lanes saved on kernel entry. |

### RunThread

```csharp
internal static ThreadRunOutcome RunThread(ThreadControlBlock* thread)
```

Dispatches `thread` into Ring 3 on the current processor with atomic ActiveCpuMask admission and post-CR3 teardown.

| Parameter | Description |
| --- | --- |
| `thread` | The ready thread to execute. |

**Returns** A [`ThreadRunOutcome`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadRunOutcome) describing why execution returned to the kernel scheduler.

### RunThread (2)

```csharp
internal static ThreadRunOutcome RunThread(
    ThreadControlBlock* thread,
    out uint executedGeneration
)
```

Dispatches `thread` into Ring 3 on the current processor and returns its captured generation counter.

| Parameter | Description |
| --- | --- |
| `thread` | The ready thread to execute. |
| `executedGeneration` | Receives the thread's [`ThreadControlBlock.ObjectGeneration`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadControlBlock) captured under TaskLock. |

**Returns** A [`ThreadRunOutcome`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadRunOutcome) describing why execution returned to the kernel scheduler.

### PreemptFromInterrupt

```csharp
internal static void PreemptFromInterrupt(TrapFrame* frame, byte* savedXmm0To5)
```

Preempts the currently running Ring-3 thread from a Local APIC timer or reschedule ISR, preserving XSAVEOPT, FS/GS, and TrapFrame state.

| Parameter | Description |
| --- | --- |
| `frame` | Pointer to the full 22-qword hardware [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-TrapFrame) pushed by boot_trap.S. |
| `savedXmm0To5` | Pointer to 96 bytes holding caller XMM0..XMM5 lanes saved on ISR entry. |

### HandleRing3Exception

```csharp
internal static void HandleRing3Exception(TrapFrame* frame, byte* savedXmm0To5)
```

Handles a synchronous Ring-3 CPU exception (vector &lt; 32) by switching off the task CR3 and freezing or killing the task safely.

| Parameter | Description |
| --- | --- |
| `frame` | Pointer to the saved hardware [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-TrapFrame). |
| `savedXmm0To5` | Pointer to 96 bytes holding caller XMM0..XMM5 lanes saved on ISR entry. |

### RegisterPicoTrap

```csharp
internal static KernelStatus RegisterPicoTrap(
    TaskControlBlock* caller,
    ThreadControlBlock* thread,
    ulong trapHandlerRip,
    ulong trapFrameVaddr,
    ulong extraArg2,
    ulong extraArg3,
    ulong extraArg4,
    ulong extraArg5
)
```

Validates and binds a per-thread Pico-process trap handler and VMO trap-frame address (Call 11).

| Parameter | Description |
| --- | --- |
| `caller` | Calling Ring-3 task requiring [`TaskFlags.PicoProcess`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-TaskFlags). |
| `thread` | Active thread registering its trap reflection target. |
| `trapHandlerRip` | User-executable Ring-3 trap handler instruction pointer. |
| `trapFrameVaddr` | 8-byte-aligned single-page user-writable [`PicoTrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-PicoTrapFrame) virtual address. |
| `extraArg2` | Reserved argument 2 (must be zero). |
| `extraArg3` | Reserved argument 3 (must be zero). |
| `extraArg4` | Reserved argument 4 (must be zero). |
| `extraArg5` | Reserved argument 5 (must be zero). |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### PopulateSyscallResumeContext

```csharp
internal static void PopulateSyscallResumeContext(
    ThreadControlBlock* thread,
    SyscallFrame* frame,
    KernelStatus returnStatus
)
```

Populates a thread's resume [`TrapFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-TrapFrame) from a Ring-3 [`SyscallFrame`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-SyscallFrame) prior to yielding or blocking.

| Parameter | Description |
| --- | --- |
| `thread` | Thread control block receiving the saved register snapshot. |
| `frame` | Active syscall register frame. |
| `returnStatus` | Default status stored in the primary return register when resumed. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `CallerStackGuardScanPages` | `uint` | Maximum downward scan depth (64 pages = 256 KB) to verify an unmapped guard page below caller-supplied stacks. |
| `_nextSpawnCpuCursor` | `uint` | Round-robin cursor distributing spawned Ring-3 threads across all online SMP cores. |
| `_nextFreeThreadSlot` | `int` | Roving cursor locating the next free thread control block slot under TaskLock. |
| `_threadsPhys` | `ulong` | Physical base address of the permanently carved [`ThreadControlBlock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadControlBlock) array. |
| `_allocatedEpoch` | `ulong` | PhysicalAllocator initialization epoch for which [`ThreadManager._threadsPhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadManager) was carved. |

[EnsureInitialized](#ensureinitialized) / [CreateThreadLocked](#createthreadlocked) / [ReapThreadSlotLocked](#reapthreadslotlocked) / [ReleaseStackSlotLocked](#releasestackslotlocked) / [HasValidCallerStackAndGuard](#hasvalidcallerstackandguard) / [RestoreThreadExtendedState](#restorethreadextendedstate)

### EnsureInitialized

```csharp
private static void EnsureInitialized()
```

Ensures the boot-proportional thread control block table is carved for the active [`PhysicalAllocator.InitEpoch`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator).

### CreateThreadLocked

```csharp
private static ThreadControlBlock* CreateThreadLocked(
    TaskControlBlock* task,
    ulong entryRip,
    ulong callerStackRsp,
    ulong arg0,
    ulong arg1,
    ulong argR14
)
```

Allocates a thread slot, XSAVE frame, and optional internal 16 KB stack VMO while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `task` | Owning Ring-3 task. |
| `entryRip` | Initial Ring-3 instruction pointer. |
| `callerStackRsp` | Caller-supplied stack pointer, or 0 to allocate a kernel-managed 16 KB guard-paged stack VMO. |
| `arg0` | Initial RDI register value. |
| `arg1` | Initial RSI register value. |
| `argR14` | Initial R14 register value. |

**Returns** Pointer to the initialized [`ThreadControlBlock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadControlBlock), or null on failure.

### ReapThreadSlotLocked

```csharp
private static void ReapThreadSlotLocked(ThreadControlBlock* thread)
```

Reaps an exited thread slot whose handle reference count has reached zero while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `thread` | Exited thread control block to return to the free pool. |

### ReleaseStackSlotLocked

```csharp
private static void ReleaseStackSlotLocked(ThreadControlBlock* thread)
```

Returns a thread's per-task bitmap stack slot to its owning task while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `thread` | Thread whose kernel-allocated stack has already been destroyed. |

### HasValidCallerStackAndGuard

```csharp
private static bool HasValidCallerStackAndGuard(
    ulong taskPml4Phys,
    ulong stackRsp
)
```

Verifies that a caller-supplied Ring-3 stack has a writable top page and an unmapped lower guard page within 256 KB.

| Parameter | Description |
| --- | --- |
| `taskPml4Phys` | Physical address of the target task PML4. |
| `stackRsp` | Caller-supplied initial Ring-3 RSP. |

**Returns** True when the stack is writable and bounded below by an unmapped guard page.

### RestoreThreadExtendedState

```csharp
private static void RestoreThreadExtendedState(ThreadControlBlock* thread)
```

Restores extended SIMD and TLS state from `thread` prior to Ring-3 dispatch.

| Parameter | Description |
| --- | --- |
| `thread` | Target thread whose saved SIMD and TLS state is loaded into the processor. |
