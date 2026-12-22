[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Capabilities.MapProt`

**Declared access** `internal`

Specifies page protection flags requested for a virtual memory mapping.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `None` | `MapProt` | No access permissions. |
| `Read` | `MapProt` | Readable user mapping. |
| `Write` | `MapProt` | Writable user mapping (mutually exclusive with [`MapProt.Execute`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-MapProt)). |
| `Execute` | `MapProt` | Executable user mapping (mutually exclusive with [`MapProt.Write`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-MapProt)). |
| `Replace` | `MapProt` | Replaces page protections in-place on an existing matching VMO mapping while enforcing W^X. |
