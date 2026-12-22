[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Memory.VmoStore`

**Declared access** `internal`

Implements capability-checked Virtual Memory Object creation, mapping, attenuation, revocation, and shootdown-ordered teardown.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `MaxVmos` | `int` | Dynamic boot-proportional capacity of concurrently active VMOs. |
| `InlineMappingCount` | `int` | Number of inline mapping entries embedded directly inside [`VmoObject`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoObject). |
| `InlineDerivedCount` | `int` | Number of inline derived handle entries embedded directly inside [`VmoObject`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoObject). |
| `MappingsPerOverflowBlock` | `int` | Number of [`VmoMappingEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoMappingEntry) records stored per 4 KB [`VmoMappingBlock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoMappingBlock). |
| `DerivedPerOverflowBlock` | `int` | Number of [`VmoDerivedHandleEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoDerivedHandleEntry) records stored per 4 KB [`VmoDerivedBlock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoDerivedBlock). |
| `MaxTopRadixSlots` | `uint` | Maximum number of top-level radix slots inside [`VmoObject.FrameListPages`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoObject). |
| `MaxDepth1Pages` | `uint` | Maximum number of 4 KB pages stored at radix depth 1 (32 \* 512 = 16,384 pages = 64 MB). |
| `MaxPagesPerVmo` | `uint` | Maximum number of 4 KB backing pages supported per RAM VMO (32 \* 512 \* 512 = 8,388,608 pages = 32 GB). |
| `MaxMmioPagesPerVmo` | `uint` | Maximum number of 4 KB pages supported per contiguous physical MMIO VMO (16,777,216 pages = 64 GB). |
| `UserMapMax` | `ulong` | Exclusive upper virtual address allowed for Ring-3 VmoMap calls, protecting kernel-managed thread stacks and trampoline. |
| `SystemUserMapMax` | `ulong` | Exclusive upper virtual address allowed for kernel-internal thread stack VMO mappings. |
| `VmoLock` | `TicketSpinLock` | Rank-3 IRQ-safe ticket spinlock protecting VMO descriptors, mappings, derived handles, and user page tables. |

[GetVmoPtr](#getvmoptr) / [IsVmoActive](#isvmoactive) / [MarkUnconfirmedDmaLocked](#markunconfirmeddmalocked) / [OnDmaBoundLocked](#ondmaboundlocked) / [OnDmaUnboundLocked](#ondmaunboundlocked) / [GetVmoGenerationLocked](#getvmogenerationlocked) / [TryGetPageZeroVirtLocked](#trygetpagezerovirtlocked) / [GetVmoByteSizeLocked](#getvmobytesizelocked) / [GetBackingFramePhys](#getbackingframephys) / [Reset](#reset) / [CreateInternal](#createinternal) / [CreateInternalLocked](#createinternallocked) / [Create](#create) / [CreateLocked](#createlocked) / [CreatePhysicalMmio](#createphysicalmmio) / [CreatePhysicalMmioLocked](#createphysicalmmiolocked) / [WriteBytes](#writebytes) / [WriteBytesLocked](#writebyteslocked) / [ReadBytes](#readbytes) / [ReadBytesLocked](#readbyteslocked) / [WriteBytesById](#writebytesbyid) / [WriteBytesByIdLocked](#writebytesbyidlocked) / [ReadBytesById](#readbytesbyid) / [ReadBytesByIdLocked](#readbytesbyidlocked) / [OnHandleTransferredLocked](#onhandletransferredlocked) / [Map](#map) / [MapInternalById](#mapinternalbyid) / [MapInternalByIdLocked](#mapinternalbyidlocked) / [MapLocked](#maplocked) / [Grant](#grant) / [GrantLocked](#grantlocked) / [Revoke](#revoke) / [RevokeLocked](#revokelocked) / [CloseVmoHandleLocked](#closevmohandlelocked) / [DestroyVmoById](#destroyvmobyid) / [DestroyVmoByIdLocked](#destroyvmobyidlocked) / [RemoveTaskReferencesLocked](#removetaskreferenceslocked) / [DestroyOwnedByTaskLocked](#destroyownedbytasklocked)

### GetVmoPtr

```csharp
internal static VmoObject* GetVmoPtr(uint vmoId)
```

Returns a pointer to the descriptor for the specified VMO identifier.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO slot identifier. |

**Returns** Pointer to the [`VmoObject`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoObject) slot.

### IsVmoActive

```csharp
internal static bool IsVmoActive(uint vmoId)
```

Reports whether a VMO identifier refers to an active VMO descriptor.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO slot identifier. |

**Returns** True if `vmoId` is in bounds and active.

### MarkUnconfirmedDmaLocked

```csharp
internal static void MarkUnconfirmedDmaLocked(uint vmoId)
```

Marks an active VMO as having unconfirmed hardware DMA invalidation so its backing frames are quarantined on destruction.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO slot identifier. |

### OnDmaBoundLocked

```csharp
internal static void OnDmaBoundLocked(uint vmoId)
```

Increments the active DMA binding counter for `vmoId` while holding VmoLock.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO slot identifier. |

### OnDmaUnboundLocked

```csharp
internal static void OnDmaUnboundLocked(uint vmoId)
```

Decrements the active DMA binding counter for `vmoId` while holding VmoLock.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO slot identifier. |

### GetVmoGenerationLocked

```csharp
internal static uint GetVmoGenerationLocked(uint vmoId)
```

Returns the current object generation counter of an active VMO while holding VmoLock.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO slot identifier. |

**Returns** Non-zero generation counter when active, or 0 otherwise.

### TryGetPageZeroVirtLocked

```csharp
internal static byte* TryGetPageZeroVirtLocked(
    uint vmoId,
    uint expectedGen,
    ulong minByteSize
)
```

Validates VMO liveness, generation, and minimum byte length and returns a higher-half pointer to page 0 while holding VmoLock.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO slot identifier. |
| `expectedGen` | Expected object generation, or 0 to match any live generation. |
| `minByteSize` | Minimum required VMO byte length. |

**Returns** Higher-half virtual pointer to page 0, or null if validation failed.

### GetVmoByteSizeLocked

```csharp
internal static ulong GetVmoByteSizeLocked(uint vmoId)
```

Returns the page-rounded byte size of an active VMO while holding VmoLock.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO slot identifier. |

**Returns** Byte size when active, or 0 otherwise.

### GetBackingFramePhys

```csharp
internal static ulong GetBackingFramePhys(VmoObject* vmo, uint pageIndex)
```

Reads the backing 4 KB physical frame address for `pageIndex` inside `vmo`.

| Parameter | Description |
| --- | --- |
| `vmo` | Active VMO descriptor. |
| `pageIndex` | Zero-based backing page index below [`VmoObject.PageCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoObject). |

