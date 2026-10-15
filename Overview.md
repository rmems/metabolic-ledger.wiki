# Overview

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Wiki map for **rmems/metabolic-ledger**, refreshed against package `main` @ `37f626f` (PR #28, 2026-10-14).

Devin org wiki (if available):
https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/metabolic-ledger?branch=main

## Since the last refresh

| PR | Change |
|----|--------|
| [#28](https://github.com/rmems/metabolic-ledger/pull/28) (RM-1863) | New integer `PaperLedger` exact-fill layer (`paper`, `units`, `types`, `error`, `audit`), `AtpPolicy`, `metabolic-ledger.parity.v1` schema + 9 hand-verified fixtures + `tests/parity_harness.rs`, `docs/accounting-contract.md`. ATP / Kelly is now documented as policy only |
| [#24](https://github.com/rmems/metabolic-ledger/pull/24) | Transfer references moved to `rmems`: `Cargo.toml` `repository`, README git deps, GHCR image `ghcr.io/rmems/metabolic-ledger`, new `docs/transfer-hygiene.md` |

## Pages

| Page | Purpose |
|------|---------|
| [Home](Home) | Intro |
| [Getting Started](Getting-Started) | Install |
| [Paper Accounting](Paper-Accounting) | `PaperLedger` exact-fill layer (RM-1863) |
| [Parity Harness](Parity-Harness) | Golden fixtures + replay |
| [Energy Model](Energy-Model) | ATP math |
| [Kelly Criterion](Kelly-Criterion) | Adaptive sizing |
| [API Reference](API-Reference) | Surface |
| [JSONL Audit Log](JSONL-Audit-Log) | Log schema |
| [Sentry Integration](Sentry-Integration) | Feature flag |
| [Architecture](Architecture) | Design |
| [CI and Quality](CI-and-Quality) | Pipelines |
| [Ecosystem](Ecosystem) | Stack role |
| [Glossary](Glossary) | Terms |

---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for PaperLedger / parity harness (#28) and the rmems transfer (#24); earlier refresh by KAI*
*Package tip reference: `37f626f` (main, through PR #28)*
