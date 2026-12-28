# About Wickra Compile

Wickra Compile turns a strategy spec into a Rust project that is ready to build: for
WebAssembly, as a native program, or as a `no_std` library for a microcontroller. A
compile is a JSON document — **data, not code** — so the manifest it produces is
byte-for-byte identical in every one of ten languages and reproducible across runs.

## What makes it different

- **Strategy in, project out.** You put your strategy into a `CompileSpec` — the same
  `StrategySpec` `wickra-backtest` runs — and the compiler checks it and generates a
  Rust project with the spec inside.
- **Three targets.** A WASM module, a native program, or a static `no_std` library for
  an allow-listed microcontroller — one spec, whichever target you name.
- **A reproducible manifest.** The list of generated files with their hashes plus the
  canonical spec hash (`project_hash`) is byte-identical across all ten bindings.
- **Checked against the backtester.** A spec that `wickra-backtest` could not read is
  refused before a file is written.

## What a generated project does today

It hands the spec back: the WASM module through two functions, the program by printing
it, the library through a function that returns it. It takes no prices and gives no
signals. Running the strategy inside the project is the next step on the
[roadmap](https://github.com/wickra-lib/wickra-compile/blob/main/ROADMAP.md); until
then, [Wickra Backtest](https://backtest.wickra.org) runs the same spec.

## Why it exists

Taking a strategy to another runtime usually means rewriting it in the language that
runtime speaks. Wickra Compile keeps the strategy **data** and generates the project
around it, exposing the compiler as a JSON-over-C-ABI data API to Rust, Python,
Node.js, WASM and — over a C ABI — C, C++, C#, Go, Java and R. Write the spec
anywhere, emit the same project everywhere.

## Open source

The compiler core, the CLI and all ten bindings live in one repository,
[wickra-lib/wickra-compile](https://github.com/wickra-lib/wickra-compile), under
[MIT](https://github.com/wickra-lib/wickra-compile/blob/main/LICENSE-MIT) or
[Apache-2.0](https://github.com/wickra-lib/wickra-compile/blob/main/LICENSE-APACHE).

## Disclaimer

Wickra Compile generates projects from a spec and does not judge the strategy in it. The
[Wickra disclaimer](https://wickra.org/about#disclaimer) applies.
