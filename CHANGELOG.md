# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.4] - 2026-12-27

Corrected documentation and refreshed dependencies; the library code is unchanged.

### Changed

- **Built on wickra-core 2.2.2.** Fifteen bounded oscillators, among them
  `Stochastic`, `WilliamsR`, `Cmo` and `Tsi`, stay inside their documented range at
  saturation; other values of these indicators move by at most a few units in the last
  place.
- **The family pins follow the owners' releases.** `wickra-backtest` =0.2.3 ->
  =0.2.4, `wickra-exchange` =0.2.3 -> =0.2.4 -- the exact pins this repository
  keeps on its siblings move to the versions those repositories release in the
  same train, and every tracked lockfile follows.
- **A release is not measured by Codecov.** A version bump changes generated
  version strings, which counted as untested lines; the tests run as before.
- **macOS is tested once, after the merge.** `ci.yml` runs a pull request on
  Linux and Windows; the push to `main` adds one macOS job that runs the same steps
  for every binding, and a release publishes only once that run is green.
- **A draft pull request cannot be merged by accident.** The ci-ok gate
  now runs on a draft and fails there; skipped, it counted as passed and let
  auto-merge merge a draft the moment it was marked ready, before its CI ran.
- **A release no longer asks Maven Central for its own version.** The check
  whether a version is already on Maven Central read it with `mvn help:evaluate`,
  which first downloads maven-help-plugin from Central; under Central's
  throttling (429) that download failed a release's Maven job. The version is
  now read from `bindings/java/pom.xml` directly.
- **The READMEs and `docs/` say what the engine does.** Slippage is counted from the mid of
  the book, not from the inside price; the 44 basis points of the worked example were
  explained with the wrong one. `linear_impact` and `square_root` take the depth of the
  book's whole side and fill nothing without a book. Python, Node.js and WebAssembly answer
  a failed command with `"ok":false` and do not throw. The C page described the search of
  another product, the Go quick start imported a module `go get` does not install, six
  quick starts used a variable `data` that was never made, and the npm WebAssembly package
  is wasm-pack's bundler build without `init()`.
- **Dependency updates from Dependabot (#132-#136):** `@napi-rs/cli` 3.11.1 and
  `es-toolkit` 1.54.0 in the Node.js lock file, `exec-maven-plugin` 3.7.0 in the Java
  example, `Microsoft.NET.Test.Sdk` 18.12.0 and thirteen GitHub Actions.

### Security

- **`Cargo.lock` takes `serde_json` 1.0.157, `serde` 1.0.230,
  `pin-project-lite` 0.2.19 and `ecdsa` 0.17.1:** `cargo deny check` failed on the
  advisories of `serde_json` 1.0.154 (RUSTSEC-2026-0649, -0650, -0659) and on the
  yanked `serde` 1.0.229 and `ecdsa` 0.17.0.

## [0.2.3] - 2026-11-27

A release of the build and release pipeline; the library code is unchanged.

### Changed

- **The family pins follow the owners' releases.** `wickra-backtest` =0.2.2 ->
  =0.2.3, `wickra-exchange` =0.2.2 -> =0.2.3 -- the exact pins this repository
  keeps on its siblings move to the versions those repositories release in the
  same train, and every tracked lockfile follows.
- **The Maven sources jar no longer carries the native libraries.** The release
  workflow stages every platform's library into the resources before the
  deploy, and the sources jar packed them a second time. A release's size on
  Maven Central roughly halves (measured on wickra-impact 0.2.2: the sources jar
  drops from 3.6 MB to 7 KB, the jar is unchanged).
- **The GitHub Release no longer waits on Maven Central.** Central can refuse a
  release over its monthly publishing limits after every other registry has
  published it, and the release page then never appeared. It now does, and the
  jar is attested in a job of its own once Central has taken it.
- **PyPI uploads go through PyPA's publishing action** instead of
  `maturin upload`, which maturin has deprecated. maturin still builds every
  wheel; token, files and the skip of versions already on PyPI are unchanged.
- **CI retries Maven Central's throttling** (429 and 5xx, eight times with a
  back-off of up to five minutes), and the link check skips r-universe's pages,
  which answer every non-browser client with a Cloudflare challenge.
- **Draft pull requests start no CI.** Every job of the workflows that run
  on pull requests skips a draft, and marking it ready for review starts
  the full run.
- **CI caches the Maven repository with restore-keys.** setup-java's own
  cache keyed on the pom alone, so every version bump started empty and
  fetched every plugin from Maven Central again; in a release train that ran
  into Central's 429 throttling. A changed pom now restores the previous
  cache and downloads only what is new.

