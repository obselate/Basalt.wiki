[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Tasks.SyscallContractCore`

**Declared access** `internal`

Implements dual-target Ring-0 capability syscall validation and dispatch shared between live SyscallDispatcher and host tests.

## Internal members

[DispatchCapGrant](#dispatchcapgrant) / [DispatchCapRevoke](#dispatchcaprevoke) / [DispatchTaskCreate](#dispatchtaskcreate) / [DispatchVmoMap](#dispatchvmomap) / [DispatchIommuBindVmo](#dispatchiommubindvmo) / [DispatchMmioMapBar](#dispatchmmiomapbar) / [DispatchIrqBindEvent](#dispatchirqbindevent) / [DispatchDualTargetCall](#dispatchdualtargetcall)

### DispatchCapGrant

```csharp
internal static KernelStatus DispatchCapGrant(
    TaskControlBlock* caller,
    ulong sourceHandle,
    ulong restrictedRightsRaw,
    out ulong outDerivedHandle
)
```

Executes generalized Call 2 (CapGrant) deriving an attenuated VMO handle or an exclusive revocable DeviceCap lease.

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking CapGrant. |
| `sourceHandle` | Root VMO or root DeviceCap handle possessing [`RightsMask.Grant`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-RightsMask). |
| `restrictedRightsRaw` | Requested 8-bit attenuated rights bitmask. |
| `outDerivedHandle` | Receives the derived capability handle on success, or 0 on error. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### DispatchCapRevoke

```csharp
internal static KernelStatus DispatchCapRevoke(
    TaskControlBlock* caller,
    ulong handle,
    ulong flags,
    ulong nowTsc
)
```

Executes generalized Call 3 (CapRevoke) for VMO, DeviceCap, Channel, Thread, IrqEvent, and Task capabilities.

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking CapRevoke. |
| `handle` | Packed 64-bit capability handle to revoke or close. |
| `flags` | 0 for derived revocation or standard close, or 1 to close a VMO or root DeviceCap handle. |
| `nowTsc` | Current monotonic TSC reading for waking satisfied waiters. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### DispatchTaskCreate

```csharp
internal static KernelStatus DispatchTaskCreate(
    TaskControlBlock* caller,
    ulong flagsRaw,
    ulong faultEndpointHandle,
    ulong bootstrapEndpointHandle,
    ulong faultTag,
    out ulong outTaskHandle,
    out ulong outChildBootstrapHandle,
    ulong quotaMaxFrames,
    ulong quotaHandlesThreads
)
```

Executes generalized Call 10 (TaskCreate) with validated fault endpoint binding, optional atomic bootstrap channel handoff, optional launch correlation tag, and inescapable hierarchical resource quotas.

| Parameter | Description |
| --- | --- |
| `caller` | Supervisor or parent task invoking TaskCreate. |
| `flagsRaw` | Bitmask of [`TaskFlags`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-TaskFlags). |
| `faultEndpointHandle` | Optional fault channel endpoint handle held by `caller`, or 0. |
| `bootstrapEndpointHandle` | Optional channel endpoint moved atomically into child slot 0 when [`TaskFlags.BootstrapChannel`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-TaskFlags) is set. |
| `faultTag` | Optional non-zero 64-bit launch correlation tag when [`TaskFlags.FaultTag`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-TaskFlags) is set. |
| `outTaskHandle` | Receives the parent's packed Task capability handle on success, or 0 on failure. |
| `outChildBootstrapHandle` | Receives the child-local packed Channel handle at slot 0 when [`TaskFlags.BootstrapChannel`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-TaskFlags) is set, or 0. |
| `quotaMaxFrames` | Optional 4 KB physical frame ceiling when [`TaskFlags.ResourceQuota`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-TaskFlags) is set. |
| `quotaHandlesThreads` | Optional packed ceiling (upper 32 bits max threads, lower 32 bits max handles) when [`TaskFlags.ResourceQuota`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-TaskFlags) is set. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### DispatchVmoMap

```csharp
internal static KernelStatus DispatchVmoMap(
    TaskControlBlock* caller,
    ulong taskHandle,
    ulong vmoHandle,
    ulong vaddrHint,
    ulong offset,
    ulong length,
    ulong protRaw,
    out ulong outMappedVaddr
)
```

Executes Call 1 (VmoMap, selective unmap via MapProt.None, and in-place W^X reprotect via MapProt.Replace).

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking VmoMap. |
| `taskHandle` | Target task handle or 0 for caller. |
| `vmoHandle` | VMO capability handle. |
| `vaddrHint` | 4 KB-aligned Ring-3 virtual base address. |
| `offset` | 4 KB-aligned VMO byte offset. |
| `length` | 4 KB-aligned byte length. |
| `protRaw` | Requested 64-bit MapProt bitmask. |
| `outMappedVaddr` | Receives mapped, unmapped, or reprotected virtual base address on success, or 0 on error. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### DispatchIommuBindVmo

```csharp
internal static KernelStatus DispatchIommuBindVmo(
    TaskControlBlock* caller,
    ulong deviceCapHandle,
    ulong vmoHandle,
    ulong iova,
    ulong rightsRaw
)
```

Executes Call 12 (IommuBindVmo or selective single-IOVA unbind via DmaRights.None).

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking IommuBindVmo. |
| `deviceCapHandle` | DeviceCap capability handle. |
| `vmoHandle` | VMO capability handle. |
| `iova` | 4 KB-aligned I/O virtual address. |
| `rightsRaw` | Requested 64-bit DmaRights bitmask (0 to unbind this IOVA). |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### DispatchMmioMapBar

```csharp
internal static KernelStatus DispatchMmioMapBar(
    TaskControlBlock* caller,
    ulong deviceCapHandle,
    ulong barIndexRaw,
    ulong targetVaddr,
    out ulong outMappedVaddr
)
```

Executes Call 13 (MmioMapBar) with argument validation.

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking MmioMapBar. |
| `deviceCapHandle` | DeviceCap capability handle. |
| `barIndexRaw` | PCI BAR index (0..5). |
| `targetVaddr` | 4 KB-aligned Ring-3 virtual destination address. |
| `outMappedVaddr` | Receives mapped BAR virtual base address on success, or 0 on error. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### DispatchIrqBindEvent

```csharp
internal static KernelStatus DispatchIrqBindEvent(
    TaskControlBlock* caller,
    ulong deviceCapHandle,
    ulong vectorIndexRaw,
    out ulong outIrqHandle
)
```

Executes Call 14 (IrqBindEvent) with argument validation.

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking IrqBindEvent. |
| `deviceCapHandle` | DeviceCap capability handle. |
| `vectorIndexRaw` | Zero-based MSI-X vector index. |
| `outIrqHandle` | Receives packed IrqEvent capability handle on success, or 0 on error. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### DispatchDualTargetCall

```csharp
internal static KernelStatus DispatchDualTargetCall(
    TaskControlBlock* caller,
    ulong callId,
    ulong arg0,
    ulong arg1,
    ulong arg2,
    ulong arg3,
    ulong arg4,
    ulong arg5,
    ulong nowTsc,
    out ulong out0,
    out ulong out1
)
```

Dispatches any dual-target non-scheduler-unwinding syscall (Calls 0..6, 10, 12..14, and unknown IDs) for host tests.

| Parameter | Description |
| --- | --- |
| `caller` | Calling task control block. |
| `callId` | Syscall identifier. |
| `arg0` | First syscall argument. |
| `arg1` | Second syscall argument. |
| `arg2` | Third syscall argument. |
| `arg3` | Fourth syscall argument. |
| `arg4` | Fifth syscall argument. |
| `arg5` | Sixth syscall argument. |
| `nowTsc` | Monotonic timestamp value. |
| `out0` | Receives primary output value (guaranteed 0 on error). |
| `out1` | Receives secondary output value (guaranteed 0 on error). |

**Returns** Signed [`KernelStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) code.
