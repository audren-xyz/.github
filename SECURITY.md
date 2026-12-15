# Security Policy — Audren Organization

## Cryptographic Posture

Audren (`v1.0.0`) uses pure hash-based post-quantum primitives across note ownership (`Poseidon2-KB`), shielded Vault spend proofs (`SmallWood+GKR`, `0 B` setup, zero curves, zero lattices), Everyday Spending Cards (`RFC 8554 LMS_H10`), and repeat Contact Channels (`13 B` SHA-256 stream + 24-bit view tags), paired with hybrid post-quantum `IETF X-Wing` (`ML-KEM-768 + X25519`) for first-contact handshakes. Solana’s outer transaction signature currently uses Ed25519 at the validator layer.

## Reporting a Vulnerability

Please submit private vulnerability reports via GitHub Security Advisories:

- Core protocol, program, WASM prover & SDKs: https://github.com/audren-xyz/audren/security/advisories/new
- Standalone Gateway: https://github.com/audren-xyz/gateway/security/advisories/new

Do **not** post exploit details in public issues or pull requests.
