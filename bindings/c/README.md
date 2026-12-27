<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Impact — the backtester that knows you would have moved the market" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/ci.svg)](https://github.com/wickra-lib/wickra-impact/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-impact)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/release.svg)](https://github.com/wickra-lib/wickra-impact/releases/latest)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/license.svg)](https://github.com/wickra-lib/wickra-impact#license)

# Wickra Impact — C / C++

---

**A backtest that pays for its size — for C / C++. `cargo build -p wickra-impact-c --release` — a prebuilt shared/static library plus a generated `wickra_impact.h`, no system dependencies.**

You record the book anyway. Hand the snapshots over with the candles, and the backtest
fills each order from them, level by level, where others assume one price for any quantity.

## Install

```bash
# wickra-impact-c-<target>.tar.gz with header, shared and static library:
#   https://github.com/wickra-lib/wickra-impact/releases
```

A C++ program can use `wickra::Impact` instead of the handle; it is in
[`wickra_impact.hpp`](https://github.com/wickra-lib/wickra-impact/blob/main/bindings/c/include/wickra_impact.hpp),
which you take from the repository.

### Building from this repository (contributors)

```bash
cargo build -p wickra-impact-c --release      # into target/release/
# after a change to the ABI; CI compares the header with the committed one
cbindgen --config cbindgen.toml --crate wickra-impact-c --output include/wickra_impact.h
```

## Quick start

[`examples/c/run.c`](https://github.com/wickra-lib/wickra-impact/blob/main/examples/c/run.c) is the runnable example the CI smoke job executes; in full:

```c
/* A runnable C example: back-test a buy-and-hold strategy against a thin order
 * book through the wickra-impact C ABI and print the market impact. Every
 * language example runs the same thin_book request and prints the same summary. */
#include <stdio.h>
#include <stdlib.h>

#include "wickra_impact.h"

static const char *SPEC =
    "{\"strategy\":{\"spec_version\":1,\"symbol\":\"IMPACT\",\"timeframe\":\"1h\","
    "\"indicators\":{},\"entry\":{\"ge\":[{\"price\":\"close\"},0]},\"exit\":{\"in_position\":true},"
    "\"sizing\":{\"type\":\"fixed_qty\",\"qty\":10.0},"
    "\"execution\":{\"order_type\":\"market\",\"fill_timing\":\"next_open\"}},"
    "\"book_model\":{\"kind\":\"orderbook_walk\"},\"participation_cap\":1.0,\"latency_ms\":0}";

/* The thin_book worked example: the second bar's ask ladder is thin. */
static const char *RUN_CMD =
    "{\"cmd\":\"run\",\"data\":{\"candles\":["
    "{\"time\":0,\"open\":100,\"high\":100,\"low\":100,\"close\":100,\"volume\":1000},"
    "{\"time\":3600,\"open\":100,\"high\":103,\"low\":100,\"close\":102,\"volume\":1000}],"
    "\"books\":[{\"bids\":[{\"price\":99.9,\"size\":100}],\"asks\":[{\"price\":100.1,\"size\":100}]},"
    "{\"bids\":[{\"price\":99.9,\"size\":100}],\"asks\":[{\"price\":100.1,\"size\":3},"
    "{\"price\":100.3,\"size\":3},{\"price\":100.8,\"size\":4}]}]}}";

int main(void) {
    WickraImpact *impact = wickra_impact_new(SPEC);
    if (!impact) {
        fprintf(stderr, "failed to build impact\n");
        return 1;
    }
    int len = wickra_impact_command(impact, RUN_CMD, NULL, 0);
    if (len < 0) {
        fprintf(stderr, "command failed: code %d\n", len);
        wickra_impact_free(impact);
        return 1;
    }
    char *buf = (char *)malloc((size_t)len + 1);
    if (!buf) {
        wickra_impact_free(impact);
        return 1;
    }
    wickra_impact_command(impact, RUN_CMD, buf, (size_t)len + 1);

    printf("wickra-impact %s\n", wickra_impact_version());
    printf("report bytes: %d\n", len);

    free(buf);
    wickra_impact_free(impact);
    return 0;
}
```

### Surface

```c
typedef struct WickraImpact WickraImpact;

WickraImpact *wickra_impact_new(const char *spec_json);   /* NULL on an invalid spec */
void          wickra_impact_free(WickraImpact *handle);   /* NULL-safe */
int32_t       wickra_impact_command(WickraImpact *handle, const char *cmd_json,
                                    char *out, uintptr_t cap);
const char   *wickra_impact_version(void);                /* static NUL string */
```

With `out = NULL` the command runs and you learn how long the report is; the same command
with a buffer of that length plus one hands it over, without a second run. What comes back
negative is no length: `-1` for a null pointer, `-2` for bytes that are not UTF-8, `-3` for
a panic inside the library, which does not cross into your program.

Check the text for `"ok":false` before you read the slippage. A run without books, or with
one book too few, is a complete answer of that kind and not a negative number. The three
commands are in
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-impact/blob/main/docs/ARCHITECTURE.md#the-command-surface).

## Benchmark

About 1.85 million bars a second for a run of 1 000 bars with an order on each and five
levels to walk, measured on the core:
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-impact/blob/main/BENCHMARKS.md).

## Documentation

- **C and C++ API page:** <https://impact.wickra.org/api/c>
- **Examples:** [`run.c` and `run.cpp`](https://github.com/wickra-lib/wickra-impact/tree/main/examples/c)
- **The walk of this example, step by step:** [BOOK_WALK.md](https://github.com/wickra-lib/wickra-impact/blob/main/docs/BOOK_WALK.md)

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
