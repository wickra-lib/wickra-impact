<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Impact — the backtester that knows you would have moved the market" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/ci.svg)](https://github.com/wickra-lib/wickra-impact/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-impact)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/npm.svg)](https://www.npmjs.com/package/wickra-impact-wasm)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/license.svg)](https://github.com/wickra-lib/wickra-impact#license)

# Wickra Impact — WASM

---

**A backtest that pays for its size — for WASM. `npm install wickra-impact-wasm` — pure WebAssembly, runs anywhere a modern JS engine does.**

An order-size slider that tells the truth: drag it, and the page reruns the backtest
against the book it already shows and prints what that size would have paid.

## Install

```bash
npm install wickra-impact-wasm     # wasm-pack's bundler build, for Vite or webpack
```

### Building from this repository (contributors)

```bash
wasm-pack build --target web      # a page without a bundler; it awaits init() first
```

## Quick start

```js
import { Impact } from "wickra-impact-wasm";

const impact = new Impact("{}");          // one handle, a new spec for each size
const ask = (command) => JSON.parse(impact.command(JSON.stringify(command)));

// candles: [{ time, open, high, low, close, volume }, ...]
// books:   [{ bids: [{ price, size }, ...], asks: [{ price, size }, ...] }, ...], one per candle
export function slippage(qty, candles, books) {
  ask({
    cmd: "set_spec",
    spec: {
      strategy: { spec_version: 1, symbol: "CHART", timeframe: "1h",
        indicators: {},
        entry: { ge: [{ price: "close" }, 0] },
        exit: { in_position: true },
        sizing: { type: "fixed_qty", qty },
        execution: { order_type: "market", fill_timing: "next_open" } },
      book_model: { kind: "orderbook_walk" },
    },
  });
  const answer = ask({ cmd: "run", data: { candles, books } });
  return answer.ok === false ? answer.error : answer.impact_stats.avg_slippage_bps;
}
```

Nothing here throws on a missing book or a wrong value, so the function returns the
`error` text for the page to show; `new Impact` alone throws, on JSON that is no spec.
Call `impact.free()` when the widget goes. The commands:
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-impact/blob/main/docs/ARCHITECTURE.md#the-command-surface).

## Benchmark

Natively 1 000 bars take about half a millisecond. How much slower a browser is has not been
measured; the walk itself is not what costs the time
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-impact/blob/main/BENCHMARKS.md)).

## Documentation

- **WebAssembly API page:** <https://impact.wickra.org/api/wasm>
- **A page that compares the three fill models:** [`examples/wasm/slippage.html`](https://github.com/wickra-lib/wickra-impact/blob/main/examples/wasm/slippage.html)
- **Why size matters at all:** [BOOK_WALK.md](https://github.com/wickra-lib/wickra-impact/blob/main/docs/BOOK_WALK.md)

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-impact/blob/main/SECURITY.md>.

## Disclaimer

Wickra Impact is a research and backtesting tool. It measures the slippage an
order would have paid against recorded market data; it does not place orders,
and a measurement over history is not a prediction about the future. Nothing
here is financial advice. Trading carries risk, including the loss of the
capital committed. Use it at your own risk.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-impact/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-impact/blob/main/LICENSE-MIT) at your option.
