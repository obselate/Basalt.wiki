[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.EfiGraphicsOutputModeInfo`

**Declared access** `internal`

Describes pixel geometry for a UEFI Graphics Output Protocol mode.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Version` | `uint` | Structure version number. |
| `HorizontalResolution` | `uint` | Visible horizontal resolution in pixels. |
| `VerticalResolution` | `uint` | Visible vertical resolution in pixels. |
| `PixelFormat` | `uint` | UEFI pixel format enumeration. |
| `RedMask` | `uint` | Red channel bitmask for bitmask pixel formats. |
| `GreenMask` | `uint` | Green channel bitmask for bitmask pixel formats. |
| `BlueMask` | `uint` | Blue channel bitmask for bitmask pixel formats. |
| `ReservedMask` | `uint` | Reserved channel bitmask. |
| `PixelsPerScanLine` | `uint` | Total pixels per scan line including pitch padding. |
