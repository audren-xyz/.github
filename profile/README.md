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
  <a href="https://github.com/audren-xyz/audren/releases/tag/v1.7.0"><img src="https://img.shields.io/badge/Mainnet-v1.7.0-121210" alt="Mainnet Release v1.7.0" /></a>
  <a href="https://explorer.solana.com/address/AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3/verified-build"><img src="https://img.shields.io/badge/Solana%20Verified%20Build-sBPFv3-184433" alt="Solana Verified Build" /></a>
  <a href="https://github.com/audren-xyz/audren/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-434039" alt="Apache-2.0 License" /></a>
</p>

**Private payments, live shielded DeFi, and zero-knowledge proofs of holdings on Solana.**

Audren is an open-source (Apache-2.0), self-custodial, zero-crank Multi-Asset Shielded Pool (`v1.7.0` live on Mainnet & Devnet, `PROTOCOL_VERSION = 1`). Native SOL, Classic SPL tokens, and transferable Token-2022 mints share one 4-ary Depth-20 global pool ($4^{20}$ capacity) verified via client-side `192 B` BN254 Groth16 proofs (`17,861` R1CS) with zero wrapper tokens, zero protocol fees, and instant inline spendability on confirmation.

- **Private Payments, Payment URIs & Portable PQ Bearer Links (`audren-bearer/v1`):** Send Native SOL, classic SPL, or supported transferable Token-2022 tokens to reusable `aud1...` stealth addresses (or isolated HD sub-accounts) with AEAD-encrypted `14 B` `payment_id` invoice memos and `audren:` payment URIs — or send self-custodial `#fragment`-only `audb1...` PQ bearer claim links (over an E2EE channel) to recipients who do not yet have a wallet, `aud1...` address, or SOL (zero-SOL claiming via a compatible Gateway).
- **Single-Transaction Shielded DeFi (`ExecViaEscrow`, Tag 6):** Run atomic swaps across 6 aggregators (`AudrenSwapRouter`: Jupiter, DFlow, OKX, Titan, Bedrock, bloXroute with automatic 64-account CPI fallback), Kamino Lending & Yield Vaults, JitoSOL, and JLP via isolated escrow PDAs, or fund zero-dust `B_i` session wallets for stateful DeFi.
- **Zero-Indexer Sync & Built-In Disclosure (Modes 1, 2, 3):** Sync directly over ordinary Solana RPC (`CompactWalletStore`, zero indexers or background cranks); export Mode 1 single-payment receipts, Mode 2 read-only `FullViewingKey`s, and Mode 3 live ZK proofs of holdings & multi-asset portfolios (`>= X` or `>= 1` ownership with hidden exact balance for disclosed mints, verified in pure JS with zero WASM).
- **100% Optional Permissionless Gateways (`audren-gateway/v1`):** Submit directly from your own wallet, fund a one-time burner wallet (from an external SOL source or a one-time `WITHDRAW_FLAG_UNWRAP_WSOL` withdrawal paid by an already-funded wallet or Gateway) for subsequent zero-gateway spends, or route through any operator's self-hostable Gateway.

---

### Repositories

