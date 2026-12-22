[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.BootSlotAction`

**Declared access** `internal`

Defines the pre-execution boot-slot selection action computed from `\EFI\BOOT\BASALT.SLOT` and volatile handoff state.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `BootPrimaryFallbackPrev` | `BootSlotAction` | Authenticate and boot primary `\EFI\BASALT`, falling back to `\EFI\BASALT.PREV`. |
| `ChainloadNextAsTrial` | `BootSlotAction` | Authenticate `\EFI\BASALT.NEXT`, decrement attempts, persist `TrialBooting`, and chainload it. |
| `BootNextSlotDirectly` | `BootSlotAction` | Execute inside the already chainloaded `\EFI\BASALT.NEXT` trial or promoting kernel. |
| `RollbackFailedTrial` | `BootSlotAction` | Persist `RolledBack`, then authenticate and boot primary `\EFI\BASALT` (or `\EFI\BASALT.PREV`). |
| `ChainloadNextForPromotion` | `BootSlotAction` | Authenticate `\EFI\BASALT.NEXT`, advance sequence while keeping `Promoting`, and chainload it to finish promotion. |
