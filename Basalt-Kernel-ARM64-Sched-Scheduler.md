[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Sched.Scheduler`

**Declared access** `internal`

Coordinates multicore preemptive scheduling, tickless one-shot timers, and AP worker loops.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `ActiveRunningCpuMask` | `CpuMask` | Multi-word bitmask of logical CPUs currently executing a Ring-3 thread dispatched by the scheduler. |
| `QuantumTscTicks` | `ulong` | Contended quantum slice length in cycle ticks (4 ms). |
| `TotalTimerIrqs` | `uint` | Cumulative count of timer interrupts observed across all online cores. |
| `TotalTimerPreemptions` | `uint` | Cumulative count of Ring-3 hardware timer preemptions observed across all online cores. |
| `TotalDirectHandoffs` | `uint` | Cumulative count of bounded same-core direct thread handoffs executed across all online cores. |

[Initialize](#initialize) / [OnTimerInterrupt](#ontimerinterrupt) / [OnRescheduleInterruptInRing3](#onrescheduleinterruptinring3) / [HasAnyQueuedRunnableThreads](#hasanyqueuedrunnablethreads) / [SubmitThread](#submitthread) / [TryRunNextOnCurrentCore](#tryrunnextoncurrentcore) / [ApWorkerLoop](#apworkerloop) / [ReadTotalTimerIrqs](#readtotaltimerirqs) / [ReadTotalTimerPreemptions](#readtotaltimerpreemptions) / [ReadTotalDirectHandoffs](#readtotaldirecthandoffs)

### Initialize

```csharp
internal static void Initialize()
```

Resets all per-CPU runqueues, timers, and calibrated slice durations after SMP bring-up.

### OnTimerInterrupt

```csharp
internal static void OnTimerInterrupt(bool fromRing3)
```

Records one timer interrupt on the executing processor.

| Parameter | Description |
| --- | --- |
| `fromRing3` | True when the timer interrupt preempted a Ring-3 thread. |

### OnRescheduleInterruptInRing3

```csharp
internal static bool OnRescheduleInterruptInRing3()
```

Evaluates a reschedule IPI arriving while Ring 3 executes, preempting on root command, task stop/freeze, or boosted wakeup over an exhausted thread, or arming a contended quantum slice.

**Returns** True when the current Ring-3 thread must be preempted immediately.

### HasAnyQueuedRunnableThreads

```csharp
internal static bool HasAnyQueuedRunnableThreads()
```

Reports whether any online logical processor currently has at least one queued runnable thread.

**Returns** True when any online core runqueue is non-empty.

### SubmitThread

```csharp
internal static void SubmitThread(ThreadControlBlock* thread, uint targetCpuId)
```

Enqueues `thread` onto `targetCpuId` and sends a reschedule IPI if targeting a remote core.

| Parameter | Description |
| --- | --- |
| `thread` | Ready thread control block to schedule. |
| `targetCpuId` | Preferred logical processor index. |

### TryRunNextOnCurrentCore

```csharp
internal static bool TryRunNextOnCurrentCore()
```

Attempts to pop or steal one runnable thread, arm or disarm the one-shot timer, and dispatch it on this core.

**Returns** True if a thread was popped and dispatched (or skipped), or false when no runnable work is available.

### ApWorkerLoop

```csharp
internal static void ApWorkerLoop()
```

Permanent scheduler and tickless idle HLT loop executed by every online Application Processor.

### ReadTotalTimerIrqs

```csharp
internal static uint ReadTotalTimerIrqs()
```

Reads the total timer interrupt count atomically across all cores.

**Returns** Current global timer interrupt count.

### ReadTotalTimerPreemptions

```csharp
internal static uint ReadTotalTimerPreemptions()
```

Reads the total Ring-3 hardware timer preemption count atomically across all cores.

**Returns** Current global Ring-3 preemption count.

### ReadTotalDirectHandoffs

```csharp
internal static uint ReadTotalDirectHandoffs()
```

Reads the total bounded same-core direct thread handoff count atomically across all cores.

**Returns** Current global direct thread handoff count.

## Private members

### IsCoreRunningExhaustedThread

```csharp
private static bool IsCoreRunningExhaustedThread(uint cpuId, ulong nowTsc)
```

Reports whether `cpuId` is currently executing a Ring-3 thread whose effective sleep credit is exhausted.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical processor index. |
| `nowTsc` | Current monotonic cycle counter reading. |

**Returns** True when the executing thread has zero effective sleep credit.
