# WASM

The WebAssembly build runs the same Rust core in the browser or any WASM runtime.
Construct a `Compiler` and drive it with `command(json) -> json`.

```bash
npm install wickra-compile-wasm    # a build for bundlers, ready on import
# without a bundler, from the repository: wasm-pack build bindings/wasm --target web
```

```javascript
import { Compiler } from 'wickra-compile-wasm'

const c = new Compiler()
const spec = { strategy: { symbol: 'x', timeframe: '1h',
  indicators: { f: { type: 'Ema', params: [3] } },
  entry: { cross_above: ['f', 'f'] }, exit: { cross_below: ['f', 'f'] },
  sizing: { type: 'fixed_qty', qty: 1 } }, target: { kind: 'wasm' }, crate_name: 'demo' }
const resp = JSON.parse(c.command(JSON.stringify({ cmd: 'compile', dry_run: true, spec })))
console.log(resp.manifest.project_hash)
```

The same spec yields a manifest byte-identical to the native build. See the
[live demo](https://live.wickra.org) for the Wickra core running in your browser.

## More

- [npmjs.com/package/wickra-compile-wasm](https://www.npmjs.com/package/wickra-compile-wasm)
- [Source & examples](https://github.com/wickra-lib/wickra-compile/tree/main/bindings/wasm)
