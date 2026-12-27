# Wickra Impact examples — Go

`run.go` prices one order with the [Go binding](../../bindings/go) of this checkout, as its
`go.mod` says. cgo links the library from the folder of your platform, so put it there
first:

```bash
cargo build -p wickra-impact-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_impact.so bindings/go/lib/linux_amd64/
```

## Run

```bash
cd examples/go && go run .
```

## The examples

| Example | What it does |
|---------|--------------|
| `run.go` | Prints `44` basis points and an entry at `100.44`. |
