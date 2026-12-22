[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (x64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-x64)

# `Basalt.Kernel.Arch.X86_64.CpuApicIdStorage`

**Declared access** `internal`

Fixed storage holding up to 1,024 discovered hardware Local APIC identifiers.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Ids` | `CpuApicIdStorage.<Ids>e__FixedBuffer` | Hardware APIC IDs indexed by logical Basalt CPU ID (slot 0 is always the BSP). |