**Returns** 4 KB-aligned physical backing frame address, or 0 if out of range.

### Reset

```csharp
internal static void Reset()
```

Zeroes all VMO descriptor slots for the active [`PhysicalAllocator.InitEpoch`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator).

### CreateInternal

```csharp
internal static KernelStatus CreateInternal(
    uint ownerTaskId,
    ulong byteLength,
    out uint outVmoId
)
```

Allocates a kernel-internal VMO owned by `ownerTaskId` without consuming a Ring-3 handle slot.

| Parameter | Description |
| --- | --- |
| `ownerTaskId` | One-based owning task identifier. |
| `byteLength` | Requested byte length, rounded up to 4 KB pages. |
| `outVmoId` | Receives the zero-based VMO slot identifier on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### CreateInternalLocked

```csharp
internal static KernelStatus CreateInternalLocked(
    uint ownerTaskId,
    ulong byteLength,
    out uint outVmoId
)
```

Allocates a kernel-internal VMO while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager) and [`VmoStore.VmoLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoStore).

| Parameter | Description |
| --- | --- |
| `ownerTaskId` | One-based owning task identifier. |
| `byteLength` | Requested byte length, rounded up to 4 KB pages. |
| `outVmoId` | Receives the zero-based VMO slot identifier on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### Create

```csharp
internal static KernelStatus Create(
    TaskControlBlock* caller,
    ulong byteLength,
    ulong flags,
    out ulong outHandle
)
```

Allocates a zero-filled VMO and inserts a handle into `caller` under TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking VmoCreate. |
| `byteLength` | Requested byte length, rounded up to 4 KB pages. |
| `flags` | Reserved creation flags (must be zero). |
| `outHandle` | Receives the newly created 64-bit capability handle on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### CreateLocked

```csharp
internal static KernelStatus CreateLocked(
    TaskControlBlock* caller,
    ulong byteLength,
    ulong flags,
    out ulong outHandle
)
```

Creates a VMO while the caller holds both [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager) and [`VmoStore.VmoLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoStore).

| Parameter | Description |
| --- | --- |
| `caller` | Task owning the new VMO. |
| `byteLength` | Requested byte length, rounded up to 4 KB pages. |
| `flags` | Reserved creation flags (must be zero). |
| `outHandle` | Receives the newly created 64-bit capability handle on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### CreatePhysicalMmio

```csharp
internal static KernelStatus CreatePhysicalMmio(
    TaskControlBlock* owner,
    ulong physBase,
    ulong byteLength,
    bool writeCombining,
    out ulong outHandle
)
```

Creates a capability VMO backed by a contiguous physical MMIO region (such as UEFI GOP) without allocating or freeing RAM frames.

| Parameter | Description |
| --- | --- |
| `owner` | Task receiving the root physical MMIO VMO handle (Read, Write, Map, Grant, Transfer, Manage without Execute). |
| `physBase` | 4 KB-aligned non-zero physical base address of the MMIO window. |
| `byteLength` | Requested byte length rounded up to 4 KB pages (up to 64 MB). |
| `writeCombining` | True to map Ring-3 views with PAT PA4 Write-Combining, or false for strongly uncacheable UC. |
| `outHandle` | Receives the packed 64-bit capability handle on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### CreatePhysicalMmioLocked

```csharp
internal static KernelStatus CreatePhysicalMmioLocked(
    TaskControlBlock* owner,
    ulong physBase,
    ulong byteLength,
    bool writeCombining,
    out ulong outHandle
)
```

