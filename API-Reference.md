# API Reference

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Constants

| Constant | Type | Value | Description |
|----------|------|-------|-------------|
| `CELLULAR_ATP` | `f32` | `500.0` | Initial energy budget (quote units) |
| `ENERGY_COMMITMENT` | `f32` | `0.08` | Default fraction of ATP committed per trade |
| `METABOLIC_COST` | `f32` | `0.001` | Friction per action (0.1%) |

## Functions

### `execute_buy`

```rust
pub fn execute_buy(
    wallet: &mut GhostWallet,
    asset: &str,
    price: f32,
    step: u64,
    reason: &str,
    log_path: Option<&str>,
)
```

Execute a ghost buy order. Commits `kelly_fraction() * balance_atp` ATP, deducts metabolic cost, buys fractional units, and updates the weighted-average cost basis.

- **Returns nothing** -- mutates the wallet in place
- **No-op** if computed spend < $0.01 (prevents dust trades)
- **Logs** to stderr and optionally to a JSONL file

### `execute_sell`

```rust
pub fn execute_sell(
    wallet: &mut GhostWallet,
    asset: &str,
    price: f32,
    step: u64,
    reason: &str,
    log_path: Option<&str>,
)
```

Execute a ghost sell order. Sells `kelly_fraction() * balance[asset]` units, computes realized PnL, and triggers Kelly recalculation.

- **Returns nothing** -- mutates the wallet in place
- **No-op** if computed quantity < 1e-9 (nothing to sell)
- **Updates Kelly** via `record_pnl_and_update_kelly()` after each sell
- **Logs** to stderr and optionally to a JSONL file

## Types

### `GhostWallet`

The core portfolio state. Created with `GhostWallet::new()`.

```rust
pub struct GhostWallet {
    pub balance_atp: f32,
    pub balances: HashMap<String, f32>,
    pub entry_prices: HashMap<String, f32>,
    pub cumulative_pnl: f32,
    pub realized_pnls: HashMap<String, f32>,
    pub trade_count: u64,
    pub win_count: u64,
    pub loss_count: u64,
    pub total_win: f32,
    pub total_loss: f32,
    pub closed_trade_count: u64,
    // trade_fraction is pub(crate) -- use kelly_fraction() getter
}
```

#### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `new()` | `-> Self` | Create wallet with `CELLULAR_ATP` initial balance |
| `portfolio_value(prices)` | `(&self, &HashMap<String, f32>) -> f32` | Total value = ATP + sum of (holdings * prices) |
| `balance(asset)` | `(&self, &str) -> f32` | Get holdings for an asset (0.0 if unknown) |
| `entry_price(asset)` | `(&self, &str) -> f32` | Get weighted-average cost basis (0.0 if unknown) |
| `kelly_fraction()` | `(&self) -> f32` | Current Kelly fraction, always valid (sanitized) |
| `win_rate()` | `(&self) -> Option<f64>` | Win rate from closed trades (`None` if no trades) |
| `summary()` | `(&self) -> PortfolioSummary` | Canonical accounting snapshot |
| `record_pnl_and_update_kelly(pnl)` | `(&mut self, f32)` | Record closed trade and update Kelly fraction |

### `MarketPrices`

Wrapper for current market prices.

```rust
pub struct MarketPrices {
    pub prices: HashMap<String, f32>,
}
```

| Method | Signature | Description |
|--------|-----------|-------------|
| `get(asset)` | `(&self, &str) -> f32` | Get price for asset (0.0 if unknown) |

### `PortfolioSummary`

Read-only accounting snapshot. Safe to serialize/deserialize.

```rust
pub struct PortfolioSummary {
    pub total_realized_pnl: f32,
    pub realized_pnl_per_asset: HashMap<String, f32>,
    pub win_rate: Option<f64>,
    pub trade_count: u64,
    pub closed_trade_count: u64,
    // current_kelly_fraction is private -- use getter
}
```

| Method | Signature | Description |
|--------|-----------|-------------|
| `new(...)` | `(pnl, per_asset, win_rate, trades, closed, kelly) -> Self` | Construct with Kelly sanitization |
| `current_kelly_fraction()` | `(&self) -> f32` | Always-valid Kelly fraction |

#### Serialization

`PortfolioSummary` implements `Serialize` and `Deserialize`. The `current_kelly_fraction` field:
- Defaults to `ENERGY_COMMITMENT` (0.08) if missing from JSON
- Sanitizes invalid values (NaN, Inf, out of range) on deserialization

```rust
let json = r#"{
    "total_realized_pnl": 12.34,
    "realized_pnl_per_asset": {"BTC": 12.34},
    "win_rate": 0.6,
    "trade_count": 10,
    "closed_trade_count": 5,
    "current_kelly_fraction": 0.08
}"#;
let summary: PortfolioSummary = serde_json::from_str(json).unwrap();
```

### `GhostTradeLog`

Individual trade record for JSONL logging.

```rust
pub struct GhostTradeLog {
    pub timestamp: String,      // RFC 3339
    pub step: u64,              // trade sequence number
    pub action: String,         // "buy" or "sell"
    pub asset: String,          // asset identifier
    pub price_usd: f32,         // execution price
    pub quantity: f32,          // units traded
    pub trade_value_usdt: f32,  // total trade value
    pub realized_pnl_usdt: f32, // per-trade PnL
    pub balance_atp: f32,       // ATP after trade
    pub cumulative_pnl: f32,    // running PnL total
    pub reason: String,         // trade rationale
}
```

See [[JSONL-Audit-Log]] for the full schema and analysis tips.

---

*Last updated: September 16, 2026*
*Updated by: KAI*
*Package tip reference: `62d78a2` (main, through PR #23)*
