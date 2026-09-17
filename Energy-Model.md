# Energy Model

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Constants (`engine.rs`)

| Constant | Value | Meaning |
|----------|-------|---------|
| `CELLULAR_ATP` | `500.0` | Initial quote-unit energy |
| `ENERGY_COMMITMENT` | `0.08` | Default Kelly / commitment fraction |
| `METABOLIC_COST` | `0.001` | 0.1% friction |

## Buy (matches `execute_buy`)

```text
spend_usdt = balance_atp × kelly_fraction()     // full commitment
if spend_usdt < 0.01 → no-op
fee        = spend_usdt × METABOLIC_COST
net_spend  = spend_usdt − fee                   // capital into cost basis
qty        = net_spend / max(price, 1e-9)
apply_buy(asset, qty, net_spend)
balance_atp −= spend_usdt                       // fee leaves the wallet as part of spend
trade_count += 1
log: realized_pnl_usdt = −fee
```

## Sell (matches `execute_sell`)

```text
qty = balance(asset) × kelly_fraction()
if qty < 1e-9 → no-op
proceeds     = qty × price
fee          = proceeds × METABOLIC_COST
net_proceeds = proceeds − fee
pnl          = (price − entry_price) × qty − fee
apply_sell; balance_atp += net_proceeds
cumulative_pnl += pnl; per-asset realized_pnls
record_pnl_and_update_kelly(pnl)
```

## Metaphor

ATP as cellular energy (Alberts et al. 2002). Commitment fraction prevents all-in trades; metabolic cost models spread/slippage.

## Related

- [Kelly Criterion](Kelly-Criterion)
- [API Reference](API-Reference)

---

*Last updated: September 16, 2026*
*Updated by: KAI*
*Package tip reference: `62d78a2` (main, through PR #23)*
