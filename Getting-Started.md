# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Installation

Add metabolic-ledger as a git dependency in your `Cargo.toml`:

```toml
[dependencies]
metabolic-ledger = { git = "https://github.com/rmems/metabolic-ledger" }
```

### Pin for Reproducibility

Always pin to an exact commit for reproducible builds. The repo has **no
tags and no GitHub releases** (re-checked 2026-10-15 with `git ls-remote --tags`), so commit-pinning is the
only stable option. Note that the README still shows a `tag = "v0.1.0"` example that does not resolve:

```toml
# Pin to an exact commit (recommended; no release tags exist yet)
metabolic-ledger = { git = "https://github.com/rmems/metabolic-ledger", rev = "37f626f" }
```

Do not use `tag = "v0.1.0"` — no such tag exists on the repo.

## Paper accounting (exact fills)

For integer, exact-fill accounting use `PaperLedger`, not `execute_buy` / `execute_sell`. A minimal example is on [Home](Home). The full rules are on [Paper Accounting](Paper-Accounting). Run the golden-fixture parity tests with:

```bash
cargo test --test parity_harness
```

## Quick Start (legacy ATP / Kelly ghost trades)

### 1. Create a Wallet

```rust
use metabolic_ledger::GhostWallet;

let mut wallet = GhostWallet::new();
println!("Starting ATP: {:.2}", wallet.balance_atp); // 500.00
```

### 2. Execute a Buy

```rust
use metabolic_ledger::execute_buy;
use std::collections::HashMap;

let prices: HashMap<String, f32> = HashMap::from([
    ("BTC".to_string(), 65_000.0),
    ("ETH".to_string(), 3_500.0),
]);

// SNN fires a BUY signal
execute_buy(
    &mut wallet,
    "BTC",           // asset
    65_000.0,        // current price
    1,               // step number
    "bull signal: confidence=0.92",  // reason
    None,            // optional JSONL log path
);

println!("BTC balance: {:.6}", wallet.balance("BTC"));
println!("Remaining ATP: {:.2}", wallet.balance_atp);
```

### 3. Execute a Sell

```rust
use metabolic_ledger::execute_sell;

// SNN fires a SELL signal
execute_sell(
    &mut wallet,
    "BTC",           // asset
    67_000.0,        // current price (higher = profit)
    2,               // step number
    "take profit",   // reason
    None,            // optional JSONL log path
);

println!("BTC balance after sell: {:.6}", wallet.balance("BTC"));
println!("ATP after sell: {:.2}", wallet.balance_atp);
```

### 4. Check Portfolio Summary

```rust
let summary = wallet.summary();

println!("Total realized PnL: {:.4}", summary.total_realized_pnl);
println!("Win rate: {:?}", summary.win_rate);
println!("Trade count: {}", summary.trade_count);
println!("Kelly fraction: {:.4}", summary.current_kelly_fraction());

// Per-asset breakdown
for (asset, pnl) in &summary.realized_pnl_per_asset {
    println!("  {}: {:+.4}", asset, pnl);
}
```

## Full Example with Logging

Write every trade to a JSONL file for downstream analysis:

```rust
use metabolic_ledger::{GhostWallet, execute_buy, execute_sell};

let mut wallet = GhostWallet::new();
let log_path = Some("trades.jsonl");

execute_buy(&mut wallet, "BTC", 65_000.0, 1, "bull signal", log_path);
execute_buy(&mut wallet, "ETH", 3_500.0, 2, "bull signal", log_path);
execute_sell(&mut wallet, "BTC", 67_000.0, 3, "take profit", log_path);
execute_sell(&mut wallet, "ETH", 3_400.0, 4, "stop loss", log_path);

// Each line in trades.jsonl is a complete JSON record
// See the JSONL Audit Log wiki page for the full schema
```

## Enabling Sentry (Optional)

For error monitoring in production, enable the `sentry` feature:

```toml
[dependencies]
metabolic-ledger = { git = "https://github.com/rmems/metabolic-ledger", features = ["sentry"] }
```

See [[Sentry-Integration]] for full setup instructions.

---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for PaperLedger / parity harness (#28) and the rmems transfer (#24); earlier refresh by KAI*
*Package tip reference: `37f626f` (main, through PR #28)*
