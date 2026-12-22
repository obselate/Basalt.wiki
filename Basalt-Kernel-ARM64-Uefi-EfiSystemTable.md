[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.EfiSystemTable`

**Declared access** `internal`

Minimal projection of the UEFI 2.x EFI_SYSTEM_TABLE structure.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Signature` | `ulong` | UEFI table header signature ("IBI SYST"). |
| `Revision` | `uint` | UEFI specification revision encoded as (Major &lt;&lt; 16) \| Minor. |
| `ConsoleOutHandle` | `void*` | Firmware handle associated with the active console output device. |
| `RuntimeServices` | `EfiRuntimeServices*` | Pointer to the UEFI Runtime Services dispatch table. |
| `BootServices` | `EfiBootServices*` | Pointer to the UEFI Boot Services dispatch table. |
| `NumberOfTableEntries` | `nuint` | Number of entries in [`EfiSystemTable.ConfigurationTable`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Uefi-EfiSystemTable). |
| `ConfigurationTable` | `EfiConfigurationTable*` | Pointer to the array of firmware configuration tables. |
