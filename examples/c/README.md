# Wickra Impact — C / C++ examples

`run.c` fills one order from a thin book and prints how long the report is; pipe `buf` to a
JSON library of your choice for more. It needs
[`wickra_impact.h`](../../bindings/c/include/wickra_impact.h). `run.cpp` includes
[`wickra_impact.hpp`](../../bindings/c/include/wickra_impact.hpp) and gets the report as a
`std::string`.

## Build the library

From the workspace root:

```sh
cargo build -p wickra-impact-c --release
```

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/run.c -I bindings/c/include -L target/release -lwickra_impact -lm -o run
LD_LIBRARY_PATH=target/release ./run        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/run.c -I bindings/c/include target/release/wickra_impact.dll -lm -o run.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `run.c` | Asks for the length, allocates, asks again. |
| `run.cpp` | Asks once and catches `wickra::ImpactError`. |
| `book_required_test.c` | A test: a walk without books is refused, not answered with zero slippage. |
| `golden_test.c` | A test: the six reports of [`golden/`](../../golden), byte for byte. |

## Usage shape

One handle can price many days: the spec stays in it, and each `run` brings its own candles
and books. Nothing of a run is kept for the next one, so the order of the days does not
matter.
