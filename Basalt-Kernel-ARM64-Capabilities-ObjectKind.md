[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Capabilities.ObjectKind`

**Declared access** `internal`

Enumerates kernel object types addressable through generational capability handles.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `None` | `ObjectKind` | Unused or invalidated capability slot. |
| `Vmo` | `ObjectKind` | Virtual Memory Object backed by physical pages. |
| `Channel` | `ObjectKind` | Asynchronous IPC message channel endpoint. |
| `Task` | `ObjectKind` | Isolated Ring-3 task address space and handle domain. |
| `Thread` | `ObjectKind` | Schedulable execution thread within a task. |
| `IrqEvent` | `ObjectKind` | Interrupt delivery event object. |
| `DeviceCap` | `ObjectKind` | Hardware MMIO and DMA device capability. |
