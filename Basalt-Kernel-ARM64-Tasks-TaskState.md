[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Tasks.TaskState`

**Declared access** `internal`

Represents the lifecycle state of a kernel-managed Ring-3 task address space.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Free` | `TaskState` | Slot is unused and available for allocation. |
| `Ready` | `TaskState` | Task is initialized and owns an isolated PML4 and capability table. |
| `Running` | `TaskState` | At least one thread in this task is currently executing in Ring 3. |
| `Frozen` | `TaskState` | Task faulted with FreezeOnFault enabled and is preserved for inspection. |
| `Killed` | `TaskState` | Task was terminated on an unhandled fault and is being reclaimed. |
| `Stopping` | `TaskState` | Task is draining remote processors outside TaskLock prior to final reclamation. |
