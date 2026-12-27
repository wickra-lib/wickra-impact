<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Impact — the backtester that knows you would have moved the market" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/ci.svg)](https://github.com/wickra-lib/wickra-impact/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-impact)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/license.svg)](https://github.com/wickra-lib/wickra-impact#license)

# Wickra Impact — R

---

**A backtest that pays for its size — for R. `install.packages("wickraimpact", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

The square-root law says that impact grows with the root of the order over the depth. Here
it stands beside a walk through the recorded book, on the same strategy and the same bars,
so you can fit its coefficient instead of quoting one.

## Install

```r
install.packages("wickraimpact", repos = "https://wickra-lib.r-universe.dev")
```

For R 4.1 or later. A C compiler builds the small wrapper, Rtools on Windows; the fill
engine is downloaded in the version of the package.

### Building from this repository (contributors)

These two variables keep the installation from downloading:

```bash
cargo build -p wickra-impact-c --release
export WKIMPACT_INC="$PWD/bindings/c/include" WKIMPACT_LIB="$PWD/target/release"
R CMD INSTALL bindings/r
Rscript bindings/r/tests/run_tests.R     # target/release on LD_LIBRARY_PATH, DYLD_LIBRARY_PATH or PATH
```

## Quick start

```r
library(wickraimpact)

spec <- function(model) sprintf('{
  "strategy":{"spec_version":1,"symbol":"IMPACT","timeframe":"1h","indicators":{},
    "entry":{"ge":[{"price":"close"},0]},"exit":{"in_position":true},
    "sizing":{"type":"fixed_qty","qty":10.0},
    "execution":{"order_type":"market","fill_timing":"next_open"}},
  "book_model":%s}', model)

run <- '{"cmd":"run","data":{
  "candles":[{"time":0,"open":100,"high":100,"low":100,"close":100,"volume":1000},
             {"time":3600,"open":100,"high":103,"low":100,"close":102,"volume":1000}],
  "books":[{"bids":[{"price":99.9,"size":100}],"asks":[{"price":100.1,"size":100}]},
           {"bids":[{"price":99.9,"size":100}],
            "asks":[{"price":100.1,"size":3},{"price":100.3,"size":3},{"price":100.8,"size":4}]}]}}'

bps <- function(model) {
  answer <- wkimpact_command(wkimpact_new(spec(model)), run)
  as.numeric(sub('.*"avg_slippage_bps":([0-9.]+).*', "\\1", answer))
}
bps('{"kind":"orderbook_walk"}')                # 44
bps('{"kind":"square_root","coef":0.0044}')     # 44: the order takes the whole side, so coef is the impact
```

If the answer has `"ok":false` in it, the run could not be done, and `as.numeric()` warns
because there is no number; only a text that is no `ImpactSpec` stops the script. The
commands:
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-impact/blob/main/docs/ARCHITECTURE.md#the-command-surface).

## Benchmark

Each evaluation of such a fit over 1 000 bars takes the engine about half a millisecond, at
1.84 million bars a second for the square root and 1.85 for the walk
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-impact/blob/main/BENCHMARKS.md)).

## Documentation

- **R API page:** <https://impact.wickra.org/api/r>
- **Example:** [`examples/r/run.R`](https://github.com/wickra-lib/wickra-impact/blob/main/examples/r/run.R)
- **The formula and its depth:** [IMPACT_MODELS.md](https://github.com/wickra-lib/wickra-impact/blob/main/docs/IMPACT_MODELS.md#square_root)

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