Creates a physical MMIO VMO while holding [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager) and [`VmoStore.VmoLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoStore).

| Parameter | Description |
| --- | --- |
| `owner` | Task owning the new physical MMIO VMO. |
| `physBase` | 4 KB-aligned non-zero physical base address. |
| `byteLength` | Requested byte length rounded up to 4 KB pages. |
| `writeCombining` | True for PAT PA4 Write-Combining, false for UC. |
| `outHandle` | Receives the packed 64-bit capability handle on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### WriteBytes

```csharp
internal static KernelStatus WriteBytes(
    TaskControlBlock* caller,
    ulong vmoHandle,
    ulong vmoOffset,
    byte* src,
    ulong length
)
```

Copies raw kernel bytes directly into a VMO's physical backing frames under TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `caller` | Task holding the VMO handle. |
| `vmoHandle` | Capability handle referencing the VMO. |
| `vmoOffset` | Destination byte offset inside the VMO. |
| `src` | Source byte buffer pointer. |
| `length` | Number of bytes to copy. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### WriteBytesLocked

```csharp
internal static KernelStatus WriteBytesLocked(
    TaskControlBlock* caller,
    ulong vmoHandle,
    ulong vmoOffset,
    byte* src,
    ulong length
)
```

Copies raw bytes into a VMO while the caller holds both TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `caller` | Task holding the VMO handle. |
| `vmoHandle` | Capability handle referencing the VMO. |
| `vmoOffset` | Destination byte offset inside the VMO. |
| `src` | Source byte buffer pointer. |
| `length` | Number of bytes to copy. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### ReadBytes

```csharp
internal static KernelStatus ReadBytes(
    TaskControlBlock* caller,
    ulong vmoHandle,
    ulong vmoOffset,
    byte* dst,
    ulong length
)
```

Reads raw bytes from a VMO's physical backing frames under TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `caller` | Task holding the VMO handle. |
| `vmoHandle` | Capability handle referencing the VMO. |
| `vmoOffset` | Source byte offset inside the VMO. |
| `dst` | Destination byte buffer pointer. |
| `length` | Number of bytes to read. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### ReadBytesLocked

```csharp
internal static KernelStatus ReadBytesLocked(
    TaskControlBlock* caller,
    ulong vmoHandle,
    ulong vmoOffset,
    byte* dst,
    ulong length
)
```

Reads raw bytes from a VMO while the caller holds both TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `caller` | Task holding the VMO handle. |
| `vmoHandle` | Capability handle referencing the VMO. |
| `vmoOffset` | Source byte offset inside the VMO. |
| `dst` | Destination byte buffer pointer. |
| `length` | Number of bytes to read. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### WriteBytesById

```csharp
internal static KernelStatus WriteBytesById(
    uint vmoId,
    ulong vmoOffset,
    byte* src,
    ulong length
)
```

Copies raw bytes into an active VMO addressed by `vmoId` under TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO descriptor identifier. |
| `vmoOffset` | Destination byte offset inside the VMO. |
| `src` | Source byte buffer pointer. |
| `length` | Number of bytes to copy. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### WriteBytesByIdLocked

```csharp
internal static KernelStatus WriteBytesByIdLocked(
    uint vmoId,
    ulong vmoOffset,
    byte* src,
    ulong length
)
```

Copies raw bytes into an active VMO addressed by `vmoId` while holding VmoLock.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO descriptor identifier. |
| `vmoOffset` | Destination byte offset inside the VMO. |
| `src` | Source byte buffer pointer. |
| `length` | Number of bytes to copy. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### ReadBytesById

```csharp
internal static KernelStatus ReadBytesById(
    uint vmoId,
    ulong vmoOffset,
    byte* dst,
    ulong length
)
```

Reads raw bytes from an active VMO addressed by `vmoId` under TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO descriptor identifier. |
| `vmoOffset` | Source byte offset inside the VMO. |
| `dst` | Destination byte buffer pointer. |
| `length` | Number of bytes to read. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### ReadBytesByIdLocked

```csharp
internal static KernelStatus ReadBytesByIdLocked(
    uint vmoId,
    ulong vmoOffset,
    byte* dst,
    ulong length
)
```

Reads raw bytes from an active VMO addressed by `vmoId` while holding VmoLock.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO descriptor identifier. |
| `vmoOffset` | Source byte offset inside the VMO. |
| `dst` | Destination byte buffer pointer. |
| `length` | Number of bytes to read. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### OnHandleTransferredLocked

```csharp
internal static void OnHandleTransferredLocked(
    uint vmoId,
    byte isDerivedGrant,
    uint fromTaskId,
    uint fromSlotIndex,
    uint toTaskId,
    uint toSlotIndex
)
```

Updates VMO ownership or derived-handle tracking atomically during a linear IPC HandleTransfer move.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO descriptor identifier. |
| `isDerivedGrant` | Non-zero when the transferred capability was derived via VmoGrant. |
| `fromTaskId` | One-based identifier of the sending task. |
| `fromSlotIndex` | Handle table slot index invalidated in the sending task. |
| `toTaskId` | One-based identifier of the receiving task. |
| `toSlotIndex` | Handle table slot index populated in the receiving task. |

### Map

```csharp
internal static KernelStatus Map(
    TaskControlBlock* caller,
    ulong taskHandle,
    ulong vmoHandle,
    ulong vaddrHint,
    ulong offset,
    ulong length,
    MapProt prot,
    out ulong outMappedVaddr
)
```

Maps a slice of a VMO into a target task address space under TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking VmoMap. |
| `taskHandle` | Target task capability handle, or 0 for `caller` itself. |
| `vmoHandle` | Capability handle referencing the VMO to map. |
| `vaddrHint` | 4 KB-aligned Ring-3 virtual address inside the user VMO window. |
| `offset` | 4 KB-aligned byte offset into the VMO. |
| `length` | 4 KB-aligned mapping length in bytes. |
| `prot` | Requested page protection flags. |
| `outMappedVaddr` | Receives the mapped Ring-3 virtual base address on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### MapInternalById

```csharp
internal static KernelStatus MapInternalById(
    TaskControlBlock* targetTask,
    uint vmoId,
    ulong vaddrHint,
    ulong offset,
    ulong length,
    MapProt prot,
    bool allowSystemUserRange,
    out ulong outMappedVaddr
)
```

Maps a kernel-internal VMO by identifier into `targetTask` under TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `targetTask` | Destination task address space. |
| `vmoId` | Zero-based VMO descriptor identifier. |
| `vaddrHint` | 4 KB-aligned Ring-3 virtual address. |
| `offset` | 4 KB-aligned byte offset into the VMO. |
| `length` | 4 KB-aligned mapping length in bytes. |
| `prot` | Requested page protection flags. |
| `allowSystemUserRange` | True only for kernel-managed thread stacks above [`VmoStore.UserMapMax`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoStore). |
| `outMappedVaddr` | Receives the mapped virtual base address on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### MapInternalByIdLocked

```csharp
internal static KernelStatus MapInternalByIdLocked(
    TaskControlBlock* targetTask,
    uint vmoId,
    ulong vaddrHint,
    ulong offset,
    ulong length,
    MapProt prot,
    bool allowSystemUserRange,
    out ulong outMappedVaddr
)
```

Maps a kernel-internal VMO by identifier while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `targetTask` | Destination task address space. |
| `vmoId` | Zero-based VMO descriptor identifier. |
| `vaddrHint` | 4 KB-aligned Ring-3 virtual address. |
| `offset` | 4 KB-aligned byte offset into the VMO. |
| `length` | 4 KB-aligned mapping length in bytes. |
| `prot` | Requested page protection flags. |
| `allowSystemUserRange` | True only for kernel-managed thread stacks above [`VmoStore.UserMapMax`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoStore). |
| `outMappedVaddr` | Receives the mapped virtual base address on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### MapLocked

```csharp
internal static KernelStatus MapLocked(
    TaskControlBlock* caller,
    ulong taskHandle,
    ulong vmoHandle,
    ulong vaddrHint,
    ulong offset,
    ulong length,
    MapProt prot,
    bool allowSystemUserRange,
    out ulong outMappedVaddr
)
```

Maps a VMO slice while the caller holds both [`TaskManager.TaskLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskManager) and [`VmoStore.VmoLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoStore).

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking VmoMap. |
| `taskHandle` | Target task capability handle, or 0 for `caller` itself. |
| `vmoHandle` | Capability handle referencing the VMO to map. |
| `vaddrHint` | 4 KB-aligned Ring-3 virtual address. |
| `offset` | 4 KB-aligned byte offset into the VMO. |
| `length` | 4 KB-aligned mapping length in bytes. |
| `prot` | Requested page protection flags. |
| `allowSystemUserRange` | True only for kernel-internal thread stack mappings above [`VmoStore.UserMapMax`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoStore). |
| `outMappedVaddr` | Receives the mapped Ring-3 virtual base address on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### Grant

```csharp
internal static KernelStatus Grant(
    TaskControlBlock* caller,
    ulong vmoHandle,
    RightsMask restrictedRights,
    out ulong outDerivedHandle
)
```

Derives a monotonically attenuated VMO handle with a subset of source handle rights under TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking VmoGrant. |
| `vmoHandle` | Source VMO capability handle with [`RightsMask.Grant`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-RightsMask). |
| `restrictedRights` | Requested rights bitmask, which must be a subset of the source rights. |
| `outDerivedHandle` | Receives the new attenuated capability handle on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### GrantLocked

```csharp
internal static KernelStatus GrantLocked(
    TaskControlBlock* caller,
    ulong vmoHandle,
    RightsMask restrictedRights,
    out ulong outDerivedHandle
)
```

Derives an attenuated VMO handle while the caller holds both TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `caller` | Task invoking VmoGrant. |
| `vmoHandle` | Source VMO capability handle with [`RightsMask.Grant`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-RightsMask). |
| `restrictedRights` | Requested rights bitmask, which must be a subset of the source rights. |
| `outDerivedHandle` | Receives the new attenuated capability handle on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### Revoke

```csharp
internal static KernelStatus Revoke(TaskControlBlock* caller, ulong vmoHandle)
```

Authoritatively revokes all derived handles and derived mappings for a VMO and issues TLB shootdowns.

| Parameter | Description |
| --- | --- |
| `caller` | Owner task invoking VmoRevoke. |
| `vmoHandle` | Non-derived VMO handle possessing [`RightsMask.Manage`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-RightsMask). |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### RevokeLocked

```csharp
internal static KernelStatus RevokeLocked(
    TaskControlBlock* caller,
    ulong vmoHandle
)
```

Revokes derived VMO handles and mappings while the caller holds both TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `caller` | Owner task invoking VmoRevoke. |
| `vmoHandle` | Non-derived VMO handle possessing [`RightsMask.Manage`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-RightsMask). |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### CloseVmoHandleLocked

```csharp
internal static KernelStatus CloseVmoHandleLocked(
    TaskControlBlock* caller,
    CapabilitySlot* slot,
    uint slotIndex
)
```

Closes a VMO capability handle, destroying the VMO with shootdown-before-free on root close and propagating HardwareError on unconfirmed DMA.

| Parameter | Description |
| --- | --- |
| `caller` | Task closing the handle. |
| `slot` | Validated VMO capability slot pointer. |
| `slotIndex` | Zero-based slot index inside `caller`. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) once closed cleanly, or [`KernelStatus.HardwareError`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) when DMA invalidation failed and frames were quarantined.

### DestroyVmoById

```csharp
internal static void DestroyVmoById(uint vmoId)
```

Unmaps all mappings of `vmoId`, invalidates derived handles, shoots down TLBs, and frees physical frames.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO descriptor identifier. |

### DestroyVmoByIdLocked

```csharp
internal static bool DestroyVmoByIdLocked(uint vmoId)
```

Unmaps, shoots down TLBs, and frees or quarantines every physical frame belonging to `vmoId` while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO descriptor identifier. |

**Returns** True when all hardware DMA invalidations for this VMO were confirmed, or false when backing frames had to be quarantined.

### RemoveTaskReferencesLocked

```csharp
internal static void RemoveTaskReferencesLocked(uint taskId)
```

Clears mapping and derived handle references belonging to a task while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `taskId` | Identifier of the destroyed task. |

### DestroyOwnedByTaskLocked

```csharp
internal static bool DestroyOwnedByTaskLocked(uint ownerTaskId)
```

Unmaps, shoots down TLBs, and frees or quarantines physical frames for all VMOs owned by `ownerTaskId`.

| Parameter | Description |
| --- | --- |
| `ownerTaskId` | Identifier of the owning task being torn down. |

**Returns** True when all hardware DMA invalidations for owned VMOs were confirmed, or false when any frames had to be quarantined.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `Page4K` | `ulong` | Standard 4 KB page size in bytes. |
| `_vmosPhys` | `ulong` | Physical base address of the permanently carved [`VmoObject`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoObject) descriptor array. |
| `_allocatedEpoch` | `ulong` | PhysicalAllocator initialization epoch for which [`VmoStore._vmosPhys`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoStore) was carved. |
| `_nextFreeVmo` | `int` | Roving allocation hint for VMO descriptors. |

[EnsureInitialized](#ensureinitialized) / [AllocateMappingSlotLocked](#allocatemappingslotlocked) / [ReleaseMappingSlotLocked](#releasemappingslotlocked) / [AllocateDerivedSlotLocked](#allocatederivedslotlocked) / [ReleaseDerivedSlotLocked](#releasederivedslotlocked) / [FreeMappingOverflowChainLocked](#freemappingoverflowchainlocked) / [FreeDerivedOverflowChainLocked](#freederivedoverflowchainlocked) / [PruneEmptyMappingBlocksLocked](#pruneemptymappingblockslocked) / [PruneEmptyDerivedBlocksLocked](#pruneemptyderivedblockslocked) / [SetBackingFramePhys](#setbackingframephys) / [AllocateVmoDescriptorLocked](#allocatevmodescriptorlocked) / [CopyBytesByIdLocked](#copybytesbyidlocked) / [UpdateTransferredVmoRefCountsLocked](#updatetransferredvmorefcountslocked) / [UnmapViewLocked](#unmapviewlocked) / [HasEnclosingMappingLocked](#hasenclosingmappinglocked) / [ApplyUnmapToMappingEntryLocked](#applyunmaptomappingentrylocked) / [TryVerifyContiguousSpanLocked](#tryverifycontiguousspanlocked) / [TryAdvanceSpanStep](#tryadvancespanstep) / [ReprotectViewLocked](#reprotectviewlocked) / [MapCoreLocked](#mapcorelocked) / [RevokeSingleMappingEntryLocked](#revokesinglemappingentrylocked) / [InvalidateSingleDerivedEntryLocked](#invalidatesinglederivedentrylocked) / [UnmapAndInvalidateVmoLocked](#unmapandinvalidatevmolocked) / [UnmapSingleMappingEntryLocked](#unmapsinglemappingentrylocked) / [ResetVmoDescriptorLocked](#resetvmodescriptorlocked) / [FreeRadixTreeLocked](#freeradixtreelocked) / [FreeVmoFramesLocked](#freevmoframeslocked)

### EnsureInitialized

```csharp
private static void EnsureInitialized()
```

Ensures the boot-proportional VMO descriptor array is carved for the current [`PhysicalAllocator.InitEpoch`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator).

### AllocateMappingSlotLocked

```csharp
private static VmoMappingEntry* AllocateMappingSlotLocked(
    VmoObject* vmo,
    bool allowEmergencyReserve,
    uint quotaGroupId,
    out VmoMappingBlock* outBlock
)
```

Allocates a free mapping record slot from `vmo`'s inline slots or demand-paged overflow chain.

| Parameter | Description |
| --- | --- |
| `vmo` | Target active VMO descriptor. |
| `allowEmergencyReserve` | True for root tasks permitted to consume the emergency frame reserve. |
| `quotaGroupId` | One-based hierarchical quota group charged if a new 4 KB overflow block is allocated. |
| `outBlock` | Receives the owning overflow block pointer, or null when allocated inline. |

**Returns** Pointer to the allocated [`VmoMappingEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoMappingEntry) slot, or null on out-of-memory.

