[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.EfiGuid`

**Declared access** `internal`

Represents a 128-bit UEFI protocol or configuration table GUID.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Data1` | `uint` | First 32-bit GUID component. |
| `Data2` | `ushort` | Second 16-bit GUID component. |
| `Data3` | `ushort` | Third 16-bit GUID component. |
| `D0` | `byte` | Byte 0 of the 8-byte GUID node sequence. |
| `D1` | `byte` | Byte 1 of the 8-byte GUID node sequence. |
| `D2` | `byte` | Byte 2 of the 8-byte GUID node sequence. |
| `D3` | `byte` | Byte 3 of the 8-byte GUID node sequence. |
| `D4` | `byte` | Byte 4 of the 8-byte GUID node sequence. |
| `D5` | `byte` | Byte 5 of the 8-byte GUID node sequence. |
| `D6` | `byte` | Byte 6 of the 8-byte GUID node sequence. |
| `D7` | `byte` | Byte 7 of the 8-byte GUID node sequence. |

### EqualsGuid

```csharp
internal bool EqualsGuid(in EfiGuid other)
```

Compares this GUID with another GUID for exact byte equality.

| Parameter | Description |
| --- | --- |
| `other` | The GUID to compare against. |

**Returns** True when all 16 bytes match.
