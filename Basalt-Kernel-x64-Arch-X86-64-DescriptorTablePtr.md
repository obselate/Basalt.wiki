[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.X86_64.DescriptorTablePtr`

**Declared access** `internal`

Represents the 10-byte pseudo-descriptor loaded by LGDT and LIDT.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Limit` | `ushort` | Byte length of the descriptor table minus one. |
| `Base` | `ulong` | Linear base address of the descriptor table. |
