[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Ipc.PortBinding`

**Declared access** `internal`

Tracks one intrusive O(1) binding linking a watched kernel object to a Channel-backed Event Port.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Active` | `uint` | Non-zero while this binding slot is live. |
| `OwnerTaskId` | `uint` | One-based task identifier that created this binding. |
| `PortEndpointId` | `uint` | One-based channel endpoint identifier acting as the destination Event Port. |
| `PortEndpointGen` | `uint` | Captured endpoint generation preventing stale notifications after port reuse. |
| `WatchedKind` | `byte` | Encoded [`ObjectKind`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-ObjectKind) of the watched capability handle. |
| `EventMask` | `byte` | Subscribed [`PortEvents`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-PortEvents) bitmask for this binding. |
| `HasLastSeq` | `byte` | Non-zero when [`PortBinding.LastWriteSeq`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Ipc-PortBinding) tracks a previously emitted packet for coalescing. |
| `Pad0` | `byte` | Explicit alignment padding. |
| `WatchedObjectId` | `uint` | One-based object identifier of the watched Channel, IrqEvent, or Thread. |
| `WatchedTargetGen` | `uint` | Captured generation counter for watched IrqEvent or Thread objects, or 0 for Channel. |
| `LastWriteSeq` | `uint` | Ring write sequence index of the most recently written packet for O(1) duplicate coalescing. |
| `UserKey` | `ulong` | Caller-supplied 64-bit correlation key emitted with every notification packet. |
| `PrevOnObject` | `uint` | Previous one-based binding index on the watched object list, or 0 at head. |
| `NextOnObject` | `uint` | Next one-based binding index on the watched object list (or free list when inactive), or 0 at tail. |
| `PrevOnPort` | `uint` | Previous one-based binding index on the destination port list, or 0 at head. |
| `NextOnPort` | `uint` | Next one-based binding index on the destination port list, or 0 at tail. |
| `Pad1` | `uint` | Explicit alignment padding keeping each binding slot 64 bytes. |
| `Pad2` | `uint` | Explicit alignment padding keeping each binding slot 64 bytes. |
