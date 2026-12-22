[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.RawArrayData`

**Declared access** `internal`

Internal layout overlay exposing the 32-bit length header of a NativeAOT single-dimensional array.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Length` | `uint` | Number of elements stored in the array. |
| `Padding` | `uint` | Alignment padding preceding the first array element on x64. |
| `Data` | `byte` | First byte of the contiguous array element storage. |

## Private members

### Constructor

```csharp
private RawArrayData()
```

Prevents direct instantiation of the layout overlay.
