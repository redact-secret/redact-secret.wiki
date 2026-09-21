# Runtimes and packages

🌐 **English** · [한국어](Runtimes-and-Packages-KO)

Every surface runs the same Rust core. Bindings translate values, ranges, and errors; none of them has its own detector. Details below reflect `0.1.0-beta.5`.

## Packages

All packages share one lockstep version and one `v{version}` tag.

| Registry | Package | Purpose |
|---|---|---|
| npm | `@redact-secret/core` | The JavaScript API for Node.js and browsers |
| npm | `@redact-secret/wasm` | WebAssembly build (browser, edge, Node fallback); `./common` for the `common` profile |
| npm | `@redact-secret/node-<platform>` | Native N-API addons, installed automatically as optional dependencies |
| crates.io | `redact-secret` | The Rust core library |
| crates.io | `redact-secret-cli` | The `redact-secret` command |
| PyPI | `redact-secret` (import `redact_secret`) | Python binding; beta.5 is spelled `0.1.0b5` |

> npm's `latest` tag still points at beta.1. Install `@redact-secret/core@beta` or pin the exact version. See [release status](https://github.com/redact-secret/redact-secret/blob/main/docs/releases/status.md).

## Runtime support

| Runtime | How it loads | Range unit | Status |
|---|---|---|---|
| Node.js 20, 22, 24 | Native addon: macOS, Windows, Linux glibc and musl, each x64 and arm64 | UTF-16 code units | Supported |
| Node.js on other platforms, or if the addon fails to load | Falls back to the WebAssembly build; `artifact()` reports `"wasm"` | UTF-16 code units | Supported |
| Browsers (Chromium, Firefox, WebKit) | WebAssembly | UTF-16 code units | Supported |
| Cloudflare Workers (`workerd`) | WebAssembly via a dedicated `workerd` export condition | UTF-16 code units | Supported |
| Vercel Edge | — | — | **Unsupported** (see below) |
| CPython 3.10+ | abi3 wheels: manylinux, musllinux, macOS, Windows, each x64 and arm64 | Unicode code points | Supported; a source build needs Rust |
| Rust 1.88+ (MSRV) | Direct crate | UTF-8 bytes | Supported |
| CLI | Native binary: macOS, Windows, Linux glibc, each x64 and arm64 | UTF-8 bytes | Supported; no musl build |

**Range units differ by runtime on purpose.** Each binding reports offsets in the unit its host language uses to index strings, so `text.slice(start, end)` works natively. The selected span is identical across runtimes; only the numbers differ. See [Offsets and Unicode](Offsets-and-Unicode).

### How JavaScript picks an artifact

```mermaid
flowchart TD
    I["await initialize()"] --> C{"Package export<br/>condition"}
    C -- node --> A{"Matching native addon<br/>installed and loadable?"}
    A -- yes --> AD["Native addon<br/>artifact() = addon"]
    A -- no --> WF["WebAssembly fallback<br/>artifact() = wasm"]
    C -- browser --> WB["WebAssembly<br/>fetched by the glue"]
    C -- workerd --> WW["WebAssembly<br/>bundler-compiled module"]
    AD --> P{"Version and profile<br/>match the entry point?"}
    WF --> P
    WB --> P
    WW --> P
    P -- yes --> OK(["Ready"])
    P -- no --> ERR(["INITIALIZATION_FAILED"])
```

Vercel Edge resolves the `browser` condition, but its initialization fails there (see below).

**JavaScript always calls `await initialize()` first.** On Node with a native addon this is close to a no-op. It stays in the shared contract so application code works unchanged on every runtime, and a loading failure surfaces in one place.

### Why Vercel Edge is unsupported

Vercel's reference Edge engine (`@edge-runtime/vm`) evaluates a classic script with no ES module loader. Every import, including the `.wasm` module, would have to be inlined by Vercel's build tooling before the code runs. The package cannot control or verify that step. Nobody has observed a real Vercel production build working, so the project does not claim support. See the decision [Verify edge runtimes](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-verify-edge-runtimes.md).

## The CLI

```bash
redact-secret config.txt              # check a file
redact-secret --json config.txt       # JSON metadata report
redact-secret --redact input.txt > sanitized.txt
```

| Exit | Check mode | Redact mode |
|---|---|---|
| 0 | No findings | Output written |
| 1 | At least one finding, including `warn` and `allow` | — |
| 2 | Usage, read, UTF-8, limit, or write failure | Failed; output may be partial |

The CLI never prints matched content. It does not walk directories, and it does not edit files in place. With stdin in a pipeline, enable `set -o pipefail` and accept output only after exit 0. See the [CLI guide](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/cli.md).

## Not provided

- Go binding or stable C ABI
- Pure-Python or pure-JavaScript detector fallback. Node uses the WebAssembly build of the same core instead.
- `common` profile in Python or the CLI
- musl CLI binary

## Sources

- [README: Architecture at a glance](https://github.com/redact-secret/redact-secret/blob/main/README.md#architecture-at-a-glance)
- [ARCHITECTURE.md: Runtime surfaces and range units](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#runtime-surfaces-and-range-units)
- [Python packaging](https://github.com/redact-secret/redact-secret/blob/main/docs/python-packaging.md), [Rust workspace](https://github.com/redact-secret/redact-secret/blob/main/docs/rust-workspace.md)
- Decisions: [Define runtime bindings](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-define-runtime-bindings.md), [Node WebAssembly fallback](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-add-node-webassembly-fallback.md), [musl Node addons](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-publish-musl-node-addon-packages.md), [Verify edge runtimes](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-verify-edge-runtimes.md)
