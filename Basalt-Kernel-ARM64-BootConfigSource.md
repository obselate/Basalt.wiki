[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.BootConfigSource`

**Declared access** `internal`

Identifies which configuration source supplied the active [`BootConfig`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-BootConfig).

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Default` | `BootConfigSource` | Built-in default configuration was used. |
| `BootCfgFile` | `BootConfigSource` | Configuration was parsed from the ESP boot configuration file. |
| `LoadOptions` | `BootConfigSource` | Configuration was parsed or overridden from UEFI LoadOptions. |
