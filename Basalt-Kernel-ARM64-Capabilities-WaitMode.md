[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Capabilities.WaitMode`

**Declared access** `internal`

Controls whether WaitSetWait waits on handle sets or manages an O(1) Event Port binding.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `WaitAny` | `WaitMode` | Wakes as soon as any single handle in the wait set becomes satisfied. |
| `WaitAll` | `WaitMode` | Wakes only when all handles in the wait set are simultaneously satisfied. |
| `PortBind` | `WaitMode` | Binds or updates a watched handle on a Channel-backed Event Port ring. |
| `PortUnbind` | `WaitMode` | Unbinds a watched handle (or all handles when watched handle is 0) from an Event Port. |
