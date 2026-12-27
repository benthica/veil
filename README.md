<p align="center">
  <img src="assets/brand/banner.jpg" width="100%" alt="Veil banner">
</p>

# `veil` v0.1.0 — Zero-Oracle Secrets & Lease Broker

A standalone Pure Isurus repository replacing plaintext `.env` files for AI agents and production services with compile-time capability isolation, single-use post-quantum leases, hardware-key sealing, and zero-oracle Honey Encryption.

![veil Capability Keystone Architecture](assets/veil_architecture.svg)

## Architecture

| File | Capabilities | Role |
|---|---|---|
| `isurus.toml` | Policy | Least-privilege capability allowlist (`IO`, `Clock`, `Crypto.Rng`, `Crypto.HardwareKey`, `Deception.Alert`); denies `Proc`, `FS.Read`, `FS.Write`, `Net.Http`, `Net.Https`, `Net.Listen`, `FFI`, `Env`, `Crypto.KeyStore`. |
| `src/vault.isr` | `[]` (**pure**) | `secret[str]` storage with automatic zeroization, `linear struct LeaseToken` (single-use, prevents replay/forgotten revocation via `E219_USE_AFTER_MOVE`), `ML-DSA-65` + `BLAKE2b-256` + `ct_eq` lease verification with strict TTL expiry, and `honey_encrypt`/`honey_decrypt` returning plausible `canary[str]` decoys (`sk-live-veil-...`) with zero error oracle. |
| `src/hwkey_broker.isr` | `Crypto.HardwareKey`, `Crypto.Rng`, `Deception.Alert` | Hardware-backed key sealing (`hwkey_seal`/`hwkey_unseal`: Windows DPAPI / POSIX host-keyed XChaCha20-Poly1305 AEAD fallback), `ML-DSA-65` lease issuance, and an air-gapped `Deception.Alert` lure emitter isolated from `secret[T]` (`E225`) and `Crypto.HardwareKey`/`FS`/`Proc`/`FFI` (`E226`). |
| `src/main.isr` | All allowed | Runnable 4-step demo (seal secret, consume single-use lease, reject expired lease, brute-force Honey Encryption decoy + `Deception.Alert`) plus 5 unit tests. |

## Verification

```bash
ISURUS=/path/to/isurus
$ISURUS check --manifest isurus.toml
$ISURUS audit src/vault.isr
$ISURUS test
$ISURUS run --manifest isurus.toml
```

## Notes & Caveats

- On Linux/POSIX, `hwkey_seal` / `hwkey_unseal` use Isurus's host-keyed XChaCha20-Poly1305 AEAD fallback rather than a physical TPM/DPAPI enclave.
- `src/vault.isr` stays strictly pure (`uses []`), so `ML-DSA-65` key generation and signing (`uses [Crypto.Rng]`) are delegated to `src/hwkey_broker.isr`, while verification (`crypto_mldsa65_verify`) stays pure inside `src/vault.isr`.
