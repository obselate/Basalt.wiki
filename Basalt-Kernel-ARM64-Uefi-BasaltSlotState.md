[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.BasaltSlotState`

**Declared access** `internal`

Pure zero-allocation parser, serializer, and transition engine for `\EFI\BOOT\BASALT.SLOT`.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `SlotRecordBytes` | `int` | Exact byte length of the `\EFI\BOOT\BASALT.SLOT` state record. |
| `CrcOffset` | `int` | Byte offset of the trailing IEEE 802.3 CRC-32 field. |
| `ExpectedMagic` | `ulong` | Expected 8-byte ASCII magic signature (`BSLTSLT1`). |
| `ExpectedVersion` | `uint` | Supported on-disk record format version. |

[ComputeCrc32](#computecrc32) / [TryParse](#tryparse) / [Serialize](#serialize) / [EvaluateBootAction](#evaluatebootaction) / [CreateRolledBackRecord](#createrolledbackrecord)

### ComputeCrc32

```csharp
internal static uint ComputeCrc32(byte* data, int byteLen)
```

Computes the IEEE 802.3 CRC-32 (`0xEDB88320`) over `byteLen` bytes at `data`.

| Parameter | Description |
| --- | --- |
| `data` | Pointer to input bytes. |
| `byteLen` | Exact byte count. |

**Returns** Computed 32-bit CRC-32 value.

### TryParse

```csharp
internal static bool TryParse(byte* buf, int byteLen, out BasaltSlotRecord record)
```

Parses and validates a 512-byte `\EFI\BOOT\BASALT.SLOT` buffer.

| Parameter | Description |
| --- | --- |
| `buf` | Pointer to raw file bytes. |
| `byteLen` | Exact byte count read from disk. |
| `record` | Receives the validated slot record on success. |

**Returns** True when length, magic, version, lifecycle state, and CRC-32 are all valid.

### Serialize

```csharp
internal static void Serialize(in BasaltSlotRecord record, byte* dst512)
```

Serializes `record` into a zero-padded 512-byte buffer with refreshed CRC-32.

| Parameter | Description |
| --- | --- |
| `record` | Source slot record fields. |
| `dst512` | Destination buffer of at least 512 bytes. |

### EvaluateBootAction

```csharp
internal static void EvaluateBootAction(
    bool hasSlotFile,
    in BasaltSlotRecord current,
    bool hasMatchingVolatileHandoff,
    out BootSlotAction action,
    out BasaltSlotRecord nextRecord
)
```

Evaluates the pre-execution boot action and next durable slot record without side effects.

| Parameter | Description |
| --- | --- |
| `hasSlotFile` | True when `\EFI\BOOT\BASALT.SLOT` parsed cleanly. |
| `current` | Current parsed slot record (ignored when `hasSlotFile` is false). |
| `hasMatchingVolatileHandoff` | True when UEFI BS-only `BasaltTrialHandoff` matched [`BasaltSlotRecord.Sequence`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Uefi-BasaltSlotRecord). |
| `action` | Receives the required pre-execution boot action. |
| `nextRecord` | Receives the updated durable slot record when a state transition is required. |

### CreateRolledBackRecord

```csharp
internal static BasaltSlotRecord CreateRolledBackRecord(
    in BasaltSlotRecord current
)
```

Creates a `RolledBack` successor record preserving the confirmed anti-rollback timestamp.

| Parameter | Description |
| --- | --- |
| `current` | Current slot record. |

**Returns** Updated record marked `RolledBack`.

## Private members

### ReadU32Le

```csharp
private static uint ReadU32Le(byte* ptr)
```

Reads a little-endian 32-bit unsigned integer from `ptr`.

| Parameter | Description |
| --- | --- |
| `ptr` | Readable byte pointer. |

**Returns** Decoded 32-bit unsigned value.

### ReadU64Le

```csharp
private static ulong ReadU64Le(byte* ptr)
```

Reads a little-endian 64-bit unsigned integer from `ptr`.

| Parameter | Description |
| --- | --- |
| `ptr` | Readable byte pointer. |

**Returns** Decoded 64-bit unsigned value.

### WriteU32Le

```csharp
private static void WriteU32Le(byte* ptr, uint value)
```

Writes a little-endian 32-bit unsigned integer to `ptr`.

| Parameter | Description |
| --- | --- |
| `ptr` | Writable byte pointer. |
| `value` | Value to encode. |

### WriteU64Le

```csharp
private static void WriteU64Le(byte* ptr, ulong value)
```

Writes a little-endian 64-bit unsigned integer to `ptr`.

| Parameter | Description |
| --- | --- |
| `ptr` | Writable byte pointer. |
| `value` | Value to encode. |
