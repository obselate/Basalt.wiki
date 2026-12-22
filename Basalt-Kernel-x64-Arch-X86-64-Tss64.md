[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.X86_64.Tss64`

**Declared access** `internal`

Represents the architectural 64-bit Task State Segment containing RSP0 and IST stack pointers.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Reserved0` | `uint` | Reserved field at offset 0. |
| `Rsp0` | `ulong` | Ring-0 stack pointer loaded on privilege transitions from Ring 3. |
| `Rsp1` | `ulong` | Ring-1 stack pointer (unused). |
| `Rsp2` | `ulong` | Ring-2 stack pointer (unused). |
| `Reserved1` | `ulong` | Reserved field at offset 28. |
| `Ist1` | `ulong` | Interrupt Stack Table 1 pointer dedicated to #DF (vector 8). |
| `Ist2` | `ulong` | Interrupt Stack Table 2 pointer dedicated to NMI (vector 2). |
| `Ist3` | `ulong` | Interrupt Stack Table 3 pointer (unused). |
| `Ist4` | `ulong` | Interrupt Stack Table 4 pointer (unused). |
| `Ist5` | `ulong` | Interrupt Stack Table 5 pointer (unused). |
| `Ist6` | `ulong` | Interrupt Stack Table 6 pointer (unused). |
| `Ist7` | `ulong` | Interrupt Stack Table 7 pointer (unused). |
| `Reserved2` | `ulong` | Reserved field at offset 92. |
| `Reserved3` | `ushort` | Reserved field at offset 100. |
| `IoMapBase` | `ushort` | Byte offset from TSS base to the I/O permission bitmap. |
