[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.Arm64.PendingSmmuFaultStorage`

**Declared access** `internal`

Fixed static storage holding up to 64 [`PendingSmmuFault`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Arch-Arm64-PendingSmmuFault) ISR-to-scheduler records.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Bytes` | `PendingSmmuFaultStorage.<Bytes>e__FixedBuffer` | Raw byte backing store for queued SMMUv3 faults. |
