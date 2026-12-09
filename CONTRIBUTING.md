# Contributing to Audren

Thank you for contributing to Audren! The code repositories under [`audren-xyz`](https://github.com/audren-xyz) (`audren`, `gateway`, `examples`) enforce strict zero-drift verification, cross-language conformance, artifact-level zero-BN254 CI gates, and automated CI checks.

## Repositories & Contribution Guides

| Repository | Guide & Required Checks |
| --- | --- |
| [**`audren-xyz/audren`**](https://github.com/audren-xyz/audren) | Read [`CONTRIBUTING.md`](https://github.com/audren-xyz/audren/blob/main/CONTRIBUTING.md) and [`AGENTS.md`](https://github.com/audren-xyz/audren/blob/main/AGENTS.md). Run `python3 idl/verify-idl.py` (IDLs, 4 SDKs, `124` UniFFI exports + `<REDACTED>` overrides, WASM/PK/UPK pins, zero-BN254 gate, docs), Rust clippy/tests across all manifests, `packages/sdk` + `apps/{relay,web}` checks & Wrangler dry-runs, Swift/Kotlin conformance (`swift test` / `gradle test`), and sBPFv3 `litesvm_e2e` + `cross_sdk_litesvm` when touching on-chain code. |
| [**`audren-xyz/gateway`**](https://github.com/audren-xyz/gateway) | Read [`CONTRIBUTING.md`](https://github.com/audren-xyz/gateway/blob/main/CONTRIBUTING.md) and [`AGENTS.md`](https://github.com/audren-xyz/gateway/blob/main/AGENTS.md). Keep `cloudflare/` 100% standalone (`< 150 KiB` gzipped, zero `file:`/`workspace:` imports, Mainnet starter defaults in `wrangler.jsonc`, strict Solana fee terminology) and pass tests across `cloudflare/`, `packages/gateway-core/`, `spec/conformance/` (24 checks), and `tools/screening-publisher/`. |
| [**`audren-xyz/examples`**](https://github.com/audren-xyz/examples) | Read [`AGENTS.md`](https://github.com/audren-xyz/examples/blob/main/AGENTS.md). Always import official SDKs (zero hand-rolled wire constants) and keep all 4 language quickstarts (`rust`, `typescript`, `swift`, `kotlin`) 100% byte-for-byte identical in canonical stdout (`diff -u` enforced in CI). |

## Pinned Toolchains (Matched to CI)

- **Rust:** `1.97.1` (`rust-toolchain.toml`) · **Agave / sBPFv3:** `4.3.0`, platform-tools `v1.57`, `--arch v3`
- **Node.js & pnpm:** Node `22+` (`>= 22.13` for `gateway`) and **`pnpm 10`** (`CI=1 npx --yes pnpm@10`)
- **Python:** `>= 3.11` · **Kotlin / JVM:** JDK `21` + Gradle `9.7.1` (no `./gradlew` wrapper) · **Swift:** macOS `13+` / Swift `5.10`

## Security, Code of Conduct & Hygiene

- **Security issues:** Report privately to `security@audren.xyz` — see [`SECURITY.md`](./SECURITY.md). Do not open public issues for unpatched vulnerabilities.
- **Code of Conduct:** See [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md).
- **Secrets:** Never commit keypairs (`hot-payer.json`, `gateway-payer.json`), local credential directories, `.npmrc` token files, `wrangler.prod.jsonc`, `wrangler.{mainnet,devnet}.jsonc`, `.dev.vars`, private RPC URLs, or Cloudflare `account_id`s.
- **License:** All contributions are licensed under Apache-2.0.
