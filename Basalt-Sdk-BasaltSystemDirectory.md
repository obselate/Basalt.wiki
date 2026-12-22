[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.BasaltSystemDirectory`

**Declared access** `public`

Capability-gated `SUP.DIR` client helpers for shell package enumeration, app launch, service telemetry, power control, and UTC clock queries.

## Public members

[ListPackages](#listpackages) / [ListServices](#listservices) / [QueryUtcClock](#queryutcclock) / [RunApp](#runapp) / [LaunchApp](#launchapp) / [RequestPower](#requestpower)

### ListPackages

```csharp
public static int ListPackages(
    ServiceSession directory,
    BasaltPackageSummary[] destination,
    out int count
)
```

Enumerates installed `.bpkg` packages via `DirOpPkgList` (requires `sys.shell`).

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` session. |
| `destination` | Caller-allocated array receiving decoded package records. |
| `count` | Receives the number of decoded records written. |

**Returns** Signed RPC status code (0 on success).

### ListServices

```csharp
public static int ListServices(
    ServiceSession directory,
    BasaltServiceEntry[] destination,
    out int count
)
```

Enumerates registered Supervisor services via `DirOpListServices` (requires `sys.shell`).

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` session. |
| `destination` | Caller-allocated array receiving decoded service entries. |
| `count` | Receives the number of decoded entries written. |

**Returns** Signed RPC status code (0 on success).

### QueryUtcClock

```csharp
public static int QueryUtcClock(
    ServiceSession directory,
    out ulong unixSeconds,
    out ulong bootUtcSeconds,
    out uint clockSourceFlags
)
```

Queries Supervisor's read-only monotonic UTC wall clock anchor via `DirOpSystemControl`.

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` session. |
| `unixSeconds` | Receives current Unix UTC epoch seconds. |
| `bootUtcSeconds` | Receives initial boot Unix UTC seconds. |
| `clockSourceFlags` | Receives active `UtcWallClock.Source*` flags. |

**Returns** Signed RPC status code (0 on success).

### RunApp

```csharp
public static int RunApp(
    ServiceSession directory,
    string packageId,
    out int exitCode,
    out ulong faultKind,
    out int stdoutLen
)
```

Launches an installed foreground native `KindApp` package via `DirOpPkgRunApp` (requires `sys.shell`).

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` session. |
| `packageId` | Normalized lowercase ASCII package identifier. |
| `exitCode` | Receives the signed 32-bit application exit code. |
| `faultKind` | Receives kernel fault code or 0 on normal exit. |
| `stdoutLen` | Receives captured stdout byte count. |

**Returns** Signed RPC status code (0 on success, or `RpcErrBusy` if another app launch is active).

### LaunchApp

```csharp
public static int LaunchApp(
    ServiceSession directory,
    string packageId,
    out ulong launchTag
)
```

Launches an installed `KindApp` package detached and concurrently via `DirOpPkgRunApp` with `DirFlagRunAppDetached` (requires `sys.shell`).

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` session. |
| `packageId` | Normalized lowercase ASCII package identifier. |
| `launchTag` | Receives Supervisor's launch correlation tag for the spawned task. |

**Returns** Signed RPC status code (0 on success).

### RequestPower

```csharp
public static int RequestPower(ServiceSession directory, bool reboot)
```

Requests system reboot or halt via `DirOpSystemControl` (requires `sys.shell`).

| Parameter | Description |
| --- | --- |
| `directory` | Connected `SUP.DIR` session. |
| `reboot` | True to reboot, false to halt. |

**Returns** Signed RPC status code when denied or failed.
