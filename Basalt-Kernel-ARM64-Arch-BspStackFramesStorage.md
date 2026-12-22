[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.BspStackFramesStorage`

**Declared access** `internal`

Fixed 24-slot early boot ledger holding BSP boot and kernel stack frame physical addresses prior to SMP discovery.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Frames` | `BspStackFramesStorage.<Frames>e__FixedBuffer` | Physical addresses of BSP boot, EL1 exception, and EL1 syscall stack frames. |
