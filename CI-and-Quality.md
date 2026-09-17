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
- `docker.yml`: buildx → **ghcr.io/limen-neural/metabolic-ledger** (push on main).
  GHCR-only: the Docker Hub login was removed from the workflow (the image
  namespace in the workflow metadata is still `ghcr.io/limen-neural/...`;
  no `docker.io` images are configured).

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

---

*Last updated: September 16, 2026*
*Updated by: KAI*
*Package tip reference: `62d78a2` (main, through PR #23)*
