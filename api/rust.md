# Rust

The native crate. Compile a `CompileSpec` with `compile`, or drive a `Compiler`
handle with the JSON command protocol every other binding uses.

```bash
cargo add wickra-compile-core
```

```rust
use std::path::Path;
use wickra_compile_core::{compile, CompileSpec};

// SPEC: the CompileSpec JSON of the home page. The project is generated and built with
// cargo; `generate(&spec)` stops before the build, as `dry_run` does.
let spec = CompileSpec::from_json(SPEC).expect("valid spec");
let artifact = compile(&spec, Path::new("_out")).expect("compile");

println!("{}", artifact.manifest.project_hash);
```

## More

- [crates.io/crates/wickra-compile](https://crates.io/crates/wickra-compile) - [docs.rs](https://docs.rs/wickra-compile)
- [Source & examples](https://github.com/wickra-lib/wickra-compile/tree/main/examples/rust)
- [CompileSpec & targets](https://github.com/wickra-lib/wickra-compile/blob/main/docs/COMPILESPEC.md)