## [0.2.2] - 2026-11-26

A maintenance release: it follows wickra-core 2.2.0, builds on Rust 1.100 and
Go 1.27, and ships the refreshed dependency tree.

### Changed

- **Built on wickra-core 2.2.0** (from 2.1.0). The lock takes the indicator
  core's release; the caret requirement already admitted it. Saturated `Rsi` and
  `StochRsi` values are now exactly 100 (and 0), and `TtmSqueeze` detrends its
  momentum per bar, as the reference does, with a warmup of `2 * period - 1`;
  anything here that runs those indicators can report different values with it.
- **The family pins follow the owners' releases.** `wickra-backtest` =0.2.1 ->
  =0.2.2, `wickra-exchange` =0.2.1 -> =0.2.2 -- the exact pins this repository
  keeps on its siblings move to the versions those repositories release in the
  same train, and every tracked lockfile follows.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 101 crates at their
  latest releases within the declared ranges. The npm and Python dev locks are
  re-resolved the same way. The refresh itself changes no manifest.
- **Dependabot's monthly updates** (GitHub Actions, Maven, npm): 4 pull
  requests, each checked against the versions the rest of the family holds.
- **CI and release workflow:** point osv-scanner at the Python lockfiles it was
  silently skipping; install the Node binding with npm ci now that the lock
  names every platform package; correct the action version comments Dependabot
  left behind; ignore the Python extension maturin develop builds; use
  setup-java's *-env-var inputs.

### Fixed

- **Builds on Rust 1.100.** Its `clippy::used_underscore_items` fires on the
  code `#[pymodule]` generates for an underscore-named module function. The
  function has a plain name now and `#[pyo3(name = "_...")]` keeps the extension
  module's import name unchanged.
- **The Go binding links on Windows with Go 1.27,** which rejects
  `-l:<name>.dll` in `#cgo LDFLAGS` as an invalid flag. It is `-l<name>` now;
  the MinGW linker resolves that to the same DLL.

### Security

- **url 2.5.9** in the lockfile, for RUSTSEC-2026-0592: a stack overflow in
  `Url::origin()` on nested `blob:` URLs.
- **rustix 1.1.6** in the lockfile, for RUSTSEC-2026-0486: xattr functions
  marked unwritten bytes as initialised when given a zero-length buffer.
- **quinn-proto 0.11.19** in the lockfile, for RUSTSEC-2026-0523 and
  RUSTSEC-2026-0524: a `MAX_STREAM_DATA` frame could open streams beyond the
  limit, and a long Retry token could panic or exhaust memory in a QUIC client.
- **quinn-udp 0.5.16** in the lockfile, for RUSTSEC-2026-0538: the receive loop
  could spin after a truncated datagram.
- **The GHSA-6w46-j5rx-g56g entry is gone from `osv-scanner.toml`.** It
  covered the pytest 8.4.2 pin of the Python 3.9 CI row. That row runs the
  suite without pytest, so no lock carries an affected pytest any more, and
  osv-scanner reported the entry as unused.

## [0.2.1] - 2026-10-28

A maintenance release: the impact models and their bindings are unchanged. It
ships the security fixes in the dependency tree.

### Changed

- **Built on wickra-core 2.1.0.** The lock takes the indicator core's minor
  release; the `2.0` requirement already admitted it. It adds `RunningDrawdown`
  and updates `MaxDrawdown` in amortised O(1) with the same values; nothing here
  computes differently.
- **The family pins follow the owners' releases.** `wickra-backtest` =0.2.0 ->
  =0.2.1, `wickra-exchange` =0.2.0 -> =0.2.1 -- the exact pins this repository
  keeps on its siblings move to the versions those repositories release in the
  same train, and every tracked lockfile follows.
- **MSRV 1.87** (was 1.86) for the workspace; the Node binding stays at 1.88.
  wickra-exchange reaches `crypto-bigint` and `ctutils` through `p256`, and the
  releases that fix RUSTSEC-2026-0387 and RUSTSEC-2026-0385 require Rust 1.87.
  Every earlier crypto-bigint 0.7 release is yanked, so a fresh resolve could no
  longer build on 1.86.
- **napi 3.15.0 with napi-derive 3.6.13** for the Node binding, moved together
  with napi-derive-backend 6.1.6, napi-build 2.6.0 and napi-sys 3.4.1; the pair
  Dependabot proposed on its own did not compile. `@napi-rs/cli` 3.10.8 builds
  it. All five keep the binding's Rust 1.88 floor.
- **pyo3 0.30.1** for the Python binding, and serde_json 1.0.154. pyo3 0.30
  drops Python 3.8, which the wheels never supported: they still need Python 3.9
  or later.
