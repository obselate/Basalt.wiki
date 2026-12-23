[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.BaseInternal](https://github.com/obselate/Basalt/wiki/Basalt-BaseInternal)

# `Basalt.Sip.Common.DiskProvisionGuard`

**Declared access** `public`

Non-destructive GPT provisioning guard enforcing disk layout classification, read-only lockouts over pre-existing foreign and BasaltFS partitions, and explicit erase authorization.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `BasaltFirst` | `ulong` | Starting 512-byte LBA of the active BasaltFS partition, or 0 when none is present. |
| `BasaltLast` | `ulong` | Inclusive ending 512-byte LBA of the active BasaltFS partition, or 0 when none is present. |
| `EspFirst` | `ulong` | Starting 512-byte LBA of the active EFI System Partition, or 0 when none is present. |
| `EspLast` | `ulong` | Inclusive ending 512-byte LBA of the active EFI System Partition, or 0 when none is present. |
| `ForeignCount` | `int` | Number of protected pre-existing foreign GPT partition intervals recorded in this guard. |
| `ForeignFirst` | `ulong[]` | Starting 512-byte LBAs of pre-existing foreign GPT partitions captured at device discovery. |
| `ForeignLast` | `ulong[]` | Inclusive ending 512-byte LBAs of pre-existing foreign GPT partitions captured at device discovery. |
| `LayoutState` | `uint` | Driver-classified disk layout state (SipServiceProtocol.DiskLayout\*). |
| `MaxForeignPartitions` | `int` | Maximum pre-existing foreign GPT partitions tracked for permanent write protection. |
| `SectorSizeOk` | `bool` | True when the block device advertises 512-byte logical sectors. |

[Constructor](#constructor) / [AuthorizeErase](#authorizeerase) / [BeginScan](#beginscan) / [ClassifyLayout](#classifylayout) / [Crc32Finish](#crc32finish) / [Crc32Init](#crc32init) / [Crc32Update](#crc32update) / [Crc32UpdateByte](#crc32updatebyte) / [HasForeignOverflow](#hasforeignoverflow) / [InspectMbr](#inspectmbr) / [IsWriteRangeAllowed](#iswriterangeallowed) / [LockForeignIntervals](#lockforeignintervals) / [RecordPartitionEntry](#recordpartitionentry) / [VerifyPrimaryGptHeader](#verifyprimarygptheader)

### Constructor

```csharp
public DiskProvisionGuard()
```

Initializes an empty provisioning guard prior to disk inspection.

### AuthorizeErase

```csharp
public void AuthorizeErase()
```

Explicitly unlocks partition table writes and clears recorded foreign intervals until the next rebind after admin confirmation.

### BeginScan

```csharp
public void BeginScan()
```

Resets mutable ESP, BasaltFS, layout, and erase-authorization state before a scan while preserving locked pre-existing intervals once discovered.

### ClassifyLayout

```csharp
public uint ClassifyLayout(
    bool sectorSizeOk,
    bool readOk,
    ulong totalSectors,
    bool wholeDiskBasalt,
    bool hasMbrSig,
    bool hasEe,
    bool hasPrimaryGptSig,
    bool primaryGptValid,
    ulong altLba,
    bool trailing33AllZero,
    bool hasBackupGptSig,
    bool headAndTail1MbAllZero
)
```

Computes the final SipServiceProtocol.DiskLayout\* state from scanned disk observations and stores it in &lt;see cref="LayoutState"/&gt;.

| Parameter | Description |
| --- | --- |
| `sectorSizeOk` | True when logical sector size is 512 bytes. |
| `readOk` | True when every required read succeeded. |
| `totalSectors` | Total physical 512-byte sectors on the disk. |
| `wholeDiskBasalt` | True when whole-disk BasaltFS or superfloppy filesystem contents were detected. |
| `hasMbrSig` | True when LBA 0 carries the 0x55AA signature. |
| `hasEe` | True when LBA 0 contains a 0xEE protective MBR entry. |
| `hasPrimaryGptSig` | True when LBA 1 starts with "EFI PART". |
| `primaryGptValid` | True when the primary GPT header, entries CRC-32, and all used entry bounds passed validation. |
| `altLba` | AlternateLBA reported by the primary GPT header. |
| `trailing33AllZero` | True when the last 33 sectors on disk are completely zero (grown virtual disk). |
| `hasBackupGptSig` | True when the final LBA starts with "EFI PART". |
| `headAndTail1MbAllZero` | True when every byte of the first 1 MB and last 1 MB is zero. |

**Returns** Classified SipServiceProtocol.DiskLayout\* constant.

### Crc32Finish

```csharp
public uint Crc32Finish(uint crc)
```

Finalizes an incremental IEEE 802.3 CRC-32 accumulator.

| Parameter | Description |
| --- | --- |
| `crc` | Running CRC-32 accumulator. |

**Returns** Final IEEE 802.3 CRC-32 checksum.

### Crc32Init

```csharp
public uint Crc32Init()
```

Returns the initial running CRC-32 state prior to incremental updates.

**Returns** Initial inverted CRC-32 accumulator (`0xFFFFFFFFU`).

### Crc32Update

```csharp
public uint Crc32Update(uint crc, ulong vaddr, ulong len)
```

Feeds &lt;paramref name="len"/&gt; bytes from &lt;paramref name="vaddr"/&gt; into an incremental IEEE 802.3 CRC-32 state.

| Parameter | Description |
| --- | --- |
| `crc` | Current running CRC-32 accumulator. |
| `vaddr` | Readable Ring-3 virtual address of input bytes. |
| `len` | Byte length to hash. |

**Returns** Updated running CRC-32 accumulator.

### Crc32UpdateByte

```csharp
public uint Crc32UpdateByte(uint crc, byte value)
```

Feeds one byte value into an incremental IEEE 802.3 CRC-32 state.

| Parameter | Description |
| --- | --- |
| `crc` | Current running CRC-32 accumulator. |
| `value` | Byte value to hash. |

**Returns** Updated running CRC-32 accumulator.

### HasForeignOverflow

```csharp
public bool HasForeignOverflow()
```

Returns true when a partition-table overflow or invalid entry forced fail-closed write lockout.

**Returns** True when overflow lockout is active.

### InspectMbr

```csharp
public void InspectMbr(ulong mbrVaddr, out bool outHasSig, out bool outHasEe)
```

Inspects a 512-byte MBR sector at &lt;paramref name="mbrVaddr"/&gt; for the 0x55AA signature and any 0xEE protective partition entry.

| Parameter | Description |
| --- | --- |
| `mbrVaddr` | Readable Ring-3 virtual address of LBA 0 (512 bytes). |
| `outHasSig` | Receives true when bytes 510..511 equal 0x55AA. |
| `outHasEe` | Receives true when any of the four MBR partition records has partition type 0xEE. |

### IsWriteRangeAllowed

```csharp
public bool IsWriteRangeAllowed(
    ulong rawLba,
    ulong sectorCount,
    ulong totalSectors
)
```

Validates whether an admin provisioning write covering &lt;paramref name="sectorCount"/&gt; sectors from &lt;paramref name="rawLba"/&gt; is strictly non-destructive.

| Parameter | Description |
| --- | --- |
| `rawLba` | Starting physical 512-byte sector LBA. |
| `sectorCount` | Number of 512-byte sectors to write. |
| `totalSectors` | Total physical 512-byte sectors on the disk. |

**Returns** True when the write does not overlap any foreign or pre-existing BasaltFS partition and is permitted by layout state or erase authorization.

### LockForeignIntervals

```csharp
public void LockForeignIntervals()
```

Freezes the discovered pre-existing foreign and BasaltFS partition intervals so later updates cannot unprotect them.

### RecordPartitionEntry

```csharp
public void RecordPartitionEntry(
    ulong typeLow,
    ulong typeHigh,
    ulong firstLba,
    ulong lastLba,
    ulong totalSectors
)
```

Classifies one 128-byte GPT partition entry and records it as ESP, BasaltFS, or a write-protected foreign partition.

| Parameter | Description |
| --- | --- |
| `typeLow` | Low 64 bits of the GPT partition type GUID. |
| `typeHigh` | High 64 bits of the GPT partition type GUID. |
| `firstLba` | Starting 512-byte sector LBA of the partition. |
| `lastLba` | Inclusive ending 512-byte sector LBA of the partition. |
| `totalSectors` | Total 512-byte sectors on the physical disk. |

### VerifyPrimaryGptHeader

```csharp
public bool VerifyPrimaryGptHeader(
    ulong hdrVaddr,
    ulong totalSectors,
    out ulong outAltLba,
    out ulong outFirstUsable,
    out ulong outLastUsable,
    out uint outEntriesCrc
)
```

Validates a 512-byte primary GPT header at &lt;paramref name="hdrVaddr"/&gt; including signature, header size, header CRC-32, MyLBA=1, entry layout (128 x 128 at LBA 2), and usable LBA bounds.

| Parameter | Description |
| --- | --- |
| `hdrVaddr` | Readable Ring-3 virtual address of LBA 1 (512 bytes). |
| `totalSectors` | Total 512-byte sectors on the disk. |
| `outAltLba` | Receives AlternateLBA from the header. |
| `outFirstUsable` | Receives FirstUsableLBA from the header. |
| `outLastUsable` | Receives LastUsableLBA from the header. |
| `outEntriesCrc` | Receives expected CRC-32 of the 16 KB partition entry array. |

**Returns** True when the primary GPT header passes every structural and checksum check.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_crcTable` | `uint[]` | Precomputed 256-entry IEEE 802.3 CRC-32 lookup table. |
| `_eraseAuthorized` | `bool` | True after an explicit BlkOpAuthorizeErase call unlocked partition table writes until the next scan or rebind. |
| `_existingBasaltFirst` | `ulong` | Starting 512-byte LBA of a BasaltFS partition present at initial scan (never raw-writable), or 0. |
| `_existingBasaltLast` | `ulong` | Inclusive ending 512-byte LBA of a BasaltFS partition present at initial scan, or 0. |
| `_foreignLocked` | `bool` | True once pre-existing foreign partition intervals have been locked from initial discovery. |
| `_foreignOverflow` | `bool` | True when more than &lt;see cref="MaxForeignPartitions"/&gt; foreign partitions or an out-of-range entry were observed, failing closed on all writes. |
| `_initialLockDone` | `bool` | True once initial scan captured pre-existing BasaltFS partition bounds. |

### InitCrc32Table

```csharp
private void InitCrc32Table()
```

Populates the 256-entry IEEE 802.3 CRC-32 lookup table.
