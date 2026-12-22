[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Tasks.CloseRegistration`

**Declared access** `internal`

Tracks ownership, completion, and hardware teardown status for one consumed task management close across task generations.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `TargetTaskId` | `uint` | One-based identifier of the target task being closed. |
| `TargetGeneration` | `uint` | Expected object generation of the target task. |
| `OwnerTaskId` | `uint` | One-based identifier of the supervisor task currently responsible for completing this close, or 0 for kernel or fault origins. |
| `OwnerGeneration` | `uint` | Expected object generation of [`CloseRegistration.OwnerTaskId`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-CloseRegistration), or 0 when unowned. |
| `Active` | `byte` | Non-zero while this registration slot is allocated. |
| `Completed` | `byte` | Non-zero once teardown for the target task generation has completed. |
| `HardwareFailed` | `byte` | Non-zero when any hardware IOMMU flush timed out across the target task or its descendants. |
| `Reserved` | `byte` | Reserved alignment byte set to 0. |
