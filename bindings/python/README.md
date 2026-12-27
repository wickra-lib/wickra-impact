<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Impact — the backtester that knows you would have moved the market" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/ci.svg)](https://github.com/wickra-lib/wickra-impact/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-impact)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/pypi.svg)](https://pypi.org/project/wickra-impact/)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/license.svg)](https://github.com/wickra-lib/wickra-impact#license)

# Wickra Impact — Python

---

**A backtest that pays for its size — for Python. `pip install wickra-impact` — prebuilt wheels for Linux, macOS and Windows, nothing to compile.**

Draw the capacity curve of a strategy: the same rules with one unit, with six, with ten,
and the slippage each size would have paid in the recorded book. Where the profit crosses
zero is as large as it gets.

## Install

```bash
pip install wickra-impact     # CPython 3.9 or newer, no dependencies
```

### Building from this repository (contributors)

```bash
maturin develop --release
```

## Quick start

```python
import json
from wickra_impact import Impact

spec = {
    "strategy": { "spec_version": 1, "symbol": "IMPACT", "timeframe": "1h",
        "indicators": {},
        "entry": {"ge": [{"price": "close"}, 0]},
        "exit": {"in_position": True},
        "sizing": {"type": "fixed_qty", "qty": 10.0},
        "execution": {"order_type": "market", "fill_timing": "next_open"} },
    "book_model": {"kind": "orderbook_walk"},
    "participation_cap": 1.0, "latency_ms": 0,
}

def side(*levels):
    return [{"price": price, "size": size} for price, size in levels]

data = {
    "candles": [
        {"time": 0, "open": 100, "high": 100, "low": 100, "close": 100, "volume": 1000},
        {"time": 3600, "open": 100, "high": 103, "low": 100, "close": 102, "volume": 1000},
    ],
    "books": [
        {"bids": side((99.9, 100)), "asks": side((100.1, 100))},
        {"bids": side((99.9, 100)), "asks": side((100.1, 3), (100.3, 3), (100.8, 4))},
    ],
}

for qty in (1, 6, 10):
    spec["strategy"]["sizing"]["qty"] = qty
    report = json.loads(Impact(json.dumps(spec)).command(json.dumps({"cmd": "run", "data": data})))
    print(qty, report["impact_stats"]["avg_slippage_bps"])
# 1 10.0      half the spread
# 6 20.0      two levels
# 10 44.0     all three
```

`Impact` raises `ValueError` if the JSON is no `ImpactSpec`. `command` raises nothing when a
run fails: the dict then has `"ok": False` and an `error` in place of `impact_stats`. What
can go into `data`, and the other two commands:
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-impact/blob/main/docs/ARCHITECTURE.md#the-command-surface).

## Benchmark

A hundred sizes over 10 000 bars are a million bars, six tenths of a second for the engine
at 1.63 million a second
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-impact/blob/main/BENCHMARKS.md)).

## Documentation

- **Python API page:** <https://impact.wickra.org/api/python>
- **Example:** [`examples/python/run.py`](https://github.com/wickra-lib/wickra-impact/blob/main/examples/python/run.py)
- **Capping, latency, curves:** [Cookbook.md](https://github.com/wickra-lib/wickra-impact/blob/main/docs/Cookbook.md)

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
