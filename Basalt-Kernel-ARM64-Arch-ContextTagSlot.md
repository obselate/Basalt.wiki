[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Arch.ContextTagSlot`

**Declared access** `internal`

Caches the last task identity and page-table mutation epoch bound to one hardware PCID or ASID slot on a single CPU core.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `TaskId` | `uint` | One-based task identifier currently associated with this hardware context tag, or 0 when empty. |
| `TaskGeneration` | `uint` | Task object generation preventing stale TLB reuse across recycled task slots. |
| `Pml4Physical` | `ulong` | Physical address of the task root page table associated with this tag. |
| `MutationEpoch` | `ulong` | Observed `Pml4MutationEpoch` at the time this core last validated or flushed this tag, or 0 when invalidated. |
