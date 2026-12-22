[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Supervisor](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Supervisor)

# `Basalt.Sip.Supervisor.IoServiceHost`

**Declared access** `public`

Supervises the Ring-3 USB xHCI HID/block/Ethernet driver (XHCI.EXE) and multi-NIC IPv4/IPv6/TLS 1.3 network service (NET.EXE), handling discovery, brokering, fault respawns, and shutdown.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `LastStartError` | `ulong` | Last startup diagnostic failure code recorded by StartIoStack. |
| `NetHealthy` | `uint` | Non-zero when NET.EXE is online and healthy. |
| `NetLaunchTag` | `ulong` | Launch correlation tag for the active NET.EXE instance. |
| `NetPresent` | `uint` | Non-zero when a supported PCIe or USB Ethernet NIC was discovered. |
| `NetRestartCount` | `uint` | Cumulative supervisor restart count for NET.EXE. |
| `NetSessions` | `uint` | Cumulative brokered session count accepted by NET.EXE. |
| `UsbBlockSessions` | `uint` | Cumulative brokered USB block client session count accepted by XHCI.EXE. |
| `UsbHealthy` | `uint` | Non-zero when XHCI.EXE is online and healthy. |
| `UsbLaunchTag` | `ulong` | Launch correlation tag for the active XHCI.EXE instance. |
| `UsbMassStorageReady` | `uint` | Non-zero when XHCI.EXE detected a dedicated BasaltFS GPT partition on a USB mass-storage device. |
| `UsbNetKind` | `uint` | USB Ethernet adapter kind reported by XHCI.EXE (NicKindUsbCdcEcm, NicKindUsbCdcNcm, or 0 if absent). |
| `UsbNetMac48` | `ulong` | 48-bit MAC address reported by XHCI.EXE for the attached USB Ethernet adapter. |
| `UsbNetVendorDeviceId` | `ulong` | Packed USB vendor and product identifier ((pid &lt;&lt; 16) \| vid) reported by XHCI.EXE. |
| `UsbRestartCount` | `uint` | Cumulative supervisor restart count for XHCI.EXE. |
| `UsbSessions` | `uint` | Cumulative brokered session count accepted by XHCI.EXE. |

