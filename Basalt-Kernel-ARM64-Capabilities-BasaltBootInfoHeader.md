[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Capabilities.BasaltBootInfoHeader`

**Declared access** `internal`

Fixed 128-byte header placed at offset 0 of the read-only root supervisor boot handoff VMO.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `ExpectedMagic` | `ulong` | Magic signature value identifying Basalt Boot Info v1. |
| `Magic` | `ulong` | Magic signature verifying the boot handoff VMO format. |
| `AbiVersion` | `uint` | Ring-0 ABI specification version number (1). |
| `HeaderBytes` | `uint` | Byte length of this header structure (128). |
| `TscHz` | `ulong` | Calibrated monotonic processor Time Stamp Counter frequency in Hertz. |
| `OnlineCpuCount` | `uint` | Count of online logical processors available for SMP scheduling. |
| `IommuActive` | `byte` | Non-zero when a verified hardware IOMMU backend is active. |
| `IommuBackendKind` | `byte` | Active hardware IOMMU backend identifier matching IommuBackendKind. |
| `InterruptRemapActive` | `byte` | Non-zero when hardware IOMMU interrupt remapping is active. |
| `BootFlags` | `byte` | Bit 0 is AutoHalt, bit 1 is SecureBootActive, bit 2 is SetupModeActive, bit 3 is ActiveBootSlot, bit 4 is NvramBootRegistered, bit 5 is HardwareCompat. |
| `BootInfoVmoHandle` | `ulong` | Packed read-only VMO handle to this boot handoff VMO installed in the root supervisor. |
| `DeviceCount` | `uint` | Number of populated [`BasaltBootDeviceEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-BasaltBootDeviceEntry) records starting at [`BasaltBootInfoHeader.DeviceTableOffset`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-BasaltBootInfoHeader). |
| `DeviceTableOffset` | `uint` | Byte offset from the start of the boot handoff VMO to the device descriptor array (128). |
| `ImageCount` | `uint` | Number of populated [`BasaltBootImageEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-BasaltBootImageEntry) records starting at [`BasaltBootInfoHeader.ImageTableOffset`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-BasaltBootInfoHeader). |
| `ImageTableOffset` | `uint` | Byte offset from the start of the boot handoff VMO to the staged image descriptor array (8320). |
| `SupervisorRole` | `uint` | Requested root supervisor execution role selector. |
| `KernelImageBytes` | `uint` | Exact file byte length of the staged kernel EFI binary backed by [`BasaltBootInfoHeader.KernelImageVmoHandle`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-BasaltBootInfoHeader), or 0 if unavailable. |
| `TargetRounds` | `ulong` | Requested round count for bounded verification runs, or 0 for continuous service mode. |
| `Seed` | `ulong` | Deterministic 64-bit boot seed from BOOT.CFG. |
| `GopFramebufferVmoHandle` | `ulong` | Packed write-combining physical MMIO VMO handle backing the UEFI GOP framebuffer, or 0 if unavailable. |
| `GopPhysicalBase` | `ulong` | Physical base address of the UEFI GOP linear framebuffer, or 0 if unavailable. |
| `GopByteLength` | `ulong` | Page-rounded byte size of the UEFI GOP linear framebuffer VMO. |
| `GopWidth` | `uint` | Visible horizontal resolution of the UEFI GOP framebuffer in pixels. |
| `GopHeight` | `uint` | Visible vertical resolution of the UEFI GOP framebuffer in pixels. |
| `GopPixelsPerScanLine` | `uint` | Scanline stride of the UEFI GOP framebuffer in 32-bit pixels. |
| `GopPixelFormat` | `uint` | UEFI GOP pixel format enumeration value (0=RGBX, 1=BGRX). |
| `KernelImageVmoHandle` | `ulong` | Packed read-only VMO handle to the staged kernel EFI binary installed in the root supervisor, or 0 if unavailable. |
