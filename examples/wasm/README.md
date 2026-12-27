# Wickra Impact WASM examples

`slippage.html` puts the walk next to the two formulas. Press the button and compare: 44
basis points from the book, 1 000 from the linear curve and 5 000 from the square root with
the coefficients in the script, which are there to be changed.

## Build

```bash
wasm-pack build bindings/wasm --target web     # the page loads the module from bindings/wasm/pkg
```

## Serve

```bash
python -m http.server 8000     # in the repository root
```

Go to <http://localhost:8000/examples/wasm/slippage.html>. From a `file://` address the
browser would block the module.

## Demos

| Demo | What it shows |
|------|---------------|
| `slippage.html` | A new `Impact` per model, one row each, and the three reports as JSON below. |

## See also

- [`bindings/wasm/README.md`](../../bindings/wasm/README.md) — the npm package, with one
  handle for many order sizes.
- [`docs/IMPACT_MODELS.md`](../../docs/IMPACT_MODELS.md) — what `coef` multiplies.
