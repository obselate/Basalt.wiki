[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sip.Runtime](https://github.com/obselate/Basalt/wiki/Basalt-Sip-Runtime)

# `Basalt.Sip.Runtime.HeapBlockHeader`

**Declared access** `internal`

16-byte metadata header stored immediately before every Ring-3 per-SIP heap allocation.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Magic` | `uint` | Magic sentinel identifying live (0x53495048) vs freed (0x46524545) heap blocks. |
| `SizeClass` | `uint` | Segregated size class index (0..11), or 0xFF for dedicated large VMOs. |
| `BlockSize` | `ulong` | Total allocation size in bytes including this 16-byte header. |
