[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.BspStackFramesStorage`

**Declared access** `internal`

Fixed 24-slot early boot ledger holding BSP boot, descriptor, and kernel stack frame physical addresses prior to SMP discovery.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Frames` | `BspStackFramesStorage.<Frames>e__FixedBuffer` | Physical addresses of the 4 BSP boot stack frames plus 16 BSP kernel/IST/SYSCALL stack frames. |
