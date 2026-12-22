[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.EfiTime`

**Declared access** `internal`

Represents the 16-byte UEFI EFI_TIME calendar timestamp returned by EFI_RUNTIME_SERVICES.GetTime.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Year` | `ushort` | Gregorian year in the range 1900 to 9999. |
| `Month` | `byte` | Month of the year in the range 1 to 12. |
| `Day` | `byte` | Day of the month in the range 1 to 31. |
| `Hour` | `byte` | Hour of the day in the range 0 to 23. |
| `Minute` | `byte` | Minute of the hour in the range 0 to 59. |
| `Second` | `byte` | Second of the minute in the range 0 to 59 (or 60 for a leap second). |
| `Pad1` | `byte` | Firmware alignment padding byte 1. |
| `Nanosecond` | `uint` | Fractional nanoseconds in the range 0 to 999,999,999. |
| `TimeZone` | `short` | Offset in minutes from UTC (-1440 to 1440), or 0x07FF when unspecified. |
| `Daylight` | `byte` | UEFI daylight saving time flags. |
| `Pad2` | `byte` | Firmware alignment padding byte 2. |
