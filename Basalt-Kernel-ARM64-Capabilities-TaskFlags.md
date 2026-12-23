[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Capabilities.TaskFlags`

**Declared access** `internal`

Controls per-task lifecycle and fault-handling policy.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `None` | `TaskFlags` | Default policy that kills and reclaims the task on unhandled faults. |
| `FreezeOnFault` | `TaskFlags` | Suspends the task and preserves its trap frame for inspection on fault. |
| `PicoProcess` | `TaskFlags` | Marks the task as a Ring-3 Pico-process container for foreign-ABI compatibility workloads. |
| `BootstrapChannel` | `TaskFlags` | Atomically moves the Arg2 channel endpoint into slot 0 of the new child task and returns the child handle in R8. |
| `FaultTag` | `TaskFlags` | Binds the non-zero 64-bit caller launch correlation tag in Arg3 to all FaultRecords emitted by the child task. |
| `ResourceQuota` | `TaskFlags` | Applies inescapable hierarchical subtree physical-frame, handle, and thread quotas encoded in Arg4 and Arg5. |
