[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.BootSlotLifecycleState`

**Declared access** `internal`

Defines durable A/B Base OS boot-slot lifecycle states persisted in `\EFI\BOOT\BASALT.SLOT`.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Confirmed` | `BootSlotLifecycleState` | Primary `\EFI\BASALT` slot is confirmed healthy and active. |
| `TrialPending` | `BootSlotLifecycleState` | A verified update is staged in `\EFI\BASALT.NEXT` awaiting its first trial boot. |
| `TrialBooting` | `BootSlotLifecycleState` | A trial boot of `\EFI\BASALT.NEXT` is currently in progress prior to health confirmation. |
| `RolledBack` | `BootSlotLifecycleState` | A trial boot failed authentication, chainload, or health confirmation and reverted to `\EFI\BASALT`. |
| `Promoting` | `BootSlotLifecycleState` | A verified `\EFI\BASALT.NEXT` slot is being promoted atomically into `\EFI\BASALT`. |
