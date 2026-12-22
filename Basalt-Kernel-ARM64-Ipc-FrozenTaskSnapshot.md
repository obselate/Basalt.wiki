[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Ipc.FrozenTaskSnapshot`

**Declared access** `internal`

Stores the 192-byte frozen register snapshot written into a 4 KB fault channel ring VMO on FreezeOnFault.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Registers` | `FrozenRegisterState` | Captured 176-byte portable register snapshot of the faulting thread. |
| `FrozenStateHandle` | `ulong` | Non-zero inspector token matching [`FaultRecord.FrozenStateHandle`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-FaultRecord). |
| `FaultingThreadId` | `uint` | One-based thread identifier of the faulting thread. |
| `FrozenThreadCount` | `uint` | Total count of task threads synchronously halted across cores. |
