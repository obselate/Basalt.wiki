[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.BasaltClock`

**Declared access** `public`

Public Ring-3 monotonic cycle counter and UTC wall-clock formatting helper.

## Public members

[ReadTicks](#readticks) / [TicksToMicroseconds](#tickstomicroseconds) / [NowUtcSeconds](#nowutcseconds) / [TryCalendarToUnixSeconds](#trycalendartounixseconds) / [FormatIso8601Utc](#formatiso8601utc) / [FormatIso8601Utc (2)](#formatiso8601utc-2)

### ReadTicks

```csharp
public static ulong ReadTicks()
```

Reads the serialized 64-bit monotonic hardware cycle counter.

**Returns** Current hardware counter ticks.

### TicksToMicroseconds

```csharp
public static ulong TicksToMicroseconds(ulong tickDelta, ulong tscHz)
```

Converts a hardware tick delta into whole microseconds using `tscHz`.

| Parameter | Description |
| --- | --- |
| `tickDelta` | Elapsed hardware ticks. |
| `tscHz` | Calibrated hardware counter frequency in Hertz. |

**Returns** Elapsed microseconds, or 0 when `tscHz` is below 1 MHz.

### NowUtcSeconds

```csharp
public static ulong NowUtcSeconds()
```

Returns the current Unix UTC epoch seconds from the process monotonic [`UtcWallClock`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-UtcWallClock) anchor.

**Returns** Unix UTC seconds since 1970-01-01T00:00:00Z, or 0 if not anchored.

### TryCalendarToUnixSeconds

```csharp
public static bool TryCalendarToUnixSeconds(
    uint year,
    uint month,
    uint day,
    uint hour,
    uint minute,
    uint second,
    out ulong unixSeconds
)
```

Converts a proleptic Gregorian UTC calendar date into Unix epoch seconds.

| Parameter | Description |
| --- | --- |
| `year` | Gregorian year (1970..9999). |
| `month` | Month index (1..12). |
| `day` | Day of month (1..31). |
| `hour` | Hour (0..23). |
| `minute` | Minute (0..59). |
| `second` | Second (0..60). |
| `unixSeconds` | Receives Unix UTC seconds on success. |

**Returns** True when the calendar components are valid.

### FormatIso8601Utc

```csharp
public static int FormatIso8601Utc(ulong unixSeconds, Span<byte> destination)
```

Formats `unixSeconds` as a 20-byte ISO-8601 UTC timestamp ("YYYY-MM-DDTHH:MM:SSZ") into `destination` with zero heap allocation.

| Parameter | Description |
| --- | --- |
| `unixSeconds` | Unix UTC epoch seconds. |
| `destination` | Target mutable byte span (at least 20 bytes). |

**Returns** Number of bytes written (20 on success, or 0 if span is too small).

### FormatIso8601Utc (2)

```csharp
public static int FormatIso8601Utc(
    ulong unixSeconds,
    byte[] destination,
    int offset
)
```

Formats `unixSeconds` as a 20-byte ISO-8601 UTC timestamp directly into `destination` with zero heap allocations.

| Parameter | Description |
| --- | --- |
| `unixSeconds` | Unix UTC epoch seconds. |
| `destination` | Target ASCII byte array. |
| `offset` | Starting write offset (must have at least 20 bytes available). |

**Returns** Number of bytes written (20 on success, or 0 if capacity is insufficient).
