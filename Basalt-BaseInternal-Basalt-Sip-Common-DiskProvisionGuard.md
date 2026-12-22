[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.BaseInternal](https://github.com/obselate/Basalt/wiki/Basalt-BaseInternal)

# `Basalt.Sip.Common.DiskProvisionGuard`

**Declared access** `public`

Non-destructive GPT provisioning guard enforcing read-only lockouts over pre-existing foreign partitions while permitting writes strictly to GPT tables, EFI System Partitions, and BasaltFS partitions.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `BasaltFirst` | `ulong` | Starting 512-byte LBA of the active BasaltFS v2 partition, or 0 when none is present. |
| `BasaltLast` | `ulong` | Inclusive ending 512-byte LBA of the active BasaltFS v2 partition, or 0 when none is present. |
| `EspFirst` | `ulong` | Starting 512-byte LBA of the active EFI System Partition, or 0 when none is present. |
| `EspLast` | `ulong` | Inclusive ending 512-byte LBA of the active EFI System Partition, or 0 when none is present. |
| `ForeignCount` | `int` | Number of protected pre-existing foreign GPT partition intervals recorded in this guard. |
| `ForeignFirst` | `ulong[]` | Starting 512-byte LBAs of pre-existing foreign GPT partitions captured at device discovery. |
| `ForeignLast` | `ulong[]` | Inclusive ending 512-byte LBAs of pre-existing foreign GPT partitions captured at device discovery. |
| `MaxForeignPartitions` | `int` | Maximum pre-existing foreign GPT partitions tracked for permanent write protection. |

[Constructor](#constructor) / [BeginScan](#beginscan) / [IsWriteRangeAllowed](#iswriterangeallowed) / [LockForeignIntervals](#lockforeignintervals) / [RecordPartitionEntry](#recordpartitionentry)

### Constructor

```csharp
public DiskProvisionGuard()
```

Initializes an empty provisioning guard prior to GPT inspection.

### BeginScan

```csharp
public void BeginScan()
```

Resets mutable ESP and BasaltFS partition bounds before a GPT scan while preserving locked foreign intervals once discovered.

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

**Returns** True when the write does not overlap any foreign partition and falls inside GPT metadata, an ESP, or a BasaltFS partition.

### LockForeignIntervals

```csharp
public void LockForeignIntervals()
```

Freezes the discovered pre-existing foreign partition intervals so later GPT updates cannot unprotect them.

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

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_foreignLocked` | `bool` | True once pre-existing foreign partition intervals have been locked from initial discovery. |
| `_foreignOverflow` | `bool` | True when more than &lt;see cref="MaxForeignPartitions"/&gt; foreign partitions were observed, failing closed on all writes. |
