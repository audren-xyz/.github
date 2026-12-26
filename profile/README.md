# Audren

**Open-source private payments built into Solana — Shielded Vault, shareable Claim Links, Everyday Spending Cards, composable DeFi escrows, and scoped Proof Permissions.**

- **Website, Wallet & Sandbox:** https://audren.xyz
- **Verified On-Chain Program:** `AUDReapbi3T33idXqbFxdYTPrZ2sgoVq2RvZ9R5Gk4Nt` — reproducible Docker sBPFv3 build ([OtterSec Verified](https://verify.osec.io/status/AUDReapbi3T33idXqbFxdYTPrZ2sgoVq2RvZ9R5Gk4Nt)) + on-chain Solana Program Metadata (`idl` & `security` on Mainnet & Devnet)
- **Private Savings, Transfers & Claim Links:** Shared multi-asset shielded pool (Native SOL, Classic SPL, and compatible Token-2022) with zero-conjecture hash-based spend proofs verified directly on Solana, zero trusted setup, shareable bearer Claim Links (`audb1…`), 3-tier split viewing keys (`audfvk1…` / `audivk1…`), and zero per-spend nullifier rent
- **Everyday Spending Cards & Composable DeFi Escrows:** Load a separate pocket balance from your Vault and settle retail checkout in a single Solana transaction (`0x0F CardPay`, `0x12 CardSwap` with optional `CARD_FLAG_RE_SHIELD = 0x04` 1-TX atomic MASP re-shielding) with cold-seed reclaim, or compose with any Solana DEX aggregator (Jupiter, bloXroute/Blox, Titan, DFlow, OKX, Bedrock, or custom routers), lending market (including Kamino & Jupiter Lend SDK integration examples), or custom contract through isolated one-time escrows (`0x05` / `0x0D`–`0x0E`), seed-derived disposable signers, and inbound `#![no_std]` `audren-cpi` (`0x03 DepositMasp` `DEP_FLAG_HAS_DEFI_DST = 0x04` for 1-TX variable-output DeFi-to-MASP settlement)
- **Scoped TX View Keys (`audtx1…`), Audit Bundles & Proof Permissions (`audren-permission/v2`):** Prove one payment (`audtx1…`), a chosen subset of payments, or a short-lived minimum balance directly against Solana RPC with zero Gateway—without exposing other transactions, your exact balance, or permanent viewing keys
- **Direct RPC Recovery & Zero Lock-In:** Restore your portfolio (Vault balances, seed-derived outbound Claim Links, and Contact Channels via pure `getMultipleAccounts`, plus active Spending Cards and open DeFi escrows via `getProgramAccounts` or `cardMode: "gma"`) from a 32-byte seed over a standard Solana RPC with no indexer—or monitor Vault notes, spentness, and incoming Contact Channels with a watch-only `audfvk1…` key—and integrate directly via published Codama & Anchor IDLs or with our optional Apache-2.0 SDKs (`@audren-xyz/sdk@1.25.0`, Rust, Swift, Kotlin), `#![no_std]` `audren-cpi`, and independent Gateways

## Repositories

| Repository | Description |
|---|---|
| [`audren-xyz/audren`](https://github.com/audren-xyz/audren) | Core Solana sBPFv3 program (`v1.2.0`, `solana-verify` + OtterSec verified), `#![no_std]` `audren-cpi`, native & WASM prover, IDLs, Rust/TypeScript/Swift/Kotlin SDKs, and Web App |
| [`audren-xyz/gateway`](https://github.com/audren-xyz/gateway) | Optional `audren-gateway/v1` (`@audren-xyz/gateway-core@1.16.0`, `@audren-xyz/gateway-conformance@1.6.1`) for Cloudflare Workers and Node 22+ |
| [`audren-xyz/examples`](https://github.com/audren-xyz/examples) | Offline 4-language runnable examples with reproducible assertions (Rust, TypeScript `16` scripts incl. zero-SDK raw Solana, one-call portfolio recovery, multi-aggregator swaps, & lending examples, Swift, and Kotlin); LiteSVM simulation & live cluster E2E harnesses live in `audren-xyz/audren` |

## License & Security

All repositories are licensed under Apache-2.0. Please report vulnerabilities privately via [GitHub Security Advisories](https://github.com/audren-xyz/audren/security/advisories/new) or `security@audren.xyz`.
