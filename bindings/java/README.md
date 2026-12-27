<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Impact — the backtester that knows you would have moved the market" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/ci.svg)](https://github.com/wickra-lib/wickra-impact/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-impact)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-impact)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-impact/license.svg)](https://github.com/wickra-lib/wickra-impact#license)

# Wickra Impact — Java

---

**A backtest that pays for its size — for Java. `org.wickra:wickra-impact` — prebuilt native library inside the jar, no JNI, no system dependencies.**

How much of the book may one order take before the backtest stops being honest? Set a
participation cap, and what exceeds it stays unfilled and is counted, instead of being
bought at a price nobody offered.

## Requirements

**JDK 22 or later.** The JVM wants `--enable-native-access=ALL-UNNAMED`, because the fill
engine is a native library.

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-impact</artifactId>
  <version>0.2.4</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-impact:0.2.4")
```

The jar holds the engine for every platform and unpacks yours the first time an `Impact`
is made. Give `-Dnative.lib.dir=<dir>` to load your own build; `mvn test` in this
repository takes the one `cargo build -p wickra-impact-c` left in `target/debug`.

## Quick start

```java
import org.wickra.impact.Impact;

public class Capped {
    public static void main(String[] args) {
        // An order for ten units that may take half of what is offered.
        String spec = """
            {"strategy":{"spec_version":1,"symbol":"IMPACT","timeframe":"1h","indicators":{},
               "entry":{"ge":[{"price":"close"},0]},"exit":{"in_position":true},
               "sizing":{"type":"fixed_qty","qty":10.0},
               "execution":{"order_type":"market","fill_timing":"next_open"}},
             "book_model":{"kind":"orderbook_walk"},"participation_cap":0.5}""";

        String run = """
            {"cmd":"run","data":{
              "candles":[{"time":0,"open":100,"high":100,"low":100,"close":100,"volume":1000},
                         {"time":3600,"open":100,"high":103,"low":100,"close":102,"volume":1000}],
              "books":[{"bids":[{"price":99.9,"size":100}],"asks":[{"price":100.1,"size":100}]},
                       {"bids":[{"price":99.9,"size":100}],
                        "asks":[{"price":100.1,"size":3},{"price":100.3,"size":3},
                                {"price":100.8,"size":4}]}]}}""";

        try (Impact impact = new Impact(spec)) {
            String report = impact.command(run);
            System.out.println(report.substring(report.indexOf("\"impact_stats\"")));
            // "impact_stats":{"avg_slippage_bps":18.0,...,"orders_partially_filled":1}}
        }
    }
}
```

Five units were bought at 18 basis points, and five were not. `new Impact` throws an
`IllegalArgumentException` if the text is no `ImpactSpec`; a cap of 2 is only found by the
run, whose answer then is `"ok":false` with the reason. All commands:
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-impact/blob/main/docs/ARCHITECTURE.md#the-command-surface).

## Benchmark

`orderbook_walk` and `linear_impact` both run at about 1.85 million bars a second over
1 000 bars, `square_root` at 1.84: choose the model by what you know of the book, not by
its speed
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-impact/blob/main/BENCHMARKS.md)).

## Documentation

- **Java API page:** <https://impact.wickra.org/api/java>
- **Example:** [`Run.java`](https://github.com/wickra-lib/wickra-impact/blob/main/examples/java/src/main/java/org/wickra/impact/examples/Run.java)
- **What a cap does to each model:** [IMPACT_MODELS.md](https://github.com/wickra-lib/wickra-impact/blob/main/docs/IMPACT_MODELS.md#participation-cap)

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
