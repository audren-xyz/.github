# Security Policy — Audren Organization

## Cryptographic Posture

Audren (`v1.1.0`) uses pure hash-based post-quantum primitives across note ownership (`Poseidon2-KoalaBear-t32`), shielded Vault spend proofs (zero-knowledge `SmallWood+GKR`, `0 B` setup, zero curves, zero lattices), nullifier double-spend prevention (`256`-shard Depth-30 SHA-256 IMT), Everyday Spending Cards (`1,024`-tap tweaked-SHA-256 WOTS+ with `576 B` cold-seed reclaim and `16 B` `AUDRCDCL` tombstone), and repeat Contact Channels (`55 B` ChaCha20-Poly1305 + 24-bit view tags + encrypted 88-bit `inv_ref`), paired with hybrid post-quantum `IETF X-Wing` (`ML-KEM-768 + X25519`) for first-contact handshakes. Solana's outer transaction signature currently uses Ed25519 at the validator layer (`SIMD-0759` proposes `ML-DSA-44` typed signers, currently unscheduled for mainnet activation).

## Reporting a Vulnerability

Please submit private vulnerability reports via GitHub Security Advisories or email `security@audren.xyz`:

- Core protocol, program, WASM prover & SDKs: https://github.com/audren-xyz/audren/security/advisories/new
- Standalone Gateway: https://github.com/audren-xyz/gateway/security/advisories/new

Do **not** post exploit details in public issues or pull requests.
