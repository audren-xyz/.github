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
  <a href="https://github.com/audren-xyz/audren/releases/tag/v2.0.0"><img src="https://img.shields.io/badge/Mainnet-v2.0.0-121210" alt="Mainnet Release v2.0.0" /></a>
  <a href="https://explorer.solana.com/address/AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3/verified-build"><img src="https://img.shields.io/badge/Solana%20Verified%20Build-sBPFv3-184433" alt="Solana Verified Build" /></a>
  <a href="https://github.com/audren-xyz/audren/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-434039" alt="Apache-2.0 License" /></a>
</p>

**Composable shielded primitives on Solana: private transfers, arbitrary DeFi CPI, on-chain program CPI, and live ZK proofs of holdings.**

Audren (`v2.0.0`, `PROTOCOL_VERSION = 2`) is an open-source (Apache-2.0), self-custodial, zero-crank Multi-Asset Shielded Pool primitive on Solana. Native SOL, Classic SPL tokens, and transferable Token-2022 mints share one unified `H = 26` Regular Redundant Binary Forest (`52` peaks, `100,663,295` bundle capacity) verified in a single Solana Transaction v1 (`0x81`, `4,096 B`) via client-side `192 B` BLS12-381 Groth16 proofs (`27,166` R1CS, HorizenLabs `Poseidon2(t=3)`) and hybrid PQ CFRG X-Wing (`ML-KEM-768 + X25519`) recipient memos with zero wrapper tokens, zero protocol fees, and instant inline spendability on confirmation.

Hash-based note ownership, hybrid post-quantum confidentiality for supported recipient memos, and classical BLS12-381 spend soundness.

- **Private Payments, Dual `aud1`/`audpq1` Addresses & Portable Bearer Links (`audren-bearer/v2`):** Send Native SOL, classic SPL, or supported transferable Token-2022 tokens to compact `aud1...` (on-chain `KemKeyRegistry`-backed) or zero-RPC `audpq1...` stealth addresses with AEAD-encrypted `14 B` `payment_id` invoice memos, `1,120 B` X-Wing hybrid PQ capsules for third-party recipients (`0 B` KEM overhead on self-owned memos), and `#fragment`-only `audb1...` bearer claim links with PQ-symmetric memos.
- **Unopinionated Outbound & Inbound Program Composability (`ExecViaEscrow` `0x15` + `#![no_std]` `audren-cpi`):** Execute atomic 1-transaction CPI calls into **any** compatible Solana program via 16 isolated `audren_pq1_escrow` PDAs (with lossless `EXEC_FLAG_REFUND_LEFTOVER`, `EXEC_FLAG_ZERO_OUTPUT`, native SOL legs, and Token-2022 `TransferHook` separation) — or CPI inbound into Audren from your own Solana program via `#![no_std]` `audren-cpi`. Reference Mainnet integrations ship for 6-aggregator swaps (`AudrenSwapRouter`: Jupiter, DFlow, OKX, Titan, Bedrock, bloXroute), Kamino Lending & Yield Vaults, JitoSOL, JLP, and zero-dust `DefiSessionKeypair` sessions.
- **Zero-Indexer Sync & Built-In Disclosure (Modes 1, 2, 3):** Sync directly over ordinary Solana RPC (`CompactWalletStore`, zero indexers or background cranks); export Mode 1 single-payment receipts, Mode 2 read-only `FullViewingKey`s (`spend_pk + nk + xwing_seed`), and Mode 3 live BLS12-381 ZK proofs of holdings & multi-asset portfolios (`audren-balance-proof/v2`, verified in pure JS `@noble/curves/bls12-381` with zero WASM).
- **100% Optional Permissionless Gateways (`audren-gateway/v1`):** Submit single-tx Transaction v1 (`0x81`) payloads directly from your own wallet, fund a one-time burner wallet for subsequent zero-gateway spends, or route through any operator's self-hostable Gateway.

---

### Repositories

