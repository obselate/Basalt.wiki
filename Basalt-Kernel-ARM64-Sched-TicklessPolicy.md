[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Sched.TicklessPolicy`

**Declared access** `internal`

Implements dual-target O(1) intrusive per-CPU FIFO runqueues across up to 1,024 CPUs, work stealing, and tickless deadline math.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `MaxCpus` | `int` | Maximum number of per-CPU runqueues supported. |
| `NoDeadline` | `ulong` | Sentinel TSC deadline value indicating no pending wait or slice timer. |
| `MaxSleepCredit` | `uint` | Maximum accumulated sleep credit units permitted per thread. |
| `InitialSleepCredit` | `uint` | Initial sleep credit units granted to every newly created thread. |
| `MaxConsecutiveFrontEnqueues` | `uint` | Maximum consecutive front-enqueued wakeups permitted before forcing a tail enqueue to prevent starvation. |
| `MaxDirectHandoffHops` | `uint` | Maximum chained same-core direct thread handoffs permitted within one donated slice before returning to the scheduler. |
| `QueueCapacity` | `int` | Dynamic per-epoch thread node capacity supported by the intrusive runqueues. |
| `ActiveCpuCount` | `uint` | Upper bound of active logical CPU queues configured by the scheduler. |

[EnsureInitialized](#ensureinitialized) / [SetActiveCpuCount](#setactivecpucount) / [Reset](#reset) / [ClearAllQueues](#clearallqueues) / [Enqueue](#enqueue) / [EnqueueFront](#enqueuefront) / [HasBoostWakePending](#hasboostwakepending) / [TryPopOrSteal](#trypoporsteal) / [PeekRunnableCount](#peekrunnablecount) / [GetRunnableCount](#getrunnablecount) / [RemoveThreadEverywhere](#removethreadeverywhere) / [ComputeNextTimerDeadline](#computenexttimerdeadline) / [AccountCpuBurst](#accountcpuburst) / [AccountWakeupSleep](#accountwakeupsleep) / [IsEffectiveSleepCreditExhausted](#iseffectivesleepcreditexhausted) / [SetDirectHandoffHint](#setdirecthandoffhint) / [ClearDirectHandoffHint](#cleardirecthandoffhint) / [TryConsumeDirectHandoffHint](#tryconsumedirecthandoffhint) / [CanContinueDirectHandoff](#cancontinuedirecthandoff) / [TryClaimDirectHandoff](#tryclaimdirecthandoff)

### EnsureInitialized

```csharp
internal static void EnsureInitialized()
```

Ensures the boot-proportional runqueue headers and intrusive thread nodes are carved for the current [`PhysicalAllocator.InitEpoch`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator).

### SetActiveCpuCount

```csharp
internal static void SetActiveCpuCount(uint onlineCpuCount)
```

Configures the active logical processor count bounding queue scans.

| Parameter | Description |
| --- | --- |
| `onlineCpuCount` | Number of online logical processors (clamped to 1..MaxCpus). |

### Reset

```csharp
internal static void Reset()
```

Clears every per-CPU runqueue and intrusive node to empty.

### ClearAllQueues

```csharp
internal static void ClearAllQueues()
```

Clears every per-CPU runqueue and intrusive node to empty acquiring one per-core lock at a time.

### Enqueue

```csharp
internal static bool Enqueue(uint cpuId, uint threadId)
```

Enqueues `threadId` at the tail of `cpuId`'s runqueue in O(1) if not already queued on any core.

| Parameter | Description |
| --- | --- |
| `cpuId` | Destination logical processor index. |
| `threadId` | One-based runnable thread identifier. |

**Returns** True if the thread was enqueued.

### EnqueueFront

```csharp
internal static bool EnqueueFront(uint cpuId, uint threadId, bool setBoostWake)
```

Enqueues `threadId` at the head of `cpuId`'s runqueue when within the bounded anti-starvation cap, or at the tail otherwise.

| Parameter | Description |
| --- | --- |
| `cpuId` | Destination logical processor index. |
| `threadId` | One-based runnable thread identifier. |
| `setBoostWake` | True to flag a pending boosted wakeup for immediate preemption of exhausted threads. |

**Returns** True if the thread was enqueued.

### HasBoostWakePending

```csharp
internal static bool HasBoostWakePending(uint cpuId)
```

Reports lock-free whether `cpuId` has a sleep-credit-boosted woken thread awaiting immediate dispatch.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical processor index. |

**Returns** True when a boosted wakeup is queued on `cpuId`.

### TryPopOrSteal

```csharp
internal static bool TryPopOrSteal(
    uint localCpuId,
    uint onlineCpuCount,
    out uint threadId,
    out uint remainingOnLocalCore
)
```

Pops the next runnable thread from `localCpuId`, or steals one from the busiest remote CPU holding at most one core lock.

| Parameter | Description |
| --- | --- |
| `localCpuId` | Calling logical processor index. |
| `onlineCpuCount` | Total count of online logical processors. |
| `threadId` | Receives the popped or stolen one-based thread identifier. |
| `remainingOnLocalCore` | Receives the remaining queued thread count on `localCpuId` after popping. |

**Returns** True when a runnable thread was obtained.

### PeekRunnableCount

```csharp
internal static uint PeekRunnableCount(uint cpuId)
```

Reads the queued runnable thread count on `cpuId` lock-free using an acquire load.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical processor index. |

**Returns** Approximate queued thread count on `cpuId`.

### GetRunnableCount

```csharp
internal static uint GetRunnableCount(uint cpuId)
```

Returns the current queued runnable thread count on `cpuId`.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical processor index. |

**Returns** Number of queued threads on `cpuId`.

### RemoveThreadEverywhere

```csharp
internal static void RemoveThreadEverywhere(uint threadId)
```

Removes `threadId` from its owning per-CPU runqueue in O(1) while preserving FIFO ordering.

| Parameter | Description |
| --- | --- |
| `threadId` | One-based thread identifier to purge. |

### ComputeNextTimerDeadline

```csharp
internal static bool ComputeNextTimerDeadline(
    uint totalRunnableOnCore,
    ulong nowTsc,
    ulong quantumTscTicks,
    ulong earliestSleepDeadlineTsc,
    out ulong armDeadlineTsc
)
```

Computes the next one-shot TSC timer deadline enforcing tickless disarm when &lt;= 1 thread is runnable.

| Parameter | Description |
| --- | --- |
| `totalRunnableOnCore` | Total runnable threads on this core (running thread plus queued local contenders). |
| `nowTsc` | Current 64-bit TSC counter reading. |
| `quantumTscTicks` | Contended preemption slice in TSC ticks. |
| `earliestSleepDeadlineTsc` | Earliest waiting thread deadline in TSC ticks, or [`TicklessPolicy.NoDeadline`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sched-TicklessPolicy) when none. |
| `armDeadlineTsc` | Receives the target absolute TSC deadline when returning true, or 0 when disarmed. |

**Returns** True when the one-shot Local APIC timer must be armed, or false when the timer must be disarmed.

### AccountCpuBurst

```csharp
internal static void AccountCpuBurst(
    ulong elapsedCycles,
    ulong quantumTicks,
    ref uint sleepCredit,
    ref ulong consumedSliceCycles,
    ref ulong accumulatedSleepCycles
)
```

Charges one completed Ring-3 CPU execution burst against a thread's sleep credit and partial sleep accumulator.

| Parameter | Description |
| --- | --- |
| `elapsedCycles` | Observed architectural cycle delta executed by the thread. |
| `quantumTicks` | Contended scheduler slice duration in architectural cycles. |
| `sleepCredit` | Thread sleep credit counter decremented once per full consumed quantum. |
| `consumedSliceCycles` | Sub-quantum cycle accumulator carried across short bursts. |
| `accumulatedSleepCycles` | Partial sleep cycle accumulator drained at the 4-to-1 ratio when burning CPU at zero credit. |

### AccountWakeupSleep

```csharp
internal static bool AccountWakeupSleep(
    ulong sleptCycles,
    ulong quantumTicks,
    bool externalWake,
    ref uint sleepCredit,
    ref ulong accumulatedSleepCycles
)
```

Replenishes thread sleep credit on wait completion using a 4-to-1 sleep-to-burn ratio that rejects micro-sleep and colluding ping-pong gaming.

| Parameter | Description |
| --- | --- |
| `sleptCycles` | Observed architectural cycles spent blocked in WaitSetWait. |
| `quantumTicks` | Contended scheduler slice duration in architectural cycles. |
| `externalWake` | True for external channel, IRQ, or thread-exit wakeups, false for self-timed timeouts. |
| `sleepCredit` | Thread sleep credit counter updated up to [`TicklessPolicy.MaxSleepCredit`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sched-TicklessPolicy). |
| `accumulatedSleepCycles` | Accumulated qualifying blocked cycles toward the next credit unit. |

**Returns** True when the woken thread retains positive sleep credit and qualifies for front-queue boost.

### IsEffectiveSleepCreditExhausted

```csharp
internal static bool IsEffectiveSleepCreditExhausted(
    uint savedSleepCredit,
    ulong consumedSliceCycles,
    ulong lastDispatchTsc,
    ulong nowTsc,
    ulong quantumTicks
)
```

Determines whether a currently running thread has exhausted its sleep credit including its live in-flight Ring-3 burst.

| Parameter | Description |
| --- | --- |
| `savedSleepCredit` | Sleep credit stored before the current dispatch. |
| `consumedSliceCycles` | Previously accumulated sub-quantum CPU cycles. |
| `lastDispatchTsc` | Cycle counter captured when the thread entered Ring 3. |
| `nowTsc` | Current monotonic cycle counter reading. |
| `quantumTicks` | Contended scheduler slice duration in architectural cycles. |

**Returns** True when saved plus live cycles have exhausted all sleep credit.

### SetDirectHandoffHint

```csharp
internal static void SetDirectHandoffHint(
    uint cpuId,
    uint sourceThreadId,
    uint targetThreadId,
    uint targetGen
)
```

Records a single-waiter direct handoff candidate on `cpuId` after Call 5 wakes a blocked peer.

| Parameter | Description |
| --- | --- |
| `cpuId` | Executing logical processor index. |
| `sourceThreadId` | One-based thread identifier of the signaling caller. |
| `targetThreadId` | One-based thread identifier of the woken peer. |
| `targetGen` | Object generation of `targetThreadId` captured at wakeup. |

### ClearDirectHandoffHint

```csharp
internal static void ClearDirectHandoffHint(uint cpuId)
```

Clears any pending direct handoff hint recorded on `cpuId`.

| Parameter | Description |
| --- | --- |
| `cpuId` | Executing logical processor index. |

### TryConsumeDirectHandoffHint

```csharp
internal static bool TryConsumeDirectHandoffHint(
    uint cpuId,
    uint sourceThreadId,
    out uint targetThreadId,
    out uint targetGen
)
```

Consumes and clears a pending direct handoff hint on `cpuId` if it belongs to `sourceThreadId`.

| Parameter | Description |
| --- | --- |
| `cpuId` | Executing logical processor index. |
| `sourceThreadId` | One-based thread identifier that just blocked in WaitSetWait. |
| `targetThreadId` | Receives the candidate peer thread identifier on success. |
| `targetGen` | Receives the expected object generation of `targetThreadId`. |

**Returns** True when a valid handoff candidate was recorded by `sourceThreadId`.

### CanContinueDirectHandoff

```csharp
internal static bool CanContinueDirectHandoff(
    uint hopsCompleted,
    ulong nowTsc,
    ulong chainDeadlineTsc,
    ulong quantumTscTicks
)
```

Evaluates whether a direct handoff chain may continue under the 4-hop cap and remaining donated slice deadline.

| Parameter | Description |
| --- | --- |
| `hopsCompleted` | Number of chained handoffs already completed in the current slice. |
| `nowTsc` | Current monotonic cycle counter reading. |
| `chainDeadlineTsc` | Fixed slice expiration deadline captured when the root thread began running. |
| `quantumTscTicks` | Contended scheduler slice duration in architectural cycles. |

**Returns** True when another bounded direct handoff is permitted.

### TryClaimDirectHandoff

```csharp
internal static bool TryClaimDirectHandoff(
    uint localCpuId,
    uint targetThreadId,
    bool donorHasCredit
)
```

Atomically claims `targetThreadId` for same-core direct slice-donation handoff without starving older or boosted waiters.

| Parameter | Description |
| --- | --- |
| `localCpuId` | Executing logical processor index. |
| `targetThreadId` | One-based woken peer thread identifier to claim. |
| `donorHasCredit` | True when the blocking donor retains positive sleep credit and may donate its remaining slice to a non-boosted peer. |

**Returns** True when `targetThreadId` was claimed cleanly.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_queuesPhys` | `ulong` | Physical base address of the permanently carved [`CoreRunQueue`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sched-CoreRunQueue) array. |
| `_nodesPhys` | `ulong` | Physical base address of the permanently carved [`RunQueueNode`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sched-RunQueueNode) array (indexed 1..QueueCapacity). |
| `_allocatedEpoch` | `ulong` | PhysicalAllocator initialization epoch for which [`TicklessPolicy._queuesPhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sched-TicklessPolicy) and [`TicklessPolicy._nodesPhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sched-TicklessPolicy) were carved. |

### GetQueuePtr

```csharp
private static CoreRunQueue* GetQueuePtr(uint cpuId)
```

Returns a 64-byte-aligned pointer to the [`CoreRunQueue`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sched-CoreRunQueue) belonging to `cpuId`.

| Parameter | Description |
| --- | --- |
| `cpuId` | Zero-based logical processor identifier. |

**Returns** Pointer to the per-CPU queue.

### GetNodePtr

```csharp
private static RunQueueNode* GetNodePtr(uint threadId)
```

Returns a pointer to the intrusive [`RunQueueNode`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Sched-RunQueueNode) for one-based `threadId`.

| Parameter | Description |
| --- | --- |
| `threadId` | One-based thread identifier. |

**Returns** Pointer to the thread's runqueue node.

### PopHeadLocked

```csharp
private static uint PopHeadLocked(CoreRunQueue* q)
```

Pops the head thread from a locked non-empty runqueue in O(1).

| Parameter | Description |
| --- | --- |
| `q` | Locked per-CPU runqueue header. |

**Returns** Popped one-based thread identifier, or 0 if empty.

### UnlinkNodeLocked

```csharp
private static void UnlinkNodeLocked(
    CoreRunQueue* q,
    RunQueueNode* node,
    bool refundFrontCredit
)
```

Removes `node` from locked queue `q` in O(1), optionally refunding one consecutive front-enqueue slot when a boosted wakeup is claimed via direct handoff.

| Parameter | Description |
| --- | --- |
| `q` | Locked per-CPU runqueue header. |
| `node` | Intrusive runqueue node owned by `q`. |
| `refundFrontCredit` | True when a direct slice-donation handoff claims a boosted node without bypassing queued work. |
