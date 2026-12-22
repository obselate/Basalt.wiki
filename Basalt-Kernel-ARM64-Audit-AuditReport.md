[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Audit.AuditReport`

**Declared access** `internal`

Summarizes the results of a full double-entry RAM, page-table, W^X, 1-to-1 frame uniqueness, and handle integrity audit.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `Passed` | `bool` | True only when every conservation, uniqueness, W^X, supervisor boundary, and handle integrity invariant passed. |
| `TotalFrames` | `ulong` | Total usable 4 KB frames registered in [`PhysicalAllocator`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator). |
| `FreeReported` | `ulong` | Free frame count reported by [`PhysicalAllocator.FreeFrameCount`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Memory-PhysicalAllocator). |
| `FreeBitmapPopcount` | `ulong` | Exact free frame count recomputed by popcounting the 512 KB bitmap. |
| `KernelTableFrames` | `ulong` | 4 KB frames allocated to the root kernel page-table hierarchy. |
| `CpuFrames` | `ulong` | 4 KB frames allocated to boot and per-CPU kernel stacks. |
| `TaskFrames` | `ulong` | 4 KB frames owned by active tasks (user page tables, trampoline, and optional raw payload frame). |
| `ThreadFrames` | `ulong` | 4 KB frames owned by active threads (4 KB XSAVE state buffers). |
| `VmoFrames` | `ulong` | 4 KB frames owned by active VMOs (frame lists plus backing data and thread stack pages). |
| `IommuFrames` | `ulong` | 4 KB frames owned by IOMMU hardware tables (Root, Context, IRTA, QI) and active device SLPT hierarchies. |
| `RwxViolations` | `ulong` | Count of writable-and-executable leaf mappings detected across kernel and task PML4 trees. |
| `SupervisorBoundaryViolations` | `ulong` | Count of supervisor-region user-bit, kernel lower-half, or null-guard violations. |
| `HandleIntegrityViolations` | `ulong` | Count of broken handle, VMO mapping, PTE leaf, layout, or physical frame uniqueness violations. |
| `FrameAccountingDelta` | `ulong` | Absolute discrepancy between [`AuditReport.TotalFrames`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Audit-AuditReport) and the sum of all accounted frame categories. |
