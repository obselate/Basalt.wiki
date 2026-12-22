[Home](https://github.com/obselate/Basalt/wiki/Home) / [SDK](https://github.com/obselate/Basalt/wiki/SDK) / [Basalt.Sdk](https://github.com/obselate/Basalt/wiki/Basalt-Sdk)

# `Basalt.Sdk.BasaltNetStatus`

**Declared access** `public`

Network interface status snapshot returned by `BasaltNet.QueryStatus`.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `NicKind` | `uint` | Active NIC driver kind constant (see [`InputNetworkProtocol`](https://github.com/obselate/Basalt/wiki/Basalt-Sdk-Basalt-Sip-Common-InputNetworkProtocol) `NicKind*`). |
| `VendorDeviceId` | `uint` | Packed PCI vendor/device identifier (`(deviceId << 16) \| vendorId`). |
| `Mac48` | `ulong` | Active 48-bit Ethernet MAC address packed little-endian. |
| `LocalIpv4` | `uint` | Configured local IPv4 address packed in host big-endian order. |
| `GatewayIpv4` | `uint` | Configured gateway IPv4 address packed in host big-endian order. |
| `RxPackets` | `uint` | Cumulative received packet count. |
| `TxPackets` | `uint` | Cumulative transmitted packet count. |

### Constructor

```csharp
public BasaltNetStatus(
    uint nicKind,
    uint vendorDeviceId,
    ulong mac48,
    uint localIpv4,
    uint gatewayIpv4,
    uint rxPackets,
    uint txPackets
)
```

Initializes a new network interface status snapshot.

| Parameter | Description |
| --- | --- |
| `nicKind` | NIC driver kind constant. |
| `vendorDeviceId` | Packed PCI vendor/device ID. |
| `mac48` | 48-bit MAC address. |
| `localIpv4` | Local IPv4 address. |
| `gatewayIpv4` | Gateway IPv4 address. |
| `rxPackets` | Received packet counter. |
| `txPackets` | Transmitted packet counter. |
