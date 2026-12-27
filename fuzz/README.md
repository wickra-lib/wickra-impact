# Fuzzing Wickra Impact

Recorded books have gaps: a side without levels, a size of zero, a price that is not one.
The walk divides by what it took and by the mid. These
[cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html) targets try to make it, or
the arithmetic of the latency, panic.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01     # as in the fuzz job of ci.yml
```

## Targets

| Target | What it exercises |
| --- | --- |
| `spec_parse` | Arbitrary bytes as an `ImpactSpec`. |
| `book_walk` | One order against any two ladders, straight through `book_model::fill`. |
| `run_batch` | Any strategy over a few fixed candles and books, with the cap clamped into its range. |
| `latency_select` | Any text as a timeframe, and the choice of the snapshot for it. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu book_walk
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu run_batch
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu latency_select
```

Without a limit they go on until they find something. The limit CI sets:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu book_walk -- -max_total_time=30
```
