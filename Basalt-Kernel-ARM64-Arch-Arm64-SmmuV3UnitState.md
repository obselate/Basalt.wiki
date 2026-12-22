[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.Arm64.SmmuV3UnitState`

**Declared access** `internal`

Holds hardware MMIO base and permanent 2-level Stream Table, CMDQ, EVENTQ, and Context Descriptor pool state for one ARM SMMUv3 unit.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Active` | `uint` | Non-zero while this SMMUv3 hardware unit is active. |
| `EventGsiv` | `uint` | GIC SPI interrupt identifier for this unit's Event Queue. |
| `Coherent` | `byte` | Non-zero when ACPI IORT COHACC indicates hardware cache-coherent page-table walks. |
| `IpsCode` | `byte` | Hardware OAS/IPS code supported by this SMMUv3 unit (clamped to 5 = 48-bit). |
| `Pad0` | `ushort` | Explicit alignment padding. |
| `CmdqProd` | `uint` | Current 32-bit producer index written to SMMU_CMDQ_PROD. |
| `MmioBasePhys` | `ulong` | 4 KB-aligned physical MMIO base address of the 128 KB SMMUv3 register aperture. |
| `StrtabL1Phys` | `ulong` | Physical address of the 4 KB L1 Stream Table (256 8-byte L1 descriptors covering 65,536 StreamIDs with SPLIT=8). |
| `CmdqPhys` | `ulong` | Physical address of the 4 KB Command Queue (256 16-byte commands, LOG2SIZE=8). |
| `EvtqPhys` | `ulong` | Physical address of the 4 KB Event Queue (128 32-byte events, LOG2SIZE=7). |
| `CdPoolPhys` | `ulong` | Physical address of the pre-allocated 4 KB Context Descriptor pool holding 64 64-byte CDs. |
| `DummyRootPhys` | `ulong` | Physical address of a permanently zeroed 4 KB default-deny translation root so unbound endpoints record F_TRANSLATION faults. |
