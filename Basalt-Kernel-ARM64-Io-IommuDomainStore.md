[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Io.IommuDomainStore`

**Declared access** `internal`

Implements dual-target IOMMU device registry, capability leases, Calls 12..13 DMA and BAR mapping, and synchronous DMA teardown. Implements kernel-mediated PCIe MSI-X and legacy MSI IRQ event bindings (Call 14), ISR signaling, and teardown. Implements IOMMU Second-Level Page Table allocation, mapping, RMRR seeding, permanent hardware frame tracking, and frame quarantine.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `MaxDevices` | `int` | Dynamic boot-proportional capacity of PCIe endpoint devices tracked in kernel storage. |
| `MaxDmaBindings` | `int` | Dynamic boot-proportional capacity of concurrent VMO-to-IOVA DMA bindings across all devices. |
| `BackendKind` | `IommuBackendKind` | Active hardware IOMMU backend kind ([`IommuBackendKind.None`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IommuBackendKind) when absent). |
| `IsHardwareActive` | `bool` | True only when hardware DMA and interrupt remapping are active and default-deny enforced. |
| `IsPageWalkCoherent` | `bool` | True when hardware IOMMU page walks snoop CPU caches without requiring CLFLUSH. |
| `SupportsSuperpage2M` | `bool` | True when all active hardware IOMMU units support 2 MB Second-Level Page Table superpage leaves. |
| `SlptLevels` | `int` | Number of Second-Level Page Table levels (3 for 39-bit AGAW, 4 for 48-bit AGAW, 5 for 57-bit AGAW). |
| `AgawCode` | `byte` | VT-d Context Entry AW field code (1 for 39-bit 3-level, 2 for 48-bit 4-level, 3 for 57-bit 5-level). |
| `MaxIovaAddress` | `ulong` | Exclusive maximum IOVA supported by the active IOMMU domain width. |
| `DeviceCount` | `uint` | Count of discovered PCIe endpoints stored in the dynamic device table. |
| `MaxIrqEvents` | `int` | Dynamic boot-proportional capacity of concurrent kernel-mediated MSI-X IRQ event bindings. |
| `VectorDeviceIrqBase` | `byte` | First CPU IDT interrupt vector reserved for remapped PCIe MSI-X device events (0x40..0xDF). |
| `DeviceIrqVectorCount` | `int` | Total number of CPU IDT vectors (0x40..0xDF) multiplexed across active PCIe device IRQ events. |
| `LegacyMsiVectorSelect` | `uint` | Explicit Call 14 vector selector requesting kernel-mediated remapped PCI MSI vector 0 on dual-capability endpoints whose MSI-X table shares a 4 KB BAR page with operational registers. |
| `MaxPendingFlushFrames` | `uint` | Hard upper cap on destroyed-VMO 4 KB frames buffered before forcing a synchronous hardware IOTLB drain. |
| `MaxPendingFlushDevices` | `uint` | Hard upper cap on distinct dirty IOMMU devices buffered in the destroyed-VMO holding pen before forcing a drain. |
| `MaxPermanentHwFrames` | `int` | Dynamic boot-proportional capacity of permanent boot IOMMU hardware table 4 KB frames tracked for KernelAudit. |
| `PermanentHwFrameCount` | `uint` | Count of permanent boot IOMMU 4 KB hardware frames recorded in the dynamic permanent frame list. |
| `QuarantinedHwFrameCount` | `ulong` | Count of unconfirmed 4 KB frames quarantined in [`PhysicalAllocator.QuarantinedBitmapPhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator) after invalidation timeouts. |
| `PendingFlushFrameCount` | `uint` | Current count of destroyed-VMO 4 KB frames buffered in the holding pen awaiting batched hardware IOTLB invalidation. |
| `TotalDeferredFlushBatches` | `ulong` | Cumulative count of batched holding-pen hardware IOTLB drains executed since boot or test reset. |
| `TotalDeferredFlushFrames` | `ulong` | Cumulative count of destroyed-VMO 4 KB frames drained through the holding pen since boot or test reset. |
| `AllocatedFrameCount` | `ulong` | Exact total count of 4 KB frames currently allocated to permanent IOMMU tables, quarantined frames, pending-flush holding pen frames, and active SLPTs. |