[AcceptNetClient](#acceptnetclient) / [AcceptUsbBlockClient](#acceptusbblockclient) / [AcceptUsbClient](#acceptusbclient) / [AttachExternalNetBridge](#attachexternalnetbridge) / [ClaimedPciNicRootDevCap](#claimedpcinicrootdevcap) / [ControlNetService](#controlnetservice) / [ControlUsbService](#controlusbservice) / [DetachExternalNetBridge](#detachexternalnetbridge) / [RespawnNetDriver](#respawnnetdriver) / [RespawnUsbDriver](#respawnusbdriver) / [ShutdownIoStack](#shutdowniostack) / [StartIoStack](#startiostack)

### AcceptNetClient

```csharp
public static int AcceptNetClient(
    ulong serverEp,
    ulong serverRingGrant,
    ulong reqId,
    ulong callerCapMask
)
```

Forwards a brokered client session endpoint and ring VMO grant to NET.EXE ("NET.IP").

| Parameter | Description |
| --- | --- |
| `serverEp` | Server-side client channel endpoint handle. |
| `serverRingGrant` | Derived RW client session ring VMO grant. |
| `reqId` | Monotonic control-RPC correlation identifier. |
| `callerCapMask` | Supervisor-stamped caller capability mask passed in `arg0`. |

**Returns** RpcOk when NET.EXE accepted the client session.

### AcceptUsbBlockClient

```csharp
public static int AcceptUsbBlockClient(
    ulong serverEp,
    ulong serverRingGrant,
    ulong reqId,
    bool isAdmin,
    ulong callerCapMask
)
```

Forwards a brokered block client session endpoint and ring VMO grant to XHCI.EXE ("BLK.USB").

| Parameter | Description |
| --- | --- |
| `serverEp` | Server-side client channel endpoint handle. |
| `serverRingGrant` | Derived RW client session ring VMO grant. |
| `reqId` | Monotonic control-RPC correlation identifier. |
| `isAdmin` | True to authorize read-only admin disk layout inspection on the accepted session. |
| `callerCapMask` | Supervisor-stamped caller capability mask passed in `arg0`. |

**Returns** RpcOk when XHCI.EXE accepted the USB mass-storage client session.

### AcceptUsbClient

```csharp
public static int AcceptUsbClient(
    ulong serverEp,
    ulong serverRingGrant,
    ulong reqId,
    ulong callerCapMask
)
```

Forwards a brokered client session endpoint and ring VMO grant to XHCI.EXE ("HID.IN").

| Parameter | Description |
| --- | --- |
| `serverEp` | Server-side client channel endpoint handle. |
| `serverRingGrant` | Derived RW client session ring VMO grant. |
| `reqId` | Monotonic control-RPC correlation identifier. |
| `callerCapMask` | Supervisor-stamped caller capability mask passed in `arg0`. |

**Returns** RpcOk when XHCI.EXE accepted the client session.

### AttachExternalNetBridge

```csharp
public static int AttachExternalNetBridge(
    int ownerSlot,
    ulong netSideEp,
    ulong netRingGrant,
    ulong mac48,
    ulong vendorDeviceId
)
```

Attaches an external 128 KB L2 Ethernet packet ring from a packaged network driver and starts NET.EXE on demand when no wired or USB NIC is active.

| Parameter | Description |
| --- | --- |
| `ownerSlot` | Dynamic service slot index owning the bridge. |
| `netSideEp` | Channel endpoint handle to transfer to NET.EXE for packet notifications. |
| `netRingGrant` | Derived RW VMO grant to the caller's 128 KB UsbNetRingMagic packet ring. |
| `mac48` | 48-bit Ethernet MAC address packed little-endian. |
| `vendorDeviceId` | Packed vendor and device identifier for status reporting. |

**Returns** RpcOk on clean attachment, RpcErrExists when another link is already active, or an explicit error code.

### ClaimedPciNicRootDevCap

```csharp
public static ulong ClaimedPciNicRootDevCap()
```

Returns the root DeviceCap handle of the Base OS wired PCIe NIC claimed by IoServiceHost, or 0 if absent.

**Returns** Claimed wired PCIe NIC root DeviceCap handle, or 0.

### ControlNetService

```csharp
public static int ControlNetService(ulong action)
```

Executes an interactive service lifecycle command (1=start, 2=stop, 3=restart) for NET.EXE.

| Parameter | Description |
| --- | --- |
| `action` | Lifecycle verb selector (1=start, 2=stop, 3=restart). |

**Returns** RpcOk on success, or an explicit negative RPC error code.

### ControlUsbService

```csharp
public static int ControlUsbService(ulong action)
```

Executes an interactive service lifecycle command (1=start, 2=stop, 3=restart) for XHCI.EXE.

| Parameter | Description |
| --- | --- |
| `action` | Lifecycle verb selector (1=start, 2=stop, 3=restart). |

**Returns** RpcOk on success, or an explicit negative RPC error code.

### DetachExternalNetBridge

```csharp
public static void DetachExternalNetBridge(int ownerSlot)
```

Gracefully stops NET.EXE and clears external bridge state when the owning dynamic network package stops, crashes, or is removed.

| Parameter | Description |
| --- | --- |
| `ownerSlot` | Owning dynamic service slot index, or -1 to force detach unconditionally. |

### RespawnNetDriver

```csharp
public static bool RespawnNetDriver()
```

Respawns NET.EXE after a supervised fault notification.

**Returns** True when the replacement NET.EXE initialized cleanly.

### RespawnUsbDriver

```csharp
public static bool RespawnUsbDriver()
```

Respawns XHCI.EXE after a supervised fault notification and reattaches NET.EXE if bridged over USB Ethernet.

**Returns** True when the replacement XHCI.EXE initialized cleanly.

### ShutdownIoStack

```csharp
public static void ShutdownIoStack()
```

Cleanly shuts down resident NET.EXE and XHCI.EXE services and releases all handles, VMOs, and DeviceCap leases.

### StartIoStack

```csharp
public static bool StartIoStack(
    ulong bootInfoVaddr,
    ulong faultEp,
    ulong trackedHandlesBase
)
```

Discovers PCIe xHCI and supported PCIe or USB Ethernet NICs from BasaltBootInfo and boots XHCI.EXE and NET.EXE.

| Parameter | Description |
| --- | --- |
| `bootInfoVaddr` | Mapped virtual base address of BasaltBootInfo v1. |
| `faultEp` | Supervisor fault channel endpoint handle. |
| `trackedHandlesBase` | Virtual base address of ServiceBus TrackedHandlesBase VMO. |

**Returns** True when XHCI.EXE and any discovered network service initialized and signaled ready.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `MaxXhciControllers` | `int` | Maximum PCIe xHCI controllers concurrently leased to XHCI.EXE. |
| `NetCtrlRingBase` | `ulong` | Virtual base address for the 4 KB NET.EXE control session ring. |
| `NetRelocatedBase` | `ulong` | Relocated virtual base address for supervised NET.EXE. |
| `UsbCtrlBarSizesOffset` | `ulong` | Byte offset inside the XHCI.EXE control ring storing per-controller BAR 0 byte lengths (4 x 8 bytes). |
| `UsbCtrlRingBase` | `ulong` | Virtual base address for the 4 KB XHCI.EXE control session ring. |
| `UsbNetRingInitBase` | `ulong` | Temporary virtual base address used to initialize the 128 KB NET.USB packet ring header before transfer. |
| `UsbRelocatedBase` | `ulong` | Relocated virtual base address for supervised XHCI.EXE. |
| `_extBridgeMac48` | `ulong` | 48-bit MAC address reported by the active external L2 Ethernet bridge package. |
| `_extBridgeOwnerSlot` | `int` | Dynamic service slot index currently owning the external L2 Ethernet bridge, or -1 when inactive. |
| `_extBridgeVidDid` | `ulong` | Packed vendor and device identifier reported by the active external L2 Ethernet bridge package. |
| `_extPendingEp` | `ulong` | Pending NET.EXE-side channel endpoint handle staged for StartNetService when launching an external bridge. |
| `_extPendingRingGrant` | `ulong` | Pending NET.EXE-side 128 KB packet ring VMO grant staged for StartNetService when launching an external bridge. |
| `_faultEp` | `ulong` | Supervisor fault channel endpoint shared with ServiceBus. |
| `_netBar0Size` | `ulong` | Page-rounded BAR 0 byte length of the discovered PCIe Ethernet NIC. |
| `_netBar2Size` | `ulong` | Page-rounded BAR 2 byte length of the discovered PCIe Ethernet NIC. |
| `_netBar4Size` | `ulong` | Page-rounded BAR 4 byte length of the discovered PCIe Ethernet NIC. |
| `_netBootRingVmo` | `ulong` | Bootstrap channel backing ring VMO for NET.EXE. |
| `_netCtrlEp` | `ulong` | Supervisor control endpoint connected to NET.EXE slot 0. |
| `_netCtrlRingVmo` | `ulong` | Supervisor-owned 4 KB control session ring VMO for NET.EXE. |
| `_netDeviceId` | `ushort` | PCI Device ID of the discovered PCIe Ethernet NIC. |
| `_netImgBytes` | `ulong` | Exact byte length of NET.EXE. |
| `_netImgVmo` | `ulong` | Staged read-only image VMO handle for NET.EXE. |
| `_netMsixVectors` | `ulong` | MSI-X vector count of the discovered PCIe Ethernet NIC. |
| `_netPciKind` | `uint` | Driver kind constant for the discovered PCIe Ethernet NIC, or NicKindNone if absent. |
| `_netRootDevCap` | `ulong` | Root DeviceCap handle for the discovered PCIe Ethernet NIC. |
| `_netTask` | `ulong` | Live task handle for NET.EXE. |
| `_netThread` | `ulong` | Live thread handle for NET.EXE. |
| `_netTrackedCount` | `ulong` | Tracked PE section VMO count for NET.EXE at +0x600. |
| `_netUseExtBridge` | `uint` | Non-zero when NET.EXE is bridged to an external L2 Ethernet packet ring owned by a dynamic packaged network driver. |
| `_netUseUsbBridge` | `uint` | Non-zero when NET.EXE is bridged to a USB Ethernet adapter hosted by XHCI.EXE. |
| `_netVendorId` | `ushort` | PCI Vendor ID of the discovered PCIe Ethernet NIC. |
| `_platformExtVaddr` | `ulong` | Mapped readable virtual address of BasaltBootPlatformExt forwarded to NET.EXE at startup, or 0 if absent. |
| `_readOnlyCompat` | `uint` | Non-zero when profile=hwcheck read-only lockout is active for XHCI.EXE. |
| `_trackedHandlesBase` | `ulong` | Virtual base address of the ServiceBus tracked section-VMO table. |
| `_tscHz` | `ulong` | Calibrated TSC frequency in Hz from BasaltBootInfo passed to XHCI.EXE for bounded timeouts. |
| `_usbBootRingVmo` | `ulong` | Bootstrap channel backing ring VMO for XHCI.EXE. |
| `_usbCtrlEp` | `ulong` | Supervisor control endpoint connected to XHCI.EXE slot 0. |
| `_usbCtrlRingVmo` | `ulong` | Supervisor-owned 4 KB control session ring VMO for XHCI.EXE. |
| `_usbImgBytes` | `ulong` | Exact byte length of XHCI.EXE. |
| `_usbImgVmo` | `ulong` | Staged read-only image VMO handle for XHCI.EXE. |
| `_usbNetChanVmo` | `ulong` | Supervisor-owned 4 KB channel ring VMO backing the NET.USB notification channel pair. |
| `_usbNetRingVmo` | `ulong` | Supervisor-owned 128 KB shared packet ring VMO connecting XHCI.EXE and NET.EXE when using USB Ethernet. |
| `_usbTask` | `ulong` | Live task handle for XHCI.EXE. |
| `_usbThread` | `ulong` | Live thread handle for XHCI.EXE. |
| `_usbTrackedCount` | `ulong` | Tracked PE section VMO count for XHCI.EXE at +0x500. |
| `_xhciBar0Sizes` | `ulong[]` | Page-rounded BAR 0 byte lengths for each discovered PCIe xHCI controller. |
| `_xhciCount` | `int` | Number of discovered PCIe xHCI controllers stored in &lt;see cref="_xhciRootDevCaps"/&gt;. |
| `_xhciRootDevCaps` | `ulong[]` | Root DeviceCap handles for up to four discovered PCIe xHCI USB 3.x controllers. |

[AcceptUsbNetBridge](#acceptusbnetbridge) / [ClassifyPciNic](#classifypcinic) / [FindSupportedPciNic](#findsupportedpcinic) / [StartNetService](#startnetservice) / [StartUsbService](#startusbservice) / [TeardownNetResources](#teardownnetresources) / [TeardownUsbResources](#teardownusbresources) / [TryStartAnyXhciController](#trystartanyxhcicontroller)

### AcceptUsbNetBridge

```csharp
private static int AcceptUsbNetBridge(
    ulong xhciEp,
    ulong xhciRingGrant,
    ulong reqId
)
```

Forwards a NET.USB packet bridge channel endpoint and 128 KB ring VMO grant to XHCI.EXE.

| Parameter | Description |
| --- | --- |
| `xhciEp` | Channel endpoint handle owned by XHCI.EXE for NET.USB notifications. |
| `xhciRingGrant` | Derived RW grant for the 128 KB NET.USB packet ring VMO. |
| `reqId` | Monotonic control-RPC correlation identifier. |

**Returns** RpcOk when XHCI.EXE accepted and mapped the NET.USB bridge.

### ClassifyPciNic

```csharp
private static uint ClassifyPciNic(
    ushort vendorId,
    ushort deviceId,
    ulong bar0Size,
    ulong bar2Size,
    ulong bar4Size
)
```

Classifies a PCIe Ethernet controller into its Basalt Ring-3 driver kind using PCI vendor, device, and BAR layout.

| Parameter | Description |
| --- | --- |
| `vendorId` | PCI Vendor ID. |
| `deviceId` | PCI Device ID. |
| `bar0Size` | Page-rounded BAR 0 byte length. |
| `bar2Size` | Page-rounded BAR 2 byte length. |
| `bar4Size` | Page-rounded BAR 4 byte length. |

**Returns** Matching InputNetworkProtocol.NicKind\* constant, or NicKindNone if unsupported.

### FindSupportedPciNic

```csharp
private static bool FindSupportedPciNic(ulong bootInfoVaddr)
```

Scans the BasaltBootInfo PCIe device directory for a supported Ethernet NIC (Intel e1000e, Intel igb/igc, Realtek PCIe, or VirtIO-Net).

| Parameter | Description |
| --- | --- |
| `bootInfoVaddr` | Mapped BasaltBootInfo virtual base address. |

**Returns** True when a supported PCIe Ethernet NIC was found and its metadata cached.

### StartNetService

```csharp
private static bool StartNetService()
```

Launches NET.EXE, transfers its control ring and either a PCIe NIC DeviceCap lease or a NET.USB packet bridge, and awaits its ready signal.

**Returns** True when NET.EXE initialized its active network backend cleanly.

### StartUsbService

```csharp
private static bool StartUsbService()
```

Launches XHCI.EXE, transfers its control ring and derived xHCI DeviceCap leases for all discovered controllers, and awaits its ready signal.

**Returns** True when XHCI.EXE initialized at least one controller cleanly.

### TeardownNetResources

```csharp
private static void TeardownNetResources()
```

Revokes the active NIC DeviceCap lease or NET.USB bridge resources and reclaims all NET.EXE handles and tracked section VMOs.

### TeardownUsbResources

```csharp
private static void TeardownUsbResources()
```

Revokes all active xHCI DeviceCap leases and reclaims all XHCI.EXE handles and tracked section VMOs.

### TryStartAnyXhciController

```csharp
private static bool TryStartAnyXhciController(ulong bootInfoVaddr)
```

Discovers all PCIe xHCI controllers in BasaltBootInfo (MSI-X first, up to four) and launches XHCI.EXE to drive them concurrently.

| Parameter | Description |
| --- | --- |
| `bootInfoVaddr` | Mapped BasaltBootInfo virtual base address. |

**Returns** True when XHCI.EXE initialized cleanly across the discovered controllers.