- **central-publishing-maven-plugin 0.12.0** publishes the Java binding.
- **uv 0.13.5** for the lockfile bootstrap in `scripts/update-lockfiles.sh`.
- **The ecosystem list quotes the backtest registry's count** (495) for the
  products that resolve indicators through it, rather than the core's 514.

### Security

- **crypto-bigint 0.7.9, ctutils 0.4.6 and tokio 1.53.3** in the lockfile, for
  RUSTSEC-2026-0387, RUSTSEC-2026-0385 and RUSTSEC-2026-0386.
- **rustls 0.23.46** in the lockfile, for RUSTSEC-2026-0346 to RUSTSEC-2026-0349:
  TLS secrets in the `Debug` output of client session values, application data
  sent to the outer server after an ECH rejection, Brotli certificate
  decompression allocating before authentication, and a ServerHello downgrade to
  classical key exchange.
- **rustls-webpki 0.103.16 and webpki-roots 1.0.10** in the lockfile, for
  RUSTSEC-2026-0382 and RUSTSEC-2026-0381: certificates chaining through the
  distrusted emSign intermediates are refused.

## [0.2.0] - 2026-10-06

A follow-up release on the wickra 2.0 family.

### Changed

- **Built on wickra 2.0, wickra-backtest 0.2.0 and wickra-exchange 0.2.0.**
  `wickra-core` moves from 1.0 to 2.0, the formula-audit release of the
  indicator core; the exact pin on `wickra-backtest` moves from =0.1.9 to
  =0.2.0; the exact pin on `wickra-exchange` moves from =0.1.8 to =0.2.0; every
  tracked lockfile follows. Indicators the audit corrected return the values of
  their published definitions; wickra's changelog lists them, with the warmup
  changes and the new defaults.

## [0.1.6] - 2026-09-27

A follow-up release: the impact model and its bindings are unchanged. It pins
wickra-backtest 0.1.9, whose strategy-spec schema is now generated by schemars
1.x -- the same schema, still draft 07 -- so schemars 0.8 leaves this
repository's dependency tree.

### Changed

- **Built on wickra-backtest 0.1.9.** The exact pin on `wickra-backtest` moves
  from =0.1.8 to =0.1.9, and every tracked lockfile follows. Besides the family
  crates the locks move `ref-cast` 1.0.27 (new), `ref-cast-impl` 1.0.27 (new),
  `schemars` 0.8.22 -> 1.2.2, `schemars_derive` 0.8.22 -> 1.2.2,
  `serde_derive_internals` 0.29.1 -> 0.30.0.
- **The Node binding's build-tool tree matches the family.** The packages
  `bindings/node/package-lock.json` holds only for `@napi-rs/cli` 3.10.4 are
  resolved again, so every repository in the family builds with one identical
  tree; the CLI itself, which generates the committed loader, stays.
- **The READMEs show the organization's banner as vectors,** so its text stays
  sharp at any width and zoom.

## [0.1.5] - 2026-09-24

A follow-up release: the impact model and its bindings are unchanged. It pins
wickra-exchange 0.1.8, the release that makes exchange's R package build on
r-universe's WebAssembly target and its release pipeline re-runnable.

### Changed

- **Built on wickra-exchange 0.1.8.** The exact pin on `wickra-exchange` moves
  from =0.1.7 to =0.1.8, and every tracked lockfile follows. Nothing in
  exchange's Rust API changed between the two; 0.1.8 fixes its R package's
  WebAssembly build and its Maven Central step.

## [0.1.4] - 2026-09-23

A maintenance release: the impact model and its bindings are unchanged. It
publishes the refreshed dependency tree and toolchain pins.

### Added

- **The Node binding reports which artifact it loaded.** The loader generated
  by `@napi-rs/cli` 3.10.4 exports `__napiBindingTarget` -- `'native'` for the
  native addon, otherwise the WASI flavor it resolved -- and follows a
  `NAPI_RS_NATIVE_LIBRARY_PATH` override to a WASI loader instead of
  misreporting it as native. Typed in `index.d.ts`.

### Changed

- **Built on wickra-core 1.0.6.** The lock takes the indicator core's latest
  release; the `1.0` requirement already admitted it.
- **The family pins follow the owners' releases.** `wickra-backtest` =0.1.7 ->
  =0.1.8, `wickra-exchange` =0.1.6 -> =0.1.7 -- the exact pins this repository
  keeps on its siblings move to the versions those repositories release in the
  same train, and every tracked lockfile follows.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 108 crates to their
  newest versions compatible with the Rust floor (the lock now resolves
  MSRV-aware, see below), run across the family in one pass so every repository
  resolves the same day's versions. The refresh itself changes no manifest.
