# Kelly Criterion

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Overview

The Kelly criterion is a formula for optimal bet sizing that maximizes long-term geometric growth rate. metabolic-ledger uses **half-Kelly** sizing -- a conservative variant that reduces variance at the cost of slightly lower expected growth.

The Kelly fraction starts at `ENERGY_COMMITMENT` (0.08) and **auto-updates** after 10+ decisive trades based on realized win rate.

## The Formula

### Full Kelly

```
f* = (p * b - q) / b
```

Where:
- `p` = probability of winning (win rate)
- `q` = 1 - p (probability of losing)
- `b` = ratio of average win to average loss (odds)

### Half-Kelly (used in metabolic-ledger)

```
f = f* / 2
```

Half-Kelly is standard practice because:
- Full Kelly maximizes growth but has high variance
- Half-Kelly achieves ~75% of the growth with ~50% of the variance
- More forgiving of estimation errors in win rate

## Adaptive Update

The Kelly fraction updates automatically via `record_pnl_and_update_kelly()`, which is called internally after every sell.

### Update Rules

1. **Minimum sample**: 10+ decisive (non-zero PnL) trades required before any update
2. **Decisive trades only**: Break-even trades (PnL = 0) are excluded from the win rate calculation
3. **Average ratio**: `b = avg_win / avg_loss` (requires both > 0)
4. **Half-Kelly**: The full Kelly result is halved
5. **Clamped**: Result is clamped to the operational range `[0.02, 0.20]`

### Worked Example

After 15 decisive trades: 10 wins, 5 losses.

```
win_rate (p) = 10 / 15 = 0.667
q = 1 - 0.667 = 0.333
avg_win = total_wins / 10
avg_loss = total_losses / 5
b = avg_win / avg_loss

full_kelly = (0.667 * b - 0.333) / b
half_kelly = full_kelly * 0.5
result = clamp(half_kelly, 0.02, 0.20)
```

## Bounds System

There are two distinct bound ranges, serving different purposes:

### Defensive Bounds (Getter Safety Net)

| Bound | Value | Used By |
|-------|-------|---------|
| `KELLY_MIN` | `0.01` | `kelly_fraction()` getter |
| `KELLY_MAX` | `0.25` | `kelly_fraction()` getter |

These are the **outer safety net**. The `kelly_fraction()` getter and `PortfolioSummary` serialization/deserialization enforce these bounds. Any value outside `[0.01, 0.25]` or non-finite (NaN, Inf) is sanitized to `ENERGY_COMMITMENT` (0.08).

### Operational Bounds (Computed Updates)

| Bound | Value | Used By |
|-------|-------|---------|
| `KELLY_OPERATIONAL_MIN` | `0.02` | `record_pnl_and_update_kelly()` |
| `KELLY_OPERATIONAL_MAX` | `0.20` | `record_pnl_and_update_kelly()` |

These are the **tighter range** for computed half-Kelly values. The update logic clamps to `[0.02, 0.20]`, which is narrower than the defensive range. This is intentional:

- Defensive `[0.01, 0.25]`: catches any corrupted or manually-set value
- Operational `[0.02, 0.20]`: constrains the math-based update to reasonable bounds

## Always-Valid Contract

The Kelly fraction is guaranteed to be valid (finite, within bounds) for all public API paths:

| Path | Enforcement |
|------|-------------|
| `wallet.kelly_fraction()` | Sanitized getter: clamps to `[0.01, 0.25]`, falls back to `ENERGY_COMMITMENT` |
| `wallet.summary()` | Calls `kelly_fraction()` internally |
| `PortfolioSummary::new()` | Sanitizes via `sanitize_kelly_fraction()` |
| JSON deserialization | Custom serde deserialize sanitizes |
| JSON serialization | Custom serde serialize sanitizes |

This means **no consumer of the public API can ever receive an invalid Kelly fraction**.

## Practical Implications

### Conservative by Design
- Starts at 8% (not the theoretical optimum)
- Half-Kelly reduces variance
- Operational clamp of 20% max prevents over-leveraging even with a 90% win rate

### Adapts to Reality
- First 10 trades use the default 8% (no adaptation)
- After 10+ decisive trades, the fraction reflects actual performance
- A losing strategy will reduce position size automatically
- A winning strategy will increase position size (up to 20%)

### Break-Even Trades Are Ignored
Only decisive trades (PnL > 0 or PnL < 0) count toward the win rate. This prevents flat trades from diluting the signal.

## References

- Kelly, J.L. (1956). A New Interpretation of Information Rate. *Bell System Technical Journal*, 35(4), 917-926.
- Thorp, E.O. (1969). Optimal Gambling Systems for Favorable Games. *Review of the International Statistical Institute*, 37(3), 273-293. Half-Kelly variance reduction rationale.

---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for PaperLedger / parity harness (#28) and the rmems transfer (#24); earlier refresh by KAI*
*Package tip reference: `37f626f` (main, through PR #28)*
