[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk.Abi](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi)

# `Basalt.Sdk.Abi.BasaltStatus`

**Declared access** `public`

Stable signed status codes returned across the frozen 15-call Basalt Ring-0 capability ABI.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Ok` | `BasaltStatus` | Operation succeeded. |
| `InvalidArgument` | `BasaltStatus` | Caller passed a misaligned, out-of-range, or invalid parameter. |
| `InvalidHandle` | `BasaltStatus` | Handle index, kind, rights encoding, or generation tag did not match a live slot. |
| `AccessDenied` | `BasaltStatus` | Capability handle lacks the rights required for the requested operation. |
| `WxViolation` | `BasaltStatus` | Requested virtual mapping violated strict write-xor-execute enforcement. |
| `OutOfMemory` | `BasaltStatus` | Kernel object table, handle table, or physical frame allocator is exhausted. |
| `InvalidSyscallOrigin` | `BasaltStatus` | Syscall originated outside the kernel-mapped sealed capability trampoline. |
| `Revoked` | `BasaltStatus` | Derived capability or mapping was invalidated by an authoritative revocation. |
| `IommuRequired` | `BasaltStatus` | Device DMA operation requires an active hardware IOMMU isolation domain. |
| `TimedOut` | `BasaltStatus` | Wait deadline elapsed or non-blocking receive queue was empty. |
| `PeerClosed` | `BasaltStatus` | Peer endpoint of the IPC channel was closed and no pending signal or handle remains. |
| `Busy` | `BasaltStatus` | Bounded transfer queue is full or endpoint cannot move while transferred handles are queued. |
| `HardwareError` | `BasaltStatus` | Hardware IOMMU invalidation or command completion failed or timed out. |
