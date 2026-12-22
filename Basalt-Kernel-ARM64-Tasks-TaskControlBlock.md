[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Tasks.TaskControlBlock`

**Declared access** `internal`

Holds address space, active-CPU TLB mask, object generation, fault snapshot, and capability slots for one Ring-3 task.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `TaskId` | `uint` | One-based task identifier (0 when free). |
| `State` | `TaskState` | Current lifecycle state of the task. |
| `Flags` | `TaskFlags` | Policy flags controlling fault handling and isolation mode. |
| `ThreadCount` | `uint` | Count of live threads currently attached to this task. |
| `ObjectGeneration` | `uint` | Monotonically incremented generation counter preventing stale Task handle aliasing across slot reuse. |
| `SupervisorFaultEndpointId` | `uint` | Optional one-based IPC channel endpoint receiving FaultRecords on unhandled Ring-3 exceptions. |
| `SupervisorFaultEndpointGen` | `uint` | Expected endpoint generation binding [`TaskControlBlock.SupervisorFaultEndpointId`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskControlBlock) to its exact lifetime. |
| `IsRootTask` | `uint` | Non-zero for boot or proof root tasks not requiring an external parent management capability handle. |
| `TeardownGeneration` | `uint` | Task object generation of the active or most recently completed two-phase teardown. |
| `TeardownOwnerId` | `uint` | One-based logical CPU identifier currently executing two-phase teardown on this slot. |
| `TeardownFlags` | `uint` | Bitmask tracking active teardown, teardown hardware failure, active freeze progress, and stopping-caller adopted failures. |
| `FaultCorrelationId` | `ulong` | Stable 64-bit launch correlation identifier emitted in [`FaultRecord.FaultingTask`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-FaultRecord). |
| `ActiveCpuMask` | `CpuMask` | Multi-word bitmask of logical CPUs currently holding this task's CR3 for targeted TLB shootdowns. |
| `EverLoadedCpuMask` | `CpuMask` | Multi-word bitmask of logical CPUs that have ever loaded this task's page tables into a PCID or ASID slot. |
| `Pml4Physical` | `ulong` | Physical address of the task private PML4 table. |
| `Pml4MutationEpoch` | `ulong` | Per-task monotonically incremented epoch bumped strictly under VmoLock whenever this task's PML4 changes. |
| `UserTableFrameCount` | `uint` | Count of allocated intermediate user page-table frames (PDPT, PD, PT) in this task's PML4. |
| `ParentTaskId` | `uint` | One-based identifier of the parent task holding the linear Manage capability for this task, or 0 for root tasks. |
| `TrampolinePhys` | `ulong` | Physical address of the sealed Ring-3 syscall trampoline page. |
| `FrozenInspectorToken` | `ulong` | Inspector handle token assigned when frozen on fault. |
| `StackSlotMask` | `ulong` | Per-task 64-bit occupancy bitmap for lowest-slot kernel-allocated thread stack windows (slots 0..63). |
| `FirstFreeSlot` | `uint` | Lower-bound hint of the first unoccupied capability handle slot. |
| `LiveHandleCount` | `uint` | Count of currently occupied capability handle slots in this task. |
| `ManageHandleRefCount` | `uint` | Count of active external Task Manage capability handles targeting this task generation. |
| `OwnedVmoCount` | `uint` | Count of active VMOs currently owned by this task. |
| `VmoRefCount` | `uint` | Count of active virtual mappings and derived VMO handles referencing this task. |
| `QuotaGroupId` | `uint` | One-based hierarchical [`TaskQuotaGroup`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskQuotaGroup) identifier bounding this task subtree, or 0 if unconstrained. |
| `SlotsDirty` | `byte` | Non-zero when handle slots require a full reset before task slot reuse. |
| `TrampolineOnlyPt` | `byte` | Non-zero while the task PML4 contains only the sealed syscall trampoline mapping. |
| `TaskMetaPad` | `ushort` | Explicit alignment padding. |
| `FrozenTrapFrame` | `TrapFrame` | Captured CPU trap frame when [`TaskControlBlock.State`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskControlBlock) is [`TaskState.Frozen`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskState). |
| `Handles` | `TaskHandleTable` | Demand-paged 2-level capability handle table scaling from 256 direct slots up to 1,048,576 handles. |
