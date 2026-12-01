<p>
  <a href="https://audren.xyz">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/audren-xyz/audren/main/assets/brand/audren-wordmark-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/audren-xyz/audren/main/assets/brand/audren-wordmark-light.svg" />
      <img alt="Audren — Private money on Solana" src="https://raw.githubusercontent.com/audren-xyz/audren/main/assets/brand/audren-wordmark-light.svg" height="52" />
    </picture>
  </a>
</p>

<p>
  <a href="https://github.com/audren-xyz/audren/actions/workflows/ci.yml"><img src="https://github.com/audren-xyz/audren/actions/workflows/ci.yml/badge.svg" alt="Core & 4 SDKs CI" /></a>
  <a href="https://github.com/audren-xyz/gateway/actions/workflows/ci.yml"><img src="https://github.com/audren-xyz/gateway/actions/workflows/ci.yml/badge.svg" alt="Audren Gateway v1 CI" /></a>
  <a href="https://github.com/audren-xyz/examples/actions/workflows/ci.yml"><img src="https://github.com/audren-xyz/examples/actions/workflows/ci.yml/badge.svg" alt="4-Language Examples Parity CI" /></a>
  <a href="https://www.npmjs.com/package/@audren-xyz/sdk"><img src="https://img.shields.io/npm/v/%40audren-xyz%2Fsdk?color=121210&label=%40audren-xyz%2Fsdk" alt="npm @audren-xyz/sdk" /></a>
  <a href="https://github.com/audren-xyz/audren/releases/tag/v1.5.0"><img src="https://img.shields.io/badge/release-v1.5.0-121210" alt="Release v1.5.0" /></a>
  <a href="https://explorer.solana.com/address/AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3/verified-build"><img src="https://img.shields.io/badge/Solana%20Verified%20Build-sBPFv3-184433" alt="Solana Verified Build" /></a>
  <a href="https://github.com/audren-xyz/audren/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-434039" alt="Apache-2.0 License" /></a>
</p>

**Private money on Solana. Existing tokens. One global multi-asset shielded pool.**

Audren is an open-source, self-custodial, zero-crank privacy protocol on Solana (`sBPFv3`, `#![no_std]`, `pinocchio 0.11.1`, `groth16-solana`). Native SOL, Classic SPL tokens, and transferable Token-2022 mints share one permissionless global 4-ary Depth-20 Multi-Asset Shielded Pool ($4^{20}$ note capacity, 16-lane-capable architecture starting at 4 active lanes) verified on-chain via `192 B` BN254 Groth16 proofs (`17,861` R1CS, `alt_bn128` syscall) in a single Solana Transaction v1 (`0x81`), with inline dual-ring `GlobalRootHistory` (instant spendability upon confirmation, target `~150ms` under Alpenglow, zero background cranks), inline auto-`OpenPage`, protocol-neutral `ExecViaEscrow` DeFi CPIs (`EXEC_FLAG_FEE_ON_OUTPUT`, lossless `EXEC_FLAG_REFUND_LEFTOVER`, `EXEC_FLAG_ZERO_OUTPUT`, native-SOL and Token-2022 Hook legs) with decoupled 5-aggregator swap routing (`AudrenSwapRouter`: Jupiter, DFlow, OKX, Titan, Bedrock), atomic WSOL unwrapping (`WITHDRAW_FLAG_UNWRAP_WSOL`), zero-dust sweeps (`DEPOSIT_FLAG_FEE_FROM_AMOUNT`), Mode 1/Mode 2 compliance primitives, and zero-indexer ordinary Solana RPC wallet sync (`CompactWalletStore` with Rendezvous HRW decoy batches).

Using any Gateway is strictly optional: users can submit directly with their own wallet, fund a one-time burner wallet (from an external SOL source or a one-time `WITHDRAW_FLAG_UNWRAP_WSOL` withdrawal paid by an already-funded wallet or Gateway) to pay Solana transaction fees, priority fees, and rent on subsequent transactions with zero gateway involvement, or route through any `audren-gateway/v1` operator.

