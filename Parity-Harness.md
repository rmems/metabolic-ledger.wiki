# Parity Harness and Golden Fixtures

`src/parity.rs` and `tests/parity_harness.rs` (PR [#28](https://github.com/rmems/metabolic-ledger/pull/28), RM-1863) replay versioned JSON fixtures through [`PaperLedger`](Paper-Accounting) and compare the committed state with the expected values. It runs offline only.

## Schema `metabolic-ledger.parity.v1`

`PARITY_SCHEMA_ID = "metabolic-ledger.parity.v1"`, `PARITY_SCHEMA_VERSION = 1` ([src/parity.rs](https://github.com/rmems/metabolic-ledger/blob/37f626f/src/parity.rs#L24-L27)).

| Field | Meaning |
|-------|---------|
| `schema`, `schema_version` | Must match the constants above |
| `source` | e.g. `hand-verified` (later: Julia-emitted) |
| `name` | Fixture name |
| `units` | `instrument`, `quote`, `price_scale`, `qty_scale` |
| `initial` | `cash_subunits`. `inventory_lots` and `total_cost_subunits` must be 0: v1 fixtures start flat |
| `events` | Tagged by `kind`: `fill`, `reject`, `cancel`, `non_fill` |
| `mark_price_ticks` | Optional external mark for unrealized PnL |
| `expected` | Optional `error.type` plus optional `cash_subunits`, `inventory_lots`, `total_cost_subunits`, `weighted_cost_basis_ticks`, `realized_pnl_subunits`, `fees_subunits`, `unrealized_pnl_subunits`, `audit` |
| `tolerances` | Per-field epsilon. **0** on the integer path; the field exists so a later Julia float oracle can declare a nonzero epsilon without a new schema id |

If `expected.error` is set, the **last** event must fail with that `type_name()`.

## Replay

```mermaid
flowchart LR
    JSON["fixtures/v1/*.json"] --> Load["parity::load_fixture(path)<br/>schema id + version check"]
    Load --> Run["parity::run_fixture(fx)"]
    Run --> Book["PaperLedger::new(instrument, Scale, cash)"]
    Book --> Ev{"each event"}
    Ev -->|"fill"| AF["apply_fill(AcceptedFill)"]
    Ev -->|"reject / cancel / non_fill"| NF["record_non_fill(NonFillEvent)"]
    AF --> Cmp["compare snapshot to expected (± tolerance)"]
    NF --> Cmp
    Cmp --> Res["Ok(()) or Err(message)"]
```

`shipped_fixture_dir()` returns `<crate>/fixtures/v1`.

## Fixture catalog (`fixtures/v1/`, all `source: hand-verified`)

| File | Events | Expected |
|------|--------|----------|
| `buy.json` | buy | inventory 10, cash 89995 |
| `partial_close.json` | buy, sell 4 of 10 | realized 394, inventory 6, cash 94391 |
| `full_close.json` | buy, sell, sell | realized 985, flat, cash 100985 |
| `rebate.json` | buy with negative fee | inventory 1, cash 95010 |
| `duplicate_fill.json` | same buy twice | applied once: inventory 10, cash 89995 |
| `reject.json` | reject | no state change |
| `cancel_and_nonfill.json` | buy, cancel, non_fill | inventory 2, cash 97999 |
| `short_rejected.json` | sell from flat | error `unsupported_short` |
| `instrument_mismatch.json` | buy on another symbol | error `instrument_mismatch` |

## Tests (`tests/parity_harness.rs`)

- `all_shipped_v1_fixtures_reconcile`: every `*.json` in `fixtures/v1` (at least 8) loads and reconciles.
- `same_fixture_is_byte_stable_across_replays`: replaying `full_close.json` three times gives identical snapshots.
- `fees_and_qty_applied_once_including_duplicate_id`
- `realized_pnl_never_reads_atp_or_kelly`

## DendriteTrader.jl hand-off

Versioning rules from `docs/accounting-contract.md` ([#31](https://github.com/rmems/metabolic-ledger/pull/31)):

- Shipped `fixtures/v1/*.json` files are **immutable**: don't edit, rename, or delete one to make a test pass, and don't relax its expected values or tolerances.
- A new file can go in `fixtures/v1/` (for example a DendriteTrader.jl RM-1864 emission or a new hand-verified case) only if it uses `metabolic-ledger.parity.v1` / `schema_version: 1` exactly, uses only v1 fields and event kinds, and every existing v1 fixture still passes unchanged.
- Any semantic change (units, sign rules, rounding, cost-basis or PnL formulas, error types, event kinds, audit row shape) needs a new schema id and directory, such as `metabolic-ledger.parity.v2` in `fixtures/v2/`. `load_fixture` rejects unknown schema ids and versions, so a v2 file can't be replayed under v1 rules.

The contract says not to change DendriteTrader.jl from this repo.

---

*Added 2026-10-15 by Wiki Keeper (Grok Bot) from code at `37f626f`; updated 2026-10-20 for `17a3817` (#31).*
