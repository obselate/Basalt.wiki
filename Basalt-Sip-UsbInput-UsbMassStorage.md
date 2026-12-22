[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.UsbInput](https://github.com/obselate/Basalt/wiki/Basalt-Sip-UsbInput)

# `Basalt.Sip.UsbInput.UsbMassStorage`

**Declared access** `public`

Ring-3 USB Mass Storage Bulk-Only Transport (BOT) SCSI block service scoped strictly to a dedicated GPT BasaltFS partition.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `IsReady` | `bool` | True when a USB Mass Storage device with a verified dedicated GPT BasaltFS partition is active. |
| `LogicalBlockBytes` | `uint` | Logical sector size reported by SCSI READ CAPACITY (512 or 4096 bytes). |
| `MaxBlockClients` | `int` | Maximum concurrent BLK.USB client sessions. |
| `OffBulkInRing` | `ulong` | Offset of the 64-TRB Bulk-IN Transfer Ring inside XhciController.DmaVirtBase. |
| `OffBulkOutRing` | `ulong` | Offset of the 64-TRB Bulk-OUT Transfer Ring inside XhciController.DmaVirtBase. |
| `PartitionBaseLba512` | `ulong` | Authorized starting 512-byte LBA of the GPT BasaltFS partition. |
| `ReadOnlyLockout` | `bool` | True when read-only hardware compatibility mode forbids all SCSI write and sync commands. |
| `SerialWord` | `ulong` | 8-byte ASCII serial or product identifier reported by BlkOpQueryGeometry. |
| `SlotId` | `uint` | Active xHCI device Slot ID of the USB Mass Storage device, or 0 if absent. |
| `TotalBlocks512` | `ulong` | Total physical 512-byte sector count reported by SCSI READ CAPACITY. |
| `VisibleBlocks512` | `ulong` | Authorized visible 512-byte sector count inside the GPT BasaltFS partition. |

[CloseClientSession](#closeclientsession) / [DetachIfSlot](#detachifslot) / [HandleBlockRequest](#handleblockrequest) / [InitializeDevice](#initializedevice) / [ResetState](#resetstate) / [Shutdown](#shutdown)

### CloseClientSession

```csharp
public static void CloseClientSession(int sessionSlot)
```

Unmaps and closes all registered client buffers for one disconnected BLK.USB session slot.

| Parameter | Description |
| --- | --- |
| `sessionSlot` | Zero-based BLK.USB client session slot (0..3). |

### DetachIfSlot

```csharp
public static void DetachIfSlot(int ctrlIndex, uint slotId)
```

Detaches USB Mass Storage state when the owning device slot is unplugged or torn down.

| Parameter | Description |
| --- | --- |
| `ctrlIndex` | Zero-based index of the reporting xHCI controller. |
| `slotId` | Detached xHCI device Slot ID. |

### HandleBlockRequest

```csharp
public static int HandleBlockRequest(
    int sessionSlot,
    bool isAdmin,
    ulong ep,
    uint opCode,
    ulong arg0,
    ulong arg1,
    ulong arg2,
    ulong arg3,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Dispatches one standard BLK.\* or read-only admin inspection RPC request against the USB Mass Storage device.

| Parameter | Description |
| --- | --- |
| `sessionSlot` | Zero-based BLK.USB client session slot (0..3). |
| `isAdmin` | True when Supervisor authorized admin disk layout inspection on this session. |
| `ep` | Client channel endpoint handle for handle transfers. |
| `opCode` | Block-I/O operation code. |
| `arg0` | First 64-bit request argument. |
| `arg1` | Second 64-bit request argument. |
| `arg2` | Third 64-bit request argument. |
| `arg3` | Fourth 64-bit request argument. |
| `outR0` | Receives response Res0. |
| `outR1` | Receives response Res1. |
| `outR2` | Receives response Res2. |
| `outR3` | Receives response Res3. |

**Returns** Signed RPC status code.

### InitializeDevice

```csharp
public static bool InitializeDevice(
    int ctrlIndex,
    ulong dmaVirt,
    ulong dmaIova,
    uint slotId,
    uint outDci,
    uint inDci
)
```

Probes a configured USB Mass Storage Bulk-Only Transport device and authorizes read-write access strictly when a dedicated GPT BasaltFS partition is found.

| Parameter | Description |
| --- | --- |
| `ctrlIndex` | Zero-based index of the owning xHCI controller. |
| `dmaVirt` | Mapped DMA virtual base address of the owning xHCI controller. |
| `dmaIova` | IOMMU DMA IOVA base address of the owning xHCI controller. |
| `slotId` | xHCI device Slot ID. |
| `outDci` | Bulk-OUT Device Context Index. |
| `inDci` | Bulk-IN Device Context Index. |

**Returns** True when a dedicated GPT BasaltFS partition was verified and mounted for BLK.USB.

### ResetState

```csharp
public static void ResetState()
```

Resets all USB Mass Storage device and client buffer state prior to hardware initialization.

### Shutdown

```csharp
public static void Shutdown()
```

Releases all registered client buffer VMO mappings on shutdown.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `ClientBufBase` | `ulong` | Virtual mapping base for BLK.USB client-registered buffer VMOs (2 MB per slot). |
| `MaxBounceBytes` | `ulong` | Maximum bytes transferred per single SCSI BOT data phase (64 KB = 128 512-byte sectors). |
| `MaxBufsPerClient` | `int` | Maximum registered VMO buffers per BLK.USB client session. |
| `MaxPagesPerBuffer` | `ulong` | Maximum 4 KB pages allowed per registered BLK.USB client buffer (2 MB). |
| `OffBounce` | `ulong` | Offset of the 64 KB DMA sector bounce buffer inside DmaVirtBase. |
| `OffCbw` | `ulong` | Offset of the 31-byte Command Block Wrapper (CBW) staging buffer inside DmaVirtBase. |
| `OffCsw` | `ulong` | Offset of the 13-byte Command Status Wrapper (CSW) staging buffer inside DmaVirtBase. |
| `_bufPages` | `ulong[]` | Flat registered client buffer page-count table. |
| `_bufRights` | `ulong[]` | Flat registered client buffer DMA-rights table. |
| `_bufVmo` | `ulong[]` | Flat registered client buffer VMO handle table (MaxBlockClients \* MaxBufsPerClient). |
| `_inDci` | `uint` | Bulk-IN Device Context Index (epNum \* 2 + 1). |
| `_nextTag` | `uint` | Monotonic CBW command tag counter. |
| `_outDci` | `uint` | Bulk-OUT Device Context Index (epNum \* 2). |
| `_ownerCtrlIndex` | `int` | Zero-based xHCI controller index owning the active USB Mass Storage device, or -1 if absent. |
| `_ownerDmaIova` | `ulong` | IOMMU DMA IOVA base address of the owning xHCI controller. |
| `_ownerDmaVirt` | `ulong` | Mapped DMA virtual base address of the owning xHCI controller. |

[ExecuteBotTransaction](#executebottransaction) / [InspectGptForBasaltPartition](#inspectgptforbasaltpartition) / [ReadBe32](#readbe32) / [ReadBe64](#readbe64) / [RunScsiInquiry](#runscsiinquiry) / [RunScsiReadCapacity](#runscsireadcapacity) / [RunScsiRequestSense](#runscsirequestsense) / [RunScsiSyncCache](#runscsisynccache) / [RunScsiTestUnitReady](#runscsitestunitready) / [TransferSectors512](#transfersectors512) / [WriteBe16](#writebe16) / [WriteBe32](#writebe32) / [WriteBe64](#writebe64)

### ExecuteBotTransaction

```csharp
private static bool ExecuteBotTransaction(uint dataLen, bool isWrite, byte cdbLen)
```

Runs a complete USB BOT CBW -&gt; optional Data -&gt; CSW transaction over xHCI Bulk-OUT and Bulk-IN pipes.

| Parameter | Description |
| --- | --- |
| `dataLen` | Number of data phase bytes (0 for no-data commands). |
| `isWrite` | True for host-to-device data phase, false for device-to-host. |
| `cdbLen` | SCSI Command Descriptor Block byte length (6..16). |

**Returns** True when CSW signature, tag, and status (0 = Passed) all match.

### InspectGptForBasaltPartition

```csharp
private static bool InspectGptForBasaltPartition(ulong totalDeviceBlocks)
```

Reads LBA 0 and GPT headers strictly read-only to authorize a whole-disk BasaltFS v2 volume or dedicated BasaltFS GPT partition.

| Parameter | Description |
| --- | --- |
| `totalDeviceBlocks` | Total logical blocks reported by SCSI READ CAPACITY. |

**Returns** True when a whole-disk BasaltFS v2 superblock or a dedicated GPT BasaltFS partition of at least 16 MB was located.

### ReadBe32

```csharp
private static uint ReadBe32(ulong src)
```

Reads a big-endian 32-bit unsigned integer from &lt;paramref name="src"/&gt;.

| Parameter | Description |
| --- | --- |
| `src` | Readable Ring-3 source address. |

**Returns** Decoded 32-bit unsigned integer.

### ReadBe64

```csharp
private static ulong ReadBe64(ulong src)
```

Reads a big-endian 64-bit unsigned integer from &lt;paramref name="src"/&gt;.

| Parameter | Description |
| --- | --- |
| `src` | Readable Ring-3 source address. |

**Returns** Decoded 64-bit unsigned integer.

### RunScsiInquiry

```csharp
private static bool RunScsiInquiry()
```

Executes SCSI INQUIRY (0x12) and extracts an 8-byte ASCII product identifier into &lt;see cref="SerialWord"/&gt;.

**Returns** True when the 36-byte inquiry response completed.

### RunScsiReadCapacity

```csharp
private static bool RunScsiReadCapacity(
    out ulong outTotalBlocks,
    out uint outBlockBytes
)
```

Executes SCSI READ CAPACITY(10) and falls back to READ CAPACITY(16) for drives larger than 2 TB.

| Parameter | Description |
| --- | --- |
| `outTotalBlocks` | Receives total logical blocks on the device. |
| `outBlockBytes` | Receives logical block length in bytes. |

**Returns** True when capacity geometry was read cleanly.

### RunScsiRequestSense

```csharp
private static bool RunScsiRequestSense()
```

Executes SCSI REQUEST SENSE (0x03) to clear unit-attention conditions after reset.

**Returns** True when the 18-byte sense response completed.

### RunScsiSyncCache

```csharp
private static bool RunScsiSyncCache()
```

Executes SCSI SYNCHRONIZE CACHE(10) (0x35) to flush device write caches to non-volatile media.

**Returns** True when the cache flush command completed.

### RunScsiTestUnitReady

```csharp
private static bool RunScsiTestUnitReady()
```

Executes SCSI TEST UNIT READY (0x00).

**Returns** True when the unit reports Ready.

### TransferSectors512

```csharp
private static bool TransferSectors512(ulong lba512, uint count512, bool isWrite)
```

Transfers &lt;paramref name="count512"/&gt; 512-byte sectors starting at &lt;paramref name="lba512"/&gt; via SCSI READ(10)/(16) or WRITE(10)/(16).

| Parameter | Description |
| --- | --- |
| `lba512` | Starting 512-byte logical block address. |
| `count512` | Number of 512-byte sectors to transfer (at most 128). |
| `isWrite` | True for WRITE, false for READ. |

**Returns** True when the BOT command, data stage, and CSW succeeded.

### WriteBe16

```csharp
private static void WriteBe16(ulong dst, ushort val)
```

Writes a big-endian 16-bit value at &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Writable Ring-3 destination address. |
| `val` | 16-bit value to store. |

### WriteBe32

```csharp
private static void WriteBe32(ulong dst, uint val)
```

Writes a big-endian 32-bit value at &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Writable Ring-3 destination address. |
| `val` | 32-bit value to store. |

### WriteBe64

```csharp
private static void WriteBe64(ulong dst, ulong val)
```

Writes a big-endian 64-bit value at &lt;paramref name="dst"/&gt;.

| Parameter | Description |
| --- | --- |
| `dst` | Writable Ring-3 destination address. |
| `val` | 64-bit value to store. |
