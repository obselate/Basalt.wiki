[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Capabilities.CapabilitySlot`

**Declared access** `internal`

Stores the authoritative kernel-side capability binding inside a task handle table.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Generation` | `uint` | Monotonically incremented slot generation preventing stale handle reuse. |
| `ObjectId` | `uint` | Kernel object table identifier referenced by this slot. |
| `Kind` | `ObjectKind` | Kernel object type bound to this slot. |
| `Rights` | `RightsMask` | Effective permission bitmask authorized for this handle. |
| `IsDerivedGrant` | `byte` | Non-zero when this slot holds an attenuated handle created by VmoGrant. |
| `InFlightInbox` | `byte` | Non-zero while this handle sits unread inside a channel transfer inbox and cannot be resolved directly by Ring 3. |
| `TargetGeneration` | `uint` | Expected object generation counter matching the referenced task or thread at insertion time. |
