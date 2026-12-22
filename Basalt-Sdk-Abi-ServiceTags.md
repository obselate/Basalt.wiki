[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk.Abi](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi)

# `Basalt.Sdk.Abi.ServiceTags`

**Declared access** `public`

Canonical 8-byte little-endian ASCII service tags published by Basalt Base OS services.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `SupDir` | `ulong` | Supervisor directory service tag ("SUP.DIR"). |
| `FsRoot` | `ulong` | Root BasaltFS v2 service tag ("FS.ROOT"). |
| `BlockNvme` | `ulong` | NVMe block storage service tag ("BLK.NVME"). |
| `BlockAhci` | `ulong` | SATA AHCI block storage service tag ("BLK.AHCI"). |
| `BlockUsb` | `ulong` | USB mass storage block service tag ("BLK.USB"). |
| `HidIn` | `ulong` | USB xHCI and injected HID input service tag ("HID.IN"). |
| `NetIp` | `ulong` | Dual-stack TCP/IP and TLS 1.3 network service tag ("NET.IP"). |
| `GpuVulkan` | `ulong` | Optional Vulkan GPU driver service tag ("GPU.VK"). |
| `UiComp` | `ulong` | Optional window compositor service tag ("UI.COMP"). |
| `UiShell` | `ulong` | Optional desktop shell service tag ("UI.SHELL"). |
