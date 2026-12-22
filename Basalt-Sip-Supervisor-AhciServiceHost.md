[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Supervisor](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Supervisor)

# `Basalt.Sip.Supervisor.AhciServiceHost`

**Declared access** `public`

Supervises the Ring-3 PCIe AHCI 1.3.1 SATA block driver (AHCI.EXE), handling controller discovery, client brokering, fault respawns, and shutdown.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `AhciDiskReady` | `uint` | Non-zero when AHCI.EXE discovered an authorized BasaltFS SATA disk on an AHCI controller. |
| `AhciHealthy` | `uint` | Non-zero when AHCI.EXE is online and healthy. |
| `AhciLaunchTag` | `ulong` | Launch correlation tag for the active AHCI.EXE instance. |
| `AhciRestartCount` | `uint` | Cumulative supervisor restart count for AHCI.EXE. |
| `AhciSessions` | `uint` | Cumulative brokered block client session count accepted by AHCI.EXE. |
| `LastStartError` | `ulong` | Last startup diagnostic status word recorded by StartAhciStack. |

[AcceptAhciClient](#acceptahciclient) / [ControlAhciService](#controlahciservice) / [RespawnAhciDriver](#respawnahcidriver) / [ShutdownAhciStack](#shutdownahcistack) / [StartAhciStack](#startahcistack)

### AcceptAhciClient

```csharp
public static int AcceptAhciClient(
    ulong serverEp,
    ulong serverRingGrant,
    ulong reqId,
    bool isAdmin,
    ulong callerCapMask
)
```

Forwards a brokered block client session endpoint and ring VMO grant to AHCI.EXE ("BLK.AHCI").

| Parameter | Description |
| --- | --- |
| `serverEp` | Server-side client channel endpoint handle. |
| `serverRingGrant` | Derived RW client session ring VMO grant. |
| `reqId` | Monotonic control-RPC correlation identifier. |
| `isAdmin` | True to authorize admin provisioning on the accepted session. |
| `callerCapMask` | Supervisor-stamped caller capability mask passed in `arg0`. |

**Returns** RpcOk when AHCI.EXE accepted the client session.

### ControlAhciService

```csharp
public static int ControlAhciService(ulong action)
```

Executes an interactive service lifecycle command (1=start, 2=stop, 3=restart) for AHCI.EXE.

| Parameter | Description |
| --- | --- |
| `action` | Lifecycle verb selector (1=start, 2=stop, 3=restart). |

**Returns** RpcOk on success, or an explicit negative RPC error code.

### RespawnAhciDriver

```csharp
public static bool RespawnAhciDriver()
```

Respawns AHCI.EXE after a supervised fault notification on the active AHCI controller.

**Returns** True when the replacement AHCI.EXE initialized cleanly.

### ShutdownAhciStack

```csharp
public static void ShutdownAhciStack()
```

Cleanly shuts down resident AHCI.EXE and releases all handles, VMOs, and DeviceCap leases.

### StartAhciStack

```csharp
public static bool StartAhciStack(
    ulong bootInfoVaddr,
    ulong faultEp,
    ulong trackedHandlesBase
)
```

Discovers PCIe AHCI 1.0+ controllers (class 0x010601) in BasaltBootInfo and starts AHCI.EXE on the first controller with an authorized SATA disk.

| Parameter | Description |
| --- | --- |
| `bootInfoVaddr` | Mapped virtual base address of BasaltBootInfo v1. |
| `faultEp` | Supervisor fault channel endpoint handle. |
| `trackedHandlesBase` | Virtual base address of ServiceBus TrackedHandlesBase VMO. |

**Returns** True when an authorized SATA disk was discovered and AHCI.EXE is online serving BLK.AHCI.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `AhciCtrlRingBase` | `ulong` | Virtual base address for the 4 KB AHCI.EXE control session ring. |
| `AhciRelocatedBase` | `ulong` | Relocated virtual base address for supervised AHCI.EXE. |
| `_activeAbarIdx` | `ulong` | Active PCI BAR index carrying the AHCI ABAR registers (5 standard, 0 fallback). |
| `_activeAbarSize` | `ulong` | Byte length of the active AHCI ABAR mapping. |
| `_activeRootDevCap` | `ulong` | Root DeviceCap handle for the PCIe AHCI controller hosting the authorized SATA drive. |
| `_ahciBootRingVmo` | `ulong` | Bootstrap channel backing ring VMO for AHCI.EXE. |
| `_ahciCtrlEp` | `ulong` | Supervisor control endpoint connected to AHCI.EXE slot 0. |
| `_ahciCtrlRingVmo` | `ulong` | Supervisor-owned 4 KB control session ring VMO for AHCI.EXE. |
| `_ahciImgBytes` | `ulong` | Exact byte length of AHCI.EXE. |
| `_ahciImgVmo` | `ulong` | Staged read-only image VMO handle for AHCI.EXE. |
| `_ahciTask` | `ulong` | Live task handle for AHCI.EXE. |
| `_ahciThread` | `ulong` | Live thread handle for AHCI.EXE. |
| `_ahciTrackedCount` | `ulong` | Tracked PE section VMO count for AHCI.EXE at +0x700. |
| `_faultEp` | `ulong` | Supervisor fault channel endpoint shared with ServiceBus. |
| `_readOnlyCompat` | `uint` | Non-zero when profile=hwcheck read-only lockout is active for AHCI.EXE. |
| `_readOnlyFat32` | `uint` | Non-zero when AHCI.EXE discovered a read-only superfloppy FAT32 volume excluded from root auto-selection. |
| `_trackedHandlesBase` | `ulong` | Virtual base address of the ServiceBus tracked section-VMO table. |
| `_tscHz` | `ulong` | Calibrated TSC frequency in Hz from BasaltBootInfo passed to AHCI.EXE for bounded hardware timeouts. |

### StartAhciService

```csharp
private static bool StartAhciService()
```

Launches AHCI.EXE with a derived DeviceCap lease and control ring, then awaits ready or clean no-disk exit.

**Returns** True when AHCI.EXE bound an authorized SATA disk and opened its control session ring.

### TeardownAhciResources

```csharp
private static void TeardownAhciResources()
```

Revokes the active AHCI DeviceCap derived lease and reclaims all AHCI.EXE task, thread, channel, and tracked section VMO handles.
