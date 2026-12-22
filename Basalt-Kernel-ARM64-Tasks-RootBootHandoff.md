[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Tasks.RootBootHandoff`

**Declared access** `internal`

Constructs the Basalt Boot Info v1 handoff VMO, launches the root Ring-3 PE32+ task, and runs the persistent BSP service loop.

## Internal members

| Field | Type | Description |
| --- | --- | --- |
| `BootInfoVirtAddr` | `ulong` | Fixed Ring-3 virtual base address where the read-only BasaltBootInfo VMO is mapped into the root task. |
| `MinBootInfoVmoBytes` | `ulong` | Minimum byte length of the read-only BasaltBootInfo VMO (four 4 KB pages for V1 client compatibility). |
| `ImageTagSupervisor` | `ulong` | 8-byte ASCII image tag for SUPERVISOR.EXE. |
| `MaxBootImageEntries` | `uint` | Maximum number of staged boot image descriptors supported in a dynamic BasaltBootInfo VMO. |

### LaunchRootTask

```csharp
internal static bool LaunchRootTask(in BootConfig config)
```

Launches the Ring-3 PE32+ root task selected by `config`, stages BasaltBootInfo v1, and reclaims UEFI staging frames.

| Parameter | Description |
| --- | --- |
| `config` | Parsed boot configuration specifying root image tag, profile, seed, and auto-halt flag. |

**Returns** True when the root task was loaded and scheduled onto the SMP runqueues.

### HasPendingSystemCommand

```csharp
internal static bool HasPendingSystemCommand()
```

Reports whether the persistent root task has posted a pending Ring-0 system command awaiting BSP processing.

**Returns** True when a non-zero system command opcode is queued for the BSP.

### NotifyBspIfSystemCommandPending

```csharp
internal static void NotifyBspIfSystemCommandPending(TaskControlBlock* caller)
```

Wakes the BSP when the persistent root task has queued a Ring-0 system audit, reboot, halt, or serial log command.

| Parameter | Description |
| --- | --- |
| `caller` | Task entering a blocking WaitSetWait call. |

### RunPersistentServiceLoop

```csharp
internal static void RunPersistentServiceLoop()
```

Executes the permanent tickless BSP scheduler loop while servicing root system commands and verifying root residency.

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `MaxSerialLogBytes` | `ulong` | Maximum ASCII byte count accepted per root serial console log request. |
| `_persistentSupTask` | `TaskControlBlock*` | Resident root Ring-3 task control block. |
| `_persistentSupThread` | `ThreadControlBlock*` | Resident root Ring-3 primary thread control block. |
| `_persistentResultPtr` | `ulong*` | Higher-half pointer to the root task control VMO page used for system commands. |
| `_persistentHostServiceEp` | `ulong` | Host-side service channel endpoint paired with the root task service endpoint. |

### ProcessPendingSystemCommand

```csharp
private static void ProcessPendingSystemCommand()
```

Processes an authenticated system audit, reboot, halt, or serial log request posted by the root task into its control VMO.

### WriteAuditSnapshot

```csharp
private static void WriteAuditSnapshot(ulong* resultPtr, in AuditReport rep)
```

Writes a structured Ring-0 double-entry audit and hardware counter snapshot into control VMO slots 49 through 67.

| Parameter | Description |
| --- | --- |
| `resultPtr` | Higher-half pointer to the root task control VMO page. |
| `rep` | Completed kernel audit report. |

### StageImageVmoEntry

```csharp
private static bool StageImageVmoEntry(
    TaskControlBlock* rootTask,
    ulong bootInfoRootVmo,
    uint imageTableOffset,
    ref uint imgCount,
    ulong nameTag,
    byte* bytes,
    nuint byteLen
)
```

Creates a read-only image VMO copy inside `rootTask` and appends a [`BasaltBootImageEntry`](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64-Capabilities-BasaltBootImageEntry).

| Parameter | Description |
| --- | --- |
| `rootTask` | Root task receiving the read-only image handle. |
| `bootInfoRootVmo` | Writable root boot info VMO handle in `rootTask`. |
| `imageTableOffset` | Byte offset of the image entry table inside `bootInfoRootVmo`. |
| `imgCount` | Running image entry count incremented on success. |
| `nameTag` | 8-byte ASCII image tag. |
| `bytes` | Source binary bytes staged from UEFI. |
| `byteLen` | Exact byte length of `bytes`. |

**Returns** True when the image VMO and directory entry were populated.

### GetFirstVmoPageVirt

```csharp
private static ulong* GetFirstVmoPageVirt(TaskControlBlock* task, ulong vmoHandle)
```

Resolves the higher-half pointer to the first backing frame of `vmoHandle` inside `task`.

| Parameter | Description |
| --- | --- |
| `task` | Task owning the VMO handle. |
| `vmoHandle` | Packed 64-bit VMO handle. |

**Returns** Higher-half pointer to page 0, or null on failure.
