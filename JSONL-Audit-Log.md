# JSONL Audit Log

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Overview

> This is the legacy **policy-layer** log (`GhostTradeLog`, `f32`, wall-clock RFC 3339 timestamps). The exact-fill `PaperLedger` keeps its own in-memory `AuditRecord` rows with caller-supplied `event_time_ns` instead. See [Paper Accounting](Paper-Accounting#audit-and-snapshots).

Every trade can be appended as one JSON Lines record via optional `log_path` on `execute_buy` / `execute_sell`. Useful for SNN training data, portfolio reconstruction, and debugging.

## Enabling

```rust
execute_buy(&mut wallet, "BTC", 65_000.0, 1, "bull signal", Some("trades.jsonl"));
execute_buy(&mut wallet, "BTC", 65_000.0, 1, "bull signal", None); // no file log
```

Parent directories are created automatically. Failures are silent (logging never panics the engine); stderr trade lines still print.

## Record schema (`GhostTradeLog`)

Serde field names match the struct in `src/log.rs`:

| Field | Type | Description |
|-------|------|-------------|
| **`timestamp`** | `string` | RFC 3339 UTC (`chrono`) |
| `step` | `u64` | Caller sequence number |
| `action` | `string` | `"buy"` or `"sell"` |
| `asset` | `string` | Asset id |
| `price_usd` | `f32` | Execution price |
| `quantity` | `f32` | Units traded |
| `trade_value_usdt` | `f32` | Buy: full ATP spend; sell: gross proceeds |
| `realized_pnl_usdt` | `f32` | Buy: **−fee**; sell: PnL after fee |
| `balance_atp` | `f32` | ATP after trade |
| `cumulative_pnl` | `f32` | Running realized PnL |
| `reason` | `string` | Caller rationale |

> Note: earlier drafts called the time field `ts`. On the wire it is **`timestamp`**.

## Example line

```json
{"timestamp":"2025-01-15T10:30:00+00:00","step":1,"action":"buy","asset":"BTC","price_usd":65000.0,"quantity":0.000615,"trade_value_usdt":40.0,"realized_pnl_usdt":-0.04,"balance_atp":460.0,"cumulative_pnl":0.0,"reason":"bull signal"}
```

## Downstream

- Sum sell `realized_pnl_usdt` ≈ `PortfolioSummary.total_realized_pnl`
- Win rate from sells with positive `realized_pnl_usdt`
- Feed feature rows into SNN / DendriteTrader training pipelines

Public helper: `append_ghost_log` (crate-internal use from engine; record type is public).

---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for PaperLedger / parity harness (#28) and the rmems transfer (#24); earlier refresh by KAI*
*Package tip reference: `37f626f` (main, through PR #28)*
