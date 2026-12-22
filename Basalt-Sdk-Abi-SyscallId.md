[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk.Abi](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi)

# `Basalt.Sdk.Abi.SyscallId`

**Declared access** `public`

Frozen 15-call Ring-0 capability syscall identifiers (Calls 0 through 14).

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `VmoCreate` | `SyscallId` | Call 0: Allocate a zero-filled Virtual Memory Object. |
| `VmoMap` | `SyscallId` | Call 1: Map, unmap, or reprotect a VMO slice in a task address space. |
| `CapGrant` | `SyscallId` | Call 2: Derive a monotonically attenuated VMO or exclusive DeviceCap grant. |
| `CapRevoke` | `SyscallId` | Call 3: Revoke derived grants or close a capability handle. |
| `ChannelCreate` | `SyscallId` | Call 4: Create a bidirectional zero-copy IPC channel bound to a ring VMO. |
| `RingSignal` | `SyscallId` | Call 5: Signal the peer endpoint of an IPC channel and wake blocked waiters. |
| `HandleTransfer` | `SyscallId` | Call 6: Linearly move or dequeue a capability handle over an IPC channel. |
| `ThreadSpawn` | `SyscallId` | Call 7: Spawn a preemptive Ring-3 thread in a target task. |
| `ThreadYield` | `SyscallId` | Call 8: Yield the current processor or terminate the calling thread. |
| `WaitSetWait` | `SyscallId` | Call 9: Wait on an inline handle, handle array VMO, or pure tickless deadline. |
| `TaskCreate` | `SyscallId` | Call 10: Create an isolated Ring-3 SIP or Pico-process child task. |
| `PicoTrapRegister` | `SyscallId` | Call 11: Register a per-thread Ring-3 Pico-process syscall trap handler. |
| `IommuBindVmo` | `SyscallId` | Call 12: Bind or unbind a VMO in a PCIe device hardware IOMMU domain. |
| `MmioMapBar` | `SyscallId` | Call 13: Map non-MSI-X pages of a PCIe BAR as uncacheable RW+NX. |
| `IrqBindEvent` | `SyscallId` | Call 14: Allocate an IOMMU IRTE slot and bind an IrqEvent handle to a PCIe vector. |
