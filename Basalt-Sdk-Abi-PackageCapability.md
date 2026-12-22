[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk.Abi](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi)

# `Basalt.Sdk.Abi.PackageCapability`

**Declared access** `public`

Declared Ring-3 package capability bits enforced by Supervisor on filtered SUP.DIR sessions.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `None` | `PackageCapability` | No elevated package capabilities granted. |
| `StorageApp` | `PackageCapability` | Scoped read-write storage under `/apps/<id>`. |
| `NetClient` | `PackageCapability` | Client access to `NET.IP` TCP, UDP, DNS, and HTTPS services. |
| `UiWindow` | `PackageCapability` | Access to `UI.COMP` graphical window composition. |
| `UsbHid` | `PackageCapability` | Access to `HID.IN` keyboard and pointer input streams or injection. |
| `UsbBlock` | `PackageCapability` | Brokered client access to `BLK.USB` mass storage. |
| `FsDriver` | `PackageCapability` | Pluggable Ring-3 filesystem driver package (`KindFsDriver`). |
| `CodegenWx` | `PackageCapability` | Strict W^X RW-to-RX code generation transitions. |
| `PciDisplay` | `PackageCapability` | Brokered display GPU capsule access (`GPU.VK`). |
| `PciNetwork` | `PackageCapability` | Exclusive PCIe lease permission for Network controller classes and external L2 link attachment. |
| `PciComms` | `PackageCapability` | Exclusive PCIe lease permission for Communications / LPSS controller classes. |
| `SysShell` | `PackageCapability` | Privileged desktop shell access to list installed packages, launch apps, inspect services, and request system power control. |
