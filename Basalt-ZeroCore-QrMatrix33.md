[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.ZeroCore](https://github.com/obselate/Basalt/wiki/Basalt-ZeroCore)

# `Basalt.ZeroCore.QrMatrix33`

**Declared access** `public`

Fixed 33x33 bit-packed QR Code Version 4 module matrix (137 bytes).

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Dimension` | `int` | Width and height of a Version 4 QR Code matrix in modules (33). |
| `Bits` | `QrMatrix33.<Bits>e__FixedBuffer` | Bit-packed row-major module bitmap (1089 bits stored in 137 bytes, bit 1 = dark module). |
