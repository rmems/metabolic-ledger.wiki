# metabolic-ledger

![An open paper ledger with two balanced columns, abstract transaction tiles, and a distinct pulse trace](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/metabolic-ledger?branch=main)

**Bio-inspired ghost trading engine with ATP cellular energy metaphors.**

**Version:** 0.1.0 (git dependency only; no tags, releases, or crates.io publish) | **Edition:** 2024 | **MSRV:** none declared (CI uses stable) | **License:** MIT OR Apache-2.0 | **Repo:** [rmems/metabolic-ledger](https://github.com/rmems/metabolic-ledger) (moved from Limen-Neural, #24)

Simulates a multi-asset portfolio **without real funds**. Biological energy (ATP) constrains position sizing; a metabolic cost models spread/slippage. Trades log to JSONL for SNN training and analysis. Consumed by control-plane stacks (e.g. DendriteTrader.jl) as the **persistent accounting / paper ledger** layer.

## Two layers (since #28, RM-1863)

| Layer | API | Numbers | Role |
|-------|-----|---------|------|
| **Economic accounting** | `PaperLedger::apply_fill(AcceptedFill)` | integer ticks / lots / subunits | Apply an already-decided simulated fill exactly once on a single-instrument long/flat book. Fees once, typed errors, idempotent `fill_id`, audit rows, golden-fixture parity |
| **ATP / Kelly policy** | `execute_buy` / `execute_sell`, `GhostWallet`, `AtpPolicy` | `f32` | Experimental energy sizing and ghost trades. **Realized PnL on `PaperLedger` never reads it** |

See [Paper Accounting](Paper-Accounting) and [Parity Harness](Parity-Harness).

## Key Concepts (ATP / Kelly policy layer)

| Concept | Description |
|---------|-------------|
| **ATP** | Starts at `CELLULAR_ATP = 500.0` quote units |
| **Energy commitment** | `kelly_fraction()` of ATP (default 8%) per buy |
| **Metabolic cost** | 0.1% friction on spend/proceeds |
| **Half-Kelly** | Adaptive sizing after ≥10 decisive sells |
| **JSONL audit** | Optional per-trade `GhostTradeLog` lines |

## Wiki Pages

| Page | Description |
|------|-------------|
| [Overview](Overview) | Wiki map |
| [Paper Accounting](Paper-Accounting) | `PaperLedger` exact-fill integer accounting (RM-1863) |
| [Parity Harness](Parity-Harness) | `metabolic-ledger.parity.v1` fixtures + replay |
| [Getting Started](Getting-Started) | Install and first trades |
| [Energy Model](Energy-Model) | ATP formulas and buy/sell math |
| [Kelly Criterion](Kelly-Criterion) | Half-Kelly and always-valid bounds |
| [API Reference](API-Reference) | Types and functions |
| [JSONL Audit Log](JSONL-Audit-Log) | Schema and analysis |
| [Sentry Integration](Sentry-Integration) | Optional feature |
| [Architecture](Architecture) | Modules and design |
| [CI and Quality](CI-and-Quality) | GHA, Azure, Docker (GHCR `rmems`) |
| [Ecosystem](Ecosystem) | DendriteTrader and siblings |
| [Glossary](Glossary) | Terms |

## Quick Example: paper accounting

```rust
use metabolic_ledger::{AcceptedFill, PaperLedger, Scale, Side};

let mut book = PaperLedger::new("ASSET_A", Scale::CENTS_WHOLE_LOTS, 100_000).unwrap();
book.apply_fill(AcceptedFill {
    fill_id: "f1".into(), event_time_ns: 1, instrument: "ASSET_A".into(),
    side: Side::Buy, price_ticks: 1000, qty_lots: 10, fee_subunits: 5,
}).unwrap();
assert_eq!(book.cash_subunits(), 89_995);
assert_eq!(book.total_cost_subunits(), 10_005);
```

## Quick Example: ghost trade (legacy policy path)

```rust
use metabolic_ledger::{GhostWallet, execute_buy, execute_sell};
use std::collections::HashMap;

let mut wallet = GhostWallet::new();
let prices = HashMap::from([
    ("BTC".to_string(), 65_000.0),
    ("ETH".to_string(), 3_500.0),
]);

execute_buy(&mut wallet, "BTC", 65_000.0, 1, "bull signal: confidence=0.92", None);
println!("Portfolio: {:.2}", wallet.portfolio_value(&prices));
println!("Kelly: {:.4}", wallet.kelly_fraction());
```

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: October 15, 2026*
*Package tip reference: `37f626f` (main, through PR #28)*

## Latest documentation refresh

- [Fill identity, snapshots, and audit records](Paper-Accounting#fill-identity-snapshots-and-audit-records)
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/metabolic-ledger?branch=main)
- [Repository revision reviewed](https://github.com/rmems/metabolic-ledger/tree/8e8923d2d4533029c881171f92d90f332f3ae1f3)

*Wiki updates by Codex (OpenAI).*
