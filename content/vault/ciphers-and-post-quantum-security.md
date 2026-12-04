+++
title = "Ciphers and post-quantum security"
description = "The encryption algorithms Baluard uses, how hybrid post-quantum protection works, and which SSH keys to prefer."
weight = 17
template = "page.html"

[extra]
+++

Baluard encrypts your vault on your device before anything syncs. This page explains the ciphers that protect your data, how Baluard defends against future quantum computers, and how to choose safe SSH keys.

## Vault ciphers and key derivation

Vault confidentiality and integrity rely on symmetric encryption, memory-hard key derivation, and modern elliptic-curve and post-quantum primitives:

- **Master password derivation (Argon2id):** Your master password is stretched with Argon2id using fixed, profile-based memory and iteration constants to derive a 256-bit key encryption key (KEK). That KEK seals your device private key.
- **Entries, folders, and attachments (AES-256-GCM):** Every entry, folder, and attachment is encrypted with AES-256-GCM under its own key, using a fresh 96-bit random nonce on each write of entry data. Associated data binds each ciphertext to its purpose, format version, and padding tier so encrypted blobs cannot be swapped between roles.
- **Vault root key (512-bit):** Each vault has a 512-bit random root key, unwrapped in memory by your device key and locked against swap.
- **No RSA in the vault path:** Vault encryption, key wrapping, and commit signing do not use RSA. RSA appears only at the edges: verifying FIDO hardware key attestation certificates and serving user-imported RSA keys in the SSH agent.

## Post-quantum readiness

Symmetric algorithms with 256-bit keys (AES-256-GCM and Argon2id) already resist known quantum speedups. The exposed surface is asymmetric key exchange and digital signatures, especially for "harvest now, decrypt later" attacks against encrypted git repositories stored on remote providers.

Baluard addresses this with hybrid cryptography, combining a classical algorithm and a post-quantum algorithm so both must be broken to compromise your vault:

- **Hybrid key wrapping (`X25519MLKEM768` / X-Wing):** Per-device root-key wraps, shared-space member wraps, recovery kits, escrow, and outbox seals use `X25519MLKEM768` hybrid HPKE (suite `0x0002`). Clients fail closed on unknown suites and never silently downgrade a hybrid wrap to classical-only.
- **Dual commit and roster signatures (`Ed25519` + `ML-DSA-65`):** Devices publish `ML-DSA-65` verifying keys in signed roster records, and git commits carry a second `baluard-pqsig` signature header alongside `Ed25519`. Once devices publish post-quantum keys, an AND policy raises verification requirements automatically after a 90-day grace window, enforced by a sticky local ratchet.
- **Updater verification (`Minisign` + `ML-DSA-87`):** Release checksums carry a detached `ML-DSA-87` signature sidecar alongside the `Ed25519` Minisign signature.
- **Transport in transit:** Desktop HTTPS connections use `rustls` with `aws-lc-rs` (`prefer-post-quantum`), negotiating `X25519MLKEM768` with supporting providers such as GitHub and GitLab. CLI and `git2` HTTPS use OpenSSL 3.5 (`X25519MLKEM768`), and git over SSH inherits OpenSSH 10 defaults (`mlkem768x25519-sha256`).

### Upgrade an existing vault

Before rotating an older vault to the hybrid post-quantum epoch, update Baluard on every enrolled device so older clients are not locked out by the minimum-version floor. Then run:

```bash
baluard device pq-upgrade
```

If an enrolled device has not upgraded past the 14-day grace period and you want to exclude it during rotation, add `--remove-outdated`:

```bash
baluard device pq-upgrade --remove-outdated
```

Rotation re-wraps current vault material under the hybrid suite and stamps a signed minimum client version marker.

### Known limits and residual gaps

- **Git history:** Classical wraps already committed to your git remote remain in history. Epoch rotation protects future wraps; it does not rewrite or scrub past commits.
- **Pending devices and TOFU anchors:** Devices that have not yet published `ML-DSA-65` keys, as well as initial trust-on-first-use enrollment anchors, remain `Ed25519`-only until re-attested.
- **Hardware keystores:** Platform TPM and Secure Enclave chips cannot store `ML-KEM` keys yet, so hardware-sealed devices remain classical for sealing and signing until platform support arrives.
- **Passkeys:** WebAuthn passkeys use `ES256` (`P-256`) at the pace of the FIDO and W3C ecosystem.
- **Crate maturity:** The Rust `ml-dsa` and `ml-kem` implementations are newer than classical primitives; hybrid constructions ensure a flaw in one half does not break the whole wrap or signature.

## Promoting safe SSH keys

Baluard's [SSH agent](@/sync/ssh-agent.md) supports `Ed25519`, ECDSA (`P-256`, `P-384`, `P-521`), imported `RSA`, and OpenSSH 10.6 post-quantum hybrid `ssh-mldsa44-ed25519` keys.

For new keys and everyday authentication, prefer:

1. **`ssh-mldsa44-ed25519` (OpenSSH 10.6+):** Combines `ML-DSA-44` and `Ed25519` in a composite signature, protecting SSH authentication against both classical and quantum attacks where your server and OpenSSH version support it.
2. **`Ed25519`:** The standing recommendation for classical SSH keys. Short, fast, and free of the factoring risks that affect RSA.

Avoid generating new `RSA` SSH keys. Baluard keeps `RSA` agent support only for legacy keys you already import, because a classical factoring advance or a quantum Shor attack would expose `RSA` client keys.

Keep these habits when using SSH keys in Baluard:

- Leave the device-local **SSH agent** switch off on machines that do not sign from the vault, and leave **Approve signing automatically** off so every signature prompt names the requesting key.
- Mark only the specific entries you actively use with **Serve via SSH agent**, and pin per-host keys in `~/.ssh/config` with `IdentitiesOnly yes`.
- Store unencrypted private keys inside the vault rather than passphrase-protected PEMs when serving through the agent, as the vault itself encrypts them at rest and the agent refuses passphrase-locked keys.
