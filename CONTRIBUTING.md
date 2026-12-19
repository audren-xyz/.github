# Contributing to Audren

Thank you for contributing to Audren! All code in `audren-xyz` is Apache-2.0.

## Standards

1. **Zero Elliptic-Curve Spend Proofs & `0 B` Setup:** Never introduce pairing/curve SNARK crates or ceremony `.pk`/`.upk` files.
2. **Cross-Language Parity:** Any wire or cryptographic change must keep `spec/test-vectors.json` (`audren-test-vectors/v1`) passing across Rust, UniFFI, TypeScript, Swift, and Kotlin.
3. **Open-Source Hygiene:** Never commit private RPC URLs, keypairs, `.dev.vars`, `wrangler.prod.jsonc`, or Cloudflare `account_id`s.
4. **Empirical Verification:** In `audren-xyz/audren`, run `python3 idl/verify-idl.py` and the full test suites before opening a pull request; in `audren-xyz/gateway` and `audren-xyz/examples`, run each repository's full test suite (`pnpm -r test` / `pnpm test` / language quickstarts).
