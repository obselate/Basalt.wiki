[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.BasaltServiceHost`

**Declared access** `public`

Complete Ring-3 service host runtime powered by a Ring-0 O(1) [`EventPort`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-EventPort) with dynamically growable client and wait-handle tables.

## Public members

| Property | Type | Accessors | Description |
| --- | --- | --- | --- |
| `GrantedCapabilities` | `PackageCapability` | `get` | Gets the granted package capability bitmask stamped by Supervisor. |
| `TscHz` | `ulong` | `get` | Gets the calibrated platform hardware cycle frequency in Hertz. |
| `BootUtcSeconds` | `ulong` | `get, private set` | Gets the initial Unix UTC epoch seconds stamped by Supervisor at service bootstrap, or 0 if unavailable. |
| `UtcSourceFlags` | `uint` | `get, private set` | Gets the UTC clock source bitmask stamped by Supervisor at service bootstrap. |
| `Directory` | `ServiceSession` | `get` | Gets the connected capability-pinned `SUP.DIR` directory session. |
| `AppFs` | `BasaltFs` | `get` | Gets the optional scoped `/apps/<id>` filesystem client when `storage.app` is granted, or null. |
| `PollIntervalMs` | `ulong` | `get, set` | Gets or sets the optional periodic wake interval in milliseconds (`0` = pure tickless wait with no periodic timer). |

[GetClientCallerCapabilities](#getclientcallercapabilities) / [IsClientPrivileged](#isclientprivileged) / [Bootstrap](#bootstrap) / [TryBootstrap](#trybootstrap) / [SignalReady](#signalready) / [SignalFailure](#signalfailure) / [AddWaitHandle](#addwaithandle) / [RemoveWaitHandle](#removewaithandle) / [RequestStop](#requeststop) / [TrySendReply](#trysendreply) / [Run](#run) / [Dispose](#dispose)

### GetClientCallerCapabilities

```csharp
public PackageCapability GetClientCallerCapabilities(int clientSlot)
```

Returns the Supervisor-stamped package capability mask for active client `clientSlot`.

| Parameter | Description |
| --- | --- |
| `clientSlot` | Zero-based client session slot index. |

**Returns** Granted caller package capability flags (excluding bit 31 privileged flag).

### IsClientPrivileged

```csharp
public bool IsClientPrivileged(int clientSlot)
```

Reports whether active client `clientSlot` holds the Supervisor privileged-caller flag.

| Parameter | Description |
| --- | --- |
| `clientSlot` | Zero-based client session slot index. |

**Returns** True when bit 31 ([`SipServiceProtocol.CallerCapPrivileged`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-SipServiceProtocol)) was stamped.

### Bootstrap

```csharp
public static BasaltServiceHost Bootstrap(ulong ctrlEp, int maxClients)
```

Performs the standard Supervisor `KindService`/`KindDriver` bootstrap handshake and returns the host, or null on failure.

| Parameter | Description |
| --- | --- |
| `ctrlEp` | Bootstrap control endpoint handle passed to `SipMain`. |
| `maxClients` | Optional client limit (`0` = unlimited dynamically growable). |

**Returns** Initialized [`BasaltServiceHost`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost), or null if bootstrap failed.

### TryBootstrap

```csharp
public static bool TryBootstrap(
    ulong ctrlEp,
    out BasaltServiceHost host,
    int maxClients
)
```

Performs the standard Supervisor `KindService`/`KindDriver` bootstrap handshake on `ctrlEp`.

| Parameter | Description |
| --- | --- |
| `ctrlEp` | Bootstrap control endpoint handle passed to `SipMain`. |
| `host` | Receives the initialized [`BasaltServiceHost`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost) on success, or null. |
| `maxClients` | Optional client limit (`0` = unlimited dynamically growable). |

**Returns** True when the bootstrap handshake succeeded.

### SignalReady

```csharp
public void SignalReady()
```

Initializes the Supervisor control ring and signals readiness (`CtrlRing + 0x20 = 1`) to Supervisor.

### SignalFailure

```csharp
public void SignalFailure(ulong errorCode)
```

Reports a fatal startup or runtime error code (`CtrlRing + 0x20`) to Supervisor and wakes it.

| Parameter | Description |
| --- | --- |
| `errorCode` | Non-zero diagnostic failure code (defaults to `0xDEAD0001` when 0). |

### AddWaitHandle

```csharp
public bool AddWaitHandle(ulong handle)
```

Registers an additional kernel waitable handle on the host's O(1) [`EventPort`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-EventPort).

| Parameter | Description |
| --- | --- |
| `handle` | Kernel waitable capability handle (Channel, IrqEvent, or Thread). |

**Returns** True when registered cleanly.

### RemoveWaitHandle

```csharp
public void RemoveWaitHandle(ulong handle)
```

Removes a previously registered wait handle from the host's [`EventPort`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-EventPort).

| Parameter | Description |
| --- | --- |
| `handle` | Kernel waitable capability handle to remove. |

### RequestStop

```csharp
public void RequestStop()
```

Requests the service loop inside [`BasaltServiceHost.Run`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost#run) to exit cleanly after the current iteration.

### TrySendReply

```csharp
public bool TrySendReply(int clientSlot, ulong requestId, RpcReply reply)
```

Sends a deferred RPC reply to active client `clientSlot` for correlation ID `requestId`.

| Parameter | Description |
| --- | --- |
| `clientSlot` | Zero-based client session slot index. |
| `requestId` | Original request correlation ID from [`ServiceRequest.RequestId`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-ServiceRequest). |
| `reply` | Completed four-word RPC reply. |

**Returns** True when the client slot is still open and the response was written and signaled.

### Run

```csharp
public void Run(IServiceRequestHandler handler)
```

Runs the O(1) Event Port service loop until shutdown is requested or the Supervisor control channel closes.

| Parameter | Description |
| --- | --- |
| `handler` | Application or driver request handler implementation. |

### Dispose

```csharp
public void Dispose()
```

Closes all client sessions, owned services, Event Port, and bootstrap rings deterministically.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `InitialClientCapacity` | `int` | Initial client table capacity when bootstrapping with unlimited scaling. |
| `InitialExtraCapacity` | `int` | Initial extra wait-handle array capacity. |
| `MaxRequestsPerTurn` | `int` | Maximum RPC requests drained per client session per turn to avoid starvation. |
| `KeyCtrl` | `ulong` | High-order correlation key identifying the Supervisor control endpoint. |
| `KeyClientBase` | `ulong` | High-order correlation key prefix identifying client endpoint slots. |
| `KeyExtraBase` | `ulong` | High-order correlation key prefix identifying extra wait handles. |
| `KeyCategoryMask` | `ulong` | Bitmask extracting the correlation key category prefix. |
| `_ctrlEp` | `ulong` | Bootstrap Supervisor control channel endpoint handle. |
| `_ctrlRingVmo` | `ulong` | Owned 4 KB Supervisor control ring VMO handle. |
| `_ctrlRingAddr` | `ulong` | Mapped virtual base of the 4 KB Supervisor control ring. |
| `_dirRingVmo` | `ulong` | Owned 4 KB `SUP.DIR` ring VMO handle. |
| `_dirRingAddr` | `ulong` | Mapped virtual base of the 4 KB `SUP.DIR` ring. |
| `_appFsRingVmo` | `ulong` | Owned 4 KB scoped `/apps/<id>` ring VMO handle, or 0. |
| `_appFsRingAddr` | `ulong` | Mapped virtual base of the 4 KB scoped `/apps/<id>` ring, or 0. |
| `_directory` | `ServiceSession` | Connected `SUP.DIR` service session. |
| `_appFs` | `BasaltFs` | Optional scoped `/apps/<id>` filesystem client. |
| `_eventPort` | `EventPort` | Ring-0 O(1) Event Port multiplexing control, client, and extra handles. |
| `_clientLimit` | `int` | Optional caller-specified maximum client cap (0 = unlimited growable). |
| `_clientEps` | `ulong[]` | Active client channel endpoints. |
| `_clientRingVmos` | `ulong[]` | Active client 4 KB ring VMO handles. |
| `_clientRingAddrs` | `ulong[]` | Mapped virtual base addresses for active client 4 KB session rings. |
| `_clientCallerCaps` | `ulong[]` | Raw Supervisor-stamped caller capability word per client slot. |
| `_clientGens` | `uint[]` | Non-zero 24-bit generation tags paired with [`BasaltServiceHost._clientEps`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost) to prevent stale Event Port key aliasing. |
| `_nextClientGen` | `uint` | Monotonic generator for 24-bit client slot Event Port generations. |
| `_extraHandles` | `ulong[]` | Registered extra wait handles (IRQ events, external bridge endpoints, threads). |
| `_extraIds` | `uint[]` | Monotonic correlation IDs paired with [`BasaltServiceHost._extraHandles`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost) to eliminate swap aliasing. |
| `_extraHandleCount` | `int` | Active count of registered extra wait handles. |
| `_nextExtraId` | `uint` | Monotonic generator for extra wait-handle Event Port correlation IDs. |
| `_readySignaled` | `bool` | True once [`BasaltServiceHost.SignalReady`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost#signalready) has notified Supervisor. |
| `_running` | `bool` | True while [`BasaltServiceHost.Run`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost#run) should continue serving requests. |

[Constructor](#constructor) / [WaitEventPortBatch](#waiteventportbatch) / [DrainSupervisorControl](#drainsupervisorcontrol) / [AcceptClient](#acceptclient) / [FindOrGrowClientSlot](#findorgrowclientslot) / [DrainClient](#drainclient) / [RemoveExtraById](#removeextrabyid) / [CloseClientSlot](#closeclientslot) / [CleanupPartialBootstrap](#cleanuppartialbootstrap)

### Constructor

```csharp
private BasaltServiceHost(
    ulong ctrlEp,
    ulong ctrlRingVmo,
    ulong ctrlRingAddr,
    ulong dirRingVmo,
    ulong dirRingAddr,
    ServiceSession directory,
    ulong appFsRingVmo,
    ulong appFsRingAddr,
    BasaltFs appFs,
    EventPort eventPort,
    PackageCapability grantedCaps,
    ulong tscHz,
    int clientLimit
)
```

Initializes a bootstrapped service host instance.

| Parameter | Description |
| --- | --- |
| `ctrlEp` | Supervisor control endpoint. |
| `ctrlRingVmo` | Control ring VMO handle. |
| `ctrlRingAddr` | Mapped control ring virtual address. |
| `dirRingVmo` | Directory ring VMO handle. |
| `dirRingAddr` | Mapped directory ring virtual address. |
| `directory` | Attached `SUP.DIR` session. |
| `appFsRingVmo` | Optional scoped FS ring VMO handle. |
| `appFsRingAddr` | Optional scoped FS ring virtual address. |
| `appFs` | Optional scoped `/apps/<id>` filesystem client. |
| `eventPort` | Owned [`EventPort`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-EventPort). |
| `grantedCaps` | Granted package capabilities. |
| `tscHz` | Calibrated TSC frequency in Hertz. |
| `clientLimit` | Optional explicit client limit (0 = unlimited growable). |

### WaitEventPortBatch

```csharp
private BasaltStatus WaitEventPortBatch(
    ulong timeoutTicks,
    EventPortPacket[] packetStorage,
    out int pktCount,
    out bool overflowed
)
```

Waits on [`BasaltServiceHost._eventPort`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost) using a ZeroCore-compatible pinned pointer span over `packetStorage`.

| Parameter | Description |
| --- | --- |
| `timeoutTicks` | Relative TSC timeout or [`BasaltAbi.NoDeadline`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltAbi). |
| `packetStorage` | Reusable destination packet array. |
| `pktCount` | Receives the number of drained packets. |
| `overflowed` | Receives true when Ring 0 flagged a port ring overflow. |

**Returns** Signed [`BasaltStatus`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi-BasaltStatus) code.

### DrainSupervisorControl

```csharp
private bool DrainSupervisorControl(IServiceLifecycleHandler lifecycle)
```

Drains all pending Supervisor control requests (`CtrlOpAcceptClient`, `CtrlOpShutdown`).

| Parameter | Description |
| --- | --- |
| `lifecycle` | Optional lifecycle callback handler invoked before replying to shutdown. |

**Returns** True when at least one control request was processed.

### AcceptClient

```csharp
private int AcceptClient(ulong callerCapWord)
```

Accepts one brokered client endpoint and 4 KB session ring from Supervisor, growing client arrays as needed.

| Parameter | Description |
| --- | --- |
| `callerCapWord` | Raw caller capability bitmask stamped by Supervisor in `arg0`. |

**Returns** Signed RPC status code.

### FindOrGrowClientSlot

```csharp
private int FindOrGrowClientSlot()
```

Finds a free client slot or grows the client tracking arrays when permitted by [`BasaltServiceHost._clientLimit`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost).

**Returns** Zero-based free slot index, or -1 if the explicit limit was reached.

### DrainClient

```csharp
private bool DrainClient(
    int slot,
    IServiceRequestHandler handler,
    out bool hitCap
)
```

Drains up to [`BasaltServiceHost.MaxRequestsPerTurn`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost) queued requests on client slot `slot`.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based client slot index. |
| `handler` | Active request handler. |
| `hitCap` | Receives true when draining stopped at [`BasaltServiceHost.MaxRequestsPerTurn`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost). |

**Returns** True when at least one request was processed.

### RemoveExtraById

```csharp
private ulong RemoveExtraById(uint extraId)
```

Removes an extra wait handle matching `extraId` and unbinds it from the Event Port.

| Parameter | Description |
| --- | --- |
| `extraId` | Correlation ID registered by [`BasaltServiceHost.AddWaitHandle`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-BasaltServiceHost#addwaithandle). |

**Returns** Removed handle value, or 0 if not found.

### CloseClientSlot

```csharp
private void CloseClientSlot(int slot, IServiceRequestHandler handler)
```

Closes one client session slot, unbinds it from the Event Port, and notifies `handler`.

| Parameter | Description |
| --- | --- |
| `slot` | Zero-based client slot index. |
| `handler` | Optional handler notified of disconnection. |

### CleanupPartialBootstrap

```csharp
private static void CleanupPartialBootstrap(
    ulong ctrlRingVmo,
    ulong dirEp,
    ulong dirRingVmo,
    ulong ctrlVa,
    ulong dirVa,
    ulong mappedCtrl,
    ulong mappedDir,
    ulong appFsEp,
    ulong appFsRingVmo,
    ulong appFsVa,
    ulong mappedAppFs,
    EventPort eventPort
)
```

Releases any handles, mappings, and VA reservations acquired before a bootstrap failure.

| Parameter | Description |
| --- | --- |
| `ctrlRingVmo` | Control ring VMO handle or 0. |
| `dirEp` | Directory endpoint handle or 0. |
| `dirRingVmo` | Directory ring VMO handle or 0. |
| `ctrlVa` | Allocated control VA or 0. |
| `dirVa` | Allocated directory VA or 0. |
| `mappedCtrl` | Mapped control address or 0. |
| `mappedDir` | Mapped directory address or 0. |
| `appFsEp` | Scoped app FS endpoint handle or 0. |
| `appFsRingVmo` | Scoped app FS ring VMO handle or 0. |
| `appFsVa` | Allocated app FS VA or 0. |
| `mappedAppFs` | Mapped app FS address or 0. |
| `eventPort` | Created [`EventPort`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-EventPort) or null. |
