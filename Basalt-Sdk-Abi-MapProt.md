[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk.Abi](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Abi)

# `Basalt.Sdk.Abi.MapProt`

**Declared access** `public`

Virtual memory mapping protection flags enforcing strict write-xor-execute (W^X).

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `None` | `MapProt` | Unmap an existing virtual range via Call 1. |
| `Read` | `MapProt` | Read-only non-executable user mapping. |
| `ReadWrite` | `MapProt` | Read-write non-executable user mapping. |
| `ReadExec` | `MapProt` | Read-execute non-writable user mapping. |
| `Replace` | `MapProt` | Flag instructing Call 1 to update protections in-place on an existing matching VMO mapping. |
