[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.Driver.PciClassMatchMode`

**Declared access** `public`

Specifies PCI Class/SubClass/ProgIf matching granularity passed to `DirOpAcquirePciDevice`.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Exact24Bit` | `PciClassMatchMode` | Match the full 24-bit Class/SubClass/ProgIf value. |
| `ClassSubclass16Bit` | `PciClassMatchMode` | Match the upper 16-bit Class/SubClass value. |
| `BaseClass8Bit` | `PciClassMatchMode` | Match only the 8-bit PCI base class code. |
