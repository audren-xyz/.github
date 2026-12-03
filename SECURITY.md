# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in any Audren repository (`audren-xyz/audren`, `audren-xyz/gateway`, `audren-xyz/examples`, BN254 Groth16 circuit, SDKs, Audren Gateway, bundled relayer, or web application), please report it privately to:

- **Email:** `security@audren.xyz`
- **RFC 9116 `security.txt`:** [`https://audren.xyz/.well-known/security.txt`](https://audren.xyz/.well-known/security.txt)
- **Preferred language:** English (`en`)

Please include:
- Affected repository, component, commit hash, tag, or deployed address (`AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3`)
- Clear reproduction steps, proof-of-concept transaction or test case, and impact assessment
- Any suggested remediation if known

Do not open public GitHub issues or disclose active vulnerabilities publicly before coordinated remediation.

## In-Scope Components

- `audren-xyz/audren` — on-chain sBPFv3 Solana program (`program/`), `crates/audren-core/` (`14` PDAs, `10` instruction tags, `34` errors), `crates/audren-circuits/` (`17,861` R1CS BN254 Groth16 & WASM prover), `crates/client/`, `crates/audren-ffi/` (`86` synced zero-panic UniFFI exports: `71` fallible `Result` + `15` infallible), `@audren-xyz/sdk` (`packages/sdk/`), `AudrenSDK` (`packages/swift/`), `xyz.audren.sdk` (`packages/kotlin/`), bundled multi-cluster relayer (`apps/relay/`), and web application (`apps/web/`, including `nk-v2` AES-256-GCM IndexedDB cache, PQ symmetric self-memos, Mode 3 ZK holdings prover/verifier, `/gateways/` policy builder, and Worker RPC/6-aggregator swap proxy)
- `audren-xyz/gateway` — standalone Audren Gateway v1 (`audren-gateway/v1`) Cloudflare Workers reference (`cloudflare/`, including opt-in GeoIP, fail-closed `JWT_ALLOWED_ALGS` / SHA-256 API keys & signed OFAC screening), 24-check conformance CLI (`@audren-xyz/gateway-conformance`), and Ed25519 signed screening publisher (`@audren-xyz/gateway-screening-publisher`)
- `audren-xyz/examples` — official 4-language runnable integrations consuming the Audren SDKs

## Deployment Status & Boundaries

- **Groth16 ceremony provenance & pre-audit status:** `AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3` verifies proofs under BGM17 Groth16 ceremony keys anchored to the official Hermez Perpetual Powers of Tau (`powersOfTau28_hez_final_15.ptau`, 54 public contributions plus a beacon) + two Audren-generated Phase-2 contributions + live drand Quicknet (`#34194203`) & Solana Mainnet finalized slot `472705896` blockhash beacon ([`ceremony/transcript.json`](https://github.com/audren-xyz/audren/blob/main/ceremony/transcript.json)). Until an independent contributor joins, Phase-2 soundness relies on Audren having destroyed its contribution secrets. Additional community Phase-2 contributions remain open (adopted only through a program upgrade). The program is pre-audit and upgradeable by a single operator key (`3WzAUVNX5tm9gJWS2Y2Vg3wMnAtTm23fFX2jHaYy67bV`, not a multisig); any decision to transfer or revoke the upgrade authority will be announced separately.
- **On-chain & web security metadata:** Canonical security metadata is published on-chain via Solana Program Metadata (`ProgM6JCCvbYkfKqJYHePx4xxSUSqJp7rh8Lyv7nk7S`, seed `"security"`, PDA `GU7K3e7p8zUHoKQuQ1fidi9atxQc3UN1e3Q1Xomzs2Lj`) from [`idl/security.json`](https://github.com/audren-xyz/audren/blob/main/idl/security.json), embedded directly in the sBPFv3 binary as a `.security.txt` section, and served on the web at `https://audren.xyz/.well-known/security.txt`.
- **Reproducible verified builds:** Mainnet releases are built deterministically in the Solana Foundation `solana-verifiable-build` Docker container (`Agave 4.3.0`, `platform-tools v1.57`, `sBPFv3`) and attested on-chain via the Otter Verify PDA (`FUQpuou8R4iDA5iMVTZiCB6X8uMdWdhSXxgo85Viv4Qt`, program `verifycLy8mB96wd9wqq3WDXQwM4oU6r42Th37Db9fC`) and [`verify.osec.io`](https://verify.osec.io/status/AUDRBK6kVkQoEGm3EB7swd34SUPqrHZeNEkB5vZWVSv3).
- **Intentional public boundaries (not vulnerabilities):** Unified public deposits (`Tag 3 Deposit`), public withdrawals (`Tag 5 Transact` with `ASSET_MODE_PUBLIC`, including `WITHDRAW_FLAG_UNWRAP_WSOL`), external DeFi CPI execution (`Tag 6 ExecViaEscrow`), authority/guardian pause toggles (`Tag 7 SetPaused`: `PAUSE_SOFT` keeps full exits pause-immune, while `PAUSE_HARD_FREEZE` halts all value movement during an active BN254 soundness emergency) and permissionless soundness canary trips (`Tag 9 TripSoundnessCanary`), per-mint `VaultGuard` outflow rate limits, stateful DeFi positions opened by deterministic `DefiSessionKeypair` wallets, transaction fee payers, optional 1-input vs 2-input arity selection, Mode 3 (`audren-balance-proof/v1`) backing note nullifier(s) disclosed to verifiers for live `NullifierPDA` unspentness checks (rotate the note via a private self-transfer to isolate future spends), and gateway/RPC network metadata are documented public boundaries. See [`ARCHITECTURE.md`](https://github.com/audren-xyz/audren/blob/main/ARCHITECTURE.md#5-privacy-boundaries-and-effective-anonymity) for the complete threat model and [`CRYPTOGRAPHIC_RESPONSE.md`](https://github.com/audren-xyz/audren/blob/main/docs/CRYPTOGRAPHIC_RESPONSE.md) for the cryptographic incident response runbook.
