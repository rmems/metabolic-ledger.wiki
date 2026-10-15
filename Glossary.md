# Glossary

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Term | Definition |
|------|------------|
| **Ghost trading** | Simulated portfolio, no real funds or venues |
| **ATP** | Quote-unit energy balance (`balance_atp`) |
| **Metabolic cost** | Friction rate on trade notional |
| **Kelly fraction** | Position-size fraction (`kelly_fraction()`) |
| **Decisive trade** | Closed sell with non-zero PnL (for Kelly) |
| **PortfolioSummary** | Canonical realized-PnL snapshot |
| **GhostTradeLog** | One JSONL trade record |
| **PaperLedger** | Integer single-instrument long/flat book that applies accepted fills exactly once (RM-1863) |
| **AcceptedFill** | An already-decided simulated fill (`fill_id`, `event_time_ns`, side, `price_ticks`, `qty_lots`, `fee_subunits`) |
| **Ticks / lots / subunits** | Integer price, size, and quote units defined by `Scale` (`price_scale`, `qty_scale`) |
| **Idempotent replay** | Re-applying the same `fill_id` with the same payload: no second debit, audit row marked `idempotent_replay` |
| **Parity fixture** | `metabolic-ledger.parity.v1` JSON document replayed by `parity::run_fixture` |
| **AtpPolicy** | ATP sizing proposals (`energy_commitment`, `metabolic_cost`); never applied by `PaperLedger` |

---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for PaperLedger / parity harness (#28) and the rmems transfer (#24); earlier refresh by KAI*
*Package tip reference: `37f626f` (main, through PR #28)*
