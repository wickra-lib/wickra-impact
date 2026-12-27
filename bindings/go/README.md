<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Impact — the backtester that knows you would have moved the market" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/ci.svg)](https://github.com/wickra-lib/wickra-impact/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-impact)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-impact-go)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/license.svg)](https://github.com/wickra-lib/wickra-impact#license)

# Wickra Impact — Go

---

**A backtest that pays for its size — for Go. `go get github.com/wickra-lib/wickra-impact-go` — over the C ABI via cgo, prebuilt library bundled in the module.**

The collector that stores depth snapshots can also price with them. One snapshot a bar is
enough to learn whether a strategy still works with ten times the quantity.

## Install

```bash
go get github.com/wickra-lib/wickra-impact-go
```

Building takes a C compiler, for cgo. The fill engine is part of the module; for Windows
put `wickra_impact.dll` out of its `lib/windows_amd64` beside the finished program or on
`PATH`.

### Building from this repository (contributors)

```bash
cargo build -p wickra-impact-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_impact.so bindings/go/lib/linux_amd64/
cd bindings/go && go test ./...           # with the library on the loader path
```

## Quick start

```go
package main

import (
	"encoding/json"
	"fmt"

	wickra "github.com/wickra-lib/wickra-impact-go"
)

const spec = `{"strategy":{"spec_version":1,"symbol":"IMPACT","timeframe":"1h","indicators":{},
	"entry":{"ge":[{"price":"close"},0]},"exit":{"in_position":true},
	"sizing":{"type":"fixed_qty","qty":%g},
	"execution":{"order_type":"market","fill_timing":"next_open"}},
	"book_model":{"kind":"orderbook_walk"}}`

const run = `{"cmd":"run","data":{
	"candles":[{"time":0,"open":100,"high":100,"low":100,"close":100,"volume":1000},
		{"time":3600,"open":100,"high":103,"low":100,"close":102,"volume":1000}],
	"books":[{"bids":[{"price":99.9,"size":100}],"asks":[{"price":100.1,"size":100}]},
		{"bids":[{"price":99.9,"size":100}],"asks":[{"price":100.1,"size":3},
			{"price":100.3,"size":3},{"price":100.8,"size":4}]}]}}`

type answer struct {
	Error string `json:"error"`
	Stats struct {
		Bps float64 `json:"avg_slippage_bps"`
	} `json:"impact_stats"`
}

func main() {
	for _, qty := range []float64{1, 6, 10} {
		impact, err := wickra.New(fmt.Sprintf(spec, qty))
		if err != nil {
			panic(err)
		}
		raw, err := impact.Command(run)
		impact.Close()
		if err != nil {
			panic(err)
		}
		var a answer
		if err := json.Unmarshal([]byte(raw), &a); err != nil || a.Error != "" {
			panic(fmt.Sprint(err, a.Error))
		}
		fmt.Printf("%g units: %g bps\n", qty, a.Stats.Bps) // 10, then 20, then 44
	}
}
```

Look at `Error` as the program does: a run that cannot be done is not an `err` of
`Command`, it is an answer with `"ok":false`. Everything a command and its answer hold:
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-impact/blob/main/docs/ARCHITECTURE.md#the-command-surface).

## Benchmark

A year of minute bars, 525 600 of them, takes about a third of a second at 1.63 million
bars a second, with an order on every bar
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-impact/blob/main/BENCHMARKS.md)).

## Documentation

- **Go API page:** <https://impact.wickra.org/api/go>
- **Example:** [`examples/go/run.go`](https://github.com/wickra-lib/wickra-impact/blob/main/examples/go/run.go)
- **Walk or formula:** [IMPACT_MODELS.md](https://github.com/wickra-lib/wickra-impact/blob/main/docs/IMPACT_MODELS.md)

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
