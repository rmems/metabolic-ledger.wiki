# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## GitHub Actions (`ci.yml`)

Matrix: **ubuntu-latest, windows-latest, macos-latest**

- `cargo fmt --check`
- `cargo clippy --all-targets --all-features -- -D warnings`
- `cargo build --all-features`
- `cargo test --all-features`

## Azure Pipelines

Same cargo checks on Linux / Windows / macOS (`azure-pipelines.yml`) for DevOps parity.

## Docker

- `Dockerfile`: rust:1.88-bookworm, optional `FEATURES=sentry`
- `docker.yml`: buildx → **ghcr.io/limen-neural/metabolic-ledger** (push on main)

## Local

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
```

Property tests (proptest) live in `wallet.rs` for Kelly / summary invariants.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `91822f8` (main)*
