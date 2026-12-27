# Wickra Impact examples — Java

`Run.java` is a program with one dependency, the [Java binding](../../bindings/java). Maven
finds it after it has been installed from this checkout, and Cargo builds the fill engine
it calls:

```bash
cargo build -p wickra-impact-c --release
mvn -f bindings/java/pom.xml -q install -DskipTests
```

## Run

```bash
mvn -f examples/java/pom.xml -q compile exec:exec -Dnative.lib.dir="$PWD/target/release"
```

Leave out `-Dnative.lib.dir` only if you use the jar from Maven Central, which has the
engine inside.

## The examples

| Example | What it does |
|---------|--------------|
| `src/main/java/org/wickra/impact/examples/Run.java` | Sends the `run` command as one string and searches the answer for the slippage. |
