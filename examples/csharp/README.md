# Wickra Impact examples — C#

`Run/Program.cs` hands the [C# binding](../../bindings/csharp) a strategy, two candles and
two books and prints the price the walk came to. It loads the fill engine you build here:

```bash
cargo build -p wickra-impact-c --release
```

## Run

```bash
dotnet run --project examples/csharp/Run
```

## The examples

| Example | What it does |
|---------|--------------|
| `Run/Program.cs` | One market order, bought at 100.44 instead of 100. |