| Repository | What Lives Here |
| --- | --- |
| [**`audren-xyz/audren`**](https://github.com/audren-xyz/audren) | `#![no_std]` sBPFv3 Solana program (`v2.0.0`, OtterSec verifiable-build attested — reproducible ELF match, not a third-party audit), `audren-core`, `#![no_std]` `audren-cpi` program CPI crate, BLS12-381 Groth16 circuit (`27,166` R1CS) & deterministic WASM prover, Codama & Anchor IDLs, 4 Apache-2.0 SDKs (`Rust`, [`@audren-xyz/sdk@2.0.31`](https://www.npmjs.com/package/@audren-xyz/sdk) on npm, `Swift`, `Kotlin`), `spec/test-vectors.json`, empirical [`docs/ENGINEERING_REVIEW.md`](https://github.com/audren-xyz/audren/blob/main/docs/ENGINEERING_REVIEW.md), and `audren.xyz` web app |
| [**`audren-xyz/gateway`**](https://github.com/audren-xyz/gateway) | Standalone **Audren Gateway v1** (`audren-gateway/v1`) spec & OpenAPI 3.1 contract, embeddable [`@audren-xyz/gateway-core@2.0.26`](https://www.npmjs.com/package/@audren-xyz/gateway-core) (Node `>= 22.13` / Bun / Deno), 1-click Cloudflare Workers reference (`< 150 KiB` gzipped, 4 fee models, 4 opt-in middlewares, `TRUSTED_TARGET_PROGRAMS`, advertised `policy.allowedPreIxRules`, 6 operator recipes), 24-check [`@audren-xyz/gateway-conformance`](https://www.npmjs.com/package/@audren-xyz/gateway-conformance) CLI, and [`@audren-xyz/gateway-screening-publisher`](https://www.npmjs.com/package/@audren-xyz/gateway-screening-publisher) |
| [**`audren-xyz/examples`**](https://github.com/audren-xyz/examples) | Runnable quickstarts, vendor-neutral `custom-escrow-cpi`, & integration examples across **Rust**, **TypeScript**, **Swift**, and **Kotlin** — the 4 language quickstarts are verified for **100% byte-for-byte canonical stdout parity** (`Rust == TypeScript == Swift == Kotlin`) in CI |

---

### Official SDKs & Program CPI

All four SDKs are verified byte-for-byte in CI against [`spec/test-vectors.json`](https://github.com/audren-xyz/audren/blob/main/spec/test-vectors.json) (and `idl/verify-idl.py` enforces parity across all 18 `audren_pq1_*` PDAs, 14 `AUDQ*` accounts, 10 instruction tags `0x10..=0x19`, and 42 error codes `6000..=6041`):

| Language | Package | Highlights & Packaging | CI Verification |
| --- | --- | --- | --- |
| **Rust & Program CPI** | [`crates/client`](https://github.com/audren-xyz/audren/tree/main/crates/client) · [`crates/audren-cpi`](https://github.com/audren-xyz/audren/tree/main/crates/audren-cpi) | Native `ark-bls12-381` Groth16, X-Wing KEM, `CompactWalletStore` RPC sync + `SubrootMerkleCache`, `audren:` URIs, `audren-bearer/v2`, Mode 1/2/3, all 10 builders + `#![no_std]` program CPI wrappers | Conformance + `ceremony verify` + sBPFv3 `litesvm_e2e` & `cross_sdk_litesvm` |
| **TypeScript** | [`@audren-xyz/sdk@2.0.31`](https://www.npmjs.com/package/@audren-xyz/sdk) (`packages/sdk`) | Zero-WASM core + `/prover` (`audren_circuits.wasm`) + `/worker` + `/idl`, X-Wing KEM, `audren-bearer/v2`, pure-JS BLS12-381 Mode 3 verifier, `SubrootMerkleCache`, custom `ExecViaEscrow` CPI, `checkGatewayPreIxCompatibility`, `AudrenSwapRouter`, `AudrenGatewayClient`, Tx v1 (`0x81`, `SIMD-0742` ready) | Conformance + `cross_sdk_litesvm` + examples CI |
| **Swift (iOS / macOS)** | [`packages/swift`](https://github.com/audren-xyz/audren/tree/main/packages/swift) (`AudrenSDK`) | UniFFI (`138` zero-panic exports, native BLS12-381 proving & X-Wing KEM) incl. `ExecViaEscrow`, `audren-bearer/v2`, `audren:` URIs, `CompactWalletStore` + `SubrootMerkleCache`, & Mode 3 | `swift test` + macOS examples parity (`Swift == Rust`) |
| **Kotlin (Android / JVM)** | [`packages/kotlin`](https://github.com/audren-xyz/audren/tree/main/packages/kotlin) (`xyz.audren.sdk`) | UniFFI + JNA (`138` zero-panic exports, native BLS12-381 proving & X-Wing KEM), identical FFI surface as Swift, Android `jniLibs` & JVM 21+ | `gradle test` + Linux examples parity (`Kotlin == Rust`) |

---

### Security, Ceremony & Post-Quantum Status (`Last reviewed: 2026-12-11`)

- **Pre-audit & Ceremony Provenance:** No independent third-party audit has been published yet. Groth16 Phase 1 reuses Zcash `phase1radix2m15` Powers of Tau over BLS12-381 (87 public contributors + Bitcoin beacon #88); Phase 2 has Audren-generated contributions sealed with a public drand Quicknet + Solana finalized slot random beacon ([`ceremony/transcript.json`](https://github.com/audren-xyz/audren/blob/main/ceremony/transcript.json)). Until independent contributors join, the program binary is upgraded to embed the new verifying key slot, and an in-place timelocked `UpdatePool(RotateVk)` activates it, Phase-2 soundness relies on Audren having destroyed its contribution secrets. The Solana BPF Loader program upgrade authority stays mutable under the direct operator keypair (planned for hardware / PQ PDA multisig; selective on-chain timelocks govern `PoolState` admin actions).
- **Active On-Chain Safeguards (Pool `#0`, per [`docs/DEPLOYMENTS.md`](https://github.com/audren-xyz/audren/blob/main/docs/DEPLOYMENTS.md) & [`docs/ENGINEERING_REVIEW.md`](https://github.com/audren-xyz/audren/blob/main/docs/ENGINEERING_REVIEW.md)):** Selective timelock for security-weakening `PoolState` admin actions (`Unpause`, `LoosenVaultGuard`, `ReduceDelay`, `RotateVk`, `SetGuardian`, `AcceptAuthority`, `RenounceAuthority`), instant `PoolGuardian` escalation (`0 -> 1 -> 2`) and timelock-queue cancellation (auto-revoked on `AcceptAuthority`), tight per-mint `VaultGuard` per-instruction (`max_single_tx`) and continuous token-bucket outflow (`max_outflow` over `216,000` slots, `~12.0 h` at nominal `200 ms` slots / `~12.8 h` at observed `213 ms` Mainnet cadence) caps on configured mints (7 Mainnet mints & 2 Devnet mints; Mainnet PYUSD is currently rejected on-chain due to active `PermanentDelegate`), 1-tx `PAUSE_HARD_FREEZE = 2`, permissionless `TripSoundnessCanary` (`0x18`), and pause-exempt dual-root `ArchiveRoot` (`0x19` anchoring the latest `slot_ring` tip or any retained `epoch_ring` entry with both BLS12-381 `A_global` and `sha256_root_32B`).
- **Post-Quantum Boundaries:** Hash-based note ownership, hybrid post-quantum confidentiality for supported recipient memos, and classical BLS12-381 spend soundness. Note ownership (`Poseidon2`/HKDF), the unified `H = 26` forest, third-party X-Wing hybrid PQ memos (`ML-KEM-768 + X25519`), static self-memos & `audren-bearer/v2` bearer memos (`nk`-keyed ChaCha20-Poly1305), strict HRW decoys, `nk-pq1` IndexedDB caches, past Groth16 proof privacy, and `TLS 1.3` key exchange via `X25519MLKEM768` (`RFC 10024` preferred for supporting clients; classical `X25519` fallback when needed, with classical automated 90-day ECDSA `P-256` leaf certificates over `Let's Encrypt YE2` `P-384` CA chains) are hash-based, symmetric, hybrid PQ, or zero-knowledge today. Classical BLS12-381 spend soundness is treated as an interim curve bounded by the containment safeguards above plus dual-root `sha256_root_32B` archival readiness for rehearsed future STARK cutover; Solana L1 Ed25519 signatures remain governed by Solana's Q1 2027 PQ Key Registry / Native Recovery Keys, `SIMD-0742` (`8,192 B` Tx v1), draft `SIMD-0759` typed PQ signers, and end-2027 `Quantumglow` ([`docs/CRYPTOGRAPHIC_RESPONSE.md`](https://github.com/audren-xyz/audren/blob/main/docs/CRYPTOGRAPHIC_RESPONSE.md)).

---

### On-Chain Coordinates & Links

- **App & Docs:** [audren.xyz](https://audren.xyz) · [Wallet & Sandbox](https://audren.xyz/demo/) · [Gateways Builder](https://audren.xyz/gateways/) · [Architecture](https://audren.xyz/architecture/) · [Developers](https://audren.xyz/developers/) · [Compare](https://audren.xyz/compare/) · [FAQ](https://audren.xyz/faq/)
- **AI Agent Specs:** [`audren.xyz/llms.txt`](https://audren.xyz/llms.txt) · [`audren.xyz/llms-full.txt`](https://audren.xyz/llms-full.txt)
- **Solana Mainnet & Devnet (Pool `#0`):** Program [`AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3`](https://explorer.solana.com/address/AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3) · Pool `#0` [`haGLF1kLnLNZ2Km2GMVDWvqAgJUf8r36aKxMiiPegPH`](https://explorer.solana.com/address/haGLF1kLnLNZ2Km2GMVDWvqAgJUf8r36aKxMiiPegPH) · `GlobalRootHistory` [`CYEmGCa5K5bqPZnthwmea9gxn7m3hkG3tKLjoFf2ysVY`](https://explorer.solana.com/address/CYEmGCa5K5bqPZnthwmea9gxn7m3hkG3tKLjoFf2ysVY) · `TreeState` [`5ruVXDhuhbnZTeRFYcQKCEvaD6vCvmDqYQavZjfNGFFz`](https://explorer.solana.com/address/5ruVXDhuhbnZTeRFYcQKCEvaD6vCvmDqYQavZjfNGFFz)
- **Verification:** [Verified Build](https://explorer.solana.com/address/AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3/verified-build) · [OtterSec Status](https://verify.osec.io/status/AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3) · [Program IDL](https://explorer.solana.com/address/AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3/idl) · [Security Metadata](https://explorer.solana.com/address/AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3/security)
- **Optional Reference Gateways:** Mainnet [`gateway.audren.xyz/v1/info`](https://gateway.audren.xyz/v1/info) · Devnet [`devnet-gateway.audren.xyz/v1/info`](https://devnet-gateway.audren.xyz/v1/info)
- **Security Contact:** `security@audren.xyz` · [`audren.xyz/.well-known/security.txt`](https://audren.xyz/.well-known/security.txt) · [`SECURITY.md`](https://github.com/audren-xyz/.github/blob/main/SECURITY.md)
