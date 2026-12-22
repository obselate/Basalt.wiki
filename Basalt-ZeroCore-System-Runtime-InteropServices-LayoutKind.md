[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `System.Runtime.InteropServices.LayoutKind`

**Declared access** `public`

Controls the memory layout strategy of a struct or class.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Sequential` | `LayoutKind` | Fields are laid out sequentially in declaration order. |
| `Explicit` | `LayoutKind` | Each field specifies an explicit byte offset. |
| `Auto` | `LayoutKind` | The runtime selects field layout automatically. |
