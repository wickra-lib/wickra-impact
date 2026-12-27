<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Impact — the backtester that knows you would have moved the market" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/ci.svg)](https://github.com/wickra-lib/wickra-impact/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-impact)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/nuget.svg)](https://www.nuget.org/packages/Wickra.Impact)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/license.svg)](https://github.com/wickra-lib/wickra-impact#license)

# Wickra Impact — C#

---

**A backtest that pays for its size — for C#. `dotnet add package Wickra.Impact` — prebuilt native library, no system dependencies.**

What did the strategy lose on the way in, and what on the way out? The report has the
average price of each trade as the recorded book would have given it, so the difference to
a plain backtest is one subtraction.

## Install

```bash
dotnet add package Wickra.Impact     # .NET 8 or later
```

The fill engine is a native library inside the package, picked for your platform at run
time. If you work in this repository, `cargo build -p wickra-impact-c --release` makes it.

## Quick start

```csharp
using System.Text.Json;
using Wickra.Impact;

const string spec = """
{"strategy":{"spec_version":1,"symbol":"IMPACT","timeframe":"1h","indicators":{},
   "entry":{"ge":[{"price":"close"},0]},"exit":{"in_position":true},
   "sizing":{"type":"fixed_qty","qty":10.0},
   "execution":{"order_type":"market","fill_timing":"next_open"}},
 "book_model":{"kind":"orderbook_walk"}}
""";

// Buys at the second bar and sells at the third, each time ten units.
const string run = """
{"cmd":"run","data":{
  "candles":[
    {"time":0,   "open":100,"high":100,"low":100,"close":100,"volume":1000},
    {"time":3600,"open":100,"high":103,"low":100,"close":102,"volume":1000},
    {"time":7200,"open":102,"high":103,"low":101,"close":102,"volume":1000}],
  "books":[
    {"bids":[{"price":99.9,"size":100}],"asks":[{"price":100.1,"size":100}]},
    {"bids":[{"price":99.9,"size":100}],
     "asks":[{"price":100.1,"size":3},{"price":100.3,"size":3},{"price":100.8,"size":4}]},
    {"bids":[{"price":101.9,"size":4},{"price":101.5,"size":6}],
     "asks":[{"price":102.1,"size":100}]}]}}
""";

using var impact = new Impact(spec);
using var answer = JsonDocument.Parse(impact.Command(run));
JsonElement trade = answer.RootElement.GetProperty("report").GetProperty("trades")[0];
Console.WriteLine($"in at {trade.GetProperty("entry_price")}, out at {trade.GetProperty("exit_price")}");
// in at 100.44, out at 101.66; at the opens of 100 and 102 the trade would earn 20, here it is 12.20
```

A string that is no `ImpactSpec` makes the constructor throw an `ArgumentException`. All
else is told in the answer, as `"ok": false` with an `error`; the commands are in
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-impact/blob/main/docs/ARCHITECTURE.md#the-command-surface).

## Benchmark

The walk costs next to nothing: 1.63 million bars a second over 10 000 bars, the same as
with a fill price from a formula
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-impact/blob/main/BENCHMARKS.md)).

## Documentation

- **C# API page:** <https://impact.wickra.org/api/csharp>
- **Example:** [`Program.cs`](https://github.com/wickra-lib/wickra-impact/blob/main/examples/csharp/Run/Program.cs)
- **What is the backtester's and what is not:** [INHERITANCE.md](https://github.com/wickra-lib/wickra-impact/blob/main/docs/INHERITANCE.md)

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
