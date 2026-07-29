# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Layer | Role | Entity |
|-------|------|--------|
| Strategy / control | Signal gate, Kelly proposals, ZMQ | [DendriteTrader.jl](https://github.com/Limen-Neural/DendriteTrader.jl) |
| **Accounting** | Ghost wallet, ATP, realized PnL, JSONL | **metabolic-ledger** |
| Execution muscle | HFT / venue IPC | corpus-ipc |
| Critic / modulators | Reward shaping | limbic-critic |
| Runtime SNN | Tick loop | brainstem-daemon |

DendriteTrader wiki boundary: paper decisions and sizing **proposals** live in Julia; **persistent ATP / PnL ledger** is this crate’s domain. Prefer `PortfolioSummary` as the single accounting snapshot for cross-language consumers.

## Related

- [Architecture](Architecture)
- [API Reference](API-Reference)

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `91822f8` (main)*