- **The lockfile resolves for the Rust floor.** `.cargo/config.toml` sets
  `incompatible-rust-versions = "fallback"`, so `cargo update` takes the newest
  version the workspace's `rust-version` can build rather than the newest
  release -- the setting compile, copilot and shazam already carried, now
  family-wide. Without it, a routine refresh elsewhere in the family raised the
  icu crates to 2.3.0, which declares Rust 1.88, above a 1.86 floor. Re-resolved
  under it, the lock steps back to the newest versions the floor can build for
  `icu_collections`, `icu_locale_core`, `icu_normalizer`, `icu_normalizer_data`,
  `icu_properties`, `icu_properties_data`, `icu_provider`, `wasip2`,
  `wit-bindgen`.
- **`@napi-rs/cli` 3.10.4** for the Node binding, the family's line.
- **uv 0.12.18** for the lockfile bootstrap in `scripts/update-lockfiles.sh`,
  with all four platform checksums moved together.
- **The README's static badges are served by the organization** rather than
  hot-linked from shields.io, so they no longer break when shields is down.

### Fixed

- **The Go install line names the published module.** The badge and `go get`
  in `bindings/go/README.md` pointed at the in-repo path
  `github.com/wickra-lib/wickra-impact/bindings/go`, which the Go proxy never
  serves; they now name the mirror `github.com/wickra-lib/wickra-impact-go`, as the
  other bindings' READMEs do.

### Tests

- **The paths through `run` that the golden corpus never walks are covered.**
  Nine tests assert what the report says for the refusals -- an empty dataset,
  a book feed that does not line up, `orderbook_walk` without books, and each
  optional feed of the wrong length -- and for the execution paths: close
  against next-open timing, a short entry, the `stop_loss` and `take_profit`
  intrabar exits, and funding charged from the derivatives feed.

## [0.1.3] - 2026-09-18

### Fixed

- **The Java binding loads the library it ships.** The jar carries the native
  library under `native/<os>-<arch>/` -- the release pipeline stages every
  platform there -- but the loader only ever looked at `-Dnative.lib.dir` and
  the working directory, so a Maven Central consumer got a jar it could not
  load without pointing the JVM at a library it had to build itself. The loader
  now resolves in wickra's order: `-Dnative.lib.dir` when set, the bundled copy
  extracted to a temporary file, every `target/release` or `target/debug` up
  the tree from the working directory and the class's own location, then the
  bare name.

### Changed

- **Family pins follow the owners' releases:** wickra-backtest =0.1.6 -> =0.1.7, wickra-exchange =0.1.5 -> =0.1.6. No code of this repository changes; the engine it links is the one those releases ship.
- **Every README follows wickra's shape.** A cross-repo scan compared the
  heading skeleton of each README against wickra's and this repository's
  differed throughout. The root README opens as wickra's does (banner, badges,
  the one-liner, the live-demo and ecosystem lines, no separate H1), the
  License section carries wickra's wording and its `### Contribution` clause,
  and the shared sections run in wickra's order. Each binding README is
  `Install`, `Quick start`, `Benchmark`, `Documentation`, `Security`,
  `Disclaimer`, `License` with the product's own surface and protocol notes
  as subsections; the registry pages that render them now say how to report a
  vulnerability and under which licence the package ships.
  `examples/README.md` lists every language the way wickra's does, with the
  commands the CI examples job runs; the per-language example READMEs,
  `fuzz/README.md` and the `## Editing the docs` section of
  `docs/README.md` exist as they do in wickra.

### Changed

- **wickra-backtest 0.1.6 and wickra-exchange 0.1.5.** The pins move to the releases the family is on; the lock follows.
  A cross-repo scan lined the 24 wickra-lib repositories up, and the rest is
  what this one spelled differently: the fuzz job runs the family's pinned
  `nightly-2026-07-01` rather than a rolling nightly, and the example job's
  `dotnet-version` reads `8.0.x`.

### Changed

- **wickra-backtest 0.1.6 and wickra-exchange 0.1.5.** The pins move to the releases the family is on; the lock follows.
  A cross-repo scan lined the 24 wickra-lib repositories up, and the rest is
  what this one spelled differently: the fuzz job runs the family's pinned
  `nightly-2026-07-01` rather than a rolling nightly, and the example job's
  `dotnet-version` reads `8.0.x`.

### Changed

