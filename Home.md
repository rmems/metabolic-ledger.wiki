# metabolic-ledger

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/metabolic-ledger?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Bio-inspired ghost trading engine with ATP cellular energy metaphors.**

**Version:** 0.1.0 | **Edition:** 2024 | **License:** MIT OR Apache-2.0

Simulates a multi-asset portfolio **without real funds**. Biological energy (ATP) constrains position sizing; a metabolic cost models spread/slippage. Trades log to JSONL for SNN training and analysis. Consumed by control-plane stacks (e.g. DendriteTrader.jl) as the **persistent accounting / paper ledger** layer.

## Key Concepts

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
| [Getting Started](Getting-Started) | Install and first trades |
| [Energy Model](Energy-Model) | ATP formulas and buy/sell math |
| [Kelly Criterion](Kelly-Criterion) | Half-Kelly and always-valid bounds |
| [API Reference](API-Reference) | Types and functions |
| [JSONL Audit Log](JSONL-Audit-Log) | Schema and analysis |
| [Sentry Integration](Sentry-Integration) | Optional feature |
| [Architecture](Architecture) | Modules and design |
| [CI and Quality](CI-and-Quality) | GHA, Azure, Docker |
| [Ecosystem](Ecosystem) | DendriteTrader and siblings |
| [Glossary](Glossary) | Terms |

## Quick Example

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

*Last updated: September 16, 2026*
*Updated by: KAI*
*Package tip reference: `62d78a2` (main, through PR #23)*
