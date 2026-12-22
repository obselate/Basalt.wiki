[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Audit.FlightRecorderPage`

**Declared access** `internal`

Fixed 4,096-byte black-box flight recorder image (magic BFLT0001, 64-entry structured ring, IEEE CRC-32, and ASCII summary plus QR payload).

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `ExpectedMagic` | `ulong` | Little-endian 8-byte ASCII magic header ("BFLT0001"). |
| `RingByteOffset` | `int` | Fixed byte offset of the 64-entry structured ring inside the 4 KB page. |
| `RingCapacity` | `int` | Maximum number of 32-byte entries held in the circular ring buffer. |
| `SummaryByteOffset` | `int` | Fixed byte offset of the 1,984-byte ASCII summary and QR token tail. |
| `SummaryByteCapacity` | `int` | Total byte capacity of the ASCII summary and QR token tail. |
| `Magic` | `ulong` | Magic signature verifying BFLT0001 layout. |
| `ArchMachine` | `ushort` | COFF PE machine code for the running kernel (0x8664 or 0xAA64). |
| `BootSlot` | `byte` | Active A/B boot slot index (0 for Slot A, 1 for Slot B). |
| `PlatformFlags` | `byte` | Bit 0 is SecureBootActive, bit 1 is SetupModeActive, bit 2 is HardwareCompat read-only mode. |
| `OnlineCpus` | `uint` | Count of online logical processors. |
| `CycleHz` | `ulong` | Calibrated processor cycle counter frequency in Hertz. |
| `IommuBackend` | `byte` | Active IOMMU backend identifier (0=None, 1=VT-d, 2=AMD-Vi, 3=SMMUv3). |
| `IommuUnits` | `byte` | Number of discovered hardware IOMMU translation units. |
| `PcieDeviceCount` | `ushort` | Count of active discovered PCIe devices. |
| `LastStageCode` | `uint` | Most recent 4-byte ASCII stage code recorded. |
| `LastStatusWord` | `ulong` | Most recent primary 64-bit status or fault word. |
| `LastDetailWord` | `ulong` | Most recent secondary 64-bit detail word. |
| `RecordWriteSeq` | `uint` | Monotonic total count of ring entries written (modulo 64 indexes the circular ring). |
| `PayloadCrc32` | `uint` | IEEE CRC-32 computed over bytes 0x040..0xFFF on snapshot finalization. |
| `FaultRip` | `ulong` | Most recent faulting instruction pointer when a fatal fault occurred, or 0. |
| `RingBytes` | `FlightRecorderPage.<RingBytes>e__FixedBuffer` | Raw storage for 64 x 32-byte [`FlightRecorderEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Audit-FlightRecorderEntry) records (2,048 bytes). |
| `SummaryAscii` | `FlightRecorderPage.<SummaryAscii>e__FixedBuffer` | Human-readable ASCII summary and compact BASALT1 QR diagnostic token (1,984 bytes). |
