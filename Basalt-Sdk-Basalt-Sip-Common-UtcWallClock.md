[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sip.Common.UtcWallClock`

**Declared access** `public`

Monotonic Ring-3 UTC wall-clock tracker anchored to UEFI GetTime or RFC 4330 SNTPv4 with proleptic Gregorian calendar conversion and ISO-8601 UTC formatting.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `SourceUefiRtc` | `uint` | Clock source bit indicating anchoring from pre-ExitBootServices UEFI GetTime RTC. |
| `SourceSntpSync` | `uint` | Clock source bit indicating anchoring from an authenticated RFC 4330 SNTPv4 network sync. |
| `BootUtcSeconds` | `ulong` | Initial Unix UTC seconds captured at boot from UEFI GetTime, or 0 if unavailable. |
| `SourceFlags` | `uint` | Active UTC clock source bitmask (SourceUefiRtc and/or SourceSntpSync). |

[InitializeFromPlatformExt](#initializefromplatformext) / [UpdateFromSntp](#updatefromsntp) / [AnchorFromBootstrap](#anchorfrombootstrap) / [IsAnchored](#isanchored) / [NowUnixSeconds](#nowunixseconds) / [TryCalendarToUnixSeconds](#trycalendartounixseconds) / [FormatIso8601Utc](#formatiso8601utc)

### InitializeFromPlatformExt

```csharp
public static void InitializeFromPlatformExt(ulong extVaddr, ulong tscHz)
```

Initializes the monotonic UTC clock from a validated 128-byte BasaltBootPlatformExt block and calibrated cycle frequency.

| Parameter | Description |
| --- | --- |
| `extVaddr` | Mapped readable virtual address of BasaltBootPlatformExt, or 0. |
| `tscHz` | Calibrated hardware cycle counter frequency in Hertz. |

### UpdateFromSntp

```csharp
public static void UpdateFromSntp(ulong unixUtcSeconds, ulong sampleCycles)
```

Updates the UTC wall-clock anchor from an RFC 4330 SNTPv4 response or authorized admin sync.

| Parameter | Description |
| --- | --- |
| `unixUtcSeconds` | Authoritative Unix UTC seconds since 1970-01-01T00:00:00Z. |
| `sampleCycles` | Hardware cycle counter captured alongside `unixUtcSeconds`. |

### AnchorFromBootstrap

```csharp
public static void AnchorFromBootstrap(
    ulong unixUtcSeconds,
    ulong sampleCycles,
    ulong tscHz,
    uint sourceFlags
)
```

Anchors this process's monotonic UTC wall clock from Supervisor bootstrap metadata.

| Parameter | Description |
| --- | --- |
| `unixUtcSeconds` | Current Unix UTC seconds stamped by Supervisor at spawn. |
| `sampleCycles` | Hardware cycle counter captured alongside `unixUtcSeconds`. |
| `tscHz` | Calibrated hardware cycle counter frequency in Hertz. |
| `sourceFlags` | Active clock source flags (`SourceUefiRtc` and/or `SourceSntpSync`). |

### IsAnchored

```csharp
public static bool IsAnchored()
```

Reports whether the wall clock has been anchored to either UEFI RTC or SNTP.

**Returns** True when [`UtcWallClock.NowUnixSeconds`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-UtcWallClock#nowunixseconds) returns a valid UTC timestamp.

### NowUnixSeconds

```csharp
public static ulong NowUnixSeconds()
```

Returns the current Unix UTC epoch seconds computed monotonically from the active anchor and hardware cycle counter.

**Returns** Current Unix UTC seconds, or 0 when no UTC anchor is active.

### TryCalendarToUnixSeconds

```csharp
public static bool TryCalendarToUnixSeconds(
    uint year,
    uint month,
    uint day,
    uint hour,
    uint minute,
    uint second,
    out ulong outUnixSec
)
```

Converts a validated proleptic Gregorian UTC calendar date into Unix epoch seconds since 1970-01-01T00:00:00Z.

| Parameter | Description |
| --- | --- |
| `year` | Gregorian year (1970..9999). |
| `month` | Month index (1..12). |
| `day` | Day of month (1..31). |
| `hour` | Hour (0..23). |
| `minute` | Minute (0..59). |
| `second` | Second (0..60). |
| `outUnixSec` | Receives Unix UTC seconds on success, or 0 on validation failure. |

**Returns** True when the calendar components are valid.

### FormatIso8601Utc

```csharp
public static int FormatIso8601Utc(ulong unixSec, byte[] dst, int offset)
```

Formats `unixSec` as a 20-byte ISO-8601 UTC string ("YYYY-MM-DDTHH:MM:SSZ") into `dst`.

| Parameter | Description |
| --- | --- |
| `unixSec` | Unix UTC epoch seconds. |
| `dst` | Destination ASCII byte buffer. |
| `offset` | Starting index inside `dst` (must have at least 20 bytes available). |

**Returns** Number of bytes written (20 on success, or 0 if capacity is insufficient).

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `_anchorUtcSec` | `ulong` | Anchor Unix UTC epoch seconds. |
| `_anchorCycles` | `ulong` | Hardware monotonic cycle counter paired with [`UtcWallClock._anchorUtcSec`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-UtcWallClock). |
| `_tscHz` | `ulong` | Calibrated hardware cycle counter frequency in Hertz. |

### WriteDec4

```csharp
private static void WriteDec4(byte[] dst, int pos, uint val)
```

Writes a 4-digit decimal number zero-padded into `dst`.

| Parameter | Description |
| --- | --- |
| `dst` | Destination ASCII byte array. |
| `pos` | Starting write offset. |
| `val` | Unsigned integer value (0..9999). |

### WriteDec2

```csharp
private static void WriteDec2(byte[] dst, int pos, uint val)
```

Writes a 2-digit decimal number zero-padded into `dst`.

| Parameter | Description |
| --- | --- |
| `dst` | Destination ASCII byte array. |
| `pos` | Starting write offset. |
| `val` | Unsigned integer value (0..99). |

### DaysInMonth

```csharp
private static uint DaysInMonth(uint year, uint month)
```

Returns the number of days in `month` of Gregorian `year`.

| Parameter | Description |
| --- | --- |
| `year` | Gregorian year. |
| `month` | Month index (1..12). |

**Returns** Days in the specified month (28..31).
