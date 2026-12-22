[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Ipc.ChannelEndpoint`

**Declared access** `internal`

Represents one endpoint of a bidirectional zero-copy IPC channel including its doorbell and linear handle inbox.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Active` | `uint` | Non-zero while this endpoint is live and owned by a task capability slot. |
| `HolderTaskId` | `uint` | One-based task identifier holding the unique linear capability handle to this endpoint. |
| `HolderSlotIndex` | `uint` | Zero-based handle slot index inside [`ChannelEndpoint.HolderTaskId`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-ChannelEndpoint). |
| `RingVmoId` | `uint` | Zero-based VMO descriptor identifier bound to this channel's shared memory ring. |
| `CapacityPow2` | `uint` | Power-of-two ring slot capacity validated at ChannelCreate. |
| `SignalPending` | `uint` | Persistent auto-reset doorbell flag set by peer RingSignal, HandleTransfer, or fault delivery. |
| `TransferHead` | `uint` | Circular read index into [`ChannelEndpoint.TransferHandles`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-ChannelEndpoint). |
| `TransferTail` | `uint` | Circular write index into [`ChannelEndpoint.TransferHandles`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-ChannelEndpoint). |
| `TransferCount` | `uint` | Number of transferred capability handles currently queued for receive dequeue. |
| `RingVmoGeneration` | `uint` | Expected object generation counter of [`ChannelEndpoint.RingVmoId`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-ChannelEndpoint) captured at ChannelCreate. |
| `EndpointGeneration` | `uint` | Monotonically incremented generation counter preventing stale fault-endpoint ID aliasing across reuse. |
| `WaiterRefCount` | `uint` | Count of active blocked wait slots currently monitoring this endpoint. |
| `TransferHandles` | `ChannelEndpoint.<TransferHandles>e__FixedBuffer` | Bounded 8-slot FIFO inbox storing packed 64-bit receiver capability handles already placed in the receiver table. |
| `CloseWorklistNext` | `uint` | Intrusive next one-based endpoint identifier in an iterative close worklist, or 0 at tail. |
| `CloseWorklistQueued` | `uint` | Non-zero while this endpoint is queued on the active iterative close worklist. |
| `EndpointPad2` | `ulong` | Cache-line padding word 2 aligning each endpoint to 128 bytes. |