### ReleaseMappingSlotLocked

```csharp
private static void ReleaseMappingSlotLocked(
    VmoObject* vmo,
    VmoMappingBlock* prevBlock,
    VmoMappingBlock* block,
    ulong blockPhys,
    VmoMappingEntry* entry
)
```

Deactivates one mapping entry and immediately unlinks and frees any overflow block whose live count drops to zero.

| Parameter | Description |
| --- | --- |
| `vmo` | Owning VMO descriptor. |
| `prevBlock` | Preceding overflow block in the chain, or null when head or inline. |
| `block` | Owning overflow block, or null when `entry` is inline. |
| `blockPhys` | Physical address of `block`, or 0 when inline. |
| `entry` | Mapping entry pointer to deactivate. |

### AllocateDerivedSlotLocked

```csharp
private static VmoDerivedHandleEntry* AllocateDerivedSlotLocked(
    VmoObject* vmo,
    bool allowEmergencyReserve,
    uint quotaGroupId,
    out VmoDerivedBlock* outBlock
)
```

Allocates a free derived handle slot from `vmo`'s inline slots or demand-paged overflow chain.

| Parameter | Description |
| --- | --- |
| `vmo` | Target active VMO descriptor. |
| `allowEmergencyReserve` | True for root tasks permitted to consume the emergency frame reserve. |
| `quotaGroupId` | One-based hierarchical quota group charged if a new 4 KB overflow block is allocated. |
| `outBlock` | Receives the owning overflow block pointer, or null when allocated inline. |

