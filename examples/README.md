# Wickra Impact examples

One order for ten units, and a book that offers three at 100.1, three at 100.3 and four at
100.8. The mid is 100. What does the order pay?

## What every example prints

```
wickra-impact 0.2.3
avg slippage: 44.0 bps
entry price: 100.44
```

Go, C# and Node.js write the 44 without its decimal. C and C++ print the version and the
length of the report. Start everything in the repository root.

## Rust — `examples/rust/`

```bash
cargo run -q --manifest-path examples/rust/Cargo.toml
```

| Example | What it does |
| --- | --- |
| `src/main.rs` | Reads the two numbers out of a `serde_json::Value`. |

## C / C++ — `examples/c/`

```bash
cargo build -p wickra-impact-c --release
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

| Example | What it does |
| --- | --- |
| `run.c` | Has spec, candles and books as string constants, so all of the input is on one screen. |
| `run.cpp` | The same constants, given to a `wickra::Impact`. |

## C# — `examples/csharp/`

```bash
cargo build -p wickra-impact-c --release
dotnet run --project examples/csharp/Run
```

| Example | What it does |
| --- | --- |
| `Run/Program.cs` | Goes from `report` to `trades[0]` to `entry_price` with `JsonElement`. |

## Go — `examples/go/`

```bash
cargo build -p wickra-impact-c --release      # then stage it, see examples/go/README.md
cd examples/go && go run .
```

| Example | What it does |
| --- | --- |
| `run.go` | Has a struct with just the two fields it prints. |

## R — `examples/r/`

```bash
R CMD INSTALL bindings/r
Rscript examples/r/run.R
```

| Example | What it does |
| --- | --- |
| `run.R` | Cuts both numbers out of the text with `regmatches`. |

## Java — `examples/java/`

```bash
cargo build -p wickra-impact-c --release
mvn -f bindings/java/pom.xml -q install -DskipTests
mvn -f examples/java/pom.xml -q compile exec:exec -Dnative.lib.dir="$PWD/target/release"
```

| Example | What it does |
| --- | --- |
| `src/main/java/org/wickra/impact/examples/Run.java` | Looks for the two expected values in the report and says so if they are not there. |

## Python — `examples/python/`

```bash
pip install wickra-impact
python examples/python/run.py
```

| Example | What it does |
| --- | --- |
| `run.py` | Books as lists of dicts, the shape `json.dumps` turns into what a run takes. |

## Node.js — `examples/node/`

It runs on the binding of this checkout, so build that before `npm install`:

```bash
( cd bindings/node && npm install --no-audit --no-fund && npx napi build --platform --release )
( cd examples/node && npm install --no-audit --no-fund )
node examples/node/run.js
```

| Example | What it does |
| --- | --- |
| `run.js` | Candles and books as object literals. |

## WASM — `examples/wasm/`

```bash
wasm-pack build bindings/wasm --target web
python -m http.server 8000     # then open http://localhost:8000/examples/wasm/slippage.html
```

| Example | What it does |
| --- | --- |
| `slippage.html` | Fills the order three times, by the walk and by the two curves, and lists what each says it cost. |

## Example datasets

[`data/`](data/) has the same order for the command line tool, whole and as a spec alone:

| File | What it is |
|------|------------|
| [`data/requests/thin_book.json`](data/requests/thin_book.json) | spec and data in one file, for `--request` |
| [`data/specs/thin_book.json`](data/specs/thin_book.json) | the spec, for `--spec`; it goes with any data that has a book for each candle |

```bash
cargo run -p wickra-impact -- --request examples/data/requests/thin_book.json
cargo run -p wickra-impact -- --spec examples/data/specs/thin_book.json \
  --data golden/data/deep_book.json     # deep enough: 10 bps, half the spread
```
