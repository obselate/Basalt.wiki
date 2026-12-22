[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Capabilities.FaultRecord`

**Declared access** `internal`

Records diagnostic details for the most recent Ring-3 hardware fault.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `FaultingTask` | `ulong` | Identifier of the task that triggered the fault. |
| `FaultKind` | `uint` | Architectural CPU exception vector number. |
| `ExtraCode` | `uint` | CPU-pushed hardware error code. |
| `FaultRip` | `ulong` | Instruction pointer at which the fault occurred. |
| `FaultAddress` | `ulong` | Faulting linear address from CR2 for page faults, or zero otherwise. |
| `FrozenStateHandle` | `ulong` | Non-zero inspector token when the task was frozen via [`TaskFlags.FreezeOnFault`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-TaskFlags). |
