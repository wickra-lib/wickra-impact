# Documentation

How an order becomes a price here, and where that differs from a plain backtest. Packages
and first commands are at [impact.wickra.org](https://impact.wickra.org).

| Page | What it answers |
|------|-----------------|
| [BOOK_WALK.md](BOOK_WALK.md) | How an order is walked across levels, and what the fill price means |
| [IMPACT_MODELS.md](IMPACT_MODELS.md) | The fill models: the book walk and the analytic curves, and which needs what |
| [LATENCY.md](LATENCY.md) | What `latency_ms` delays, and what it does not |
| [INHERITANCE.md](INHERITANCE.md) | What is inherited from `wickra-backtest` and what IMPACT replaces |
| [ARCHITECTURE.md](ARCHITECTURE.md) | The crates, the three commands and what a `run` takes |
| [Cookbook.md](Cookbook.md) | Worked runs |

What a rule, a sizing or a stop means is documented once, in
[wickra-backtest](https://github.com/wickra-lib/wickra-backtest), since the strategy is its
`StrategySpec`. The crates and bindings are laid out in
[`../ARCHITECTURE.md`](../ARCHITECTURE.md), the measured figures in
[`../BENCHMARKS.md`](../BENCHMARKS.md).

## Editing the docs

Every number in `BOOK_WALK.md` can be recomputed from
[`../golden/data/thin_book.json`](../golden/data/thin_book.json). Keep it so: a change of
the fill price changes the page, the code and the blessed report together. The pages of
impact.wickra.org are in
[wickra-impact-site](https://github.com/wickra-lib/wickra-impact-site).
