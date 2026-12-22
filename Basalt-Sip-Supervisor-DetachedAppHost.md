[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.Supervisor](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Supervisor)

# `Basalt.Sip.Supervisor.DetachedAppHost`

**Declared access** `public`

Supervises up to 16 concurrent detached Ring-3 `KindApp` launches for the graphical desktop shell without blocking Supervisor or sharing foreground scratch VMOs.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `MaxDetachedApps` | `int` | Maximum concurrently running detached `KindApp` slots. |

[AppendWaitHandles](#appendwaithandles) / [LaunchDetachedApp](#launchdetachedapp) / [PollAndReap](#pollandreap) / [SetEventPort](#seteventport) / [ShutdownAll](#shutdownall)

### AppendWaitHandles

```csharp
public static ulong AppendWaitHandles(ulong waitSetBase, ulong startCount)
```

Appends active detached app `SUP.DIR` and thread handles into &lt;paramref name="waitSetBase"/&gt;.

| Parameter | Description |
| --- | --- |
| `waitSetBase` | Mapped virtual base address of ServiceBus's WaitSet handle array. |
| `startCount` | Current count of wait handles in &lt;paramref name="waitSetBase"/&gt;. |

**Returns** Updated handle count.

### LaunchDetachedApp

```csharp
public static int LaunchDetachedApp(
    ulong callerDirRingVaddr,
    ulong name0,
    ulong name1,
    out ulong outLaunchTag
)
```

Launches an installed native `KindApp` package detached and returns its launch correlation tag immediately.

| Parameter | Description |
| --- | --- |
| `callerDirRingVaddr` | Calling shell's `SUP.DIR` session ring virtual base address. |
| `name0` | Byte offset of package ID inside &lt;paramref name="callerDirRingVaddr"/&gt;. |
| `name1` | Byte length of package ID. |
| `outLaunchTag` | Receives the unique launch correlation tag on success. |

**Returns** RpcOk on success, or an explicit negative RPC error code.

### PollAndReap

```csharp
public static bool PollAndReap()
```

Drains filtered `SUP.DIR` requests from all active detached apps and reaps any exited, faulted, or disconnected slots.

**Returns** True when at least one request was drained or one app slot was reaped.

### SetEventPort

```csharp
public static void SetEventPort(ulong portEp)
```

Registers Supervisor's Event Port endpoint and binds all active detached app handles.

| Parameter | Description |
| --- | --- |
| `portEp` | Supervisor Event Port endpoint handle, or 0 during teardown. |

### ShutdownAll

```csharp
public static void ShutdownAll()
```

Reaps every running detached `KindApp` slot during Supervisor shutdown.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `AppMaxFrames` | `ulong` | Default hierarchical 4 KB physical frame quota per detached `KindApp` task (32 MB). |
| `AppMaxHandles` | `ulong` | Default hierarchical live capability handle quota per detached `KindApp` task. |
| `AppMaxThreads` | `ulong` | Default hierarchical live thread quota per detached `KindApp` task. |
| `DetachedAppDirRingBase` | `ulong` | Virtual base address for per-slot 4 KB filtered `SUP.DIR` rings (`16 * 4096` bytes). |
| `DetachedAppStdioBase` | `ulong` | Virtual base address for per-slot 8 KB child stdio VMOs (`16 * 8192` bytes). |
| `DetachedAppTrackedBase` | `ulong` | Virtual base address for per-slot 4 KB tracked PE section-VMO handle tables (`16 * 4096` bytes). |
| `DetachedDirPortKeyBase` | `ulong` | High-order Event Port key prefix identifying detached app `SUP.DIR` endpoints. |
| `DetachedThreadPortKeyBase` | `ulong` | High-order Event Port key prefix identifying detached app primary thread handles. |
| `_active` | `uint[]` | Per-slot active flag (0 or 1). |
| `_bootRingVmo` | `ulong[]` | Per-slot bootstrap channel ring VMO handle. |
| `_caps` | `uint[]` | Per-slot granted capability bitmask enforced on `SUP.DIR`. |
| `_dirRingVmo` | `ulong[]` | Per-slot filtered `SUP.DIR` ring VMO handle. |
| `_eventPortEp` | `ulong` | Supervisor Event Port endpoint handle used to watch detached app endpoints and thread exits in O(1). |
| `_idTmp` | `byte[]` | Reusable 64-byte package identifier staging buffer. |
| `_launchTag` | `ulong[]` | Per-slot Supervisor launch correlation tag. |
| `_pkgSlot` | `int[]` | Per-slot installed package index in &lt;see cref="PackageServiceHost"/&gt;. |
| `_scopedAppRingVmo` | `ulong[]` | Per-slot root scoped `/apps/<id>` FS ring VMO handle (0 when `storage.app` is not granted). |
| `_stdioVmo` | `ulong[]` | Per-slot child 8 KB stdio VMO handle. |
| `_supBootEp` | `ulong[]` | Per-slot bootstrap channel endpoint handle. |
| `_supDirEp` | `ulong[]` | Per-slot Supervisor-side filtered `SUP.DIR` endpoint handle. |
| `_taskCap` | `ulong[]` | Per-slot child task capability handle. |
| `_threadCap` | `ulong[]` | Per-slot child primary thread capability handle. |
| `_trackedCount` | `ulong[]` | Per-slot count of tracked PE section-VMO handles. |
| `_trackedVmo` | `ulong[]` | Per-slot tracked PE section-VMO table handle. |

### ReapSlot

```csharp
private static void ReapSlot(int slot)
```

Unbinds and releases every resource held by detached app slot &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based detached app slot index. |

### ReleaseResources

```csharp
private static void ReleaseResources(
    ulong dirRingAddr,
    ulong stdioAddr,
    ulong trackedAddr,
    ulong taskCap,
    ulong threadCap,
    ulong supBootEp,
    ulong bootRingVmo,
    ulong trackedVmo,
    ulong trackedCount,
    ulong dirRingVmo,
    ulong supDirEp,
    ulong childDirEp,
    ulong dirRingGrant,
    ulong stdioVmo,
    ulong childStdioGrant,
    ulong scopedAppEp,
    ulong scopedAppRingVmo,
    ulong scopedAppRingGrant
)
```

Unmaps and revokes every handle passed for one detached app launch or teardown.

| Parameter | Description |
| --- | --- |
| `dirRingAddr` | Mapped virtual base of the slot's 4 KB `SUP.DIR` ring. |
| `stdioAddr` | Mapped virtual base of the slot's 8 KB stdio VMO. |
| `trackedAddr` | Mapped virtual base of the slot's 4 KB tracked PE section table. |
| `taskCap` | Child task capability handle, or 0. |
| `threadCap` | Child thread capability handle, or 0. |
| `supBootEp` | Bootstrap channel endpoint handle, or 0. |
| `bootRingVmo` | Bootstrap channel ring VMO handle, or 0. |
| `trackedVmo` | Tracked PE section-VMO table handle, or 0. |
| `trackedCount` | Number of tracked PE section-VMO handles. |
| `dirRingVmo` | Filtered `SUP.DIR` ring VMO handle, or 0. |
| `supDirEp` | Supervisor filtered `SUP.DIR` endpoint handle, or 0. |
| `childDirEp` | Unsent child `SUP.DIR` endpoint handle, or 0. |
| `dirRingGrant` | Unsent child `SUP.DIR` ring grant, or 0. |
| `stdioVmo` | Child 8 KB stdio VMO handle, or 0. |
| `childStdioGrant` | Unsent child stdio grant, or 0. |
| `scopedAppEp` | Unsent scoped app FS endpoint handle, or 0. |
| `scopedAppRingVmo` | Root scoped app FS ring VMO handle, or 0. |
| `scopedAppRingGrant` | Unsent scoped app FS ring grant, or 0. |
