[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.X86_64.GdtStorage`

**Declared access** `internal`

Storage for one per-CPU 7-slot Global Descriptor Table (null, 4 code/data, 16-byte TSS).

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Entries` | `GdtStorage.<Entries>e__FixedBuffer` | Raw 64-bit GDT descriptor slots. |
