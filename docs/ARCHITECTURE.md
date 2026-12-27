# Architecture

Wickra Impact is a thin, data-driven layer over the `wickra-backtest` engine. It
changes one thing — how orders fill — and inherits everything else.

## Crates

| Crate           | Role |
|-----------------|------|
| `wickra-impact-core`   | The library: the `BookModel` fill engine, the `ImpactSpec` envelope, latency mapping, the `run` loop, and the `Impact` JSON-command handle. |
| `wickra-impact`    | `wickra-impact`, the reference CLI (`--request` / `--spec`+`--data` / `--stdin`, `--format text\|json`). |
| `impact-bench`  | Criterion benchmarks for `run`. |
| `bindings/*`    | The ten language bindings (Python, Node.js, WASM native; C, C++, C#, Go, Java, R over the C ABI hub). |

## The inheritance boundary

`wickra-impact-core` depends on one version of `wickra-backtest` and reuses its
**public** building blocks directly: `rules::eval_condition` for signals,
`registry::build` / `EvalIndicator` for indicators, `Portfolio` for position and
cash accounting, and `metrics::compute` for the result metrics. The engine offers
no fill-injection hook and its bar loop is private, so `run` rebuilds the bar loop
over those public parts and substitutes its own fill. It reimplements no signal or
metrics logic — only the execution glue (fill timing, sizing, intrabar stops,
funding) is ported faithfully, and a fidelity test pins that a zero-impact run
reproduces the engine's own `BacktestReport`. See [INHERITANCE](INHERITANCE.md).

## The command surface

The whole library is reachable as data over a JSON boundary. `Impact::command_json`
takes one of three commands and returns a response JSON string:

| Command | Answer |
|---------|--------|
| `{"cmd":"set_spec","spec":{...}}` | `{"ok":true}`; the next `run` uses the new `ImpactSpec`. |
| `{"cmd":"run","data":{"candles":[...],"books":[...]}}` | the `ImpactReport`: `report`, as `wickra-backtest` writes it, and `impact_stats`. |
| `{"cmd":"version"}` | `{"version":"..."}` |

`data` has one book for each candle, `{"bids":[{"price":99.9,"size":100}],"asks":[...]}`
with the best price first, and may have `capital` (100 000 if left out), `reference`,
`derivs` and `trades` for indicators that read those. What goes wrong, a missing book, a
`participation_cap` above 1, a command that does not exist, is answered with
`{"ok":false,"error":"..."}` in every language, Python and Node.js included: no exception.
Only the constructor refuses, and only JSON that is not an `ImpactSpec`; the values in it
are checked by `run`. `"{}"` makes a handle without a spec.

The C ABI (`wickra_impact_new` / `_command` / `_free` /
`_version`) exposes that surface with a two-call length protocol; every other
binding wraps the C ABI or calls the core directly, forwarding the command string
verbatim. Because the fill engine lives once in the Rust core and every output is
rounded onto a fixed grid, the `ImpactReport` is **byte-identical** across the CLI
and all ten languages — the property the golden corpus pins.

## Determinism

Every reduction runs serially in a fixed level order and every serialised number
is rounded to a `1e-8` grid, so the same inputs yield the same bytes on every run,
every OS and every binding. The `parallel` feature (rayon) never changes a result;
it only affects how independent runs are scheduled.