- **uv 0.12.15 for the lockfile script.** `scripts/update-lockfiles.sh`
  bootstraps 0.12.15 (was 0.12.13); the pin and all four release
  checksums move together, taken from the release's `.sha256` files.

## [0.1.2] - 2026-09-14

### Security

- **rustls 0.23.45.** RUSTSEC-2026-0285: rustls accepted TLS 1.3 handshake
  messages sent at the wrong encryption level. The lock moves to the
  patched release; nothing in the code changes.

### Fixed

- **The R package installs on macOS and Windows.** r-universe built the
  first release on every platform and failed on ten of thirteen: the package
  object linked the C ABI library but nothing bundled it, so macOS could not
  load `@rpath/libwickra_*.dylib`, and `Makevars.win` still expected the
  header and library through environment variables that r-universe never
  sets, so the Windows link found no symbols at all. The package is in the
  family's form now: `configure` / `configure.win` stage the library into
  `src/`, `install.libs.R` bundles it beside the package object (the DLL under
  its `_abi` name, the dylib and the `.so`), `Makevars.win` links the import
  library `configure.win` builds, a shipped `tests/smoke.R` runs inside the
  tarball, and `DESCRIPTION` states the R floor.

## [0.1.1] - 2026-09-14

### Fixed

- The release workflow uploads the Java jar the provenance job attests. The
  first release published every registry but ended with nothing to attest for
  Java: the Maven job never uploaded a `java-jar` artifact.
- `examples/rust` is a workspace member. It was detached with its own
  `Cargo.lock` that nothing refreshed, so scanners saw a second, older resolve
  beside the root lock.

## [0.1.0] - 2026-09-14

### Fixed

- **A timeframe count that overflows `u64` panicked instead of being
  rejected.** `bar_ms` multiplied the parsed count by the unit's
  milliseconds unchecked; the fuzzer found it (`attempt to multiply with
  overflow`). It is a `BadSpec` error now, with a regression test.
- **CI is green again.** The napi glue (`bindings/node/index.js`) was stale
  against the locked CLI, so the in-sync check failed on every Node job; it
  is regenerated. A test compared an `f64` with `assert_eq!` (clippy
  `float_cmp`). The Examples job ran `cargo run -p wickra-impact-example`
  against a crate that is not a workspace member, pointed `dotnet run` at a
  project directory that does not exist, and the Node and C# examples
  depended on the npm and NuGet packages, which are not published yet: the
  Rust example runs by manifest path, the C# one is `Run`, and both examples
  reference the binding in this checkout, which also un-breaks CodeQL's C#
  autobuild. osv-scanner runs with `--no-resolve`, since the Java example's
  dependency on the unpublished org.wickra artefact cannot be resolved from
  Maven Central until the release exists.
- **The Maven Central publish is idempotent, and waits as long as Central
  takes.** A sibling's first release deployed successfully and still went red:
  Central published after the plugin's default 30-minute wait had expired,
  and a rerun could only fail on the duplicate. The release workflow now skips
  a version already on Central, the plugin waits up to two hours
  (`waitMaxTime`), and the job has the budget for it.
- **The engine pins are exact** (`wickra-backtest = "=0.1.4"`, and the
  exchange client where it is used), as the released siblings pin them, so a
  newer patch on one side cannot leave two copies of the engine in one graph.
- zizmor's `self-repository` note is a documented policy (`.github/zizmor.yml`)
  rather than an open alert per workflow; uv 0.12.13 for the lockfile script.
- **The Python 3.9 CI row runs without pytest.** pytest 9.x requires 3.10,
  so that row could only pin 8.4.2, below the fix for GHSA-6w46-j5rx-g56g
  with no backport. The 3.9 lock carries maturin only, and the row runs the
  same test modules through `bindings/python/tests/run_without_pytest.py`
  (plain functions, plain asserts); 3.10 and up run them under pytest as
  before.
- **The R package builds for WebAssembly on r-universe.** `configure`
  refused the wasm target outright, which would have left the `wasm-release`
  job red on every build. The r-universe wasm image ships cargo and
  emscripten, so `configure` now builds the C ABI staticlib from the release
  tag's source for `wasm32-unknown-emscripten` right there and links it into
  the package object, the way the released siblings do.
- **The exported R functions are documented.** `wkimpact_new`, `wkimpact_command`
  and `wkimpact_version` carried roxygen comments but no generated `man/` pages,
  which `R CMD check` reports as a WARNING on every platform.
