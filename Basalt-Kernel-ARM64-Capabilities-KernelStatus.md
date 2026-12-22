[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Capabilities.KernelStatus`

**Declared access** `internal`

Defines stable negative error codes and success status returned across the Ring-3 capability ABI.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Ok` | `KernelStatus` | Operation succeeded. |
| `InvalidArgument` | `KernelStatus` | Caller passed a misaligned, out-of-range, or invalid parameter. |
| `InvalidHandle` | `KernelStatus` | Handle index, kind, rights encoding, or generation tag did not match a live slot. |
| `AccessDenied` | `KernelStatus` | Capability handle lacks the rights required for the requested operation. |
| `WxViolation` | `KernelStatus` | Requested virtual mapping violated strict write-xor-execute enforcement. |
| `OutOfMemory` | `KernelStatus` | Kernel object table, handle table, or physical frame allocator is exhausted. |
| `InvalidSyscallOrigin` | `KernelStatus` | Syscall originated outside the kernel-mapped sealed capability trampoline. |
| `Revoked` | `KernelStatus` | Derived capability or mapping was invalidated by an authoritative revocation. |
| `IommuRequired` | `KernelStatus` | Device DMA operation requires an active hardware IOMMU isolation domain. |
| `TimedOut` | `KernelStatus` | Wait deadline elapsed or non-blocking receive queue was empty. |
| `PeerClosed` | `KernelStatus` | Peer endpoint of the IPC channel was closed and no pending signal or handle remains. |
| `Busy` | `KernelStatus` | Bounded transfer queue is full or endpoint cannot move while transferred handles are queued. |
| `HardwareError` | `KernelStatus` | Hardware IOMMU invalidation or command completion failed or timed out. |
