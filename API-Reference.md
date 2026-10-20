# API Reference

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

> Since #28 the crate also exports a separate **integer paper-accounting** surface. It is listed at the bottom of this page under [Paper accounting surface](#paper-accounting-surface-rm-1863).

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


## Paper accounting surface (RM-1863)

Re-exported from the crate root: `PaperLedger`, `AcceptedFill`, `ApplyOutcome`, `NonFillEvent`, `NonFillKind`, `LedgerError`, `AtpPolicy`, `Side`, `Scale` ([src/lib.rs](https://github.com/rmems/metabolic-ledger/blob/37f626f/src/lib.rs)). Full semantics: [Paper Accounting](Paper-Accounting).

### `PaperLedger` (`src/paper.rs`)

```rust
pub fn new(instrument: impl Into<String>, scale: Scale, cash_subunits: i64) -> Result<Self, LedgerError>
pub fn apply_fill(&mut self, fill: AcceptedFill) -> Result<ApplyOutcome, LedgerError>
pub fn record_non_fill(&mut self, event: NonFillEvent) -> Result<(), LedgerError>
pub fn unrealized_pnl(&self, mark_price_ticks: i64) -> Result<i64, LedgerError>
pub fn snapshot(&self, mark_price_ticks: Option<i64>) -> Result<LedgerSnapshot, LedgerError>
pub fn snapshot_json(&self, mark_price_ticks: Option<i64>) -> Result<String, LedgerError>
pub fn checked_weighted_cost_basis_ticks(&self) -> Result<i64, LedgerError>  // OutOfRange if the basis doesn't fit i64
// getters: instrument(), scale(), cash_subunits(), inventory_lots(),
//          total_cost_subunits(), realized_pnl_subunits(), fees_subunits(), audit()
```

### `AcceptedFill` / `NonFillEvent`

```rust
pub struct AcceptedFill {
    pub fill_id: String,      // stable identity; duplicates are idempotent or a conflict
    pub event_time_ns: u64,   // injected by the caller
    pub instrument: String,
    pub side: Side,           // Buy | Sell
    pub price_ticks: i64,
    pub qty_lots: i64,
    pub fee_subunits: i64,    // > 0 commission, < 0 rebate
}
pub struct NonFillEvent { pub event_time_ns: u64, pub kind: NonFillKind, pub order_id: String, pub instrument: String, pub reason: String }
pub enum NonFillKind { Reject, Cancel, NonFill }
pub enum ApplyOutcome { Applied, IdempotentReplay }
```

### `Scale` (`src/units.rs`)

`Scale { price_scale: i64, qty_scale: i64 }`, `Scale::CENTS_WHOLE_LOTS` (100 / 1), `validate()`, `notional_subunits(price_ticks, qty_lots)`. Free functions `checked_add` / `checked_sub` return `LedgerError` on `i64` overflow.

### `LedgerError` (`src/error.rs`)

`UnsupportedShort`, `InstrumentMismatch`, `MalformedInput`, `OutOfRange`, `DuplicateFillConflict`, `UnsupportedSubset`. `type_name()` gives the stable snake_case name used by fixtures. `UnsupportedSubset` is reserved: no code path returns it at `17a3817` ([#31](https://github.com/rmems/metabolic-ledger/pull/31)).

### `AtpPolicy` (`src/policy.rs`)

```rust
pub struct AtpPolicy { pub energy_commitment: f32, pub metabolic_cost: f32 }
pub const LEGACY: Self;                       // ENERGY_COMMITMENT / METABOLIC_COST; also Default
pub fn propose_buy_spend(&self, balance_atp: f32) -> f32   // balance_atp * energy_commitment
pub fn propose_sell_qty(&self, inventory: f32) -> f32      // inventory * energy_commitment
pub fn atp_friction(&self, proposed_spend: f32) -> f32     // proposed_spend * metabolic_cost
```

These are proposals only. `PaperLedger` does not apply them.

### `parity` module

`PARITY_SCHEMA_ID`, `PARITY_SCHEMA_VERSION`, `ParityFixture` (+ `FixtureUnits`, `FixtureInitial`, `FixtureEvent`, `FixtureExpected`, `ExpectedError`, `FixtureTolerances`), `load_fixture(&Path)`, `run_fixture(&ParityFixture)`, `shipped_fixture_dir()`. See [Parity Harness](Parity-Harness).

---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for PaperLedger / parity harness (#28) and the rmems transfer (#24); earlier refresh by KAI*
*Package tip reference: `17a3817` (main, through PR #31: `weighted_cost_basis_ticks` renamed to `checked_weighted_cost_basis_ticks`, now fallible)*
