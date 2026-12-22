[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Audit.FlightRecorder`

**Declared access** `internal`

Maintains a zero-allocation, static 4 KB Ring-0 flight recorder with IEEE CRC-32 integrity and compact QR diagnostic token generation.

## Internal members

[Reset](#reset) / [UpdatePlatformState](#updateplatformstate) / [Record](#record) / [RecordFault](#recordfault) / [PackTag4](#packtag4) / [FinalizeSnapshot](#finalizesnapshot) / [BuildQrPayload](#buildqrpayload) / [ValidateSnapshot](#validatesnapshot) / [ComputeCrc32](#computecrc32) / [CopyFinalizedPage](#copyfinalizedpage)

### Reset

```csharp
internal static void Reset(ushort archMachine)
```

Resets the 4 KB flight recorder page for a fresh boot and initializes its BFLT0001 header.

| Parameter | Description |
| --- | --- |
| `archMachine` | COFF PE machine code (0x8664 or 0xAA64). |

### UpdatePlatformState

```csharp
internal static void UpdatePlatformState(
    byte bootSlot,
    byte secureBoot,
    byte setupMode,
    byte hwCompat,
    uint onlineCpus,
    ulong cycleHz,
    byte iommuBackend,
    byte iommuUnits,
    ushort pcieDevices
)
```

Updates platform inventory metadata inside the flight recorder header.

| Parameter | Description |
| --- | --- |
| `bootSlot` | Active A/B boot slot (0 or 1). |
| `secureBoot` | Non-zero when UEFI Secure Boot is enabled. |
| `setupMode` | Non-zero when UEFI SetupMode is enabled. |
| `hwCompat` | Non-zero when read-only hardware compatibility profile is active. |
| `onlineCpus` | Online logical CPU count. |
| `cycleHz` | Calibrated cycle frequency in Hertz. |
| `iommuBackend` | Active IOMMU backend enum byte. |
| `iommuUnits` | Discovered IOMMU unit count. |
| `pcieDevices` | Discovered PCIe device count. |

### Record

```csharp
internal static void Record(
    ulong cycleStamp,
    uint stageTag,
    uint gateTag,
    ulong value0,
    ulong value1
)
```

Appends one 32-byte milestone or fault record to the circular flight recorder ring.

| Parameter | Description |
| --- | --- |
| `cycleStamp` | Monotonic cycle counter timestamp. |
| `stageTag` | 4-byte ASCII stage identifier tag. |
| `gateTag` | 4-byte ASCII gate identifier tag. |
| `value0` | Primary 64-bit diagnostic word. |
| `value1` | Secondary 64-bit diagnostic word. |

### RecordFault

```csharp
internal static void RecordFault(
    ulong cycleStamp,
    uint stageTag,
    ulong statusWord,
    ulong detailWord,
    ulong faultRip
)
```

Records a fatal fault RIP and status metadata into the flight recorder header and ring.

| Parameter | Description |
| --- | --- |
| `cycleStamp` | Monotonic cycle counter timestamp. |
| `stageTag` | 4-byte ASCII fault stage tag. |
| `statusWord` | Primary fault status or vector word. |
| `detailWord` | Secondary fault error or address word. |
| `faultRip` | Faulting instruction pointer. |

### PackTag4

```csharp
internal static uint PackTag4(char c0, char c1, char c2, char c3)
```

Packs four uppercase ASCII bytes into a little-endian 32-bit identifier tag.

| Parameter | Description |
| --- | --- |
| `c0` | First ASCII character. |
| `c1` | Second ASCII character. |
| `c2` | Third ASCII character. |
| `c3` | Fourth ASCII character. |

**Returns** Packed 32-bit tag.

### FinalizeSnapshot

```csharp
internal static byte* FinalizeSnapshot(string stageLabel, ulong codeWord)
```

Formats the ASCII summary tail, computes the IEEE CRC-32 over bytes 0x040..0xFFF, and returns a pointer to the 4 KB page.

| Parameter | Description |
| --- | --- |
| `stageLabel` | Short uppercase ASCII stage label for the QR diagnostic token. |
| `codeWord` | Primary status word encoded into the QR diagnostic token. |

**Returns** Pointer to the finalized 4,096-byte [`FlightRecorderPage`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Audit-FlightRecorderPage).

### BuildQrPayload

```csharp
internal static int BuildQrPayload(
    byte* dst,
    int dstCap,
    string stageLabel,
    ulong codeWord
)
```

Builds a compact ASCII diagnostic QR token (at most 78 bytes) in BASALT1\|arch\|stage\|code\|iommu\|crc format.

| Parameter | Description |
| --- | --- |
| `dst` | Destination ASCII buffer. |
| `dstCap` | Capacity of `dst` in bytes (at least 78). |
| `stageLabel` | Short uppercase ASCII stage label. |
| `codeWord` | Primary diagnostic status word. |

**Returns** Exact byte length written to `dst` (0..78).

### ValidateSnapshot

```csharp
internal static bool ValidateSnapshot(byte* pageBytes)
```

Verifies that a 4,096-byte flight recorder snapshot has valid BFLT0001 magic and matching IEEE CRC-32.

| Parameter | Description |
| --- | --- |
| `pageBytes` | Pointer to the 4,096-byte buffer. |

**Returns** True when magic and PayloadCrc32 are valid.

### ComputeCrc32

```csharp
internal static uint ComputeCrc32(byte* data, int length)
```

Computes standard IEEE CRC-32 (polynomial 0xEDB88320) over `length` bytes.

| Parameter | Description |
| --- | --- |
| `data` | Pointer to input bytes. |
| `length` | Byte length. |

**Returns** 32-bit IEEE CRC-32 digest.

### CopyFinalizedPage

```csharp
internal static void CopyFinalizedPage(
    byte* dst4K,
    string stageLabel,
    ulong codeWord
)
```

Copies a finalized 4,096-byte flight recorder snapshot into `dst4K`.

| Parameter | Description |
| --- | --- |
| `dst4K` | Destination 4,096-byte buffer. |
| `stageLabel` | Stage label embedded into the QR token. |
| `codeWord` | Primary status word embedded into the QR token. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_page` | `FlightRecorderPage` | Fixed 4 KB flight recorder storage in static kernel BSS (zero frame allocations). |

[FormatQrPayloadInto](#formatqrpayloadinto) / [AppendIommuName](#appendiommuname) / [AppendAscii](#appendascii) / [AppendDec](#appenddec) / [AppendHex32](#appendhex32) / [AppendHex64](#appendhex64)

### FormatQrPayloadInto

```csharp
private static int FormatQrPayloadInto(
    byte* dst,
    int cap,
    FlightRecorderPage* p,
    string stageLabel,
    ulong codeWord,
    uint crc
)
```

Formats the compact BASALT1 QR diagnostic payload string into `dst`.

| Parameter | Description |
| --- | --- |
| `dst` | Destination ASCII buffer. |
| `cap` | Maximum byte capacity. |
| `p` | Flight recorder page header. |
| `stageLabel` | Uppercase stage token. |
| `codeWord` | Status or fault code word. |
| `crc` | 32-bit ring digest. |

**Returns** Number of bytes written.

### AppendIommuName

```csharp
private static void AppendIommuName(byte* dst, ref int pos, int cap, byte backend)
```

Appends a short IOMMU backend identifier token into `dst`.

| Parameter | Description |
| --- | --- |
| `dst` | Destination ASCII buffer. |
| `pos` | Running write cursor. |
| `cap` | Buffer byte capacity. |
| `backend` | IOMMU backend byte. |

### AppendAscii

```csharp
private static void AppendAscii(byte* dst, ref int pos, int cap, string text)
```

Appends a literal ASCII string to `dst` without overflowing `cap`.

| Parameter | Description |
| --- | --- |
| `dst` | Destination ASCII buffer. |
| `pos` | Running write cursor. |
| `cap` | Buffer byte capacity. |
| `text` | ASCII literal string. |

### AppendDec

```csharp
private static void AppendDec(byte* dst, ref int pos, int cap, ulong val)
```

Appends an unsigned 64-bit decimal integer to `dst`.

| Parameter | Description |
| --- | --- |
| `dst` | Destination ASCII buffer. |
| `pos` | Running write cursor. |
| `cap` | Buffer byte capacity. |
| `val` | Value to format. |

### AppendHex32

```csharp
private static void AppendHex32(byte* dst, ref int pos, int cap, uint val)
```

Appends 8 uppercase hexadecimal digits for a 32-bit unsigned integer.

| Parameter | Description |
| --- | --- |
| `dst` | Destination ASCII buffer. |
| `pos` | Running write cursor. |
| `cap` | Buffer byte capacity. |
| `val` | 32-bit value to format. |

### AppendHex64

```csharp
private static void AppendHex64(byte* dst, ref int pos, int cap, ulong val)
```

Appends 16 uppercase hexadecimal digits for a 64-bit unsigned integer.

| Parameter | Description |
| --- | --- |
| `dst` | Destination ASCII buffer. |
| `pos` | Running write cursor. |
| `cap` | Buffer byte capacity. |
| `val` | 64-bit value to format. |
