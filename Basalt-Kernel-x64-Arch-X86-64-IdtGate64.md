[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.X86_64.IdtGate64`

**Declared access** `internal`

Represents a 16-byte 64-bit Interrupt Descriptor Table gate entry.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `OffsetLow` | `ushort` | Bits 0..15 of the ISR handler linear address. |
| `Selector` | `ushort` | Target code segment selector (Ring 0). |
| `Ist` | `byte` | Interrupt Stack Table index (0 to 7). |
| `TypeAttr` | `byte` | Gate type, DPL, and present attribute byte. |
| `OffsetMid` | `ushort` | Bits 16..31 of the ISR handler linear address. |
| `OffsetHigh` | `uint` | Bits 32..63 of the ISR handler linear address. |
| `Reserved` | `uint` | Reserved zero 32-bit field. |