| Repository | What Lives Here |
| --- | --- |
| [**`audren-xyz/audren`**](https://github.com/audren-xyz/audren) | `#![no_std]` sBPFv3 Solana program (`v1.7.0`, OtterSec verified), `audren-core`, `#![no_std]` `audren-cpi` program CPI crate, BN254 Groth16 circuit & deterministic WASM prover, Codama & Anchor IDLs, 4 Apache-2.0 SDKs (`Rust`, [`@audren-xyz/sdk@1.7.4`](https://www.npmjs.com/package/@audren-xyz/sdk) on npm, `Swift`, `Kotlin`), `spec/test-vectors.json`, and `audren.xyz` web app |
| [**`audren-xyz/gateway`**](https://github.com/audren-xyz/gateway) | Standalone **Audren Gateway v1** (`audren-gateway/v1`) spec & OpenAPI 3.1 contract, embeddable [`@audren-xyz/gateway-core@1.1.1`](https://www.npmjs.com/package/@audren-xyz/gateway-core) (Node `>= 22.13` / Bun / Deno), 1-click Cloudflare Workers reference (`< 150 KiB` gzipped, 4 fee models, 4 opt-in middlewares, 6 operator recipes), 24-check [`@audren-xyz/gateway-conformance`](https://www.npmjs.com/package/@audren-xyz/gateway-conformance) CLI, and [`@audren-xyz/gateway-screening-publisher`](https://www.npmjs.com/package/@audren-xyz/gateway-screening-publisher) |
| [**`audren-xyz/examples`**](https://github.com/audren-xyz/examples) | Runnable quickstarts & integration examples across **Rust**, **TypeScript**, **Swift**, and **Kotlin** — the 4 language quickstarts are verified for **100% byte-for-byte canonical stdout parity** (`Rust == TypeScript == Swift == Kotlin`) in CI |

---

### Official SDKs & Program CPI

All four SDKs are verified byte-for-byte in CI against [`spec/test-vectors.json`](https://github.com/audren-xyz/audren/blob/main/spec/test-vectors.json) (and `idl/verify-idl.py` enforces parity across all 15 PDAs, `106 B` SoA memos, 11 instruction tags, and 34 error codes):

| Language | Package | Highlights & Packaging | CI Verification |
| --- | --- | --- | --- |
| **Rust & Program CPI** | [`crates/client`](https://github.com/audren-xyz/audren/tree/main/crates/client) · [`crates/audren-cpi`](https://github.com/audren-xyz/audren/tree/main/crates/audren-cpi) | Native `ark-groth16` (~90–140 ms), `CompactWalletStore` RPC sync, `audren:` URIs, `audren-bearer/v1`, Mode 1/2/3, all 11 builders + `#![no_std]` program CPI wrappers | Conformance + `ceremony verify` + 25-suite `litesvm_e2e` & `cross_sdk_litesvm` |
| **TypeScript** | [`@audren-xyz/sdk@1.7.4`](https://www.npmjs.com/package/@audren-xyz/sdk) (`packages/sdk`) | Zero-WASM core + `/prover` (`audren_circuits.wasm`) + `/worker` + `/idl`, `audren-bearer/v1`, `payment_id`/URIs, pure-JS Mode 3 verifier, `AudrenSwapRouter`, `AudrenGatewayClient`, Tx v1 | Conformance + `cross_sdk_litesvm` + examples CI |
| **Swift (iOS / macOS)** | [`packages/swift`](https://github.com/audren-xyz/audren/tree/main/packages/swift) (`AudrenSDK`) | UniFFI (`118` zero-panic exports, ~120 ms native proving) incl. `audren-bearer/v1`, `audren:` URIs, `CompactWalletStore` & Mode 3. Build `AudrenFFI.xcframework` via `scripts/build-mobile-sdks.sh ios` for `v1.7.2+` (`118` exports); Release `v1.7.0`'s prebuilt iOS device + simulator XCFramework is the `v1.7.0` `103`-function ABI (compatible with `v1.7.0`/`v1.7.1` only) | `swift test` + macOS examples parity (`Swift == Rust`) |
| **Kotlin (Android / JVM)** | [`packages/kotlin`](https://github.com/audren-xyz/audren/tree/main/packages/kotlin) (`xyz.audren.sdk`) | UniFFI + JNA (`118` zero-panic exports, ~120 ms native proving), identical FFI surface as Swift, Android `jniLibs` & JVM 21+ | `gradle test` + Linux examples parity (`Kotlin == Rust`) |

---

### Security, Ceremony & Post-Quantum Status (`Last reviewed: 2026-12-07`)

- **Pre-audit & Ceremony Provenance:** No independent third-party audit has been published yet, and upgrade/pool authority is currently a single mutable operator key (`3WzAUVNX5tm9gJWS2Y2Vg3wMnAtTm23fFX2jHaYy67bV`). Groth16 Phase 1 reuses Hermez Perpetual Powers of Tau (**54 public contributions + beacon**); Phase 2 has 2 Audren-generated contributions sealed with a public drand Quicknet + Solana Mainnet beacon ([`ceremony/transcript.json`](https://github.com/audren-xyz/audren/blob/main/ceremony/transcript.json)). Until independent contributors join and a program upgrade adopts `vk_id = 1` ([`ceremony/README.md`](https://github.com/audren-xyz/audren/blob/main/ceremony/README.md)), Phase-2 soundness relies on Audren having destroyed its contribution secrets.
- **Active On-Chain Safeguards (Pool `#0`):** Live pause-only `PoolGuardian` (`9i5Fpw4vd7YSdxfyEtnaLwPiHqrRfozkBXNo5m8cYLwV`), 7 enabled Mainnet `VaultGuard` per-mint rolling outflow caps (`216,000`-slot window across WSOL, USDC, USDT, PYUSD, EURC, JitoSOL, JLP), 1-tx `PAUSE_HARD_FREEZE = 2`, permissionless `TripSoundnessCanary` (`Tag 9`), and pause-exempt `ArchiveRoot` (`Tag 10`) — full register in [`docs/DEPLOYMENTS.md`](https://github.com/audren-xyz/audren/blob/main/docs/DEPLOYMENTS.md).
- **Post-Quantum Boundaries:** Note ownership (`Poseidon`/`HKDF`), the Depth-20 Merkle tree, `v1.6.0+` static self-memos, `v1.7.2+` static `audren-bearer/v1` bearer memos (`nk`-keyed ChaCha20-Poly1305, confidentiality independent of recipient X25519 ECDH; self-owned/bearer dynamic `AUD1DYN1`/`AUD1RFD1` outputs use `nk`-derived XOR masks stamped on-chain while third-party dynamic deposits use X25519 ECDH; send `#audb1...` links over an E2EE channel), strict HRW decoys, `nk-v2` IndexedDB caches, past Groth16 proof privacy (formal ZK relative to public tx fields with fresh 32-byte CSPRNG randomness), and `TLS 1.3` with `X25519MLKEM768` preferred for supporting clients over `Let's Encrypt YE2` `P-384` CA chains are already hash-based, symmetric, hybrid PQ, or zero-knowledge today. Classical BN254 soundness is bounded on-chain by the pool-loss containment safeguards above (`VaultGuard` on configured mints, `PoolGuardian`, `PAUSE_HARD_FREEZE`, `TripSoundnessCanary`) plus a mutable upgrade authority preserving conditional Merkle recovery into a future PQ Audren v2; classical third-party X25519 memos, edge leaf certs, and Solana L1 `Ed25519` remain separate boundaries governed by client/edge/L1 migration paths ([`docs/CRYPTOGRAPHIC_RESPONSE.md`](https://github.com/audren-xyz/audren/blob/main/docs/CRYPTOGRAPHIC_RESPONSE.md)).

---

### On-Chain Coordinates & Links

- **App & Docs:** [audren.xyz](https://audren.xyz) · [Wallet & Sandbox](https://audren.xyz/demo/) · [Gateways Builder](https://audren.xyz/gateways/) · [Architecture](https://audren.xyz/architecture/) · [Developers](https://audren.xyz/developers/) · [Compare](https://audren.xyz/compare/) · [FAQ](https://audren.xyz/faq/)
- **AI Agent Specs:** [`audren.xyz/llms.txt`](https://audren.xyz/llms.txt) · [`audren.xyz/llms-full.txt`](https://audren.xyz/llms-full.txt)
- **Solana Mainnet & Devnet:** Program [`AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3`](https://explorer.solana.com/address/AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3) · Pool `#0` [`5Bvt5f5QMfsVb9TyX8bzkRMvAX6JSWwRtnymGveF9U3G`](https://explorer.solana.com/address/5Bvt5f5QMfsVb9TyX8bzkRMvAX6JSWwRtnymGveF9U3G) · `GlobalRootHistory` [`249YJTuRtiKAnh346Tc18kF9bHrktdrTzyJMtvUKUgC7`](https://explorer.solana.com/address/249YJTuRtiKAnh346Tc18kF9bHrktdrTzyJMtvUKUgC7)
- **Verification:** [Verified Build](https://explorer.solana.com/address/AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3/verified-build) · [OtterSec Status](https://verify.osec.io/status/AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3) · [Program IDL](https://explorer.solana.com/address/AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3/idl) · [Security Metadata](https://explorer.solana.com/address/AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3/security)
- **Optional Reference Gateways:** Mainnet [`gateway.audren.xyz/v1/info`](https://gateway.audren.xyz/v1/info) · Devnet [`devnet-gateway.audren.xyz/v1/info`](https://devnet-gateway.audren.xyz/v1/info)
- **Security Contact:** `security@audren.xyz` · [`audren.xyz/.well-known/security.txt`](https://audren.xyz/.well-known/security.txt) · [`SECURITY.md`](https://github.com/audren-xyz/.github/blob/main/SECURITY.md)
