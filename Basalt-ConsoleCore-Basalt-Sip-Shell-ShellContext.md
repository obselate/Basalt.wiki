[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.ConsoleCore](https://github.com/obselate/Basalt/wiki/Basalt-ConsoleCore)

# `Basalt.Sip.Shell.ShellContext`

**Declared access** `public`

Mutable execution context holding active SUP.DIR and FS.ROOT channels, scratch window, and monotonic request sequence for shell stages.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `DirEp` | `ulong` | Supervisor capability directory channel endpoint handle. |
| `DirRingVaddr` | `ulong` | Mapped virtual base address of the Supervisor directory ring. |
| `FilesVerified` | `ulong` | Count of verified file payload hash checks performed by VmoVerifyRoStage. |
| `FsEp` | `ulong` | Connected FS.ROOT client channel endpoint handle. |
| `FsRingVaddr` | `ulong` | Mapped virtual base address of the FS.ROOT session ring. |
| `MaxBatchItems` | `int` | Maximum structured items carried in one pipeline batch. |
| `NextReqId` | `ulong` | Running monotonic RPC request correlation counter. |
| `RoWriteDenialsVerified` | `ulong` | Count of verified read-only VMO write-denial checks performed by VmoVerifyRoStage. |
| `ScratchVaddr` | `ulong` | Virtual base address of the temporary scratch mapping window. |

### Constructor

```csharp
public ShellContext(
    ulong dirEp,
    ulong dirRingVaddr,
    ulong fsEp,
    ulong fsRingVaddr,
    ulong scratchVaddr
)
```

Initializes a new shell execution context.

| Parameter | Description |
| --- | --- |
| `dirEp` | Supervisor directory channel endpoint handle. |
| `dirRingVaddr` | Mapped 4 KB directory ring virtual address. |
| `fsEp` | FS.ROOT client session channel endpoint handle. |
| `fsRingVaddr` | Mapped 4 KB FS.ROOT ring virtual address. |
| `scratchVaddr` | Temporary scratch virtual address for mapping VMOs. |

### AllocReqId

```csharp
public ulong AllocReqId()
```

Allocates and returns the next monotonic RPC correlation identifier.

**Returns** Non-zero 64-bit correlation identifier.
