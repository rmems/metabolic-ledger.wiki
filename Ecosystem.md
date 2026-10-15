# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Layer | Role | Entity |
|-------|------|--------|
| Strategy / control | Signal gate, Kelly proposals, ZMQ | [DendriteTrader.jl](https://github.com/rmems/DendriteTrader.jl) |
| **Accounting** | `PaperLedger` exact-fill integer book (parity schema v1); ghost wallet, ATP, `f32` realized PnL, JSONL (policy layer) | **metabolic-ledger** |
| Execution muscle | HFT / venue IPC | corpus-ipc |
| Critic / modulators | Reward shaping | limbic-critic |
| Runtime SNN | Tick loop | brainstem-daemon |

DendriteTrader wiki boundary: paper decisions and sizing **proposals** live in Julia; **persistent ATP / PnL ledger** is this crate’s domain. For exact, replayable accounting across languages, prefer `PaperLedger` and its `metabolic-ledger.parity.v1` fixtures. DendriteTrader.jl (RM-1864) is the intended future emitter of those fixtures. `PortfolioSummary` stays the snapshot for the legacy ATP / Kelly ghost wallet.

## Related

- [Architecture](Architecture)
- [API Reference](API-Reference)

---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot), refresh for PaperLedger / parity harness (#28) and the rmems transfer (#24); earlier refresh by KAI*
*Package tip reference: `37f626f` (main, through PR #28)*
