[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Io.IrqEventEntry`

**Declared access** `internal`

Tracks one kernel-mediated PCIe MSI-X interrupt event bound to an IRTE and CPU IDT vector.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Active` | `uint` | Non-zero while this IRQ event binding is active. |
| `IrqEventId` | `uint` | One-based IRQ event object identifier (1..MaxIrqEvents). |
| `DeviceId` | `uint` | One-based owning device descriptor identifier. |
| `MsixVectorIndex` | `uint` | Zero-based PCIe MSI-X table entry index on the device. |
| `IrteIndex` | `uint` | Zero-based hardware IOMMU IRTE slot index. |
| `HolderTaskId` | `uint` | One-based task identifier holding this IrqEvent handle. |
| `HolderSlotIndex` | `uint` | Zero-based capability slot index inside [`IrqEventEntry.HolderTaskId`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IrqEventEntry). |
| `ObjectGeneration` | `uint` | Monotonically incremented generation counter preventing stale IrqEvent handle reuse. |
| `SignalPending` | `uint` | Auto-reset pending interrupt flag consumed by WaitSetWait. |
| `NextVectorIrqId` | `uint` | One-based identifier of the next active [`IrqEventEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IrqEventEntry) multiplexed onto the same [`IrqEventEntry.CpuVector`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Io-IrqEventEntry), or 0 at tail. |
| `InterruptCount` | `ulong` | Cumulative hardware interrupts delivered on this IRQ event. |
| `LastMsixEntryPhys` | `ulong` | Last MSI-X entry physical address programmed for this IRTE slot whose upper words (+4, +8) are known zero. |
| `CpuVector` | `byte` | Assigned CPU IDT interrupt vector in \[0x40..0xDF\]. |
| `MsixUnmasked` | `byte` | Non-zero when the corresponding MSI-X table entry is currently unmasked in hardware. |
| `Pad2` | `ushort` | Explicit alignment padding. |
| `Pad3` | `uint` | Explicit alignment padding. |
