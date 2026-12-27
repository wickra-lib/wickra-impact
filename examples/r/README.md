# Wickra Impact examples — R

`run.R` is a dozen lines around two calls of the [R package](../../bindings/r). Install
the package on the fill engine of this checkout to try a change of yours:

```bash
cargo build -p wickra-impact-c --release
export WKIMPACT_INC="$PWD/bindings/c/include" WKIMPACT_LIB="$PWD/target/release"
export LD_LIBRARY_PATH="$WKIMPACT_LIB:$LD_LIBRARY_PATH"     # on Windows: PATH
R CMD INSTALL bindings/r
```

## Run

```bash
Rscript examples/r/run.R
```

## The examples

| Example | What it does |
|---------|--------------|
| `run.R` | Ten units, a thin book, 44 basis points. Set the last `size` in the book to 400 and nothing changes; set the first one to 10 and it is 10. |
