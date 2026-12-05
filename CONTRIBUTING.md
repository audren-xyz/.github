# Contributing to Audren

Thank you for contributing to Audren! Every repository under [`audren-xyz`](https://github.com/audren-xyz) enforces strict zero-drift checks, cross-language conformance, and empirical verification in CI.

## Core Protocol & 4 Official SDKs (`audren-xyz/audren`)

See [`audren-xyz/audren/CONTRIBUTING.md`](https://github.com/audren-xyz/audren/blob/main/CONTRIBUTING.md) and [`AGENTS.md`](https://github.com/audren-xyz/audren/blob/main/AGENTS.md). Requires **Rust `1.97.1`** (`rust-toolchain.toml`), **Agave `4.3.0`** / **platform-tools `v1.57`** (`--arch v3`), **Python `>= 3.11`**, **Node `22+`**, and **`pnpm 10`** (plus **JDK `21` + Gradle `9.7.1`** with no `./gradlew` wrapper for Kotlin, and **macOS 13+ / Swift `5.10`** for Swift). Before opening a PR (in cold-start order):

1. **Zero-drift & script syntax checks:** Run `python3 idl/verify-idl.py` (verifies Codama/Anchor IDLs, all 4 SDKs, all 103 synced UniFFI exports + `<REDACTED>` redaction, WASM/PK/worker cache-buster pins, `spec/test-vectors.json`, docs, and toolchain pins), plus `bash -n scripts/upgrade-program.sh && bash -n scripts/build-mobile-sdks.sh`, `python3 -m py_compile scripts/build-sbf.py idl/generate-idl.py idl/verify-idl.py`, and `node --check scripts/live-cluster-e2e.mjs`.
2. **Rust isolated sBPFv3 manifests, circuits, ceremony & host workspace:** Run `cargo check`, `cargo clippy -- -D warnings`, and `cargo test` across `program/Cargo.toml` (default and `--features no-entrypoint`), `crates/audren-cpi/Cargo.toml` (default and `--no-default-features`), `tests/mock-router/Cargo.toml`, `tests/mock-hook/Cargo.toml`, `tests/mock-cpi-caller/Cargo.toml`, and `--workspace --tests`; run `cargo test -p audren-core`, `cargo test -p audren-circuits --release`, `cargo run -p audren-circuits --release --bin ceremony -- verify --transcript ceremony/transcript.json --pk crates/audren-circuits/params/audren_joinsplit.pk --vk-rs program/src/vk_generated.rs`, `cargo test -p audren-client --release --lib`, `cargo test -p audren-client --release --test conformance_vectors`, and `cargo test -p audren-ffi --release --test conformance_ffi`.
3. **TypeScript SDK, Relayer template & Web App (+ Wrangler dry-runs):** Run `pnpm --dir packages/sdk install --frozen-lockfile && pnpm --dir packages/sdk typecheck && pnpm --dir packages/sdk test` (builds local `dist/` required by `cross_sdk_litesvm` and cluster scripts; `apps/web` and `apps/relay` consume published `@audren-xyz/sdk` from npm), then run `typecheck`/`test`/`check`/`e2e:audit` and `wrangler deploy --dry-run` on `apps/relay` and `apps/web`.
4. **Mobile SDKs & deterministic sBPFv3 LiteSVM E2E:** Build `cargo build -p audren-ffi --release` and run `swift test --package-path packages/swift` (macOS 13+ / Swift `5.10`) and `gradle -p packages/kotlin test --rerun-tasks` (JDK `21` + Gradle `9.7.1`); when touching on-chain code, build deterministic sBPFv3 ELFs into `target/deploy/` (`scripts/build-sbf.py`) and run `cargo test -p audren-client --release --test litesvm_e2e -- --nocapture` (24 suites) and `cargo test -p audren-ffi --release --test cross_sdk_litesvm -- --nocapture`.

## Standalone Audren Gateway v1 (`audren-xyz/gateway`)

See [`audren-xyz/gateway/AGENTS.md`](https://github.com/audren-xyz/gateway/blob/main/AGENTS.md). Before opening a PR:

1. Keep `cloudflare/` 100% standalone (`< 150 KiB` gzipped Worker bundle, zero `file:`/`workspace:` imports, Mainnet starter defaults in `wrangler.jsonc`, strict Solana transaction & priority fee terminology).
2. Pass the full `cloudflare/` firewall/guard/hook/pricing test suite (`pnpm --dir cloudflare typecheck && pnpm --dir cloudflare test`), `packages/gateway-core` runtime-agnostic tests, `@audren-xyz/gateway-conformance` checks, and `tools/screening-publisher` tests.

## Standardized 4-Language Examples (`audren-xyz/examples`)

See [`audren-xyz/examples/AGENTS.md`](https://github.com/audren-xyz/examples/blob/main/AGENTS.md). Before opening a PR:

1. Never duplicate PDA seeds, account offsets, instruction layouts, or `JUPITER_CPI_EXCLUDED_DEXES` — always import the official SDKs.
2. Keep all 4 `quickstart` examples (`rust`, `typescript`, `swift`, `kotlin`) 100% byte-for-byte identical in canonical stdout (`diff -u` enforced in CI on Linux & macOS).

## Security, Code of Conduct & Licensing

- **Security issues:** Report privately to `security@audren.xyz` — see [`SECURITY.md`](./SECURITY.md).
- **Code of Conduct:** See [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md).
- **Secrets:** Never commit keypairs (`hot-payer.json`, `gateway-payer.json`), local credential directories, `.npmrc` token files, `wrangler.prod.jsonc`, `wrangler.{mainnet,devnet}.jsonc`, `.dev.vars`, private RPC URLs, or operator configs.
- **License:** All contributions are licensed under Apache-2.0.
