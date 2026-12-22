[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `Internal.Runtime.DispatchMap`

**Declared access** `public`

8-byte header of a NativeAOT interface dispatch map immediately followed by packed 6-byte entries.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `StandardEntryCount` | `ushort` | Count of standard instance interface dispatch entries. |
| `DefaultEntryCount` | `ushort` | Count of default interface method entries. |
| `StandardStaticEntryCount` | `ushort` | Count of standard static interface dispatch entries. |
| `DefaultStaticEntryCount` | `ushort` | Count of default static interface method entries. |