- **The two published crates carried names the release could not upload.**
  `impact-core` and `impact-cli` are outside the org's crates.io token scope,
  which creates new crates under the `wickra-` prefix only; `cargo publish` on
  either name returns 403 at upload while `--dry-run` passes, and because the
  publish jobs run in parallel the release would have landed on PyPI, npm,
  NuGet, Maven Central and the Go mirror without ever reaching crates.io.
  `release.yml` already published `-p wickra-impact`, a package that did not
  exist. The core is now `wickra-impact-core` and the CLI crate
  `wickra-impact`, matching the binary it ships and the shape of every
  released sibling. Directories keep their names; only the packages and the
  `wickra_impact_core` path moved. The same audit ran across the family (xray
  paid for this with its first tag).

- **The `latency` golden case proved nothing.** It carried the same two-bar
  dataset as every other spec, and `fill_timing: next_open` plus `ceil(1000 /
  3_600_000)` = one bar put the fill on bar 2 of a two-bar history -- so the
  order was cancelled and the blessed report was all zeros: no trades, no
  slippage, no liquidity consumed. A case named `latency` was pinning "the
  dataset is too short". It now runs over four bars whose books step from 100.10
  to 101.50, so the entry price is what shows the latency moved the fill, and
  two tests pin both halves of the rule: a latency spanning a bar fills against
  the later book, and one running past the recorded history cancels.

- **`cargo-deny` was set to warn about duplicated crates, so it noted that split
  and moved on.** It is an error now. Only four duplicates exist across this
  workspace and each is a crate part-way through a major release reached through
  two ecosystems; they are skipped by name with the reason recorded, so a fifth
  still fails. Verified by putting 6.1.3 back and watching the check fail on
  `convert_case` before the compiler ever ran.

- **`actionlint` failed on five shell constructs the screener had already
  fixed.** `a && b || c` is not if-then-else -- when the publish succeeded but
  the echo failed, the fallback branch ran and reported "already published";
  `local pkg=$(basename …)` and `export PATH="$(cygpath …)"` hide the command's
  exit status behind `local`/`export`; and an asset count taken from `ls` breaks
  on a filename containing a newline. The runner-label config the linter needs
  for `windows-11-arm` was missing too.

- **A yanked crate was in the lockfile.** `wnaf` 0.14.0, reached through `p256`
  -> `wickra-exchange-core`, was yanked from crates.io; 0.14.1 is not.

- **Three steps of the `examples` job ran a file that is not here.** Python,
  Node.js and R each invoked `examples/<lang>/scan.*` -- the screener's file
  name, left over from the port -- so they died on a missing file before
  reaching any assertion.

- **Every language step asserted `"symbol":"BBB"`**, a line from the screener's
  scan report that no example here prints. Each step now matches a string its
  own example emits, read off the format string rather than guessed: the
  assertions were checked against a real run of each example.

- **The Rust example's lockfile pinned the pre-migration engine.** It still held
  `wickra-core` 0.9.9 and `wickra-backtest` 0.1.0 while the workspace declares
  1.0 and 0.1.4, so cargo silently repaired the lock on every build and the
  example was the one reach measured against a different engine than the rest.

- **The C++ example now goes through the C++ hull.** It called the C functions
  directly and rebuilt the two-call length protocol by hand -- the very thing
  `wickra_impact.hpp` exists to remove -- which left the shipped C++ surface
  built by nothing. Verified by running both: the C and C++ examples print
  byte-identical output.

- **Every C++ hull used the include guard `WICKRA_SCREENER_HPP`.** The C headers
  beside them are guarded correctly; only the `.hpp` files shared one name, so
  including two of the family's headers in the same translation unit dropped the
  second silently. Proven by compiling a file that includes two of them and
  names a class from each: `'Env' is not a member of 'wickra'`. All seven now
  compile standalone and together.

- **The hull's usage example could not run.** It showed a spec shaped
  `{"universe":[...]}` and `{"cmd":"scan"}`, the screener's, which this core
  rejects twice over. It now shows this repository's own spec fields and one of
  its own commands.

- **The release notes named the wrong package.** They told a reader
  `install.packages("wickrafeaturestore")` from r-universe, where this package
  is `wickraimpact`. These notes go out with the GitHub release: a reader
  following them installs a different library.

- **The issue and pull-request templates asked for a `FeatureSpec`**, a type
  this repository does not have, so a contributor was asked to attach something
  that does not exist. `GOVERNANCE.md`, `SUPPORT.md` and `CONTRIBUTING.md`
  carried the same substitution, along with the screener's "condition schema"
  for a core that has no conditions.

- **The R `configure` scripts still defined `wkscreen_download`**, the last
  trace of the screener's prefix — the CI-visible half of which already had to
  be fixed once.

