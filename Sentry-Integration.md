# Sentry Integration

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Optional feature **`sentry`** (sentry-rust **0.48**).

## Enable

```toml
[dependencies]
metabolic-ledger = { git = "https://github.com/rmems/metabolic-ledger", features = ["sentry"] }
```

## Initialize via re-export

When the feature is on, the crate re-exports Sentry as `metabolic_ledger::sentry`:

```rust
#[cfg(feature = "sentry")]
let _guard = metabolic_ledger::sentry::init((
    std::env::var("SENTRY_DSN").unwrap_or_default(),
    metabolic_ledger::sentry::ClientOptions {
        release: metabolic_ledger::sentry::release_name!(),
        environment: Some("production".into()),
        ..Default::default()
    },
));
```

Hold `_guard` for process lifetime. Empty DSN disables transport.

This crate does not wrap trade logic in Sentry spans by default; enable the feature so **consumers** share one hub and can capture panics/errors in their host binary.

Docker CI builds with `FEATURES=sentry` for compile verification.

---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for PaperLedger / parity harness (#28) and the rmems transfer (#24); earlier refresh by KAI*
*Package tip reference: `37f626f` (main, through PR #28)*
