[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.Arm64.ItsDeviceIttStorage`

**Declared access** `internal`

Fixed 64-slot table recording pre-allocated 4 KB Interrupt Translation Tables per PCIe ITS DeviceID.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `IttPhys` | `ItsDeviceIttStorage.<IttPhys>e__FixedBuffer` | Physical addresses of pre-allocated 4 KB ITT frames (indexed by device slot 0..63). |
| `MappedDeviceIds` | `ItsDeviceIttStorage.<MappedDeviceIds>e__FixedBuffer` | Registered ITS DeviceIDs mapped via MAPD, or 0xFFFFFFFF when unmapped. |
