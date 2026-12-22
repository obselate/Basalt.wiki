[Home](https://github.com/obselate/Basalt/wiki/Home) / [Base OS](https://github.com/obselate/Basalt/wiki/Base-OS) / [Basalt.Sip.AhciDriver](https://github.com/obselate/Basalt/wiki/Basalt-Sip-AhciDriver)

# `Basalt.Sip.AhciDriver.AhciDriverProgram`

**Declared access** `public`

Ring-3 G# PCIe AHCI 1.3.1 SATA zero-copy block-I/O service multiplexing up to 15 concurrent client sessions over IOMMU PRDT DMA.

## Public members

### Main

```csharp
public static void Main(ulong childBootEp, ulong reserved)
```

Entry point invoked by SipStart with the Supervisor bootstrap control channel handle in slot 0.

| Parameter | Description |
| --- | --- |
| `childBootEp` | Packed bootstrap channel endpoint handle connected to Supervisor. |
| `reserved` | Unused secondary entry argument. |

## Private members

| Field | Type | Description |
| --- | --- | --- |
| `ClientDmaIovaBase` | `ulong` | Non-identity 12 GB IOVA base aperture for client-registered DMA buffer VMOs. |
| `ClientRingBase` | `ulong` | Virtual base address for mapped client 4 KB SPSC block session rings. |
| `CtrlRingBase` | `ulong` | Virtual base address for the 4 KB Supervisor control session ring. |
| `MaxBufsPerClient` | `int` | Maximum registered DMA buffer VMOs per client session. |
| `MaxClients` | `int` | Maximum concurrent client sessions supported by the AHCI block service. |
| `MaxPagesPerBuffer` | `ulong` | Maximum 4 KB pages allowed per registered client DMA buffer (2 MB). |
| `WaitArrayVaddr` | `ulong` | Virtual base address for the 4 KB WaitSetWait handle-array VMO. |

### AcceptClientSession

```csharp
private static int AcceptClientSession(
    ulong ctrlEp,
    bool isAdmin,
    ulong[] clientEp,
    ulong[] clientRingVmo,
    byte[] clientIsAdmin
)
```

Receives a linearly transferred client session endpoint and ring VMO grant from Supervisor into a free client slot.

| Parameter | Description |
| --- | --- |
| `ctrlEp` | Supervisor control channel endpoint. |
| `isAdmin` | True when Supervisor authorized admin disk provisioning RPCs on this session. |
| `clientEp` | Active client endpoint table. |
| `clientRingVmo` | Active client session ring VMO grant table. |
| `clientIsAdmin` | Active per-client admin authorization flag table. |

**Returns** RpcOk on success, or a negative RPC error code.

### CloseClientSession

```csharp
private static void CloseClientSession(
    ulong devCap,
    int slot,
    ulong[] clientEp,
    ulong[] clientRingVmo,
    ulong[] bufVmo,
    ulong[] bufPages,
    ulong[] bufIova
)
```

Unbinds all IOMMU DMA buffers and closes the session endpoint and ring VMO for &lt;paramref name="slot"/&gt;.

| Parameter | Description |
| --- | --- |
| `devCap` | Leased AHCI DeviceCap handle. |
| `slot` | Zero-based client session slot. |
| `clientEp` | Active client endpoint table. |
| `clientRingVmo` | Active client ring VMO table. |
| `bufVmo` | Flat registered DMA buffer VMO table. |
| `bufPages` | Flat registered DMA buffer page count table. |
| `bufIova` | Flat registered DMA buffer IOVA table. |

### HandleClientRequest

```csharp
private static int HandleClientRequest(
    ulong devCap,
    ulong abarVirt,
    ulong portBase,
    uint portBit,
    ulong hbaIrq,
    ulong tscHz,
    ulong totalSectors,
    DiskProvisionGuard provGuard,
    ref ulong partBaseLba,
    ref ulong visibleBlocks,
    ulong serialWord,
    bool hasWriteCache,
    int sessionSlot,
    bool isAdmin,
    bool readOnlyCompat,
    ulong ep,
    uint opCode,
    ulong arg0,
    ulong arg1,
    ulong arg2,
    ulong arg3,
    ulong[] bufVmo,
    ulong[] bufPages,
    ulong[] bufIova,
    out ulong outR0,
    out ulong outR1,
    out ulong outR2,
    out ulong outR3
)
```

Dispatches one block-I/O or admin provisioning request for client session &lt;paramref name="sessionSlot"/&gt;.

| Parameter | Description |
| --- | --- |
| `devCap` | Leased AHCI DeviceCap capability handle. |
| `abarVirt` | Mapped ABAR virtual base address. |
| `portBase` | Mapped active SATA port register base address. |
| `portBit` | Single-bit port mask for HBA.IS clearing. |
| `hbaIrq` | Bound MSI or MSI-X IrqEvent handle. |
| `tscHz` | Calibrated platform TSC frequency in Hz. |
| `totalSectors` | Total physical 512-byte sectors reported by ATA IDENTIFY. |
| `provGuard` | Non-destructive GPT provisioning guard protecting pre-existing foreign partitions. |
| `partBaseLba` | Starting 512-byte sector LBA of the authorized BasaltFS extent. |
| `visibleBlocks` | Total authorized BasaltFS 512-byte sectors exposed to normal clients. |
| `serialWord` | Unswapped 8-byte ASCII serial prefix. |
| `hasWriteCache` | True when the SATA drive advertises an enabled volatile write cache. |
| `sessionSlot` | Zero-based client session slot (0..14). |
| `isAdmin` | True when Supervisor authorized admin disk provisioning RPCs for this session. |
| `readOnlyCompat` | True when profile=hwcheck read-only lockout forbids all physical disk writes. |
| `ep` | Client session channel endpoint handle. |
| `opCode` | Block-I/O operation code. |
| `arg0` | First request argument word. |
| `arg1` | Second request argument word. |
| `arg2` | Third request argument word. |
| `arg3` | Fourth request argument word. |
| `bufVmo` | Flat 120-entry table of registered client DMA VMO handles. |
| `bufPages` | Flat 120-entry table of registered DMA buffer page counts. |
| `bufIova` | Flat 120-entry table of bound non-identity IOVAs. |
| `outR0` | Receives response Res0. |
| `outR1` | Receives response Res1. |
| `outR2` | Receives response Res2. |
| `outR3` | Receives response Res3. |

**Returns** Signed RPC status code.