**Returns** Pointer to the allocated [`VmoDerivedHandleEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoDerivedHandleEntry) slot, or null on out-of-memory.

### ReleaseDerivedSlotLocked

```csharp
private static void ReleaseDerivedSlotLocked(
    VmoObject* vmo,
    VmoDerivedBlock* prevBlock,
    VmoDerivedBlock* block,
    ulong blockPhys,
    VmoDerivedHandleEntry* entry
)
```

Deactivates one derived handle entry and immediately unlinks and frees any overflow block whose live count drops to zero.

| Parameter | Description |
| --- | --- |
| `vmo` | Owning VMO descriptor. |
| `prevBlock` | Preceding overflow block in the chain, or null when head or inline. |
| `block` | Owning overflow block, or null when `entry` is inline. |
| `blockPhys` | Physical address of `block`, or 0 when inline. |
| `entry` | Derived handle entry pointer to deactivate. |

### FreeMappingOverflowChainLocked

```csharp
private static void FreeMappingOverflowChainLocked(VmoObject* vmo)
```

Frees all remaining mapping overflow blocks on `vmo` and zeroes inline mapping slots.

| Parameter | Description |
| --- | --- |
| `vmo` | Target VMO descriptor. |

### FreeDerivedOverflowChainLocked

```csharp
private static void FreeDerivedOverflowChainLocked(VmoObject* vmo)
```

Frees all remaining derived-handle overflow blocks on `vmo` and zeroes inline derived slots.

| Parameter | Description |
| --- | --- |
| `vmo` | Target VMO descriptor. |

### PruneEmptyMappingBlocksLocked

```csharp
private static void PruneEmptyMappingBlocksLocked(VmoObject* vmo)
```

Prunes any empty overflow mapping blocks on `vmo` immediately after a bulk pass.

| Parameter | Description |
| --- | --- |
| `vmo` | Target VMO descriptor. |

### PruneEmptyDerivedBlocksLocked

```csharp
private static void PruneEmptyDerivedBlocksLocked(VmoObject* vmo)
```

Prunes any empty overflow derived-handle blocks on `vmo` immediately after a bulk pass.

| Parameter | Description |
| --- | --- |
| `vmo` | Target VMO descriptor. |

### SetBackingFramePhys

```csharp
private static void SetBackingFramePhys(
    VmoObject* vmo,
    uint pageIndex,
    ulong framePhys
)
```

Writes the backing 4 KB physical frame address for `pageIndex` inside `vmo`.

| Parameter | Description |
| --- | --- |
| `vmo` | Active VMO descriptor. |
| `pageIndex` | Zero-based backing page index. |
| `framePhys` | 4 KB-aligned physical backing frame address. |

### AllocateVmoDescriptorLocked

```csharp
private static KernelStatus AllocateVmoDescriptorLocked(
    uint ownerTaskId,
    ulong byteLength,
    uint internalOwned,
    out uint outVmoId
)
```

Allocates backing frames and 3-depth radix metadata pages for a new RAM VMO descriptor while holding [`VmoStore.VmoLock`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoStore).

| Parameter | Description |
| --- | --- |
| `ownerTaskId` | One-based owning task identifier. |
| `byteLength` | Requested byte length, rounded up to 4 KB pages (up to 32 GB). |
| `internalOwned` | Non-zero for kernel-internal VMOs with no Ring-3 root handle. |
| `outVmoId` | Receives the zero-based VMO slot identifier on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### CopyBytesByIdLocked

```csharp
private static KernelStatus CopyBytesByIdLocked(
    uint vmoId,
    ulong vmoOffset,
    byte* buffer,
    ulong length,
    bool writeToVmo
)
```

Copies raw bytes to or from an active VMO addressed by `vmoId` while holding VmoLock.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO descriptor identifier. |
| `vmoOffset` | Byte offset inside the VMO. |
| `buffer` | Caller buffer pointer. |
| `length` | Number of bytes to copy. |
| `writeToVmo` | True to write from `buffer` into the VMO, or false to read from the VMO. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### UpdateTransferredVmoRefCountsLocked

```csharp
private static void UpdateTransferredVmoRefCountsLocked(
    uint fromTaskId,
    uint toTaskId
)
```

Transfers one derived VMO reference count between sending and receiving tasks.

| Parameter | Description |
| --- | --- |
| `fromTaskId` | One-based sending task identifier. |
| `toTaskId` | One-based receiving task identifier. |

### UnmapViewLocked

```csharp
private static KernelStatus UnmapViewLocked(
    TaskControlBlock* targetTask,
    uint vmoId,
    byte callerIsDerived,
    ulong vaddrHint,
    ulong offset,
    ulong length,
    bool allowSystemUserRange,
    out ulong outUnmappedVaddr
)
```

Selectively unmaps an exact or subrange virtual mapping of `vmoId` inside `targetTask` while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `targetTask` | Destination task control block. |
| `vmoId` | Zero-based VMO descriptor identifier. |
| `callerIsDerived` | Non-zero when invoked through a derived grant handle. |
| `vaddrHint` | 4 KB-aligned Ring-3 virtual start address. |
| `offset` | 4 KB-aligned byte offset into the VMO. |
| `length` | 4 KB-aligned byte length to unmap. |
| `allowSystemUserRange` | True only for kernel-managed stack mappings. |
| `outUnmappedVaddr` | Receives `vaddrHint` on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### HasEnclosingMappingLocked

```csharp
private static bool HasEnclosingMappingLocked(
    VmoObject* vmo,
    uint taskId,
    ulong vaddrHint,
    ulong reqEnd
)
```

Reports whether any active mapping on `vmo` strictly encloses \[`vaddrHint`, `reqEnd`) for `taskId`.

| Parameter | Description |
| --- | --- |
| `vmo` | Target VMO descriptor. |
| `taskId` | Target task identifier. |
| `vaddrHint` | Inclusive unmap start address. |
| `reqEnd` | Exclusive unmap end address. |

**Returns** True when splitting one mapping record into left and right pieces is required.

### ApplyUnmapToMappingEntryLocked

```csharp
private static bool ApplyUnmapToMappingEntryLocked(
    VmoObject* vmo,
    VmoMappingBlock* ownerBlock,
    VmoMappingEntry* entry,
    TaskControlBlock* targetTask,
    ulong vaddrHint,
    ulong reqEnd,
    uint startPage,
    uint pageCount,
    VmoMappingEntry* splitSlot,
    VmoMappingBlock* splitBlock
)
```

Updates, trims, removes, or splits one mapping record intersected by an unmap span.

| Parameter | Description |
| --- | --- |
| `vmo` | Owning VMO descriptor. |
| `ownerBlock` | Overflow block containing `entry`, or null when inline. |
| `entry` | Candidate mapping record. |
| `targetTask` | Target task control block. |
| `vaddrHint` | Inclusive unmap start virtual address. |
| `reqEnd` | Exclusive unmap end virtual address. |
| `startPage` | Starting VMO page index at `vaddrHint`. |
| `pageCount` | Number of 4 KB pages unmapped. |
| `splitSlot` | Preallocated right-half mapping slot used if an enclosing record is split. |
| `splitBlock` | Overflow block owning `splitSlot`, or null when inline. |

**Returns** True when an enclosing mapping was split and the unmap scan can terminate immediately.

### TryVerifyContiguousSpanLocked

```csharp
private static bool TryVerifyContiguousSpanLocked(
    VmoObject* vmo,
    uint taskId,
    byte callerIsDerived,
    ulong vaddrHint,
    ulong reqEnd,
    uint startPage,
    out bool accessDenied
)
```

Verifies that \[`vaddrHint`, `reqEnd`) is fully covered by contiguous matching mapping records of one VMO.

| Parameter | Description |
| --- | --- |
| `vmo` | Target VMO descriptor. |
| `taskId` | Target task identifier. |
| `callerIsDerived` | Non-zero when invoked through an attenuated derived VMO handle. |
| `vaddrHint` | Inclusive Ring-3 virtual start address. |
| `reqEnd` | Exclusive Ring-3 virtual end address. |
| `startPage` | Expected starting VMO page index at `vaddrHint`. |
| `accessDenied` | Set to true if the span is covered but touches a root mapping via a derived handle. |

**Returns** True when the entire requested span is covered and permitted for the caller.

### TryAdvanceSpanStep

```csharp
private static bool TryAdvanceSpanStep(
    VmoMappingEntry* entry,
    uint taskId,
    ulong reqEnd,
    ref ulong curVirt,
    ref uint curPage,
    ref bool sawRoot,
    out bool pageMismatch
)
```

Advances the contiguous span verification cursor across `entry` when it covers `curVirt`.

| Parameter | Description |
| --- | --- |
| `entry` | Candidate mapping entry. |
| `taskId` | Target task identifier. |
| `reqEnd` | Exclusive virtual end address of the requested span. |
| `curVirt` | Current virtual cursor advanced on match. |
| `curPage` | Current VMO page index cursor advanced on match. |
| `sawRoot` | Updated to true when a non-derived root mapping is traversed. |
| `pageMismatch` | Set to true when the virtual range matches but the VMO page offset does not. |

**Returns** True when the cursor was advanced by this entry.

### ReprotectViewLocked

```csharp
private static KernelStatus ReprotectViewLocked(
    TaskControlBlock* targetTask,
    uint vmoId,
    byte callerIsDerived,
    ulong vaddrHint,
    ulong offset,
    ulong length,
    MapProt baseProt,
    bool allowSystemUserRange,
    out ulong outMappedVaddr
)
```

Updates W^X page protections in-place on an existing matching mapping of `vmoId` inside `targetTask` while holding TaskLock and VmoLock.

| Parameter | Description |
| --- | --- |
| `targetTask` | Destination task control block. |
| `vmoId` | Zero-based VMO descriptor identifier. |
| `callerIsDerived` | Non-zero when invoked through a derived grant handle. |
| `vaddrHint` | 4 KB-aligned Ring-3 virtual start address. |
| `offset` | 4 KB-aligned byte offset into the VMO. |
| `length` | 4 KB-aligned byte length to reprotect. |
| `baseProt` | Validated target W^X protection mask without Replace. |
| `allowSystemUserRange` | True only for kernel-managed stack mappings. |
| `outMappedVaddr` | Receives `vaddrHint` on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, or an explicit negative error code.

### MapCoreLocked

```csharp
private static KernelStatus MapCoreLocked(
    TaskControlBlock* targetTask,
    uint vmoId,
    byte isDerivedGrant,
    ulong vaddrHint,
    ulong offset,
    ulong length,
    MapProt prot,
    bool allowSystemUserRange,
    out ulong outMappedVaddr
)
```

Validates alignment, range, W^X, and non-overlap before mapping backing pages of `vmoId` into `targetTask`.

| Parameter | Description |
| --- | --- |
| `targetTask` | Destination task control block. |
| `vmoId` | Zero-based VMO descriptor identifier. |
| `isDerivedGrant` | Non-zero when mapped through an attenuated grant handle. |
| `vaddrHint` | 4 KB-aligned Ring-3 virtual address. |
| `offset` | 4 KB-aligned byte offset into the VMO. |
| `length` | 4 KB-aligned mapping length in bytes. |
| `prot` | Requested page protection flags. |
| `allowSystemUserRange` | True only for kernel-managed thread stacks above [`VmoStore.UserMapMax`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoStore). |
| `outMappedVaddr` | Receives the mapped virtual address on success. |

**Returns** [`KernelStatus.Ok`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on success, [`KernelStatus.Busy`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-KernelStatus) on overlap, or another negative error code.

### RevokeSingleMappingEntryLocked

```csharp
private static void RevokeSingleMappingEntryLocked(
    VmoObject* vmo,
    VmoMappingBlock* ownerBlock,
    VmoMappingEntry* entry,
    uint ownerTaskId,
    CpuMask* shootdownMask,
    int cpuWords
)
```

Revokes one derived or non-owner mapping record and records affected CPUs in `shootdownMask`.

| Parameter | Description |
| --- | --- |
| `vmo` | Target VMO descriptor. |
| `ownerBlock` | Overflow block owning `entry`, or null when inline. |
| `entry` | Mapping record to inspect. |
| `ownerTaskId` | Task identifier of the root owner invoking revoke. |
| `shootdownMask` | Cumulative CPU mask requiring TLB shootdown. |
| `cpuWords` | Active 64-bit word count of `shootdownMask`. |

### InvalidateSingleDerivedEntryLocked

```csharp
private static void InvalidateSingleDerivedEntryLocked(
    VmoDerivedHandleEntry* entry
)
```

Invalidates one derived VMO handle entry in its holder task and clears its active marker.

| Parameter | Description |
| --- | --- |
| `entry` | Derived handle record to invalidate. |

### UnmapAndInvalidateVmoLocked

```csharp
private static void UnmapAndInvalidateVmoLocked(
    uint vmoId,
    CpuMask* shootdownMask,
    int cpuWords,
    DestroyShootdownSummary* summary
)
```

Unmaps all active mappings and invalidates derived handles for `vmoId`, merging fenced active-CPU bits into `shootdownMask`.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO descriptor identifier. |
| `shootdownMask` | Cumulative multi-word bitmask of CPUs requiring TLB shootdown before physical frame release. |
| `cpuWords` | Active 64-bit word count of `shootdownMask`. |
| `summary` | Optional single-mapping range summary populated for targeted teardown shootdowns, or null for whole-task teardown. |

### UnmapSingleMappingEntryLocked

```csharp
private static void UnmapSingleMappingEntryLocked(
    VmoMappingEntry* entry,
    CpuMask* shootdownMask,
    int cpuWords,
    DestroyShootdownSummary* summary
)
```

Unmaps one active mapping record during VMO teardown and merges affected CPUs into `shootdownMask`.

| Parameter | Description |
| --- | --- |
| `entry` | Mapping record to tear down. |
| `shootdownMask` | Cumulative CPU mask requiring TLB shootdown. |
| `cpuWords` | Active 64-bit word count of `shootdownMask`. |
| `summary` | Optional single-mapping range summary updated before invalidation. |

### ResetVmoDescriptorLocked

```csharp
private static void ResetVmoDescriptorLocked(
    VmoObject* vmo,
    uint usedSlots,
    uint nextGen
)
```

Resets a VMO descriptor's header fields, inline arrays, and active top-level radix slots.

| Parameter | Description |
| --- | --- |
| `vmo` | Target VMO descriptor pointer. |
| `usedSlots` | Number of leading [`VmoObject.FrameListPages`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-VmoObject) slots written for this VMO. |
| `nextGen` | Next non-zero object generation counter to retain in the freed slot. |

### FreeRadixTreeLocked

```csharp
private static void FreeRadixTreeLocked(
    VmoObject* vmo,
    uint allocatedBackingPages,
    bool quarantineBackingFrames,
    uint deferredFlushDeviceId
)
```

Frees, buffers for deferred IOTLB flush, or quarantines backing frames and releases all Depth-1/Depth-2 radix metadata pages owned by `vmo`.

| Parameter | Description |
| --- | --- |
| `vmo` | Target VMO descriptor. |
| `allocatedBackingPages` | Number of leading backing pages allocated on `vmo`. |
| `quarantineBackingFrames` | True when an IOMMU IOTLB flush failed and backing frames must be quarantined. |
| `deferredFlushDeviceId` | Non-zero dirty device identifier when backing frames must enter the bounded IOMMU holding pen instead of immediate release. |

### FreeVmoFramesLocked

```csharp
private static void FreeVmoFramesLocked(
    uint vmoId,
    VmoObject* vmo,
    bool quarantineBackingFrames,
    uint deferredFlushDeviceId
)
```

Frees, defers for batched IOTLB flush, or quarantines physical backing frames and frees radix and overflow metadata pages owned by `vmo`.

| Parameter | Description |
| --- | --- |
| `vmoId` | Zero-based VMO descriptor identifier. |
| `vmo` | Active VMO descriptor whose mappings have already been shot down. |
| `quarantineBackingFrames` | True when an IOMMU IOTLB flush failed and backing frames must be quarantined against reuse. |
| `deferredFlushDeviceId` | Non-zero dirty device identifier when backing frames enter the bounded 256-frame IOMMU holding pen. |
