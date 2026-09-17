# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Module Structure

metabolic-ledger is a focused Rust library with 3 public modules and ~925 lines of source code:

```
src/
  lib.rs        -- Crate root: module declarations, re-exports, doc comments
  engine.rs     -- Trade execution engine (buy/sell logic + constants)
  wallet.rs     -- Virtual wallet (ATP, positions, Kelly sizing, accounting)
  log.rs        -- Trade log record + JSONL append helper
```

### Module Dependencies

```
lib.rs
  |
  +-- engine.rs  (uses wallet.rs, log.rs)
  +-- wallet.rs  (standalone)
  +-- log.rs     (standalone)
```

- `engine.rs` depends on both `wallet` and `log`
- `wallet.rs` and `log.rs` are independent of each other

## Data Flow

```
                    +-----------------+
                    |  SNN / Caller   |
                    +--------+--------+
                             |
                    execute_buy() / execute_sell()
                             |
                             v
                    +--------+--------+
                    |    engine.rs    |
                    | (trade logic)   |
                    +--+----------+---+
                       |          |
                       v          v
              +--------+--+  +---+--------+
              | wallet.rs |  |   log.rs   |
              | (state)   |  | (JSONL)    |
              +-----------+  +------------+
                       |
                       v
              +--------+--------+
              |  GhostWallet    |
              |  - balance_atp  |
              |  - balances     |
              |  - entry_prices |
              |  - kelly state  |
              |  - pnl tracking |
              +-----------------+
```

### Trade Lifecycle

1. **Caller** invokes `execute_buy()` or `execute_sell()` with asset, price, step, reason
2. **Engine** reads Kelly fraction from wallet, computes spend/proceeds with metabolic cost
3. **Engine** calls `wallet.apply_buy()` or `wallet.apply_sell()` to update holdings
4. **Engine** updates ATP balance and trade count
5. **Engine** creates `GhostTradeLog` record
6. **Engine** prints to stderr and optionally appends to JSONL file
7. For sells: **Engine** calls `wallet.record_pnl_and_update_kelly()` to update Kelly state

## Design Decisions

### Dynamic Asset Maps (HashMap)

Assets are stored in `HashMap<String, f32>` rather than fixed structs. This allows:
- Trading any asset without code changes
- Adding new assets at runtime
- Per-asset PnL tracking without predefined fields

### Weighted-Average Cost Basis

When buying the same asset multiple times, the entry price is the weighted average:

```
new_entry = (old_entry * old_qty + net_spend) / new_qty
```

This is the standard accounting method for computing realized PnL.

### Always-Valid Kelly Fraction

The Kelly fraction has a "defensive" bound `[0.01, 0.25]` enforced at the getter level, separate from the "operational" bound `[0.02, 0.20]` used in the update math. This two-layer system ensures:
- **Getter safety net**: catches any corrupted value
- **Conservative updates**: the math-based path is tighter

### Silent Error Handling in Logging

The JSONL writer silently drops records on failure. This is intentional:
- Logging is a side effect, not core functionality
- A logging failure should never crash the trading engine
- The stderr `eprintln!` always fires regardless

### Conditional Sentry

Sentry is behind a feature flag to avoid pulling in the dependency tree for users who don't need it. The entire integration is compiled out when the feature is disabled.

## Provenance

Extracted from Eagle-Lander, the author's own private neuromorphic GPU supervisor repository (closed-source). The ghost trading engine ran in production for multi-asset portfolio optimization before being open-sourced as a standalone library.

## Dependencies

| Crate | Version | Purpose |
|-------|---------|---------|
| `serde` | 1.0 | Serialization/deserialization (with `derive`) |
| `serde_json` | 1.0 | JSONL record serialization |
| `chrono` | 0.4 | Timestamps (with `serde`) |
| `sentry` | 0.48 | Error monitoring (optional, behind feature flag) |
| `proptest` | 1.6 | Property-based testing (dev-dependency) |

## CI/CD

- **GitHub Actions**: `fmt --check`, `clippy`, `build --all-features`, `test --all-features` on Ubuntu, Windows, macOS
- **Azure Pipelines**: Same 3-OS matrix on DevOps
- **Docker**: Build verification image (Rust 1.88, Debian Bookworm)

---

*Last updated: September 16, 2026*
*Updated by: KAI*
*Package tip reference: `62d78a2` (main, through PR #23)*
