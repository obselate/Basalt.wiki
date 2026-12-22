[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Tasks.ThreadState`

**Declared access** `internal`

Represents the scheduling lifecycle state of a kernel-managed Ring-3 thread.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Free` | `ThreadState` | Slot is unused and available for allocation. |
| `Ready` | `ThreadState` | Thread is ready to be dispatched to Ring 3 on any processor. |
| `Running` | `ThreadState` | Thread is currently executing in Ring 3 on a processor. |
| `Frozen` | `ThreadState` | Thread faulted in a FreezeOnFault task and is preserved for inspection. |
| `Exited` | `ThreadState` | Thread terminated and awaits handle closure or task teardown. |
| `Blocked` | `ThreadState` | Thread is blocked in WaitSetWait awaiting a channel signal, thread exit, or one-shot deadline. |