[GetDevicePtr](#getdeviceptr) / [GetBindingPtr](#getbindingptr) / [ResetAllForTests](#resetallfortests) / [ResetRuntimeBindings](#resetruntimebindings) / [ActivateHardware](#activatehardware) / [RegisterDiscoveredDevice](#registerdiscovereddevice) / [FindDeviceByClass](#finddevicebyclass) / [FindDeviceByBdf](#finddevicebybdf) / [ResolveAmdViFaultSourceBdf](#resolveamdvifaultsourcebdf) / [GrantDeviceToTask](#grantdevicetotask) / [GrantLease](#grantlease) / [GetDeviceGenerationLocked](#getdevicegenerationlocked) / [BindVmo](#bindvmo) / [UnbindSingleVmoIovaLocked](#unbindsinglevmoiovalocked) / [MapMmioBar](#mapmmiobar) / [ValidateDeviceTransferLocked](#validatedevicetransferlocked) / [OnHandleTransferredLocked](#onhandletransferredlocked) / [UnbindVmoDmaLocked](#unbindvmodmalocked) / [UnbindVmoDmaLocked (2)](#unbindvmodmalocked-2) / [OnTaskDestroyedLocked](#ontaskdestroyedlocked) / [RevokeDeviceLeaseLocked](#revokedeviceleaselocked) / [OnDeviceCapClosedLocked](#ondevicecapclosedlocked) / [QuarantineFaultingDeviceByBdfLocked](#quarantinefaultingdevicebybdflocked) / [RevokeTaskDmaOnFreezeLocked](#revoketaskdmaonfreezelocked) / [AuditLocked](#auditlocked) / [IsDeviceHeldByLocked](#isdeviceheldbylocked) / [GetIrqEventPtr](#getirqeventptr) / [GetIrqEventGenerationLocked](#getirqeventgenerationlocked) / [BindIrqEvent](#bindirqevent) / [SignalDeviceVectorFromIsr](#signaldevicevectorfromisr) / [SignalIrqEventFromIsr](#signalirqeventfromisr) / [IsIrqEventActiveLocked](#isirqeventactivelocked) / [IsIrqSignaledLocked](#isirqsignaledlocked) / [ConsumeIrqSignalLocked](#consumeirqsignallocked) / [GetIrqInterruptCount](#getirqinterruptcount) / [OnIrqEventClosedLocked](#onirqeventclosedlocked) / [IsIrqEventHeldByLocked](#isirqeventheldbylocked) / [GetPermanentHwFramePhys](#getpermanenthwframephys) / [IsFrameQuarantined](#isframequarantined) / [WalkQuarantinedUniqueFrames](#walkquarantineduniqueframes) / [QuarantineUnconfirmedFrame](#quarantineunconfirmedframe) / [WalkPendingFlushUniqueFrames](#walkpendingflushuniqueframes) / [EnqueuePendingFlushFrameLocked](#enqueuependingflushframelocked) / [DrainPendingDestroyedVmoFlushes](#drainpendingdestroyedvmoflushes) / [DrainPendingDestroyedVmoFlushesLocked](#drainpendingdestroyedvmoflusheslocked) / [RegisterPermanentHardwareFrame](#registerpermanenthardwareframe) / [TryBuildPermanentRmrrSlpt](#trybuildpermanentrmrrslpt) / [TryGetDeviceRmrrFallback](#trygetdevicermrrfallback) / [ResolveVtdUnitSlptRoot](#resolvevtdunitslptroot) / [MapSlpt4K](#mapslpt4k) / [MapSlpt2M](#mapslpt2m) / [SplitSlpt2MTo4K](#splitslpt2mto4k) / [UnmapSlptRange](#unmapslptrange) / [UnmapSlpt4K](#unmapslpt4k) / [TryLookupSlptMapping](#trylookupslptmapping) / [TryLookupSlptLeaf](#trylookupslptleaf) / [WalkSlptUniqueFrames](#walkslptuniqueframes) / [IsSlpt2MLeaf](#isslpt2mleaf)

### GetDevicePtr

```csharp
internal static DeviceDescriptor* GetDevicePtr(uint deviceId)
```

Returns a pointer to the [`DeviceDescriptor`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DeviceDescriptor) for one-based `deviceId`.

| Parameter | Description |
| --- | --- |
| `deviceId` | One-based device identifier (1..MaxDevices). |

**Returns** Pointer to the descriptor, or null if out of range.

### GetBindingPtr

```csharp
internal static DmaBindingEntry* GetBindingPtr(int index)
```

Returns a pointer to the [`DmaBindingEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DmaBindingEntry) at zero-based `index`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based binding index (0..MaxDmaBindings-1). |

**Returns** Pointer to the binding slot.

### ResetAllForTests

```csharp
internal static void ResetAllForTests()
```

Resets all devices, bindings, IRQ events, and IOMMU hardware state for boot or host test initialization.

### ResetRuntimeBindings

```csharp
internal static void ResetRuntimeBindings()
```

Clears all runtime task/VMO/IRQ bindings while preserving discovered hardware devices and boot IOMMU tables.

### ActivateHardware

```csharp
internal static void ActivateHardware(
    IommuBackendKind kind,
    int slptLevels,
    byte agawCode,
    bool coherent,
    ulong maxIovaOverride,
    bool supportsSuperpage2M
)
```

Activates the IOMMU capability layer with verified DMA and interrupt remapping parameters.

| Parameter | Description |
| --- | --- |
| `kind` | Active hardware backend kind (Intel VT-d, AMD-Vi, or ARM SMMUv3). |
| `slptLevels` | Number of SLPT page-table levels (3 for 39-bit, 4 for 48-bit, 5 for 57-bit). |
| `agawCode` | VT-d Context Entry AW code (1, 2, or 3). |
| `coherent` | True when hardware IOMMU page walks snoop CPU caches. |
| `maxIovaOverride` | Optional exclusive maximum IOVA ceiling when heterogeneous units mix widths, or 0 for default. |
| `supportsSuperpage2M` | True when every active IOMMU unit supports verified 2 MB SLPT superpage leaves. |

### RegisterDiscoveredDevice

```csharp
internal static uint RegisterDiscoveredDevice(in DeviceDescriptor desc)
```

Registers a discovered PCIe endpoint descriptor and returns its one-based device identifier.

| Parameter | Description |
| --- | --- |
| `desc` | Populated endpoint descriptor. |

**Returns** One-based device identifier (1..64), or 0 if the device table is full.

### FindDeviceByClass

```csharp
internal static uint FindDeviceByClass(byte classCode, byte subclass, byte progIf)
```

Finds the first discovered PCIe endpoint matching PCI class, subclass, and programming interface.

| Parameter | Description |
| --- | --- |
| `classCode` | PCI base class code (such as 0x01 Mass Storage). |
| `subclass` | PCI subclass code (such as 0x08 NVM). |
| `progIf` | PCI programming interface (such as 0x02 NVMe). |

**Returns** One-based device identifier, or 0 if no matching endpoint was discovered.

### FindDeviceByBdf

```csharp
internal static uint FindDeviceByBdf(ushort segment, ushort bdf)
```

Finds a discovered PCIe endpoint by segment and 16-bit Bus/Device/Function identifier.

| Parameter | Description |
| --- | --- |
| `segment` | PCI segment group number. |
| `bdf` | 16-bit PCI Bus/Device/Function identifier. |

**Returns** One-based device identifier, or 0 if not found.

### ResolveAmdViFaultSourceBdf

```csharp
internal static ushort ResolveAmdViFaultSourceBdf(
    ushort segment,
    byte eventCode,
    ulong ev0
)
```

Resolves the 16-bit PCI BDF of an AMD-Vi Event Log record, falling back to hardware DomainId matching when bus bits are omitted.

| Parameter | Description |
| --- | --- |
| `segment` | PCI segment group number of the reporting AMD-Vi unit. |
| `eventCode` | 4-bit AMD-Vi event code from bits 63..60 of event word 0. |
| `ev0` | Low 64-bit word of the 128-bit AMD-Vi Event Log entry. |

**Returns** Resolved 16-bit PCI Bus/Device/Function identifier.

### GrantDeviceToTask

```csharp
internal static KernelStatus GrantDeviceToTask(
    TaskControlBlock* targetTask,
    uint deviceId,
    out ulong outDeviceHandle
)
```

Grants exclusive ownership of PCIe endpoint `deviceId` into `targetTask`.

| Parameter | Description |
| --- | --- |
| `targetTask` | Driver or supervisor task receiving the DeviceCap capability. |
| `deviceId` | One-based device identifier. |
| `outDeviceHandle` | Receives the packed 64-bit DeviceCap capability handle. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### GrantLease

```csharp
internal static KernelStatus GrantLease(
    TaskControlBlock* caller,
    ulong rootDeviceHandle,
    RightsMask restrictedRights,
    out ulong outLeaseHandle
)
```

Derives an exclusive revocable driver DeviceCap lease from a root DeviceCap authority handle (Call 2).

| Parameter | Description |
| --- | --- |
| `caller` | Supervisor task holding the root DeviceCap handle with [`RightsMask.Grant`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-RightsMask). |
| `rootDeviceHandle` | Non-derived root DeviceCap handle. |
| `restrictedRights` | Requested non-zero attenuated rights subset excluding [`RightsMask.Grant`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-RightsMask). |
| `outLeaseHandle` | Receives the derived DeviceCap lease handle on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### GetDeviceGenerationLocked

```csharp
internal static uint GetDeviceGenerationLocked(uint deviceId)
```

Returns the current object generation counter for `deviceId` while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `deviceId` | One-based device identifier. |

**Returns** Current generation counter, or 0 if invalid.

### BindVmo

```csharp
internal static KernelStatus BindVmo(
    TaskControlBlock* caller,
    ulong deviceCapHandle,
    ulong vmoHandle,
    ulong iova,
    DmaRights rights
)
```

Maps a VMO into a PCIe device's hardware IOMMU Second-Level Page Table at `iova` (Call 12).

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking IommuBindVmo. |
| `deviceCapHandle` | Exclusive DeviceCap handle with Map rights. |
| `vmoHandle` | VMO capability handle with Map and matching Read/Write rights. |
| `iova` | 4 KB-aligned non-zero target I/O virtual address. |
| `rights` | Requested hardware DMA Read/Write permissions. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, [`KernelStatus.IommuRequired`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) when no IOMMU is active, or another error code.

### UnbindSingleVmoIovaLocked

```csharp
internal static KernelStatus UnbindSingleVmoIovaLocked(
    TaskControlBlock* caller,
    ulong deviceCapHandle,
    ulong vmoHandle,
    ulong iova
)
```

Selectively unbinds one active VMO-to-IOVA DMA mapping and confirms synchronous IOTLB completion while preserving all other bindings.

| Parameter | Description |
| --- | --- |
| `caller` | Calling task. |
| `deviceCapHandle` | Active DeviceCap handle with Map rights. |
| `vmoHandle` | VMO capability handle previously bound at `iova`. |
| `iova` | 4 KB-aligned IOVA base address of the binding to remove. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus), [`KernelStatus.HardwareError`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on timeout, or another negative error code.

### MapMmioBar

```csharp
internal static KernelStatus MapMmioBar(
    TaskControlBlock* caller,
    ulong deviceCapHandle,
    uint barIndex,
    ulong targetVaddr,
    out ulong outMappedVaddr
)
```

Maps non-MSI-X pages of PCIe `barIndex` into `caller` as uncacheable RW+NX (Call 13).

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking MmioMapBar. |
| `deviceCapHandle` | Exclusive DeviceCap handle with Map rights. |
| `barIndex` | PCI BAR index (0..5). |
| `targetVaddr` | 4 KB-aligned Ring-3 virtual destination base address. |
| `outMappedVaddr` | Receives the mapped Ring-3 virtual base address on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, [`KernelStatus.IommuRequired`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) when no IOMMU is active, or another error code.

### ValidateDeviceTransferLocked

```csharp
internal static KernelStatus ValidateDeviceTransferLocked(
    uint deviceId,
    uint expectedGen,
    byte isDerivedGrant
)
```

Checks whether a root or derived DeviceCap can be linearly transferred via HandleTransfer (must have zero active BAR/DMA/IRQ bindings).

| Parameter | Description |
| --- | --- |
| `deviceId` | One-based device identifier. |
| `expectedGen` | Expected authority or lease generation. |
| `isDerivedGrant` | Zero for root DeviceCap authority, or non-zero for a derived driver lease. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) when transferable, [`KernelStatus.Busy`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) if active bindings or lease exist, or an error code.

### OnHandleTransferredLocked

```csharp
internal static void OnHandleTransferredLocked(
    ObjectKind kind,
    uint objectId,
    uint toTaskId,
    uint toSlotIndex,
    byte isDerivedGrant
)
```

Updates DeviceCap (root authority or derived lease) or IrqEvent holder ownership atomically during a linear IPC HandleTransfer move.

| Parameter | Description |
| --- | --- |
| `kind` | Moved capability kind (DeviceCap or IrqEvent). |
| `objectId` | One-based object identifier. |
| `toTaskId` | One-based receiving task identifier. |
| `toSlotIndex` | Destination handle table slot index. |
| `isDerivedGrant` | Zero for root DeviceCap authority, non-zero for a derived lease. |

### UnbindVmoDmaLocked

```csharp
internal static bool UnbindVmoDmaLocked(uint vmoId, bool derivedOnly)
```

Unbinds all IOMMU DMA mappings referencing `vmoId` and confirms synchronous IOTLB invalidation BEFORE frame release.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO descriptor identifier being revoked or destroyed. |
| `derivedOnly` | True on VmoRevoke (unbinding derived DMA grants only), or false on VMO destruction. |

**Returns** True when every touched hardware IOMMU unit confirmed invalidation, or false if any timeout occurred.

### UnbindVmoDmaLocked (2)

```csharp
internal static bool UnbindVmoDmaLocked(
    uint vmoId,
    bool derivedOnly,
    bool allowDeferredFlush,
    out uint deferredDeviceId
)
```

Unbinds all IOMMU DMA mappings referencing `vmoId`, optionally deferring IOTLB flush into the 256-frame holding pen strictly for destroyed zero-handle VMOs.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO descriptor identifier being revoked or destroyed. |
| `derivedOnly` | True on CapRevoke (always 100% synchronous), or false on VMO destruction. |
| `allowDeferredFlush` | True only when destroying a zero-handle VMO eligible for bounded 256-frame holding-pen batching. |
| `deferredDeviceId` | Receives the dirty one-based device identifier when caller must enqueue backing frames into the holding pen, or 0 when flushed synchronously. |

**Returns** True when hardware invalidation succeeded or was safely queued in the holding pen, or false if any synchronous invalidation timed out.

### OnTaskDestroyedLocked

```csharp
internal static bool OnTaskDestroyedLocked(uint taskId)
```

Synchronously disables DMA, flushes IOTLB/IEC, unmaps BARs, and releases all devices and IRQs owned by `taskId`.

| Parameter | Description |
| --- | --- |
| `taskId` | One-based identifier of the task being torn down. |

**Returns** True when every hardware IOMMU domain, IOTLB, and IEC invalidation succeeded, or false if any timed out.

### RevokeDeviceLeaseLocked

```csharp
internal static KernelStatus RevokeDeviceLeaseLocked(
    TaskControlBlock* caller,
    uint deviceId,
    uint expectedAuthorityGen
)
```

Authoritatively revokes any active derived DeviceCap lease while keeping the caller's root DeviceCap authority intact (Call 3 flags=0).

| Parameter | Description |
| --- | --- |
| `caller` | Supervisor task holding the root DeviceCap. |
| `deviceId` | One-based device identifier. |
| `expectedAuthorityGen` | Expected root authority generation. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus), [`KernelStatus.HardwareError`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) if invalidation timed out, or [`KernelStatus.InvalidHandle`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus).

### OnDeviceCapClosedLocked

```csharp
internal static bool OnDeviceCapClosedLocked(
    TaskControlBlock* owner,
    uint deviceId,
    uint expectedGen,
    byte isDerivedGrant
)
```

Handles explicit CapRevoke close or unread-inbox closure for a root or derived DeviceCap handle while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `owner` | Task closing the DeviceCap handle. |
| `deviceId` | One-based device identifier. |
| `expectedGen` | Expected authority or lease generation. |
| `isDerivedGrant` | Zero for root authority handle, non-zero for derived driver lease. |

**Returns** True when hardware IOMMU teardown completed cleanly, or false on invalidation timeout.

### QuarantineFaultingDeviceByBdfLocked

```csharp
internal static bool QuarantineFaultingDeviceByBdfLocked(
    ushort segment,
    ushort bdf,
    out uint ownerTaskId,
    out uint ownerTaskGen,
    bool isrFlushTimedOut
)
```

Quarantines a faulting PCIe endpoint by BDF and returns its owning task ID and generation while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `segment` | PCI segment group. |
| `bdf` | 16-bit faulting PCI Bus/Device/Function requester identifier. |
| `ownerTaskId` | Receives the owning one-based task identifier, or 0 if unassigned. |
| `ownerTaskGen` | Receives the owning task object generation, or 0 if unassigned. |
| `isrFlushTimedOut` | True when the fault ISR context or IOTLB invalidation timed out and bound frames must be quarantined. |

**Returns** True when an active owned device matched `bdf`.

### RevokeTaskDmaOnFreezeLocked

```csharp
internal static uint RevokeTaskDmaOnFreezeLocked(uint taskId)
```

Immediately revokes all active hardware DMA bindings for a task entering FreezeOnFault while keeping DeviceCap ownership intact for later termination.

| Parameter | Description |
| --- | --- |
| `taskId` | One-based identifier of the task being frozen. |

**Returns** Count of active DMA bindings revoked synchronously across all owned devices.

### AuditLocked

```csharp
internal static ulong AuditLocked()
```

Audits device handles, IRQ event handles, DMA bindings, and SLPT leaf mappings while holding TaskLock, VmoLock, and AllocLock.

**Returns** Count of integrity violations detected.

### IsDeviceHeldByLocked

```csharp
internal static bool IsDeviceHeldByLocked(
    uint deviceId,
    uint taskId,
    uint slotIndex,
    uint targetGen,
    byte isDerivedGrant
)
```

Verifies that a root or derived DeviceCap handle slot is back-referenced by an active device descriptor.

| Parameter | Description |
| --- | --- |
| `deviceId` | One-based device identifier. |
| `taskId` | Expected holding task identifier. |
| `slotIndex` | Expected handle slot index. |
| `targetGen` | Expected authority or lease generation. |
| `isDerivedGrant` | Zero for root authority handle, non-zero for derived lease handle. |

**Returns** True when the device descriptor matches the slot exactly.

### GetIrqEventPtr

```csharp
internal static IrqEventEntry* GetIrqEventPtr(uint irqEventId)
```

Returns a pointer to the [`IrqEventEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IrqEventEntry) for one-based `irqEventId`.

| Parameter | Description |
| --- | --- |
| `irqEventId` | One-based IRQ event identifier (1..MaxIrqEvents). |

**Returns** Pointer to the IRQ event entry, or null if out of range.

### GetIrqEventGenerationLocked

```csharp
internal static uint GetIrqEventGenerationLocked(uint irqEventId)
```

Returns the current object generation counter for `irqEventId` while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `irqEventId` | One-based IRQ event identifier. |

**Returns** Current generation counter, or 0 if invalid.

### BindIrqEvent

```csharp
internal static KernelStatus BindIrqEvent(
    TaskControlBlock* caller,
    ulong deviceCapHandle,
    uint vectorIndex,
    out ulong outIrqHandle
)
```

Allocates an IOMMU IRTE slot, programs the kernel-mediated MSI-X table entry, and returns an IrqEvent handle (Call 14).

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking IrqBindEvent. |
| `deviceCapHandle` | Exclusive DeviceCap handle with Manage rights. |
| `vectorIndex` | Zero-based PCIe MSI-X vector index. |
| `outIrqHandle` | Receives the packed 64-bit IrqEvent capability handle on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, [`KernelStatus.IommuRequired`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) when no IOMMU is active, or another error code.

### SignalDeviceVectorFromIsr

```csharp
internal static void SignalDeviceVectorFromIsr(byte cpuVector, ulong nowTsc)
```

Signals all active [`IrqEventEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IrqEventEntry) instances multiplexed onto hardware IDT `cpuVector` and wakes blocked waiters.

| Parameter | Description |
| --- | --- |
| `cpuVector` | Hardware CPU IDT interrupt vector in \[0x40..0xDF\]. |
| `nowTsc` | Current monotonic TSC value. |

### SignalIrqEventFromIsr

```csharp
internal static void SignalIrqEventFromIsr(uint irqEventId, ulong nowTsc)
```

Signals an active [`IrqEventEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IrqEventEntry) from a hardware MSI-X interrupt vector or host unit test and wakes blocked waiters.

| Parameter | Description |
| --- | --- |
| `irqEventId` | One-based IRQ event identifier. |
| `nowTsc` | Current monotonic TSC value. |

### IsIrqEventActiveLocked

```csharp
internal static bool IsIrqEventActiveLocked(uint irqEventId, uint targetGen)
```

Checks whether `irqEventId` is active and matches `targetGen` while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `irqEventId` | One-based IRQ event identifier. |
| `targetGen` | Captured object generation counter. |

**Returns** True when the IRQ event is live and valid for WaitSetWait.

### IsIrqSignaledLocked

```csharp
internal static bool IsIrqSignaledLocked(uint irqEventId)
```

Reports whether `irqEventId` currently has a pending interrupt signal while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `irqEventId` | One-based IRQ event identifier. |

**Returns** True when [`IrqEventEntry.SignalPending`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IrqEventEntry) is non-zero.

### ConsumeIrqSignalLocked

```csharp
internal static void ConsumeIrqSignalLocked(uint irqEventId)
```

Clears the auto-reset signal flag on `irqEventId` when consumed by WaitSetWait.

| Parameter | Description |
| --- | --- |
| `irqEventId` | One-based IRQ event identifier. |

### GetIrqInterruptCount

```csharp
internal static ulong GetIrqInterruptCount(uint irqEventId)
```

Reads the total hardware interrupts observed on `irqEventId` for telemetry.

| Parameter | Description |
| --- | --- |
| `irqEventId` | One-based IRQ event identifier. |

**Returns** Cumulative interrupt count.

### OnIrqEventClosedLocked

```csharp
internal static bool OnIrqEventClosedLocked(
    uint irqEventId,
    uint expectedGen,
    ulong nowTsc
)
```

Handles explicit CapRevoke or handle-slot closure for an IrqEvent handle while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `irqEventId` | One-based IRQ event identifier. |
| `expectedGen` | Expected IRQ event object generation. |
| `nowTsc` | Current monotonic TSC value for waking any cancelled waiters. |

**Returns** True when IEC invalidation completed cleanly, or false on hardware timeout.

### IsIrqEventHeldByLocked

```csharp
internal static bool IsIrqEventHeldByLocked(
    uint irqEventId,
    uint taskId,
    uint slotIndex,
    uint targetGen
)
```

Verifies that an IrqEvent handle slot is back-referenced by an active IRQ event descriptor.

| Parameter | Description |
| --- | --- |
| `irqEventId` | One-based IRQ event identifier. |
| `taskId` | Expected holding task identifier. |
| `slotIndex` | Expected handle slot index. |
| `targetGen` | Expected IRQ event object generation. |

**Returns** True when the IRQ event descriptor matches the slot exactly.

### GetPermanentHwFramePhys

```csharp
internal static ulong GetPermanentHwFramePhys(uint index)
```

Returns the physical address of permanent boot IOMMU hardware frame `index`.

| Parameter | Description |
| --- | --- |
| `index` | Zero-based index below [`IommuDomainStore.PermanentHwFrameCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IommuDomainStore). |

**Returns** 4 KB physical frame address, or 0 if out of range.

### IsFrameQuarantined

```csharp
internal static bool IsFrameQuarantined(ulong framePhys)
```

Reports whether `framePhys` is currently quarantined against allocator reuse.

| Parameter | Description |
| --- | --- |
| `framePhys` | 4 KB-aligned physical frame address. |

**Returns** True when the frame bit is set in the dynamic quarantine bitmap.

### WalkQuarantinedUniqueFrames

```csharp
internal static ulong WalkQuarantinedUniqueFrames(
    ulong* seenWords,
    ulong* freeWords,
    int usedWords,
    ref ulong violations
)
```

Walks every quarantined 4 KB physical frame in the dynamic quarantine bitmap and marks it unique in [`KernelAudit`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Audit-KernelAudit).

| Parameter | Description |
| --- | --- |
| `seenWords` | Audit uniqueness bitmap words. |
| `freeWords` | Physical allocator free bitmap words. |
| `usedWords` | Active word count in the bitmaps. |
| `violations` | Violation counter incremented on duplicate, free-bit, or invalid frame collisions. |

**Returns** Exact count of quarantined 4 KB frames visited.

### QuarantineUnconfirmedFrame

```csharp
internal static void QuarantineUnconfirmedFrame(ulong framePhys)
```

Records an unconfirmed 4 KB physical frame withheld from physical allocator reuse after an IOMMU timeout.

| Parameter | Description |
| --- | --- |
| `framePhys` | 4 KB-aligned physical frame address. |

### WalkPendingFlushUniqueFrames

```csharp
internal static ulong WalkPendingFlushUniqueFrames(
    ulong* seenWords,
    ulong* freeWords,
    int usedWords,
    ref ulong violations
)
```

Walks every destroyed-VMO 4 KB frame buffered in the pending-flush holding pen and marks it unique in [`KernelAudit`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Audit-KernelAudit).

| Parameter | Description |
| --- | --- |
| `seenWords` | Audit uniqueness bitmap words. |
| `freeWords` | Physical allocator free bitmap words. |
| `usedWords` | Active word count in the bitmaps. |
| `violations` | Violation counter incremented on duplicate, free-bit, or invalid frame collisions. |

**Returns** Exact count of buffered holding-pen 4 KB frames visited.

### EnqueuePendingFlushFrameLocked

```csharp
internal static bool EnqueuePendingFlushFrameLocked(
    ulong framePhys,
    uint deviceId
)
```

Records one destroyed-VMO 4 KB backing frame in the bounded holding pen while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `framePhys` | 4 KB-aligned physical backing frame address. |
| `deviceId` | One-based device identifier awaiting hardware IOTLB invalidation. |

**Returns** True when the frame was buffered in the holding pen.

### DrainPendingDestroyedVmoFlushes

```csharp
internal static bool DrainPendingDestroyedVmoFlushes()
```

Synchronously flushes every dirty device in the destroyed-VMO holding pen and frees confirmed frames (or quarantines unconfirmed ones) while acquiring TaskLock and VmoLock.

**Returns** True when every batched hardware IOTLB invalidation confirmed cleanly.

### DrainPendingDestroyedVmoFlushesLocked

```csharp
internal static bool DrainPendingDestroyedVmoFlushesLocked()
```

Synchronously flushes every dirty device in the destroyed-VMO holding pen and releases confirmed frames while holding TaskLock and VmoLock.

**Returns** True when every hardware IOTLB invalidation confirmed cleanly, or false if any device timed out and its frames were quarantined.

### RegisterPermanentHardwareFrame

```csharp
internal static void RegisterPermanentHardwareFrame(ulong framePhys)
```

Records one permanent 4 KB physical frame owned by boot IOMMU Root, Context, IRTA, or QI hardware tables.

| Parameter | Description |
| --- | --- |
| `framePhys` | 4 KB-aligned physical frame address allocated from [`PhysicalAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator). |

### TryBuildPermanentRmrrSlpt

```csharp
internal static bool TryBuildPermanentRmrrSlpt(
    DeviceDescriptor* dev,
    IommuBackendKind backendKind,
    int slptLevels,
    bool coherent,
    out ulong outRootPhys
)
```

Builds a permanent 1-to-1 VT-d or AMD-Vi SLPT hierarchy covering all firmware unity regions applicable to `dev`.

| Parameter | Description |
| --- | --- |
| `dev` | Discovered device descriptor with [`DeviceDescriptor.HasRmrr`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DeviceDescriptor) set. |
| `backendKind` | Hardware IOMMU backend kind determining page-table entry bit layout. |
| `slptLevels` | Number of SLPT page-table levels (3, 4, or 5). |
| `coherent` | True when hardware IOMMU page walks snoop CPU caches. |
| `outRootPhys` | Receives the permanent 4 KB SLPT root physical address on success. |

**Returns** True when every unity region for `dev` was mapped 1-to-1 cleanly.

### TryGetDeviceRmrrFallback

```csharp
internal static bool TryGetDeviceRmrrFallback(
    ushort segment,
    ushort bdf,
    out ushort domainId,
    out ulong rmrrRootPhys
)
```

Looks up a non-quarantined RMRR device's permanent fallback SLPT root for seamless hardware context continuity.

| Parameter | Description |
| --- | --- |
| `segment` | PCI segment group number. |
| `bdf` | 16-bit PCI Bus/Device/Function requester identifier. |
| `domainId` | Receives the device's hardware IOMMU domain identifier. |
| `rmrrRootPhys` | Receives the permanent 4 KB RMRR SLPT root physical address. |

**Returns** True when the endpoint should revert to its permanent RMRR SLPT rather than not-present.

### ResolveVtdUnitSlptRoot

```csharp
internal static ulong ResolveVtdUnitSlptRoot(
    ulong softwareRootPhys,
    byte unitAgaw,
    int softwareLevels
)
```

Resolves the hardware SLPT root physical address for a VT-d unit from a 4-level or 5-level software SLPT root.

| Parameter | Description |
| --- | --- |
| `softwareRootPhys` | 4 KB physical address of the software SLPT root table. |
| `unitAgaw` | Target unit AW encoding (1 for 3-level 39-bit, 2 for 4-level 48-bit, 3 for 5-level 57-bit). |
| `softwareLevels` | Software SLPT depth (defaults to active [`IommuDomainStore.SlptLevels`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IommuDomainStore) when 0). |

**Returns** 4 KB physical root address matching `unitAgaw`, or 0 if unmapped.

### MapSlpt4K

```csharp
internal static bool MapSlpt4K(
    ulong rootPhys,
    ulong iova,
    ulong framePhys,
    DmaRights rights,
    uint* slptFrameCount,
    bool isDeviceMmio,
    uint quotaGroupId
)
```

Maps one 4 KB physical page at `iova` inside a VT-d, AMD-Vi, or ARM SMMUv3 translation table.

| Parameter | Description |
| --- | --- |
| `rootPhys` | Physical address of the SLPT root table. |
| `iova` | 4 KB-aligned I/O virtual address. |
| `framePhys` | 4 KB-aligned physical backing frame address. |
| `rights` | Requested DMA read/write permissions. |
| `slptFrameCount` | Optional per-device counter incremented when allocating intermediate SLPT frames. |
| `isDeviceMmio` | True when mapping a device doorbell page such as GITS_TRANSLATER with Device-nGnRnE attributes. |
| `quotaGroupId` | Optional quota group identifier charged for allocated intermediate SLPT frames. |

**Returns** True when the leaf entry was written successfully.

### MapSlpt2M

```csharp
internal static bool MapSlpt2M(
    ulong rootPhys,
    ulong iova,
    ulong basePhys,
    DmaRights rights,
    uint* slptFrameCount,
    uint quotaGroupId
)
```

Maps one verified contiguous 2 MB superpage leaf at `iova` inside a VT-d, AMD-Vi, or ARM SMMUv3 SLPT.

| Parameter | Description |
| --- | --- |
| `rootPhys` | Physical address of the SLPT root table. |
| `iova` | 2 MB-aligned I/O virtual address. |
| `basePhys` | 2 MB-aligned contiguous physical base address owned by one VMO. |
| `rights` | Uniform hardware DMA read/write permissions for the full 2 MB range. |
| `slptFrameCount` | Optional per-device counter incremented when allocating intermediate SLPT frames. |
| `quotaGroupId` | Optional quota group identifier charged for allocated intermediate SLPT frames. |

**Returns** True when the 2 MB superpage leaf was installed cleanly without colliding with an existing PD entry.

### SplitSlpt2MTo4K

```csharp
internal static bool SplitSlpt2MTo4K(
    ulong rootPhys,
    ulong iova,
    uint* slptFrameCount,
    uint quotaGroupId
)
```

Atomically splits a present 2 MB superpage leaf covering `iova` into 512 equivalent 4 KB SLPT leaves.

| Parameter | Description |
| --- | --- |
| `rootPhys` | Physical address of the SLPT root table. |
| `iova` | Any IOVA inside the target 2 MB superpage. |
| `slptFrameCount` | Optional per-device SLPT frame counter incremented for the new Level-1 table. |
| `quotaGroupId` | Optional quota group identifier charged for the new Level-1 table. |

**Returns** True when the 2 MB leaf was replaced with a 512-entry 4 KB leaf table.

### UnmapSlptRange

```csharp
internal static bool UnmapSlptRange(
    ulong rootPhys,
    ulong startIova,
    uint pageCount,
    uint* slptFrameCount,
    uint quotaGroupId,
    out bool touched2MLeaf
)
```

Unmaps a contiguous IOVA range across 4 KB and 2 MB SLPT leaves, splitting any partially overlapping 2 MB leaf atomically.

| Parameter | Description |
| --- | --- |
| `rootPhys` | Physical address of the SLPT root table. |
| `startIova` | 4 KB-aligned starting IOVA. |
| `pageCount` | Number of 4 KB pages to unmap. |
| `slptFrameCount` | Optional per-device SLPT frame counter updated if a 2 MB split allocates a leaf table. |
| `quotaGroupId` | Optional quota group identifier charged if a 2 MB split allocates a leaf table. |
| `touched2MLeaf` | Receives true whenever a 2 MB superpage leaf was cleared or split and requires domain-wide IOTLB flush. |

**Returns** True if at least one present entry was cleared.

### UnmapSlpt4K

```csharp
internal static bool UnmapSlpt4K(ulong rootPhys, ulong iova)
```

Clears one 4 KB leaf entry at `iova` inside a device Second-Level Page Table.

| Parameter | Description |
| --- | --- |
| `rootPhys` | Physical address of the SLPT root table. |
| `iova` | 4 KB-aligned I/O virtual address to unmap. |

**Returns** True if a present leaf entry was cleared.

### TryLookupSlptMapping

```csharp
internal static bool TryLookupSlptMapping(
    ulong rootPhys,
    ulong iova,
    out ulong physAddr,
    out bool is2MLeaf
)
```

Resolves `iova` inside `rootPhys` to its backing 4 KB physical address and superpage indicator.

| Parameter | Description |
| --- | --- |
| `rootPhys` | Physical address of the SLPT root table. |
| `iova` | 4 KB-aligned I/O virtual address. |
| `physAddr` | Receives the resolved 4 KB-aligned physical address on success. |
| `is2MLeaf` | Receives true when `iova` is translated by a Level-2 2 MB superpage leaf. |

**Returns** True when a present 4 KB or 2 MB leaf translates `iova`.

### TryLookupSlptLeaf

```csharp
internal static bool TryLookupSlptLeaf(
    ulong rootPhys,
    ulong iova,
    out ulong leafEntry
)
```

Looks up a raw 64-bit SLPT leaf entry for `iova` inside `rootPhys`, resolving 2 MB leaves to the exact 4 KB sub-page address.

| Parameter | Description |
| --- | --- |
| `rootPhys` | Physical address of the SLPT root table. |
| `iova` | 4 KB-aligned I/O virtual address. |
| `leafEntry` | Receives the raw or synthesized 64-bit leaf entry when present. |

**Returns** True when a present 4 KB or 2 MB leaf entry exists at `iova`.

### WalkSlptUniqueFrames

```csharp
internal static ulong WalkSlptUniqueFrames(
    ulong tablePhys,
    int level,
    ulong* seenWords,
    ulong* freeWords,
    int usedWords,
    ref ulong violations
)
```

Recursively walks an active device SLPT tree, marking every table frame unique in [`KernelAudit`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Audit-KernelAudit).

| Parameter | Description |
| --- | --- |
| `tablePhys` | Physical address of the current SLPT table. |
| `level` | Current level (3, 4, or 5 at root, 1 at leaf PT). |
| `seenWords` | Audit uniqueness bitmap words. |
| `freeWords` | Physical allocator free bitmap words. |
| `usedWords` | Active word count in the bitmaps. |
| `violations` | Violation counter incremented on duplicate or invalid frames. |

**Returns** Exact count of 4 KB SLPT frames visited.

### IsSlpt2MLeaf

```csharp
internal static bool IsSlpt2MLeaf(ulong entry)
```

Checks whether a 64-bit Level-2 SLPT entry encodes a 2 MB superpage leaf for the active [`IommuDomainStore.BackendKind`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IommuDomainStore).

| Parameter | Description |
| --- | --- |
| `entry` | Raw 64-bit Level-2 SLPT entry. |

**Returns** True when the entry is a present 2 MB superpage leaf rather than a child PT pointer.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_devicesPhys` | `ulong` | Physical base address of the permanently carved [`DeviceDescriptor`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DeviceDescriptor) table. |
| `_bindingsPhys` | `ulong` | Physical base address of the permanently carved [`DmaBindingEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DmaBindingEntry) table. |
| `_allocatedEpoch` | `ulong` | PhysicalAllocator initialization epoch for which IOMMU tables were carved. |
| `_nextUnbindHint` | `int` | Roving start index accelerating sequential selective DMA unbind scans. |
| `_irqEventsPhys` | `ulong` | Physical base address of the permanently carved [`IrqEventEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IrqEventEntry) table. |
| `_vectorIrqHeads` | `DeviceVectorHeadStorage` | Per-vector singly-linked list head one-based IRQ event identifiers for vectors \[0x40..0xDF\]. |
| `MaxRmrrPagesPerRegion` | `ulong` | Maximum 4 KB pages permitted per DMAR RMRR region when constructing 1-to-1 SLPT mappings (256 MB). |
| `_pendingFlushDirtyDeviceCount` | `uint` | Count of distinct dirty devices queued in [`IommuDomainStore._pendingFlush`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IommuDomainStore). |
| `_pendingFlush` | `PendingIommuFlushStorage` | Bounded holding pen buffering destroyed-VMO 4 KB frames awaiting hardware IOTLB confirmation. |
| `_permanentFramesPhys` | `ulong` | Physical base address of the permanently carved permanent IOMMU hardware frame address array. |
| `_quarantinedMinWord` | `int` | Lowest dirty word index set in the quarantine bitmap when [`IommuDomainStore.QuarantinedHwFrameCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IommuDomainStore) is non-zero. |
| `_quarantinedMaxWord` | `int` | Highest dirty word index set in the quarantine bitmap when [`IommuDomainStore.QuarantinedHwFrameCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IommuDomainStore) is non-zero. |

[EnsureInitialized](#ensureinitialized) / [SyncDeviceCommandFlagsLocked](#syncdevicecommandflagslocked) / [SyncDeviceMsixStateLocked](#syncdevicemsixstatelocked) / [GrantLeaseLocked](#grantleaselocked) / [HasActiveDeviceBindingsLocked](#hasactivedevicebindingslocked) / [ResolveActiveDeviceOwnerLocked](#resolveactivedeviceownerlocked) / [FinishUnbindWithLeafReclaimLocked](#finishunbindwithleafreclaimlocked) / [QuarantineDeviceOnUnbindSyncFailureLocked](#quarantinedeviceonunbindsyncfailurelocked) / [BindVmoLocked](#bindvmolocked) / [MapMmioBarLocked](#mapmmiobarlocked) / [UnmapBarRangeLocked](#unmapbarrangelocked) / [TryVerifyContiguous2MRun](#tryverifycontiguous2mrun) / [QuiesceDeviceWithFlrLocked](#quiescedevicewithflrlocked) / [ReleaseDeviceInternalLocked](#releasedeviceinternallocked) / [ResetIrqEventTable](#resetirqeventtable) / [BindIrqEventLocked](#bindirqeventlocked) / [UnlinkIrqFromVectorLocked](#unlinkirqfromvectorlocked) / [DisableIrqEventLocked](#disableirqeventlocked) / [QuarantineFrameInternal](#quarantineframeinternal) / [ResetPageTableLedgers](#resetpagetableledgers) / [RecordPendingFlushDirtyDeviceLocked](#recordpendingflushdirtydevicelocked) / [CanAcceptPendingFlushLocked](#canacceptpendingflushlocked) / [MapPermanentRmrrPage4K](#mappermanentrmrrpage4k) / [SeedActiveSlptRmrrMappings](#seedactiveslptrmrrmappings) / [AllocSlptFrame](#allocslptframe) / [FreeSlptFrame](#freeslptframe) / [UnlinkEmptySlptLeafTablesInRange](#unlinkemptyslptleaftablesinrange) / [DestroySlptTree](#destroyslpttree) / [QuarantineSlptTree](#quarantineslpttree) / [ExtractSlpt2MPhys](#extractslpt2mphys) / [ExtractSlpt2MRights](#extractslpt2mrights) / [FormatSlpt2MLeafEntry](#formatslpt2mleafentry) / [IsSlptEntryPresent](#isslptentrypresent) / [FormatSlptDirEntry](#formatslptdirentry) / [FormatSlptLeafEntry](#formatslptleafentry) / [MarkSlptFrameUnique](#markslptframeunique)

### EnsureInitialized

```csharp
private static void EnsureInitialized()
```

Ensures boot-proportional device, DMA binding, IRQ event, and permanent frame tables are carved for the active [`PhysicalAllocator.InitEpoch`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator).

### SyncDeviceCommandFlagsLocked

```csharp
private static void SyncDeviceCommandFlagsLocked(
    DeviceDescriptor* dev,
    bool enableMemory,
    bool enableBusMaster,
    bool disableIntx
)
```

Updates PCIe Command flags via ECAM only when the desired Memory, BusMaster, or INTx state differs from cache.

| Parameter | Description |
| --- | --- |
| `dev` | Target device descriptor. |
| `enableMemory` | True to set PCI_COMMAND.MemorySpace. |
| `enableBusMaster` | True to set PCI_COMMAND.BusMaster. |
| `disableIntx` | True to set PCI_COMMAND.IntxDisable. |

### SyncDeviceMsixStateLocked

```csharp
private static void SyncDeviceMsixStateLocked(DeviceDescriptor* dev, bool enable)
```

Updates PCIe MSI-X enable state via ECAM only when it differs from [`DeviceDescriptor.CachedCommandState`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-DeviceDescriptor).

| Parameter | Description |
| --- | --- |
| `dev` | Target device descriptor. |
| `enable` | True to enable MSI-X and mask legacy MSI, false to disable both. |

### GrantLeaseLocked

```csharp
private static KernelStatus GrantLeaseLocked(
    TaskControlBlock* caller,
    ulong rootDeviceHandle,
    RightsMask restrictedRights,
    out ulong outLeaseHandle
)
```

Derives an exclusive revocable driver DeviceCap lease while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `caller` | Supervisor task holding the root DeviceCap. |
| `rootDeviceHandle` | Root DeviceCap handle. |
| `restrictedRights` | Attenuated rights bitmask for the lease. |
| `outLeaseHandle` | Receives the derived lease handle. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) or an explicit negative error code.

### HasActiveDeviceBindingsLocked

```csharp
private static bool HasActiveDeviceBindingsLocked(
    DeviceDescriptor* dev,
    uint deviceId
)
```

Checks whether `dev` currently holds any active DMA bindings, mapped BARs, or bound IRQ events.

| Parameter | Description |
| --- | --- |
| `dev` | Active device descriptor. |
| `deviceId` | One-based device identifier. |

**Returns** True when any hardware resource is still active on the device.

### ResolveActiveDeviceOwnerLocked

```csharp
private static KernelStatus ResolveActiveDeviceOwnerLocked(
    TaskControlBlock* caller,
    ulong deviceCapHandle,
    RightsMask requiredRight,
    out CapabilitySlot* outDevSlot,
    out DeviceDescriptor* outDev
)
```

Validates that `caller` holds active exclusive operational ownership of `deviceCapHandle`.

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking a device operation. |
| `deviceCapHandle` | Presented DeviceCap handle. |
| `requiredRight` | Required permission bit. |
| `outDevSlot` | Receives the validated capability slot. |
| `outDev` | Receives the validated device descriptor. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) when authorized, or an explicit negative error code.

### FinishUnbindWithLeafReclaimLocked

```csharp
private static KernelStatus FinishUnbindWithLeafReclaimLocked(
    DeviceDescriptor* dev,
    DmaBindingEntry* match,
    uint vmoId,
    ulong iova,
    uint unbindPages
)
```

Unmaps SLPT entries, reclaims empty leaf tables when frame usage exceeds 64 frames, and flushes the hardware IOTLB synchronously.

| Parameter | Description |
| --- | --- |
| `dev` | Active device descriptor owning the SLPT. |
| `match` | Matched active DMA binding entry to clear. |
| `vmoId` | Target VMO identifier. |
| `iova` | 4 KB-aligned starting IOVA. |
| `unbindPages` | Number of 4 KB pages to unmap. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) or [`KernelStatus.HardwareError`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on IOTLB timeout.

### QuarantineDeviceOnUnbindSyncFailureLocked

```csharp
private static void QuarantineDeviceOnUnbindSyncFailureLocked(
    DeviceDescriptor* dev,
    uint vmoId
)
```

Quarantines a device and its remaining SLPT state when synchronous hardware IOTLB invalidation times out during unbind.

| Parameter | Description |
| --- | --- |
| `dev` | Device descriptor that failed IOTLB invalidation. |
| `vmoId` | VMO identifier whose DMA unbind could not be hardware-confirmed. |

### BindVmoLocked

```csharp
private static KernelStatus BindVmoLocked(
    TaskControlBlock* caller,
    ulong deviceCapHandle,
    ulong vmoHandle,
    ulong iova,
    DmaRights rights
)
```

Maps a VMO into a device's IOMMU SLPT while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `caller` | Calling task. |
| `deviceCapHandle` | Device capability handle. |
| `vmoHandle` | VMO capability handle. |
| `iova` | Validated 4 KB-aligned IOVA. |
| `rights` | Validated DMA rights. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) or an error code.

### MapMmioBarLocked

```csharp
private static KernelStatus MapMmioBarLocked(
    TaskControlBlock* caller,
    ulong deviceCapHandle,
    uint barIndex,
    ulong targetVaddr,
    out ulong outMappedVaddr
)
```

Maps non-MSI-X BAR pages while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `caller` | Calling task. |
| `deviceCapHandle` | Device capability handle. |
| `barIndex` | PCI BAR index (0..5). |
| `targetVaddr` | Validated Ring-3 virtual address. |
| `outMappedVaddr` | Receives mapped base virtual address. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) or an error code.

### UnmapBarRangeLocked

```csharp
private static bool UnmapBarRangeLocked(
    TaskControlBlock* owner,
    DeviceDescriptor* dev,
    uint barIndex,
    ulong mappedVirt,
    ulong mappedLen
)
```

Unmaps 2 MB huge and 4 KB BAR pages covering \[`mappedVirt`, `mappedVirt` + `mappedLen`).

| Parameter | Description |
| --- | --- |
| `owner` | Task owning the virtual address space. |
| `dev` | Device descriptor owning the BAR. |
| `barIndex` | PCI BAR index (0..5). |
| `mappedVirt` | Base Ring-3 virtual address of the BAR mapping. |
| `mappedLen` | Byte length to unmap. |

**Returns** True when at least one mapping entry was cleared.

### TryVerifyContiguous2MRun

```csharp
private static bool TryVerifyContiguous2MRun(
    VmoObject* vmo,
    uint startPage,
    out ulong basePhys
)
```

Verifies that 512 consecutive 4 KB pages in `vmo` starting at `startPage` form a single 2 MB-aligned contiguous physical run.

| Parameter | Description |
| --- | --- |
| `vmo` | Active RAM-backed VMO descriptor. |
| `startPage` | Zero-based starting page index inside `vmo`. |
| `basePhys` | Receives the 2 MB-aligned physical base address when contiguous. |

**Returns** True only when all 512 pages are physically contiguous and 2 MB-aligned within `vmo`.

### QuiesceDeviceWithFlrLocked

```csharp
private static void QuiesceDeviceWithFlrLocked(DeviceDescriptor* dev)
```

Executes PCIe Function Level Reset on `dev` when supported without RMRR continuity and clears cached MSI-X table state.

| Parameter | Description |
| --- | --- |
| `dev` | Target device descriptor being quiesced prior to IOMMU domain teardown. |

### ReleaseDeviceInternalLocked

```csharp
private static bool ReleaseDeviceInternalLocked(
    TaskControlBlock* owner,
    DeviceDescriptor* dev,
    bool quarantine,
    bool releaseAuthority
)
```

Disables DMA, IRQs, BAR mappings, and SLPT frames for `dev` following strict synchronous teardown ordering.

| Parameter | Description |
| --- | --- |
| `owner` | Active operational owner task control block, if still live. |
| `dev` | Target device descriptor. |
| `quarantine` | True to retain quarantine flag instead of clearing lease ownership. |
| `releaseAuthority` | True to also clear root DeviceCap reassignment authority. |

**Returns** True when hardware IOMMU invalidations confirmed cleanly, or false on timeout.

### ResetIrqEventTable

```csharp
private static void ResetIrqEventTable()
```

Resets all IRQ event slots, vector lists, and object generations during boot or host test reset.

### BindIrqEventLocked

```csharp
private static KernelStatus BindIrqEventLocked(
    TaskControlBlock* caller,
    ulong deviceCapHandle,
    uint vectorIndex,
    out ulong outIrqHandle
)
```

Allocates an IRTE and programs MSI-X while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `caller` | Calling task. |
| `deviceCapHandle` | Device capability handle. |
| `vectorIndex` | Zero-based MSI-X vector index. |
| `outIrqHandle` | Receives the IrqEvent capability handle. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) or an error code.

### UnlinkIrqFromVectorLocked

```csharp
private static void UnlinkIrqFromVectorLocked(IrqEventEntry* ev)
```

Removes `ev` from its multiplexed IDT vector singly-linked chain while holding TaskLock.

| Parameter | Description |
| --- | --- |
| `ev` | IRQ event entry to unlink. |

### DisableIrqEventLocked

```csharp
private static bool DisableIrqEventLocked(IrqEventEntry* ev)
```

Masks the hardware MSI-X entry, clears the IRTE, flushes IEC, and deactivates `ev`.

| Parameter | Description |
| --- | --- |
| `ev` | Active IRQ event descriptor to disable. |

**Returns** True when hardware IEC invalidation confirmed cleanly.

### QuarantineFrameInternal

```csharp
private static void QuarantineFrameInternal(
    ulong framePhys,
    bool alreadyCountedInAllocated
)
```

Records an unconfirmed 4 KB physical frame in the dynamic quarantine bitmap without returning it to [`PhysicalAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator).

