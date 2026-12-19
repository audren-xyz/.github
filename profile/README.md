# Audren

**Open-source post-quantum private payments, 1-TX Everyday Spending Cards, zero-dust private Solana DeFi, and Zero-TX Proof Permissions.**

- **Website, Wallet & Live Sandbox:** https://audren.xyz
- **Verifiable On-Chain Program:** `AUDDNwUhY7YPFQ7iwFev8mM1mByrTyW84oeNqeSxH3De` — deterministic Docker sBPFv3 ELF (`solana-verify` + [OtterSec `verify.osec.io`](https://verify.osec.io/status/AUDDNwUhY7YPFQ7iwFev8mM1mByrTyW84oeNqeSxH3De), embedded `.security.txt` V1) + on-chain Solana Program Metadata (`idl` & `security` PDAs on Mainnet & Devnet)
- **Zero Trusted Setup & `0 B` Proving Key:** 100% Perfect-ZK `SmallWood+GKR` over official Plonky3 `Poseidon2-KoalaBear-t32` (`632 KB` WebAssembly prover), zero elliptic-curve spend proofs, `889,192,448`-note/epoch `O(1)` MASP forest, and `$0` per-spend nullifier rent (`256`-shard Depth-30 SHA-256 IMT)
- **Everyday Micropayments (`1 TX` Today):** `1,024`-tap tweaked-SHA-256 WOTS+ Spending Cards (`48.4k CU`, `0.157 ms` WASM, Native SOL / SPL / Token-2022, `576 B` cold-seed reclaim + permanent `16 B` `AUDRCDCL` tombstone; `1 TX` even under `ML-DSA-44`)
- **Zero-TX Proof Permissions (`audren-permission/v2`):** Scoped, expiring, one-time, recurring, historical, and revocable zero-knowledge proofs of funds — separating snapshot time, proof validity, and permission duration with zero Solana transactions per check
- **Neutral Protocol, Zero Lock-In:** Integrate directly from published Codama `v1.8.0` & Anchor IDLs with zero SDK or Gateway — or opt into our four Apache-2.0 SDKs (`@audren-xyz/sdk@1.14.2`, Rust, Swift, Kotlin), `#![no_std]` `audren-cpi`, and zero-lockup Gateways
- **Pure-`gMA` Zero-Indexer Recovery:** Sequential `LeafPage`, `NullifierPage`, `CompactMemoPage` (`24-bit` view tags, `44 B` SelfBackup & forward-secure Contact Channels), and `CiphertextPage` (`1,155 B` hybrid PQ X-Wing) — restore everything from a 32-byte seed over any Solana RPC

## Repositories

| Repository | Description |
|---|---|
| [`audren-xyz/audren`](https://github.com/audren-xyz/audren) | Core Solana sBPFv3 program (`solana-verify` + OtterSec verified), `#![no_std]` `audren-cpi`, `SmallWood+GKR` native & WASM prover, IDLs, Rust/TypeScript/Swift/Kotlin SDKs, and Web App |
| [`audren-xyz/gateway`](https://github.com/audren-xyz/gateway) | Standalone zero-lockup `audren-gateway/v1` (`@audren-xyz/gateway-core@1.6.1`, `@audren-xyz/gateway-conformance@1.3.0`) for Cloudflare Workers and Node 22+, supporting any SPL/Token-2022 asset and `SIMD-0742`/`SIMD-0759` readiness |
| [`audren-xyz/examples`](https://github.com/audren-xyz/examples) | End-to-end runnable quickstarts and production patterns in Rust, TypeScript (`14` scripts), Swift, and Kotlin |

## License & Security

All repositories are licensed under Apache-2.0. Please report vulnerabilities privately via [GitHub Security Advisories](https://github.com/audren-xyz/audren/security/advisories/new).
