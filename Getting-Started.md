# Getting started

🌐 **English** · [한국어](Getting-Started-KO)

This page takes you from install to a first redaction in each runtime. The per-language guides in the repository cover more detail: [JavaScript](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/javascript.md), [Python](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/python.md), [Rust](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/rust.md), and [CLI](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/cli.md).

All examples use synthetic values. Never test with a real credential.

## Install

Every package is a public beta. Pin the exact version: npm's `latest` tag still points at beta.1.

```bash
npm install @redact-secret/core@0.1.0-beta.5
```

```bash
python -m pip install redact-secret==0.1.0b5
```

```bash
cargo add redact-secret@0.1.0-beta.5
```

```bash
cargo install redact-secret-cli --version 0.1.0-beta.5 --locked
```

Node's prebuilt addons and Python's wheels need no Rust toolchain. For supported runtimes and platforms, see [Runtimes and packages](Runtimes-and-Packages).

## JavaScript (Node.js, browsers, Cloudflare Workers)

```ts
import { initialize, scanAndRedact } from "@redact-secret/core";

await initialize(); // required once, before any other call

const result = scanAndRedact("API_KEY=SYNTHETIC_REVOKED_CONTEXT_VALUE");
console.log(result.text);     // API_KEY=<SECRET_1>
console.log(result.findings); // [{ id: "finding-1", type: "contextual_secret", detector: "generic-token",
                              //    confidence: "high", action: "redact", start: 8, end: 39, ... }]
```

- `initialize()` loads the native addon on Node, or WebAssembly elsewhere. `artifact()` tells you which one loaded (`"addon"` or `"wasm"`).
- Offsets are UTF-16 code units into the **original** input.
- Browsers need a bundler that honors package export conditions and serves the `.wasm` asset with `application/wasm`.

## Python

```python
import redact_secret

result = redact_secret.scan_and_redact("API_KEY=SYNTHETIC_REVOKED_CONTEXT_VALUE")
assert result.text == "API_KEY=<SECRET_1>"
```

No initialization call is needed. Offsets are Unicode code points, so they match `str` indexing.

## Rust

```rust
use redact_secret::{
    default_placeholder_formatter, scan_and_redact, DefaultPolicy, DetectorRegistry, SecretScanError,
};

fn main() -> Result<(), SecretScanError> {
    let registry = DetectorRegistry::with_built_in([])?; // build once, reuse
    let result = scan_and_redact(
        "API_KEY=SYNTHETIC_REVOKED_CONTEXT_VALUE",
        &registry,
        &DefaultPolicy,
        &default_placeholder_formatter,
    )?;
    assert_eq!(result.text(), "API_KEY=<SECRET_1>");
    Ok(())
}
```

Offsets are UTF-8 bytes. The crate has no runtime dependencies.

## CLI

```bash
redact-secret config.txt                     # check; exit 1 if anything is found
redact-secret --json config.txt              # machine-readable metadata report
redact-secret --redact log.txt > safe.txt    # sanitize to a new file
git diff --cached | redact-secret            # check a staged diff (use set -o pipefail)
```

Exit codes: `0` means clean, `1` means found something (check mode), `2` means an error. The CLI never prints matched content.

## The three operations

| You want | Call |
|---|---|
| Findings only, e.g. to warn a user | `scan` |
| Sanitized text and findings | `scanAndRedact` / `scan_and_redact` |
| To redact later, using findings from an earlier `scan` of the same text | `redact(input, findings)` |
| To process text that arrives in pieces | `createIncrementalSanitizer` / `IncrementalSanitizer`, or a stream adapter (see [Incremental and streaming](Incremental-and-Streaming)) |

## Three things to get right from day one

1. **`block` does not throw.** Check `findings.some(f => f.action === "block")` and reject the request yourself.
2. **`warn` leaves text unchanged.** Under the default policy, a medium-confidence finding is reported but not removed. If you need it gone, use a stricter policy (see [Choosing a policy and profile](Choosing-a-Policy-and-Profile)).
3. **On any error, stop.** Never fall back to the unscanned input.

Next: [Safe integration patterns](Safe-Integration-Patterns).
