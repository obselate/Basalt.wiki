[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Memory.FrameMagazine`

**Declared access** `internal`

Represents one 576-byte (9-cache-line) per-core zeroed 4 KB physical frame magazine avoiding global allocator contention.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Lock` | `TicketSpinLock` | Rank-5 per-core ticket spinlock protecting this magazine on fast paths and during low-memory drains or audits. |
| `Count` | `uint` | Number of pre-zeroed 4 KB physical frames currently buffered in [`FrameMagazine.Frames`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-FrameMagazine) (0..64). |
| `Reserved` | `uint` | Reserved alignment field. |
| `Hits` | `ulong` | Cumulative count of fast-path 4 KB allocations satisfied directly from this magazine. |
| `Spills` | `ulong` | Cumulative count of half-magazine overflow spills returned to the global bitmap. |
| `Drains` | `ulong` | Cumulative count of low-memory remote drains performed on this magazine. |
| `Pad0` | `ulong` | Header cache-line padding word 0. |
| `Pad1` | `ulong` | Header cache-line padding word 1. |
| `Pad2` | `ulong` | Header cache-line padding word 2. |
| `Frames` | `FrameMagazine.<Frames>e__FixedBuffer` | LIFO stack of up to 64 pre-zeroed 4 KB-aligned physical frame addresses. |
