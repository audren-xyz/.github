# Audren

**Open-source private payments on Solana — Shielded Vault, Everyday Spending Cards, isolated DeFi swaps, and scoped Proof Permissions.**

- **Website, Wallet & Sandbox:** https://audren.xyz
- **Verified On-Chain Program:** `AUDReapbi3T33idXqbFxdYTPrZ2sgoVq2RvZ9R5Gk4Nt` — reproducible Docker sBPFv3 build ([OtterSec Verified](https://verify.osec.io/status/AUDReapbi3T33idXqbFxdYTPrZ2sgoVq2RvZ9R5Gk4Nt)) + on-chain Solana Program Metadata (`idl` & `security` on Mainnet & Devnet)
- **Private Savings & Transfers:** Shared multi-asset shielded pool (Native SOL, Classic SPL, and compatible Token-2022) with zero-conjecture hash-based spend proofs verified directly on Solana, zero trusted setup, 3-tier split viewing keys (`audfvk1…` / `audivk1…`), and zero per-spend nullifier rent
- **Everyday Spending Cards:** Load a separate pocket balance from your Vault and settle retail checkout in a single Solana transaction across SOL, SPL, and compatible Token-2022, with cold-seed reclaim
- **Scoped Proof Permissions (`audren-permission/v2`):** Control who can verify your balance, for what purpose, how often, and for how long—zero Solana transactions, without sharing a permanent viewing key
- **Direct RPC Recovery & Zero Lock-In:** Restore balances from a 32-byte seed (or watch-only `audfvk1…`) over any Solana RPC with no indexer, and integrate via published Codama & Anchor IDLs directly or with our optional Apache-2.0 SDKs (`@audren-xyz/sdk@1.15.0`, Rust, Swift, Kotlin), `#![no_std]` `audren-cpi`, and independent Gateways

## Repositories

| Repository | Description |
|---|---|
| [`audren-xyz/audren`](https://github.com/audren-xyz/audren) | Core Solana sBPFv3 program (`solana-verify` + OtterSec verified), `#![no_std]` `audren-cpi`, native & WASM prover, IDLs, Rust/TypeScript/Swift/Kotlin SDKs, and Web App |
| [`audren-xyz/gateway`](https://github.com/audren-xyz/gateway) | Optional zero-database `audren-gateway/v1` (`@audren-xyz/gateway-core@1.7.1`, `@audren-xyz/gateway-conformance@1.4.0`) for Cloudflare Workers and Node 22+ |
| [`audren-xyz/examples`](https://github.com/audren-xyz/examples) | End-to-end runnable quickstarts and integration patterns in Rust, TypeScript (`14` scripts), Swift, and Kotlin |

## License & Security

All repositories are licensed under Apache-2.0. Please report vulnerabilities privately via [GitHub Security Advisories](https://github.com/audren-xyz/audren/security/advisories/new).
