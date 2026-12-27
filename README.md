<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Impact — the backtester that knows you would have moved the market" width="100%"></a>
</p>

[![Built on Wickra](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/built-on.svg)](https://github.com/wickra-lib/wickra)
[![Status](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/status.svg)](https://github.com/wickra-lib/wickra-impact)
[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/ci.svg)](https://github.com/wickra-lib/wickra-impact/actions/workflows/ci.yml)
[![CodeQL](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/codeql.svg)](https://github.com/wickra-lib/wickra-impact/actions/workflows/codeql.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-impact)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/release.svg)](https://github.com/wickra-lib/wickra-impact/releases/latest)
[![crates.io](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/crates.svg)](https://crates.io/crates/wickra-impact)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/pypi.svg)](https://pypi.org/project/wickra-impact/)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/npm.svg)](https://www.npmjs.com/package/wickra-impact)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/nuget.svg)](https://www.nuget.org/packages/Wickra.Impact)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-impact)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-impact-go)
[![R-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/license.svg)](#license)
[![OpenSSF Scorecard](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/scorecard.svg)](https://scorecard.dev/viewer/?uri=github.com/wickra-lib/wickra-impact)
[![OpenSSF Best Practices](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/best-practices.svg)](https://www.bestpractices.dev/projects/18842)
[![Build provenance](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/provenance.svg)](https://github.com/wickra-lib/wickra-impact/attestations)
[![Docs](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/docs.svg)](https://impact.wickra.org)
[![Verified across 10 languages](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/verified.svg)](golden/)

---

**The backtester that knows you would have moved the market — agent-based fills on
the real historical L2 order book, so slippage is measured, not guessed.**

Every ordinary backtest lies: it fills your order at the close, or at a fixed
slippage estimate, as if your size were invisible. Wickra Impact does not. It
walks your order through the actual recorded L2 order book — eating liquidity
level by level — so the fill price is what the market would really have given you,
impact included.

Impact is one library, `wickra-impact-core`: it **inherits the `wickra-backtest` engine
1:1** (its `StrategySpec`, `RunRequest` and `BacktestReport`) and replaces **only
the fill stage** with an order-book-walk fill engine. It is usable in **Rust,
Python, Node.js, WASM, C, C++, C#, Go, Java and R** over a JSON-over-C-ABI
boundary (`command_json`), plus a reference CLI.

To install it and price a first order in your language go to
**[impact.wickra.org](https://impact.wickra.org)**. A strategy's signals may come from any
indicator of the [catalogue](https://docs.wickra.org/Indicators-Overview), as in the
backtester.

```rust
use wickra_impact_core::{run, ImpactSpec, RunData};

// The moat: walk the order the strategy sent across the real historical book
// and report the price it actually paid, not the one it hoped for.
let spec: ImpactSpec = serde_json::from_str(r#"{
    "strategy": { … },
    "book_model": {"kind": "orderbook_walk"},
    "participation_cap": 1.0,
    "latency_ms": 0
}"#)?;

let report = run(&data, &spec)?;
println!("{} bps average slippage", report.impact_stats.avg_slippage_bps);
```

`orderbook_walk` needs a book, and refuses a run whose data carries none rather
than falling through to a no-op that would report zero slippage. The analytic
models (`linear_impact`, `square_root`) take the depth from the book, so give them one
too: without it they fill no order.

## Status

**0.2.3 — the current release.** Three fill models, a participation cap and latency work
in all ten languages. The command line tool alone comes with
`cargo install wickra-impact`; what is open is in [ROADMAP.md](ROADMAP.md).

## Documentation

- [ARCHITECTURE](docs/ARCHITECTURE.md) — the crates, the inheritance boundary and the JSON-over-C-ABI surface.
- [IMPACT_MODELS](docs/IMPACT_MODELS.md) — the three fill models and their formulas.
- [BOOK_WALK](docs/BOOK_WALK.md) — why every other backtest lies, worked through the `thin_book` example.
- [LATENCY](docs/LATENCY.md) — how a signalled order maps to the book snapshot it fills against.
- [INHERITANCE](docs/INHERITANCE.md) — what IMPACT inherits from `wickra-backtest` unchanged and what it overrides.
- [Cookbook](docs/Cookbook.md) — recipes for common runs.

## How it works

A run request carries the strategy spec, the candle series and — what Impact makes
mandatory — the recorded L2 order books. Where a plain backtest derives a fill
price from a single number, Impact walks the order across the book's price levels,
consuming size at each until the order is filled, and reports the size-weighted
average price. Slippage is counted from the middle between the best bid and the best
ask, so an order the first level can take still pays half the spread.

## Quickstart

Run the `thin_book` worked example — a buy-and-hold order that lifts a thin ask
ladder — through the CLI:

```bash
cargo run -p wickra-impact -- --request examples/data/requests/thin_book.json
```

```
market impact
=============
avg slippage           44.0000 bps
liquidity consumed      1004.40
partial fills                 0
```

The order for 10 units fills `3 @ 100.1 + 3 @ 100.3 + 4 @ 100.8`, a VWAP of
`100.44`, **44 bps** above the mid of 100. A backtest that fills at the open, also 100,
books a profit of 20 on this trade; here it is 15.60, which the summary shows above the
block. Every language binding reproduces that report byte-for-byte.

## ImpactSpec and the book models

An `ImpactSpec` embeds a `wickra-backtest` `StrategySpec` and adds the fill model:

```json
{
  "strategy": { "...": "a wickra-backtest StrategySpec" },
  "book_model": { "kind": "orderbook_walk" },
  "participation_cap": 1.0,
  "latency_ms": 0
}
```

- **`orderbook_walk`** — the moat: consume the real L2 book level by level.
- **`linear_impact` / `square_root`** — analytic curves (`ref·(1 ± coef·q/depth)`
  and `ref·(1 ± coef·√(q/depth))`) for when you know the depth but not its shape: a
  book of one level is enough for them.
- **`participation_cap`** bounds the fraction of a bar's liquidity one order may
  take; the remainder is a partial fill. **`latency_ms`** shifts which book
  snapshot a signalled order fills against.

See [IMPACT_MODELS](docs/IMPACT_MODELS.md) for the formulas and
[BOOK_WALK](docs/BOOK_WALK.md) for the walk in detail.

## Use in any language

The worked example again, from Python and with the files of this repository:

```python
import json
from pathlib import Path
from wickra_impact import Impact

impact = Impact(Path("golden/specs/thin_book.json").read_text())
data = json.loads(Path("golden/data/thin_book.json").read_text())
report = json.loads(impact.command(json.dumps({"cmd": "run", "data": data})))
print(report["impact_stats"]["avg_slippage_bps"])    # 44.0
```

Installing it and pricing an order of your own: [Python](bindings/python/README.md),
[Node.js](bindings/node/README.md), [WebAssembly](bindings/wasm/README.md),
[C and C++](bindings/c/README.md), [C#](bindings/csharp/README.md),
[Go](bindings/go/README.md), [Java](bindings/java/README.md), [R](bindings/r/README.md);
the crate is `wickra-impact-core`. All programs in [`examples/`](examples/) send this one
order.

## Project layout

```
crates/impact-core     the fill engine: book walk, impact models, latency
crates/impact-cli      the reference `wickra-impact` binary
crates/impact-bench    criterion benchmarks
bindings/              the ten language surfaces over one C ABI hub
golden/                the cross-language corpus: specs, data, blessed reports
examples/              one runnable example per language
```

## Building everything from source

```bash
cargo build --workspace --all-features                 # Rust core + CLI + C ABI
(cd bindings/python && maturin develop --release)      # Python
(cd bindings/node   && npm ci && npm run build)        # Node
(cd bindings/wasm   && wasm-pack build --target web)   # WASM
(cd bindings/csharp && dotnet build)                   # C#
(cd bindings/go     && go build ./...)                 # Go
(cd bindings/java   && mvn -q package)                 # Java
R CMD INSTALL bindings/r                               # R
```

Before C#, Go, Java and R comes `cargo build --release -p wickra-impact-c`: they load the C
library, and it has to be where the loader looks.

## Testing

```bash
cargo test --workspace --all-features
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo fmt --all --check
```

Six runs in [`golden/`](golden/), a thin book, a deep one, a capped order, both curves and
a late order, are priced by every binding, and the reports have to equal the stored ones to
the byte. `python scripts/check_binding_surface.py` asserts the ten surfaces stayed in step.

## Requirements

Rust 1.87 for the workspace, 1.88 with the Node.js binding. The published packages run from
Python 3.9, Node.js 22, Go 1.23, Java 22, .NET 8 and R 4.1 on; the C and C++ examples are
built by CMake with a C11 / C++17 compiler.

Impact depends on `wickra-core` for the indicator types and on `wickra-backtest` for
the engine it inherits, both from crates.io.

## Benchmarks

With one order a bar against a book of five levels, a run gets through about 1.85 million
bars a second when it has 1 000 of them, and 1.63 million when it has 10 000. The three fill
models take the same time within noise: signals and accounting cost it, not the walk. See
[BENCHMARKS.md](BENCHMARKS.md) and reproduce with `cargo bench -p impact-bench`.

## Ecosystem

The strategy format, the signals and the accounting are those of
[**wickra-backtest**](https://github.com/wickra-lib/wickra-backtest): run the same spec
there and here, and the difference between the two results is what the book costs you.
Around the books themselves:

- [**wickra-synth**](https://github.com/wickra-lib/wickra-synth) — makes order books from a
  seed, to try a strategy before you have recorded any.
- [**wickra-xray**](https://github.com/wickra-lib/wickra-xray) — shows recorded depth as a
  heatmap, to see where a large order would have had to go.

The other repositories are at [github.com/wickra-lib](https://github.com/wickra-lib).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

See [SECURITY.md](SECURITY.md) and [THREAT_MODEL.md](THREAT_MODEL.md). Impact reads
recorded market data and strategy specs only — no keys, no order placement.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or
  <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option. Use it, fork it, modify it, redistribute it — commercially or
not — file issues, send pull requests; all welcome.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall be
dual licensed as above, without any additional terms or conditions.

## Disclaimer

Wickra Impact is a research and backtesting tool. It measures the slippage an
order would have paid against recorded market data; it does not place orders,
and a measurement over history is not a prediction about the future. Nothing
here is financial advice. Trading carries risk, including the loss of the
capital committed. Use it at your own risk.
