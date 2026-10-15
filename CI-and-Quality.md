# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## GitHub Actions (`ci.yml`)

Matrix: **ubuntu-latest, windows-latest, macos-latest** · toolchain `dtolnay/rust-toolchain` pinned by SHA, **stable** channel (no MSRV pin)

- `cargo fmt --check`
- `cargo clippy --all-targets --all-features -- -D warnings`
- `cargo build --all-features`
- `cargo test --all-features`

## Azure Pipelines

Same cargo checks on Linux / Windows / macOS (`azure-pipelines.yml`) for DevOps parity.

## Docker

- `Dockerfile`: rust:1.88-bookworm, optional `FEATURES=sentry`
- `docker.yml`: buildx → **ghcr.io/rmems/metabolic-ledger** (push on `main`; PRs build without logging in or pushing).
  GHCR-only: the Docker Hub login was removed, and no `docker.io` images are configured.
  The namespace moved from `ghcr.io/limen-neural/...` in PR #24 after the repo transfer to `rmems`
  ([docs/transfer-hygiene.md](https://github.com/rmems/metabolic-ledger/blob/37f626f/docs/transfer-hygiene.md)). That doc says GHCR publication under the new name still has to be checked separately.

## Static analysis

Qodana CI checks were added (#21) and then removed (#23, 2026-09-12) after
the JetBrains Qodana Cloud membership expired. There is currently no
DeepSource configuration (`.deepsource.toml`) or Qodana workflow in this repo;
CI is GitHub Actions + Azure Pipelines only.

## Local

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
```

Property tests (proptest) live in `wallet.rs` for Kelly / summary invariants.

## Paper-accounting tests (#28)

- Ten unit tests in `src/paper.rs` (hand-math buy / partial / full close, typed short and over-sell errors, idempotent duplicate fill, zero-PnL non-fills, byte-stable snapshot, no mutation on failed validation, basis with `qty_scale > 1`, negative-basis floor, buy rebate larger than notional, other-instrument rejection) and `policy_does_not_claim_to_be_accounting` in `src/policy.rs`.
- `tests/parity_harness.rs`: replays every `fixtures/v1/*.json` (`metabolic-ledger.parity.v1`) through `PaperLedger`, checks byte-stable replays, and checks that realized PnL never reads ATP / Kelly. See [Parity Harness](Parity-Harness).

---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for PaperLedger / parity harness (#28) and the rmems transfer (#24); earlier refresh by KAI*
*Package tip reference: `37f626f` (main, through PR #28)*
