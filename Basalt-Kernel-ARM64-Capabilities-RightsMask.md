[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Capabilities.RightsMask`

**Declared access** `internal`

Specifies monotonically attenuable permission bits encoded in capability handles and slots.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `None` | `RightsMask` | No permissions granted. |
| `Read` | `RightsMask` | Permits read access to mapped memory or object state. |
| `Write` | `RightsMask` | Permits write access to mapped memory or object state. |
| `Execute` | `RightsMask` | Permits instruction fetch on mapped memory. |
| `Map` | `RightsMask` | Permits mapping a VMO into an address space. |
| `Grant` | `RightsMask` | Permits deriving attenuated child capabilities. |
| `Transfer` | `RightsMask` | Permits transferring the handle across IPC channels. |
| `Manage` | `RightsMask` | Permits administrative control including authoritative revocation. |
| `AllVmo` | `RightsMask` | Full initial rights assigned to a newly created VMO handle. |
| `AllTask` | `RightsMask` | Full administrative rights assigned to a parent task handle. |
| `AllChannel` | `RightsMask` | Full rights assigned to newly created IPC channel endpoints. |
| `AllThread` | `RightsMask` | Full rights assigned to spawned thread handles. |
| `AllDeviceCap` | `RightsMask` | Full rights assigned to hardware PCIe device capability handles. |
| `AllIrqEvent` | `RightsMask` | Full rights assigned to kernel-mediated IRQ event handles. |
