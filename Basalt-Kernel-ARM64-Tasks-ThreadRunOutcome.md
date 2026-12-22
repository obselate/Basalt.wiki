[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Tasks.ThreadRunOutcome`

**Declared access** `internal`

Identifies how a Ring-3 thread dispatch returned control to the kernel scheduler.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Yielded` | `ThreadRunOutcome` | Thread voluntarily yielded via Call 8 (ThreadYield). |
| `KilledOnFault` | `ThreadRunOutcome` | Thread triggered a Ring-3 CPU exception and its task was killed and reclaimed. |
| `FrozenOnFault` | `ThreadRunOutcome` | Thread triggered a Ring-3 CPU exception with FreezeOnFault set and was suspended. |
| `Preempted` | `ThreadRunOutcome` | Thread was preempted asynchronously by a Local APIC timer or reschedule interrupt. |
| `Blocked` | `ThreadRunOutcome` | Thread parked in WaitSetWait until signaled or timed out. |
| `Exited` | `ThreadRunOutcome` | Thread exited cleanly via Call 8 with [`ThreadManager.ThreadExitMagic`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-ThreadManager). |
