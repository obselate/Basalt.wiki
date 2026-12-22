[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.UefiEntropyAndTime`

**Declared access** `internal`

Captures pre-ExitBootServices UEFI EFI_RNG_PROTOCOL entropy and EFI_RUNTIME_SERVICES.GetTime UTC timestamps and converts Gregorian dates to Unix epoch seconds.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `EntropySourceUefiRng` | `uint` | Entropy source bit indicating 64 bytes of non-trivial entropy were captured from UEFI EFI_RNG_PROTOCOL. |
| `EntropySourceCpuRng` | `uint` | Entropy source bit indicating CPU RDRAND (x86_64) or FEAT_RNG RNDR (ARM64) is available. |
| `EntropySourceCpuRdSeed` | `uint` | Entropy source bit indicating CPU RDSEED (x86_64) is available. |
| `UtcSourceUefiRtc` | `uint` | UTC clock source bit indicating UEFI EFI_RUNTIME_SERVICES.GetTime produced a valid calendar timestamp. |
| `EfiUnspecifiedTimeZone` | `short` | UEFI EFI_UNSPECIFIED_TIMEZONE sentinel (0x07FF) indicating the firmware timestamp is already in UTC. |
| `EntropySourceFlags` | `uint` | Bitmask of hardware entropy sources captured during early boot. |
| `UtcSourceFlags` | `uint` | Bitmask of UTC clock sources captured during early boot. |
| `BootUtcSeconds` | `ulong` | Unix UTC epoch seconds captured from UEFI GetTime prior to ExitBootServices, or 0 when unavailable. |
| `BootCycleAnchor` | `ulong` | Monotonic hardware cycle counter value paired with [`UefiEntropyAndTime.BootUtcSeconds`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Uefi-UefiEntropyAndTime). |
| `SeedWord0` | `ulong` | Eight 64-bit hardware entropy seed words staged for BasaltBootPlatformExt. |
| `SeedWord1` | `ulong` | Hardware entropy seed word 1. |
| `SeedWord2` | `ulong` | Hardware entropy seed word 2. |
| `SeedWord3` | `ulong` | Hardware entropy seed word 3. |
| `SeedWord4` | `ulong` | Hardware entropy seed word 4. |
| `SeedWord5` | `ulong` | Hardware entropy seed word 5. |
| `SeedWord6` | `ulong` | Hardware entropy seed word 6. |
| `SeedWord7` | `ulong` | Hardware entropy seed word 7. |

[Reset](#reset) / [CapturePreExitBootServices](#capturepreexitbootservices) / [MixHardwareEntropy](#mixhardwareentropy) / [CopySeedToBuffer](#copyseedtobuffer) / [TryEfiTimeToUnixUtcSeconds](#tryefitimetounixutcseconds) / [IsNonTrivialEntropy64](#isnontrivialentropy64)

### Reset

```csharp
internal static void Reset()
```

Resets all captured boot entropy and UTC clock fields to zero.

### CapturePreExitBootServices

```csharp
internal static void CapturePreExitBootServices(
    EfiSystemTable* systemTable,
    ulong bootCycleAnchor
)
```

Captures UEFI RTC wall-clock UTC time and EFI_RNG_PROTOCOL entropy strictly before ExitBootServices.

| Parameter | Description |
| --- | --- |
| `systemTable` | UEFI System Table pointer. |
| `bootCycleAnchor` | Monotonic hardware cycle counter sampled alongside GetTime. |

### MixHardwareEntropy

```csharp
internal static void MixHardwareEntropy(
    uint hwSourceFlags,
    ulong* words,
    int wordCount,
    ulong cycleSalt
)
```

Mixes up to eight 64-bit CPU hardware random words and source flags into the captured boot seed pool.

| Parameter | Description |
| --- | --- |
| `hwSourceFlags` | Architecture hardware RNG capability bits (CPU RNG and optional RDSEED). |
| `words` | Pointer to `wordCount` 64-bit hardware random words. |
| `wordCount` | Number of valid words at `words` (0..8). |
| `cycleSalt` | Current monotonic cycle reading used only as auxiliary mixing salt. |

### CopySeedToBuffer

```csharp
internal static void CopySeedToBuffer(ulong* dst8)
```

Copies the 8 captured 64-bit boot seed words into `dst8`.

| Parameter | Description |
| --- | --- |
| `dst8` | Destination buffer holding at least 8 64-bit unsigned integers. |

### TryEfiTimeToUnixUtcSeconds

```csharp
internal static bool TryEfiTimeToUnixUtcSeconds(
    in EfiTime time,
    out ulong unixUtcSeconds
)
```

Converts a validated UEFI [`EfiTime`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Uefi-EfiTime) calendar record into Unix UTC seconds since 1970-01-01T00:00:00Z.

| Parameter | Description |
| --- | --- |
| `time` | UEFI firmware timestamp to validate and convert. |
| `unixUtcSeconds` | Receives Unix UTC seconds on success, or 0 on validation failure. |

**Returns** True when `time` represents a valid proleptic Gregorian date on or after 1970-01-01.

### IsNonTrivialEntropy64

```csharp
internal static bool IsNonTrivialEntropy64(byte* buf)
```

Checks that a 64-byte hardware entropy buffer is neither all-zero nor all-0xFF nor a single repeated byte.

| Parameter | Description |
| --- | --- |
| `buf` | Pointer to 64 bytes of raw entropy. |

**Returns** True when at least two distinct byte values appear in `buf`.

## Private members

[StoreSeedFromBuffer](#storeseedfrombuffer) / [DaysInMonth](#daysinmonth) / [IsLeapYear](#isleapyear) / [DaysSinceUnixEpoch](#dayssinceunixepoch) / [ReadLittleEndianU64](#readlittleendianu64) / [SplitMix64](#splitmix64) / [RotateLeft64](#rotateleft64)

### StoreSeedFromBuffer

```csharp
private static void StoreSeedFromBuffer(ulong* src8)
```

Stores eight 64-bit seed words from `src8` back into the static seed pool.

| Parameter | Description |
| --- | --- |
| `src8` | Source buffer holding 8 64-bit unsigned integers. |

### DaysInMonth

```csharp
private static uint DaysInMonth(uint year, uint month)
```

Returns the number of calendar days in `month` of Gregorian year `year`.

| Parameter | Description |
| --- | --- |
| `year` | Gregorian year (1970..9999). |
| `month` | Month index (1..12). |

**Returns** Days in the specified month (28, 29, 30, or 31).

### IsLeapYear

```csharp
private static bool IsLeapYear(uint year)
```

Reports whether `year` is a proleptic Gregorian leap year.

| Parameter | Description |
| --- | --- |
| `year` | Gregorian year. |

**Returns** True when `year` has 366 days.

### DaysSinceUnixEpoch

```csharp
private static ulong DaysSinceUnixEpoch(uint year, uint month, uint day)
```

Computes exact elapsed days from 1970-01-01 to the supplied Gregorian calendar date using Howard Hinnant's civil-from-days formula.

| Parameter | Description |
| --- | --- |
| `year` | Gregorian year (&gt;= 1970). |
| `month` | Month index (1..12). |
| `day` | Day of month (1..31). |

**Returns** Non-negative count of days elapsed since 1970-01-01.

### ReadLittleEndianU64

```csharp
private static ulong ReadLittleEndianU64(byte* ptr)
```

Reads an unaligned 64-bit little-endian unsigned integer from `ptr`.

| Parameter | Description |
| --- | --- |
| `ptr` | Pointer to 8 readable bytes. |

**Returns** Decoded 64-bit unsigned integer.

### SplitMix64

```csharp
private static ulong SplitMix64(ulong x)
```

Evaluates one 64-bit SplitMix64 mixing avalanche permutation.

| Parameter | Description |
| --- | --- |
| `x` | Input state word. |

**Returns** Mixed 64-bit output word.

### RotateLeft64

```csharp
private static ulong RotateLeft64(ulong value, int bits)
```

Rotates `value` left by `bits` bit positions.

| Parameter | Description |
| --- | --- |
| `value` | 64-bit unsigned integer to rotate. |
| `bits` | Rotation amount (0..63). |

**Returns** Rotated 64-bit value.
