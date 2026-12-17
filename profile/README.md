# Audren

**Open-source post-quantum private payments, 1-TX Everyday Spending Cards, atomic Solana DeFi, and scoped zero-knowledge proof of holdings.**

- **Website & Live Browser Sandbox:** https://audren.xyz
- **Verifiable On-Chain Program:** `AUDDNwUhY7YPFQ7iwFev8mM1mByrTyW84oeNqeSxH3De` — [OtterSec `verify.osec.io` Verified Build](https://verify.osec.io/status/AUDDNwUhY7YPFQ7iwFev8mM1mByrTyW84oeNqeSxH3De) (`521,240 B` deterministic Docker sBPFv3 ELF, embedded `.security.txt` V1) + on-chain Solana Program Metadata (`idl` & `security` PDAs on Mainnet & Devnet)
- **Zero Trusted Setup:** `0 B` proving key, `421 KB` WebAssembly prover (`SmallWood+GKR` over KoalaBear `Poseidon2-KB`), zero elliptic-curve spend proofs
- **Everyday Micropayments:** 1-TX Spending Cards (`RFC 8554 §5.1 LMS_SHA256_M32_H10`, `1,024` spends/card, single-use/`N`-use delegation, lost-phone preimage recovery; live relay pricing at `https://gateway.audren.xyz/v1/quote`)
- **Proof Permissions (`audren-permission/v1`):** Scoped, expiring, one-time, recurring, historical, and revocable zero-knowledge proofs of funds—separating snapshot time, proof validity, and permission duration with zero Solana transactions per check
- **Neutral Protocol, Zero Lock-In:** Talk directly to the Solana program using published Codama & Anchor IDLs and raw transactions with zero SDK or gateway—or opt into our four Apache-2.0 SDKs (`@audren-xyz/sdk@1.12.0`, Rust, Swift, Kotlin) and zero-database Gateways for effortless UX
- **Direct Solana RPC Recovery:** Compact `10 KB` on-chain ledger pages + seed-recoverable, epoch-rotatable 24-bit view-tag Contact Channels—no proprietary indexer required

## Repositories

| Repository | Description |
|---|---|
| [`audren-xyz/audren`](https://github.com/audren-xyz/audren) | Core Solana sBPFv3 program (`solana-verify` + OtterSec verified), `#![no_std]` `audren-cpi`, `SmallWood+GKR` native & WASM prover, IDLs, Rust/TypeScript/Swift/Kotlin SDKs, and Web App |
| [`audren-xyz/gateway`](https://github.com/audren-xyz/gateway) | Standalone zero-database `audren-gateway/v1` (`@audren-xyz/gateway-core@1.5.0`) for Cloudflare Workers (`147.83 KiB` raw / `50.99 KiB` gzipped, zero manual ATAs/buffers, any SPL/Token-2022 asset, `SIMD-0742`/`SIMD-0759` `ML-DSA-44` ready) and Node 22+, plus black-box conformance suite |
| [`audren-xyz/examples`](https://github.com/audren-xyz/examples) | End-to-end runnable quickstarts and production patterns in Rust, TypeScript (`14` scripts), Swift, and Kotlin |

## License & Security

All repositories are licensed under Apache-2.0. Please report vulnerabilities privately via [GitHub Security Advisories](https://github.com/audren-xyz/audren/security/advisories/new).