- **Six SHA-pinned actions sat on two lines across the family**, and two of the
  splits were inside this repository. `actions/setup-node` is pinned at the same
  commit everywhere, but some call sites annotated it `# v6.4.0`; GitHub's tag
  list says that commit is **v7.0.0** and v6.4.0 is a different one. Dependabot
  reads that comment to decide what to bump, so a wrong one misdirects the tool
  meant to keep the pin current. `Swatinem/rust-cache` ran at two commits at
  once, the older behind a floating `# v2`. Every pin now matches what the
  sibling repositories run, each target checked against the upstream tag list.

- **The CI Java example step compiled a file that is not there.** The `examples`
  job was ported from the screener, whose Java example is a single
  `examples/java/Scan.java` built with `javac`. This repository ships a Maven
  project instead, so the step compiled a missing file and then asserted on
  output the example never prints. It now builds the binding into the local
  repository and runs the example through `mvn exec:exec`, the way the example's
  own javadoc documents -- verified by running it.

- **The `examples` job installed a lockfile that is not here.** It names
  `.github/requirements/ci-dev-py3.txt`, and so does `scripts/update-lockfiles.sh`,
  but the directory held a single `ci-dev.txt` that nothing referenced. The split
  is not cosmetic: the Python matrix includes 3.9, and that single lock pinned
  `pytest==9.1.1` and `iniconfig==2.3.0`, both of which declare
  requires-python >= 3.10.

- **The `python` job installed unpinned.** `pip install maturin pytest` is a
  fetch of whatever the index serves that minute -- the exact thing the locked
  file exists to prevent. It now installs the hash-locked row for its
  interpreter, and the advisory the 3.9 pin sits inside is recorded with its
  reason in `osv-scanner.toml`.

- **Dependabot watched directories that do not exist**, so it reported nothing
  and the silence read as calm. `nuget` pointed at `WickraCompile.Tests`, a
  project name from another repository; `pip` did not cover
  `/.github/requirements` and `npm` did not cover `/examples/node`.

- **The workspace's own core was pinned as a range.** `wickra-impact-core` was named
  six times as `version = "0.1"` -- a caret range -- and the root manifest
  carried no `[workspace.dependencies]` entry for it at all. A published
  `wickra-impact` 0.1.0 would have accepted `wickra-impact-core` 0.1.99, a crate resolving
  against a core it was never built against, in a workspace whose whole point is
  that the pieces move together. It also hid the line from `bump_version.py` and
  `check_version_sync.py`, both of which look for the exact version.

- **`release.yml` overwrote the binding READMEs before packing.** Three steps
  copied the root README over `bindings/python/README.md` (wheel and sdist) and
  `bindings/node/README.md`. They date from when the bindings had no README of
  their own; they do now, one per registry, and `check_readme_links.py` exists to
  keep their links absolute because a relative link is dead on PyPI and npm. The
  copy threw that away and shipped the root README, whose links are relative by
  design. The remaining relative links in the C, C#, Go and WASM READMEs are
  absolute now.

- **The Python wheel would have shipped without its licence texts.**
  `bindings/python/` carried neither `LICENSE-MIT` nor `LICENSE-APACHE`, so
  maturin had nothing to include, while every crate and the release archive
  carry both.

- **`SECURITY.md` named a support policy for releases that do not exist yet.**
  It promised fixes for "the latest `0.x` release line" where there is no
  released line; it now says plainly that nothing is published and names `0.1.0`
  as the first version that will be.

- **`CITATION.cff` described the wrong project.** The abstract and the keyword
  list were the feature store's, describing a feature matrix for a market-impact
  model. `CITATION.cff` is what GitHub's citation box and Zenodo quote back at a
  reader as the project's own words, so it is the one file where a wrong
  description is the project saying it.

- **The Ecosystem section repeated two claims their own repositories had already
  corrected**: DARWIN at "millions of backtests per second" across "the
  514-indicator space", where its benchmark says hundreds of thousands over the
  registry, and GENOME as "a 514-dim live vector", where the dimension is
  whatever the spec's feature list names.

- **CONTRIBUTING.md described a different repository** — feature kinds, label
  kinds, `docs/FEATURES.md`, `docs/LABELS.md`, all of it
  wickra-feature-store's. This is what has been failing the link check on
  `main`.

- **`CMAKE_CXX_STANDARD` asked for C++14** while the C++ hull requires C++17.
  Nothing compiled it, so nothing found out.

### Added

- **Book-refusal tests in every binding.** Python, Node, Go, Java, C#, R, WASM
  and C each check that `orderbook_walk` refuses a run whose data carries no
  book, that it measures 44 bps when the book is there, that an analytic model
  needs none, and that the run is reproducible. That refusal is the one way this
  engine's claim can fail quietly: a binding that swallowed it would report zero
  slippage from the model whose entire purpose is to find some.

