<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Impact — the backtester that knows you would have moved the market" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/ci.svg)](https://github.com/wickra-lib/wickra-impact/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-impact)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/npm.svg)](https://www.npmjs.com/package/wickra-impact)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/license.svg)](https://github.com/wickra-lib/wickra-impact#license)

# Wickra Impact — Node.js

---

**A backtest that pays for its size — for Node.js. `npm install wickra-impact` — prebuilt native binary, no system dependencies.**

Depth snapshots from a WebSocket are arrays of price and size already. Keep one per candle
as an object, and the same data tells you what an order of your size would have paid.

## Install

```bash
npm install wickra-impact     # Node.js 22 or newer; x64 and arm64 on Linux, macOS and Windows
```

## Quick start

```js
const { Impact } = require("wickra-impact");

const spec = {
  strategy: { spec_version: 1, symbol: "IMPACT", timeframe: "1h",
    indicators: {},
    entry: { ge: [{ price: "close" }, 0] },
    exit: { in_position: true },
    sizing: { type: "fixed_qty", qty: 10.0 },
    execution: { order_type: "market", fill_timing: "next_open" } },
  book_model: { kind: "orderbook_walk" },
  participation_cap: 1.0, latency_ms: 0,
};

const levels = (rows) => rows.map(([price, size]) => ({ price, size }));
const data = {
  candles: [
    { time: 0, open: 100, high: 100, low: 100, close: 100, volume: 1000 },
    { time: 3600, open: 100, high: 103, low: 100, close: 102, volume: 1000 },
  ],
  books: [
    { bids: levels([[99.9, 100]]), asks: levels([[100.1, 100]]) },
    { bids: levels([[99.9, 100]]), asks: levels([[100.1, 3], [100.3, 3], [100.8, 4]]) },
  ],
};

const impact = new Impact(JSON.stringify(spec));
const { ok, error, impact_stats } = JSON.parse(impact.command(JSON.stringify({ cmd: "run", data })));
if (ok === false) throw new Error(error);
console.log(impact_stats.avg_slippage_bps); // 44: ten units bought at 100.44 with a mid of 100
```

The check for `ok` is needed: `command` does not throw when a book is missing or a value is
out of range, it answers. Only `new Impact` throws, on JSON that is no `ImpactSpec`. The
commands and what `data` may hold:
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-impact/blob/main/docs/ARCHITECTURE.md#the-command-surface).

## Benchmark

10 000 bars with an order on each keep the event loop for some 6 ms, at 1.63 million bars a
second, not counting the `JSON.stringify` of as many books
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-impact/blob/main/BENCHMARKS.md)).

## Documentation

- **Node.js API page:** <https://impact.wickra.org/api/node>
- **Example:** [`examples/node/run.js`](https://github.com/wickra-lib/wickra-impact/blob/main/examples/node/run.js)
- **Orders that arrive late:** [LATENCY.md](https://github.com/wickra-lib/wickra-impact/blob/main/docs/LATENCY.md)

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
