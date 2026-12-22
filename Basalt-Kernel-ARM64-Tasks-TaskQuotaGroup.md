[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Tasks.TaskQuotaGroup`

**Declared access** `internal`

Stores hierarchical subtree physical-frame, handle, and thread budgets and live usage for one quota group.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `GroupId` | `uint` | One-based quota group identifier (0 when free). |
| `ParentGroupId` | `uint` | One-based enclosing parent quota group identifier, or 0 for a top-level quota root. |
| `LiveRefCount` | `uint` | Reference count of live tasks, threads, VMOs, overflow blocks, device SLPTs, and child quota groups bound to this group. |
| `MaxHandles` | `uint` | Hard subtree capability handle ceiling (0 for unlimited). |
| `UsedHandles` | `uint` | Current count of live capability handles across this group and all descendant groups. |
| `MaxThreads` | `uint` | Hard subtree live thread ceiling (0 for unlimited). |
| `UsedThreads` | `uint` | Current count of live threads across this group and all descendant groups. |
| `Pad` | `uint` | Explicit alignment padding. |
| `MaxFrames` | `ulong` | Hard subtree 4 KB physical frame ceiling covering VMOs, page tables, handle tables, XSAVE buffers, and SLPTs. |
| `UsedFrames` | `ulong` | Current count of 4 KB physical frames charged across this group and all descendant groups, including quarantined frames. |
| `QuarantinedFrames` | `ulong` | Count of permanently quarantined 4 KB frames directly owned by this group and retained in [`TaskQuotaGroup.UsedFrames`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Tasks-TaskQuotaGroup). |
| `ReservedPad` | `ulong` | Reserved alignment word. |
