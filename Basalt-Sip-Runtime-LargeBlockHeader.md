[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sip.Runtime](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Runtime)

# `Basalt.Sip.Runtime.LargeBlockHeader`

**Declared access** `internal`

Fixed 32-byte trailer storing a dedicated large VMO handle alongside the 16-byte block header.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `VmoHandle` | `ulong` | Dedicated VMO capability handle closed on [`SipLocalHeap.Release`](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Runtime-SipLocalHeap#release). |
| `Reserved` | `ulong` | Reserved alignment word. |
| `Common` | `HeapBlockHeader` | Standard 16-byte block header immediately preceding the returned payload pointer. |
