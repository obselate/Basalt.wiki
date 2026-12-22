[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.BasaltSlotRecord`

**Declared access** `internal`

Represents the 512-byte CRC-32-protected A/B boot-slot state record stored in `\EFI\BOOT\BASALT.SLOT`.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Magic` | `ulong` | Signature magic equal to [`BasaltSlotState.ExpectedMagic`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Uefi-BasaltSlotState) (`BSLTSLT1`). |
| `Version` | `uint` | On-disk format version (currently 1). |
| `State` | `BootSlotLifecycleState` | Current durable [`BootSlotLifecycleState`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Uefi-BootSlotLifecycleState) value. |
| `Sequence` | `ulong` | Monotonically incremented state-transition sequence number. |
| `AttemptsRemaining` | `uint` | Remaining trial boot attempts before automatic rollback. |
| `ReservedFlags` | `uint` | Reserved flags field (must be 0 in version 1). |
| `PendingOtaStampSec` | `ulong` | UNIX timestamp of the staged pending OTA update, or 0 for local updates. |
| `ConfirmedOtaStampSec` | `ulong` | Highest confirmed Base OS OTA anti-rollback UNIX timestamp in seconds. |
| `Crc32` | `uint` | IEEE 802.3 CRC-32 checksum over bytes 0..507. |