> **Groth16 Ceremony & Pre-audit Status:** Audren's `vk_id = 0` parameters are anchored to the official Hermez Perpetual Powers of Tau (`powersOfTau28_hez_final_15.ptau`, 54 public contributions plus a beacon) plus two Audren-generated BGM17 Phase-2 contributions and a public drand Quicknet (`#34194203`) & Solana Mainnet slot `472705896` beacon ([`ceremony/transcript.json`](https://github.com/audren-xyz/audren/blob/main/ceremony/transcript.json)). Until an independent contributor joins, Phase-2 soundness relies on Audren having destroyed its contribution secrets. Additional community Phase-2 contributions remain open (adopted only through a program upgrade), and no independent third-party security audit has been published yet. The BPF upgrade authority stays mutable during pre-audit releases; any decision to revoke it will be announced separately.

### Repositories

| Repository | Description |
| --- | --- |
| [**`audren-xyz/audren`**](https://github.com/audren-xyz/audren) | Core `#![no_std]` Pinocchio sBPFv3 Solana program (`175,008 B`), BN254 Groth16 circuit (`JoinSplit4AryCircuit`, `17,861` R1CS) & deterministic WASM prover (`audren_circuits.wasm`), **4 optional Apache-2.0 SDKs** (`Rust`, published npm [`@audren-xyz/sdk`](https://www.npmjs.com/package/@audren-xyz/sdk), `Swift iOS/macOS`, `Kotlin Android/JVM`, `64` synced zero-panic UniFFI exports) verified against [`spec/test-vectors.json`](https://github.com/audren-xyz/audren/blob/main/spec/test-vectors.json) and real deterministic `sBPFv3` `audren.so` in LiteSVM CI, published Codama v1.8.0 & Anchor v0.30+ IDLs, and the `audren.xyz` web app (Mainnet-first Wallet Vault with `nk-v2` AES-256-GCM IndexedDB cache, free Devnet WASM Sandbox & `/gateways/` policy builder) |
| [**`audren-xyz/gateway`**](https://github.com/audren-xyz/gateway) | Standalone, non-opinionated **Audren Gateway v1** (`audren-gateway/v1`) specification & OpenAPI 3.1 contract, 1-click Cloudflare Workers reference (`< 150 KiB` gzipped, 15 firewall invariants, 4 fee models, 4 opt-in compliance/auth/audit middlewares including GeoIP, fail-closed `JWT_ALLOWED_ALGS`, SHA-256 API keys & signed OFAC screening, 5 operator recipes), published 24-check conformance CLI ([`@audren-xyz/gateway-conformance`](https://www.npmjs.com/package/@audren-xyz/gateway-conformance)), and signed OFAC/multi-feed screening publisher ([`@audren-xyz/gateway-screening-publisher`](https://www.npmjs.com/package/@audren-xyz/gateway-screening-publisher)) |
| [**`audren-xyz/examples`**](https://github.com/audren-xyz/examples) | Standardized runnable examples across **Rust**, **TypeScript** (published `@audren-xyz/sdk` + `AudrenSwapRouter`), **Swift (iOS/macOS)**, and **Kotlin (Android/JVM)** — consuming the official SDKs with **100% byte-for-byte canonical stdout parity** (`Rust == TypeScript == Swift == Kotlin`) enforced in CI |

### SDKs & Capability Matrix

Integrators can interact directly with the permissionless on-chain program (via the published Codama/Anchor IDLs for deposits/admin and the documented raw binary framing + open-source prover for spends) or use any of the four optional Apache-2.0 SDKs (`12` PDAs, `106 B` SoA memos, `9` instruction tags, `33` error codes):

| Language | Package | Engine & Capabilities | Continuous Empirical Verification |
| --- | --- | --- | --- |
| **Rust** | [`crates/client`](https://github.com/audren-xyz/audren/tree/main/crates/client) | Native `audren-circuits` (`ark-groth16`, ~90–140 ms) · full keys, PDAs, builders, prover, `CompactWalletStore` RPC scanner & witness reconstruction, auto-`OpenPage` & tight CU helpers, Mode 1/2 compliance, `ExecViaEscrow` | Conformance vectors + `ceremony verify` + deterministic WASM SHA-256 + `litesvm_e2e` & `cross_sdk_litesvm` + examples CI parity |
| **TypeScript** | [`@audren-xyz/sdk`](https://www.npmjs.com/package/@audren-xyz/sdk) ([`packages/sdk`](https://github.com/audren-xyz/audren/tree/main/packages/sdk)) | Zero-WASM `@audren-xyz/sdk` + `@audren-xyz/sdk/idl` + `audren_circuits.wasm` (`@audren-xyz/sdk/prover`) · full keys, PDAs, builders, prover, `CompactWalletStore` RPC scanner & witness reconstruction, auto-`OpenPage` & tight CU helpers, Mode 1/2 compliance, `AudrenGatewayClient`/`AudrenRelayClient`, `AudrenSwapRouter` (Jupiter/DFlow/OKX/Titan/Bedrock), Tx v1 compiler, `ExecViaEscrow` | Conformance vectors + real `sBPFv3` `audren.so` `cross_sdk_litesvm` + examples CI parity |
| **Swift (iOS / macOS)** | [`packages/swift`](https://github.com/audren-xyz/audren/tree/main/packages/swift) | UniFFI over `crates/audren-ffi` (`64` zero-panic exports: `50` fallible `throws` + `14` infallible, ~120 ms) · keys, Bech32m, PDAs, decoders, memo crypto, native Groth16 proving from a prepared `4,611 B` witness, auto-`OpenPage` planning & tight CU helpers, all 9 instruction builders, Mode 1/2 compliance | `swift test` conformance + macOS examples CI parity (`Swift == Rust`) |
| **Kotlin (Android / JVM)** | [`packages/kotlin`](https://github.com/audren-xyz/audren/tree/main/packages/kotlin) | UniFFI + JNA over `crates/audren-ffi` (`64` zero-panic exports: `50` fallible `@Throws` + `14` infallible, ~120 ms) · keys, Bech32m, PDAs, decoders, memo crypto, native Groth16 proving from a prepared `4,611 B` witness, auto-`OpenPage` planning & tight CU helpers, all 9 instruction builders, Mode 1/2 compliance | `gradle test` conformance + Linux examples CI parity (`Kotlin == Rust`) |

### On-Chain Verification & Links

- **Live App & Docs:** [audren.xyz](https://audren.xyz) · [Wallet & Sandbox](https://audren.xyz/demo/) · [Gateways Policy Builder](https://audren.xyz/gateways/) · [Architecture](https://audren.xyz/architecture/) · [Developers](https://audren.xyz/developers/) · [Privacy](https://audren.xyz/privacy/)
- **AI Agent Reference:** [`audren.xyz/llms.txt`](https://audren.xyz/llms.txt) · [`audren.xyz/llms-full.txt`](https://audren.xyz/llms-full.txt) (complete engineering spec, verified PDAs, SDK snippets, and Gateway v1 runbook)
- **Solana Program ID (Mainnet & Devnet):** [`AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3`](https://explorer.solana.com/address/AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3)
- **Canonical Pool `#0` PDA (`audren_pool`):** [`5Bvt5f5QMfsVb9TyX8bzkRMvAX6JSWwRtnymGveF9U3G`](https://explorer.solana.com/address/5Bvt5f5QMfsVb9TyX8bzkRMvAX6JSWwRtnymGveF9U3G)
- **GlobalRootHistory PDA (`audren_roots`):** [`249YJTuRtiKAnh346Tc18kF9bHrktdrTzyJMtvUKUgC7`](https://explorer.solana.com/address/249YJTuRtiKAnh346Tc18kF9bHrktdrTzyJMtvUKUgC7)
- **On-Chain Metadata & Verified Builds:** [Solana Explorer Verified Build](https://explorer.solana.com/address/AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3/verified-build) · [OtterSec Status](https://verify.osec.io/status/AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3) · [Program IDL](https://explorer.solana.com/address/AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3/idl) · [Security Metadata](https://explorer.solana.com/address/AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3/security)
- **Hosted Reference Gateways (100% optional — Direct Self-Pay or a funded one-time burner wallet require zero ongoing gateway):** Mainnet [`gateway.audren.xyz`](https://gateway.audren.xyz/v1/info) (`audren-xyz/gateway`) · Devnet [`devnet-relay.audren.xyz`](https://devnet-relay.audren.xyz/v1/info) · Bundled Multi-Cluster Relayer [`relay.audren.xyz`](https://relay.audren.xyz/v1/info)
- **Security & Incident Response:** `security@audren.xyz` · [`audren.xyz/.well-known/security.txt`](https://audren.xyz/.well-known/security.txt) · [`SECURITY.md`](https://github.com/audren-xyz/.github/blob/main/SECURITY.md) · [`CRYPTOGRAPHIC_RESPONSE.md`](https://github.com/audren-xyz/audren/blob/main/docs/CRYPTOGRAPHIC_RESPONSE.md)