| Parameter | Description |
| --- | --- |
| `framePhys` | 4 KB-aligned physical frame address. |
| `alreadyCountedInAllocated` | True when the frame is already accounted in [`IommuDomainStore.AllocatedFrameCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IommuDomainStore) (such as an SLPT frame). |

### ResetPageTableLedgers

```csharp
private static void ResetPageTableLedgers(bool freePermanentFrames)
```

Resets permanent hardware frame and quarantine ledgers during boot or host test initialization.

| Parameter | Description |
| --- | --- |
| `freePermanentFrames` | True when resetting within the same [`PhysicalAllocator.InitEpoch`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator) so previously allocated permanent hardware frames are returned to the allocator. |

### RecordPendingFlushDirtyDeviceLocked

```csharp
private static bool RecordPendingFlushDirtyDeviceLocked(uint deviceId)
```

Registers `deviceId` in the pending-flush dirty device set while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `deviceId` | One-based device identifier whose SLPT entries were cleared. |

**Returns** True when the device is present or added within [`IommuDomainStore.MaxPendingFlushDevices`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IommuDomainStore).

### CanAcceptPendingFlushLocked

```csharp
private static bool CanAcceptPendingFlushLocked(uint frameCount, uint deviceId)
```

Checks whether `frameCount` frames from `deviceId` fit inside the 256-frame holding pen.

| Parameter | Description |
| --- | --- |
| `frameCount` | Number of 4 KB frames to buffer. |
| `deviceId` | One-based dirty device identifier. |

**Returns** True when buffering would not exceed the 256-frame or 16-device caps.

### MapPermanentRmrrPage4K

```csharp
private static bool MapPermanentRmrrPage4K(
    ulong rootPhys,
    IommuBackendKind backendKind,
    int slptLevels,
    bool coherent,
    ulong phys
)
```

Maps one 4 KB 1-to-1 VT-d RMRR or AMD-Vi IVMD leaf inside a permanent SLPT tree tracked in the permanent frame list.

| Parameter | Description |
| --- | --- |
| `rootPhys` | Permanent SLPT root physical address. |
| `backendKind` | Hardware IOMMU backend kind determining page-table entry bit layout. |
| `slptLevels` | Number of SLPT levels (3, 4, or 5). |
| `coherent` | True when IOMMU page walks snoop CPU caches. |
| `phys` | 4 KB-aligned physical address mapped at identical IOVA. |

**Returns** True when the 1-to-1 leaf entry was installed.

### SeedActiveSlptRmrrMappings

```csharp
private static bool SeedActiveSlptRmrrMappings(
    DeviceDescriptor* dev,
    ulong slptRootPhys,
    uint quotaGroupId
)
```

Seeds 1-to-1 RMRR page translations inside a freshly allocated active device SLPT root.

| Parameter | Description |
| --- | --- |
| `dev` | Target RMRR device descriptor. |
| `slptRootPhys` | Freshly allocated active SLPT root physical address. |
| `quotaGroupId` | Optional quota group charged for allocated intermediate SLPT frames. |

**Returns** True when every applicable RMRR page was mapped.

### AllocSlptFrame

```csharp
private static ulong AllocSlptFrame(uint quotaGroupId)
```

Allocates one zeroed 4 KB SLPT frame, charging `quotaGroupId` and incrementing [`IommuDomainStore.AllocatedFrameCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IommuDomainStore).

