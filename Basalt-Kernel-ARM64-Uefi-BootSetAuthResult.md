[Home](https://github.com/obselate/Basalt/wiki/Home) / [Kernel](https://github.com/obselate/Basalt/wiki/Kernel) / [Basalt.Kernel (ARM64)](https://github.com/obselate/Basalt/wiki/Basalt-Kernel-ARM64)

# `Basalt.Kernel.Uefi.BootSetAuthResult`

**Declared access** `internal`

Enumerates outcomes from pre-execution Base OS boot-set manifest authentication.

## Public members

| Field | Type | Description |
| --- | --- | --- |
| `Ok` | `BootSetAuthResult` | Manifest signature, policy, kernel, architecture, and all seven Base SIPs authenticated cleanly. |
| `MissingBootCfg` | `BootSetAuthResult` | BOOT.CFG was missing or empty. |
| `InvalidManifest` | `BootSetAuthResult` | Manifest marker, version, hash line, or signature syntax was missing or malformed. |
| `BadSignature` | `BootSetAuthResult` | RSA-2048 PKCS#1 v1.5 SHA-256 signature verification failed. |
| `ArchMismatch` | `BootSetAuthResult` | Manifest architecture or kernel PE32+ machine did not match the running architecture. |
| `KernelMismatch` | `BootSetAuthResult` | Staged kernel binary was missing or its SHA-256 digest mismatched the manifest. |
| `PolicyViolation` | `BootSetAuthResult` | Parsed BOOT.CFG options violated the signed policy declaration. |
| `LoadOptionsViolation` | `BootSetAuthResult` | UEFI LoadOptions attempted to override a security-sensitive boot parameter on a signed boot set. |
| `IncompleteOrExtraSips` | `BootSetAuthResult` | The boot slot did not contain exactly the seven required Base SIP executables. |
| `SipDigestMismatch` | `BootSetAuthResult` | One or more staged Base SIP executables did not match the manifest SHA-256 digest. |
| `SipArchMismatch` | `BootSetAuthResult` | One or more staged Base SIP executables had an invalid PE32+ header or wrong machine architecture. |
