# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Module Structure

Since PR #28 (RM-1863) metabolic-ledger is a Rust library with **11 public modules** and about 2,200 lines of source, split into two layers ([src/lib.rs](https://github.com/rmems/metabolic-ledger/blob/37f626f/src/lib.rs)):

```
src/
  lib.rs     -- crate root: module declarations, re-exports, docs
  # Economic accounting layer (integer, exact-fill, no ATP)
  paper.rs   -- PaperLedger, AcceptedFill, NonFillEvent/NonFillKind, ApplyOutcome, LedgerSnapshot
  units.rs   -- Scale (price_scale / qty_scale), checked i64 notional and add/sub
  types.rs   -- Side (Buy / Sell)
  error.rs   -- LedgerError (typed, stable type_name())
  audit.rs   -- AuditRecord / AuditKind (injected event time)
  parity.rs  -- metabolic-ledger.parity.v1 fixture schema + load_fixture / run_fixture
  # ATP / Kelly policy layer (f32, experimental)
  policy.rs  -- AtpPolicy (energy_commitment, metabolic_cost; LEGACY default)
  engine.rs  -- execute_buy / execute_sell + CELLULAR_ATP, ENERGY_COMMITMENT, METABOLIC_COST
  wallet.rs  -- GhostWallet, MarketPrices, PortfolioSummary (adaptive Kelly, realized PnL)
  log.rs     -- GhostTradeLog + JSONL append helper
```

**Realized PnL on `PaperLedger` never reads ATP or Kelly state.** The two layers share no state. `policy.rs` only borrows the engine constants. See [Paper Accounting](Paper-Accounting).

### Module Dependencies (from `use crate::` lines)

```mermaid
graph TD
    subgraph "Economic accounting"
        parity["parity.rs"] --> paper["paper.rs"]
        parity --> audit["audit.rs"]
        parity --> error["error.rs"]
        parity --> types["types.rs"]
        parity --> units["units.rs"]
        paper --> audit
        paper --> error
        paper --> types
        paper --> units
        units --> error
        audit --> types
    end
    subgraph "ATP / Kelly policy"
        engine["engine.rs"] --> wallet["wallet.rs"]
        engine --> log["log.rs"]
        wallet -->|"CELLULAR_ATP, ENERGY_COMMITMENT"| engine
        policy["policy.rs"] -->|"ENERGY_COMMITMENT, METABOLIC_COST"| engine
    end
```

`wallet.rs` imports the engine constants and `engine.rs` imports `GhostWallet`, so those two refer to each other. Nothing in the accounting subgraph imports the policy subgraph.

## Data Flow

```mermaid
flowchart TD
    Caller["SNN / DendriteTrader.jl / caller"]
    Caller -->|"sizing proposal (optional)"| Policy["AtpPolicy::propose_buy_spend / propose_sell_qty"]
    Caller -->|"legacy ghost trade"| Exec["engine::execute_buy / execute_sell"]
    Exec --> Wallet["GhostWallet (f32 ATP, positions, Kelly, realized PnL)"]
    Exec --> GLog["GhostTradeLog → JSONL (optional)"]
    Caller -->|"accepted fill (already decided)"| Paper["PaperLedger::apply_fill (i64)"]
    Caller -->|"reject / cancel / non_fill"| NonFill["PaperLedger::record_non_fill"]
    Paper --> Audit["AuditRecord rows"]
    NonFill --> Audit
    Paper --> Snap["LedgerSnapshot / snapshot_json(mark)"]
    Fixtures["fixtures/v1/*.json"] --> Parity["parity::run_fixture"] --> Paper
```

The caller decides each fill (for example from an `AtpPolicy` proposal) and passes it to `PaperLedger` as an `AcceptedFill`. The ledger never sizes anything itself.

### Legacy ghost-trade lifecycle (`execute_buy` / `execute_sell`)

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

**Legacy `GhostWallet` (f32):** when buying the same asset multiple times, the entry price is the weighted average:

```
new_entry = (old_entry * old_qty + net_spend) / new_qty
```

`PaperLedger` stores an integer `total_cost_subunits` instead, and derives `weighted_cost_basis_ticks = floor((total_cost * qty_scale) / inventory)` (see [Paper Accounting](Paper-Accounting)).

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

- **GitHub Actions**: `fmt --check`, `clippy`, `build --all-features`, `test --all-features` on Ubuntu, Windows, macOS (stable toolchain). `cargo test` includes `tests/parity_harness.rs`
- **Azure Pipelines**: Same 3-OS matrix on DevOps
- **Docker**: Build verification image (`rust:1.88-bookworm`), published to `ghcr.io/rmems/metabolic-ledger` on `main`
- No `rust-version` (MSRV) is declared in `Cargo.toml`

---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for PaperLedger / parity harness (#28) and the rmems transfer (#24); earlier refresh by KAI*
*Package tip reference: `37f626f` (main, through PR #28)*
