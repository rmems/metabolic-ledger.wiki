# Paper Accounting (PaperLedger, RM-1863)

Since PR [#28](https://github.com/rmems/metabolic-ledger/pull/28) (`37f626f`), the crate has **two layers**. This page covers the economic accounting layer. The ATP / Kelly layer is on [Energy Model](Energy-Model) and [Kelly Criterion](Kelly-Criterion). Canonical contract: [`docs/accounting-contract.md`](https://github.com/rmems/metabolic-ledger/blob/37f626f/docs/accounting-contract.md).

| Layer | Types | Role |
|-------|-------|------|
| **Economic accounting** | `PaperLedger`, `AcceptedFill`, `NonFillEvent`, `LedgerError`, `AuditRecord` | Apply an already-decided simulated fill **exactly once**, using integers only |
| **ATP / Kelly policy** | `AtpPolicy`, `execute_buy` / `execute_sell`, `GhostWallet` | Experimental energy sizing. `PaperLedger` never reads it |

`execute_buy` / `execute_sell` are **not** the parity path, and `METABOLIC_COST` is not an exchange fee.

## Supported subset (M2)

- **One instrument** per `PaperLedger`. A different symbol is `instrument_mismatch`.
- **Long or flat only** (`inventory_lots >= 0`). Buys open or add. Sells reduce or close.
- A sell larger than inventory (including a sell from flat) is `unsupported_short`. Nothing is clamped.
- No shorts and no multi-instrument books: a short or oversell is `unsupported_short`, and any other symbol is `instrument_mismatch` (there is no separate multi-instrument error).
- No derivatives, because they can't be expressed: `AcceptedFill` has no contract, leverage, margin, expiry, or funding field, so every fill is a spot fill of the configured instrument.
- Paper only: no venue, credentials, or network I/O.
- A failed call leaves cash, inventory, cost, realized PnL, and earlier audit rows unchanged. `apply_fill` validates and plans the whole fill before it commits anything ([src/paper.rs](https://github.com/rmems/metabolic-ledger/blob/37f626f/src/paper.rs#L274-L292)).

## Units (`Scale`, `src/units.rs`)

Integer only. There is no `f32` / `f64` on this path.

| Quantity | Type | Meaning |
|----------|------|---------|
| `price_ticks` | `i64` | `price_scale` ticks = 1 quote unit |
| `qty_lots` | `i64` | `qty_scale` lots = 1 asset unit |
| quote subunits | `i64` | Cash, fees, cost, realized / unrealized PnL |

`Scale::CENTS_WHOLE_LOTS` is `price_scale = 100`, `qty_scale = 1`, which is what the shipped fixtures use. `notional_subunits = (price_ticks * qty_lots) / qty_scale`. The product must divide exactly by `qty_scale` and fit in `i64`, otherwise the fill is rejected before anything changes.

## Fees, cost basis, realized PnL

- Buy cash change: `-(notional + fee)`. Sell cash change: `+(notional - fee)`.
- `fee_subunits > 0` is a commission and `< 0` is a rebate. Each is applied once. A buy rebate larger than the notional is allowed: cash goes **up** and `total_cost_subunits` can go negative.
- Buy: `total_cost += notional + fee` (buy fees are part of the basis).
- Partial sell: `allocated = trunc(total_cost * sell_qty / inventory)`, `realized = (notional - fee) - allocated`.
- Full close: allocated is all remaining `total_cost`, so a flat book has no leftover dust.
- `checked_weighted_cost_basis_ticks()` = `floor((total_cost * qty_scale) / inventory)` (Euclidean floor, ticks per asset unit), or 0 when flat. The product is computed in `i128`; if the floored result doesn't fit in `i64` it returns `out_of_range` instead of saturating to `i64::MIN` / `i64::MAX`. `snapshot`, `snapshot_json`, and the parity harness use the checked value, so an unrepresentable basis fails the snapshot rather than serializing a clamped number. Ledger state is unchanged by that failure ([src/paper.rs](https://github.com/rmems/metabolic-ledger/blob/17a3817/src/paper.rs#L179-L199), [#31](https://github.com/rmems/metabolic-ledger/pull/31)).
- Mark-to-market is **not** stored. `unrealized_pnl(mark_price_ticks)` = `notional(mark, inventory) - total_cost`.

**Worked example** (`fixtures/v1/partial_close.json`): start with 100000 cash. Buy 10 lots @ 1000 ticks, fee 5 → cash 89995, cost 10005. Sell 4 @ 1100, fee 4 → credit 4396, allocated trunc(10005·4/10) = 4002, realized **394**, cash **94391**, cost **6003**, basis floor(6003/6) = **1000**, unrealized at mark 1100 = 6600 − 6003 = **597**.

## Applying a fill

```mermaid
flowchart TD
    In["apply_fill(AcceptedFill)"] --> V["validate_fill: non-empty fill_id,<br/>instrument matches, notional fits"]
    V -->|"Err"| E["Err(LedgerError), no state change"]
    V --> Seen{"fill_id already applied?"}
    Seen -->|"same payload"| Replay["push audit row (idempotent_replay = true)<br/>Ok(IdempotentReplay)"]
    Seen -->|"different payload"| Conflict["Err(DuplicateFillConflict)"]
    Seen -->|"new"| Plan["plan_fill: checked i64 math<br/>buy: debit, inventory, cost<br/>sell: reject if qty > inventory, allocate cost"]
    Plan -->|"overflow / unsupported_short"| E
    Plan --> Commit["commit_fill: update cash, inventory,<br/>total_cost, realized PnL, fees; push audit row"]
    Commit --> Ok["Ok(Applied)"]
```

Sources: [src/paper.rs](https://github.com/rmems/metabolic-ledger/blob/37f626f/src/paper.rs#L274-L426)

## Non-fills

`record_non_fill(NonFillEvent)` with `NonFillKind::{Reject, Cancel, NonFill}` appends an audit row with `realized_pnl_delta = 0` and leaves cash, inventory, cost, and fees unchanged. It needs a matching instrument and a non-empty `order_id` ([src/paper.rs](https://github.com/rmems/metabolic-ledger/blob/37f626f/src/paper.rs#L242-L270)).

## Time and identity

`event_time_ns` is passed in by the caller. The ledger never calls `Utc::now()`. `fill_id` is the stable fill identity.

## Errors (`LedgerError`, `src/error.rs`)

| Variant | `type_name()` |
|---------|---------------|
| `UnsupportedShort { instrument, inventory_lots, sell_lots }` | `unsupported_short` |
| `InstrumentMismatch { configured, requested }` | `instrument_mismatch` |
| `MalformedInput { reason }` | `malformed_input` |
| `OutOfRange { reason }` | `out_of_range` |
| `DuplicateFillConflict { fill_id }` | `duplicate_fill_conflict` |
| `UnsupportedSubset { reason }` | `unsupported_subset` (reserved; not returned at `17a3817`) |

`type_name()` is the stable machine name that fixtures (and later the Julia oracle) assert against ([src/error.rs](https://github.com/rmems/metabolic-ledger/blob/17a3817/src/error.rs#L46-L55)). `UnsupportedSubset` stays in the enum and in `type_name()` so a later schema can use it without renaming.

## Audit and snapshots

Every applied fill, idempotent replay, and non-fill pushes an `AuditRecord` (`src/audit.rs`): `event_time_ns`, `kind` (`fill` / `reject` / `cancel` / `non_fill`), optional `fill_id` / `order_id` / `side` / `price_ticks` / `qty_lots` / `fee_subunits`, `realized_pnl_delta`, `cash_after`, `inventory_after`, `total_cost_after`, `reason`, and `idempotent_replay`. `snapshot(mark)` / `snapshot_json(mark)` return a `LedgerSnapshot` with the scales, all balances, basis, unrealized PnL, and the audit rows. Both fail with `out_of_range` when unrealized PnL or the cost basis doesn't fit in `i64`.

This is separate from the legacy `GhostTradeLog` JSONL stream on [JSONL Audit Log](JSONL-Audit-Log), which uses `f32` and wall-clock timestamps.

## ATP separation

`AtpPolicy::propose_buy_spend(balance_atp)` = `balance_atp * energy_commitment` and `propose_sell_qty(inventory)` = `inventory * energy_commitment`. They do **not** read the wallet's Kelly fraction, and `PaperLedger` never applies them. `AtpPolicy::LEGACY` (also `Default`) uses `ENERGY_COMMITMENT` / `METABOLIC_COST` ([src/policy.rs](https://github.com/rmems/metabolic-ledger/blob/37f626f/src/policy.rs#L18-L59)). `tests/parity_harness.rs::realized_pnl_never_reads_atp_or_kelly` locks this.

## Related

- [Parity Harness](Parity-Harness)
- [API Reference](API-Reference)
- [Architecture](Architecture)

---

## Fill identity, snapshots, and audit records

Callers submit already-decided fills as `AcceptedFill` and preserve `fill_id`, `order_id`, and `decision_id`. `Ledger::apply_fill` commits an accepted fill and emits its economic accounting record. Restoring a snapshot retains duplicate-fill protection. The experimental ATP and ghost-wallet path is separate from economic accounting. Legacy ghost logs are deprecated as audit evidence, and caller-provided event time makes ghost-fill log output reproducible.

[docs/integration-surface.md](https://github.com/rmems/metabolic-ledger/blob/8e8923d2d4533029c881171f92d90f332f3ae1f3/docs/integration-surface.md) | [docs/accounting-contract.md](https://github.com/rmems/metabolic-ledger/blob/8e8923d2d4533029c881171f92d90f332f3ae1f3/docs/accounting-contract.md) | [src/ledger.rs](https://github.com/rmems/metabolic-ledger/blob/8e8923d2d4533029c881171f92d90f332f3ae1f3/src/ledger.rs) | [src/ghost_fill.rs](https://github.com/rmems/metabolic-ledger/blob/8e8923d2d4533029c881171f92d90f332f3ae1f3/src/ghost_fill.rs)