- **A core test for the same refusal**, which the Rust suite did not have
  either.

- **A golden test for the C binding**, which had none: all six committed specs,
  byte-identical.

- The blueprint scaffold: `LICENSES/`, `docs/README.md`, the five long-form
  issue templates, the CodeQL config, the actionlint and CodSpeed workflows, the
  five check scripts, a C++ hull, licence copies in every published crate and
  npm package, and a WASM example.

- CI gains `osv`, `links`, `binding-surface`, `semver`, `fuzz-smoke`,
  `examples` and `python-wheel-container-smoke`; the release pipeline gains the
  `gate` and `guard` jobs, provenance over the nupkg, jar and C ABI archives, a
  Maven artifact on the release page, and a Go mirror that builds before it
  publishes.

### Changed

- **The family pins move to the published releases.** `wickra-backtest` and
  `wickra-exchange` come from crates.io rather than git revs, and `wickra-core`
  / `wickra-data` rise from 0.9 to 1.0, so the tree carries one set of indicator
  types rather than two that share none.

- **`BacktestReport` gained `symbol` and `timeframe`** with that bump, so the
  blessed reports were re-blessed. Every number in them is unchanged — only the
  two new fields differ — which is what says the fill engine itself did not
  move.

### Added

- Repository scaffold: governance, supply-chain configuration (`deny.toml`,
  `lychee.toml`, `osv-scanner.toml`, `repo-metadata.toml`), the Rust workspace
  (`wickra-impact-core`, `wickra-impact`, `impact-bench`) with the language-binding crates,
  and the `wickra-backtest` / `wickra-exchange` git dependencies (the engine
  IMPACT inherits and the historical L2 order books it walks).
- `wickra-impact-core`: the market-impact engine — the `BookModel` fill engine
  (order-book walk, linear and square-root impact), the `ImpactSpec` envelope over
  an embedded `wickra-backtest` strategy, latency-to-snapshot mapping, and the
  `run` loop that reconstructs the inherited `BacktestReport` with real order-book
  fills plus an `ImpactStats` block, exposed over the `command_json` boundary
  (`Impact`). A fidelity test pins that a zero-impact run reproduces the engine's
  own result.
- `wickra-impact` CLI over the core: `--request` (a `{spec, data}` bundle),
  `--spec` + `--data`, or `--stdin`, with `--format text|json`. The text output
  summarises the backtest and the market-impact block (average slippage, liquidity
  consumed, partial fills).
- Ten language bindings over the `command_json` boundary: native Rust, Python
  (PyO3), Node.js (napi-rs) and WASM (wasm-bindgen), plus C, C++, C#, Go, Java and
  R over a C ABI hub. Each forwards the command string verbatim, so every binding
  returns the byte-identical `ImpactReport`.
- The golden corpus (`golden/`): six `spec`×`data` pairs and their blessed
  `expected/` reports covering the book-model matrix (`thin_book`,
  `thin_book_capped`, `deep_book`, `linear_impact`, `square_root`, `latency`),
  generate-once / replay-everywhere.
- Test rigor: byte-golden replay, serde/validation conformance, the walk-vs-naive
  proof, proptest invariants over the fill engine, cargo-fuzz targets
  (`spec_parse`, `book_walk`, `run_batch`, `latency_select`), a criterion bench
  crate, and a cross-language golden guard in the bindings.
- Runnable examples in all ten languages plus a CMake/ctest C/C++ harness, each
  running the `thin_book` request to the same summary.
- CI/CD: the full workflow suite (multi-OS × multi-language matrix, coverage,
  cargo-deny, fuzz-smoke, header-drift, CodeQL, Scorecard, zizmor, links,
  nightly bench) and a tag-gated, USER-GO release pipeline.

[Unreleased]: https://github.com/wickra-lib/wickra-impact/compare/v0.2.4...HEAD
[0.2.4]: https://github.com/wickra-lib/wickra-impact/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/wickra-lib/wickra-impact/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/wickra-lib/wickra-impact/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/wickra-lib/wickra-impact/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/wickra-lib/wickra-impact/compare/v0.1.6...v0.2.0
[0.1.6]: https://github.com/wickra-lib/wickra-impact/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/wickra-lib/wickra-impact/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/wickra-lib/wickra-impact/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/wickra-lib/wickra-impact/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/wickra-lib/wickra-impact/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/wickra-lib/wickra-impact/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/wickra-lib/wickra-impact/releases/tag/v0.1.0