| Parameter | Description |
| --- | --- |
| `quotaGroupId` | Optional quota group identifier charged for the allocated frame. |

**Returns** 4 KB physical frame address, or 0 on allocation or quota failure.

### FreeSlptFrame

```csharp
private static void FreeSlptFrame(ulong phys, uint quotaGroupId)
```

Frees one 4 KB SLPT frame, refunding `quotaGroupId` and decrementing [`IommuDomainStore.AllocatedFrameCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IommuDomainStore).

| Parameter | Description |
| --- | --- |
| `phys` | 4 KB physical frame address. |
| `quotaGroupId` | Optional quota group identifier to refund. |

### UnlinkEmptySlptLeafTablesInRange

```csharp
private static uint UnlinkEmptySlptLeafTablesInRange(
    ulong rootPhys,
    ulong startIova,
    uint pageCount,
    uint* slptFrameCount,
    ulong* outFrames,
    uint maxFrames
)
```

Unlinks empty SLPT leaf page tables covering \[`startIova`, `startIova` + `pageCount` \* 4 KB) so the caller can flush IOTLB before freeing or quarantining them.

| Parameter | Description |
| --- | --- |
| `rootPhys` | Physical address of the SLPT root table. |
| `startIova` | 4 KB-aligned starting IOVA. |
| `pageCount` | Number of 4 KB pages unbound. |
| `slptFrameCount` | Per-device counter of non-root SLPT frames. |
| `outFrames` | Output buffer receiving unlinked 4 KB leaf table physical addresses. |
| `maxFrames` | Maximum number of frame addresses that fit in `outFrames`. |

**Returns** Count of unlinked SLPT leaf table frames written to `outFrames`.

### DestroySlptTree

```csharp
private static void DestroySlptTree(ulong tablePhys, int level, uint quotaGroupId)
```

Recursively frees every 4 KB table frame in a device SLPT hierarchy after synchronous IOTLB flush.

| Parameter | Description |
| --- | --- |
| `tablePhys` | Physical address of the current SLPT table. |
| `level` | Current table level (3, 4, or 5 at root, 1 at leaf PT). |
| `quotaGroupId` | Optional quota group identifier refunded for each freed frame. |

### QuarantineSlptTree

```csharp
private static void QuarantineSlptTree(
    ulong tablePhys,
    int level,
    uint quotaGroupId
)
```

Recursively quarantines every 4 KB table frame in an SLPT hierarchy whose hardware invalidation timed out.

| Parameter | Description |
| --- | --- |
| `tablePhys` | Physical address of the current SLPT table. |
| `level` | Current table level (3, 4, or 5 at root, 1 at leaf PT). |
| `quotaGroupId` | Optional quota group identifier retaining each quarantined frame. |

### ExtractSlpt2MPhys

```csharp
private static ulong ExtractSlpt2MPhys(ulong entry)
```

Extracts the 2 MB-aligned physical base address from a Level-2 2 MB SLPT superpage leaf.

| Parameter | Description |
| --- | --- |
| `entry` | Raw 64-bit Level-2 2 MB leaf entry. |

**Returns** 2 MB-aligned physical base address.

### ExtractSlpt2MRights

```csharp
private static DmaRights ExtractSlpt2MRights(ulong entry)
```

Extracts the hardware DMA read/write permissions from a Level-2 2 MB SLPT superpage leaf.

| Parameter | Description |
| --- | --- |
| `entry` | Raw 64-bit Level-2 2 MB leaf entry. |

**Returns** Decoded [`DmaRights`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-DmaRights).

### FormatSlpt2MLeafEntry

```csharp
private static ulong FormatSlpt2MLeafEntry(ulong basePhys, DmaRights rights)
```

Formats a Level-2 2 MB superpage leaf entry for Intel VT-d, AMD-Vi, or ARM SMMUv3 translation tables.

| Parameter | Description |
| --- | --- |
| `basePhys` | 2 MB-aligned contiguous physical base address. |
| `rights` | Requested hardware DMA read/write permissions. |

**Returns** Encoded 64-bit 2 MB SLPT leaf entry.

### IsSlptEntryPresent

```csharp
private static bool IsSlptEntryPresent(ulong entry)
```

Checks whether a 64-bit VT-d, AMD-Vi, or ARM SMMUv3 SLPT entry is present.

| Parameter | Description |
| --- | --- |
| `entry` | Raw 64-bit SLPT entry. |

**Returns** True when present according to the active [`IommuDomainStore.BackendKind`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IommuDomainStore).

### FormatSlptDirEntry

```csharp
private static ulong FormatSlptDirEntry(ulong childPhys, int nextLevel)
```

Formats a non-leaf SLPT directory entry for Intel VT-d, AMD-Vi, or ARM SMMUv3 with zero illegal reserved bits.

| Parameter | Description |
| --- | --- |
| `childPhys` | 4 KB-aligned physical address of the child SLPT table. |
| `nextLevel` | Child level number (4, 3, 2, or 1) used by AMD-Vi NextLevel bits \[11:9\]. |

**Returns** Encoded 64-bit SLPT directory entry.

### FormatSlptLeafEntry

```csharp
private static ulong FormatSlptLeafEntry(
    ulong framePhys,
    DmaRights rights,
    bool isDeviceMmio
)
```

Formats a 4 KB leaf SLPT entry for Intel VT-d, AMD-Vi, or ARM SMMUv3 VMSAv8-64 translation.

| Parameter | Description |
| --- | --- |
| `framePhys` | 4 KB-aligned physical backing frame address. |
| `rights` | Requested hardware DMA read/write permissions. |
| `isDeviceMmio` | True when encoding Device-nGnRnE attributes for an ARM SMMUv3 MSI-X doorbell page. |

**Returns** Encoded 64-bit SLPT leaf entry.

### MarkSlptFrameUnique

```csharp
private static void MarkSlptFrameUnique(
    ulong phys,
    ulong* seenWords,
    ulong* freeWords,
    int usedWords,
    ref ulong violations
)
```

Marks one 4 KB SLPT physical frame in the audit uniqueness bitmap.

| Parameter | Description |
| --- | --- |
| `phys` | 4 KB physical frame address. |
| `seenWords` | Audit seen bitmap words. |
| `freeWords` | Free bitmap words. |
| `usedWords` | Active word count. |
| `violations` | Violation counter incremented on collision or invalid frame. |
