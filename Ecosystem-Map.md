# Ecosystem map

🌐 **English** · [한국어](Ecosystem-Map-KO)

Redact Secret spans three repositories. Each one has a clear job, and they connect in specific, one-directional ways.

```mermaid
flowchart TB
    subgraph core["redact-secret (the product)"]
        direction LR
        RC["Rust core"] --> BIND["Bindings:<br/>Node, WebAssembly, Python, CLI"]
        CONF["Conformance corpus"] -.-> BIND
    end

    subgraph reg["Registries"]
        NPM[("npm")]
        CRATES[("crates.io")]
        PYPI[("PyPI")]
    end

    subgraph adapters["redact-secret-adapters"]
        AD["pino, OpenTelemetry,<br/>Python logging adapters"]
    end

    subgraph bench["redact-secret-benchmarks"]
        BM["Benchmarks, evidence,<br/>known-gap records"]
    end

    core -- "lockstep release" --> reg
    reg -- "depends on published core" --> AD
    NPM -- "installs the published package" --> BM
    BM -. "promoted regressions,<br/>pinned support matrix" .-> core
```

## The three repositories

| | [redact-secret](https://github.com/redact-secret/redact-secret) | [redact-secret-adapters](https://github.com/redact-secret/redact-secret-adapters) | [redact-secret-benchmarks](https://github.com/redact-secret/redact-secret-benchmarks) |
|---|---|---|---|
| **Job** | The product: detection, policy, redaction, streaming | Wire logging and tracing hosts to the core | Find where the product is wrong or unproven |
| **Owns** | Rust core, bindings, CLI, [conformance corpus](Conformance-Contract), decision records | Host adapters, their fail-closed markers and walk budgets | Discovery corpora, [evidence tiers](Evidence-Tiers-and-Family-Qualification), [known-gap records](Finding-Promotion-Lifecycle), support-matrix generation |
| **Depends on** | Nothing at runtime (zero-dependency core) | The *published* core packages | The *published* npm package, plus peer scanners as external binaries |
| **Versioning** | One lockstep version for all packages | Independent per package, follows host releases | Not published |
| **Status** | Public beta, `0.1.0-beta.5` | Beta, not yet published | Active; not a release gate |

## Packages

### From `redact-secret`

All share one version (see [Versioning](Versioning-and-Release-Status)).

| Registry | Package | Import / command | Purpose |
|---|---|---|---|
| npm | `@redact-secret/core` | `import … from "@redact-secret/core"` | The JavaScript API. `./common` is the smaller profile; `./node-stream` and `./web-stream` are stream adapters. |
| npm | `@redact-secret/wasm` | (dependency) | WebAssembly build for browsers, edge runtimes, and the Node fallback |
| npm | `@redact-secret/node-<platform>` × 8 | (optional dependency) | Native addons for macOS, Windows, and Linux glibc/musl, each on x64 and arm64 |
| crates.io | `redact-secret` | `use redact_secret::…` | The Rust core |
| crates.io | `redact-secret-cli` | `redact-secret` | The command-line tool |
| PyPI | `redact-secret` | `import redact_secret` | The Python binding (abi3 wheels, CPython 3.10+) |

The Rust crate directories are still named `crates/secret-scan-*`, from the project's earlier name. Every published name is `redact-secret`.

### From `redact-secret-adapters`

| Registry | Package | Host |
|---|---|---|
| npm | `@redact-secret/adapter` | Shared base: value walker and `createMaskSecrets` for Langfuse-style mask callbacks |
| npm | `@redact-secret/adapter-pino` | pino `^10` |
| npm | `@redact-secret/adapter-otel` | OpenTelemetry `sdk-trace-base` `^2` |
| PyPI | `redact-secret-adapters` | stdlib `logging`; OpenTelemetry via `[otel]` |

Not yet published. See [Integrations](Integrations).

## How the pieces connect

**Core → registries → adapters.** Adapters build only against the core's **public, published** API, a four-item contract: `initialize()`, the `scanAndRedact` result shape, `finding.action`, and `findings` as an array. A host SDK release therefore never forces a core release, and a core change that breaks adapters shows up as a type error in the adapters' CI.

**Registries → benchmarks.** The benchmarks install the core exactly as any consumer would. Every benchmark run doubles as a real install-and-use test. The benchmarks never import the core's source.

**Benchmarks → core, through review only.** Findings flow back through the [promotion lifecycle](Finding-Promotion-Lifecycle). A reviewed defect becomes a minimal synthetic fixture in the core's conformance corpus, never a copy of the benchmark corpus. Family evidence flows back as a **pinned** support-matrix file that the core renders into its docs and checks at release.

**What stays in the core repository.** Streaming (`node-stream`, `web-stream`) needs the incremental sanitizer, so it stays in the core. MCP and model-context wiring is kept as a tested example (`examples/mcp-redact`), not an adapter package, because it depends on more than the four-item contract.

## Documentation map

| Looking for | Go to |
|---|---|
| Why it is designed this way | This wiki: [Philosophy](Design-Principles), [How it works](Architecture-Overview) |
| What is supported, family by family | [Support matrix](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix.md) (generated) |
| API details per language | Core repository `docs/guides/` and `docs/reference/` |
| Exact behavior | [`conformance/`](https://github.com/redact-secret/redact-secret/tree/main/conformance) fixtures |
| Why a specific rule exists | [Decision log](Decision-Log) |
| Benchmark results and methodology | [Benchmarks repository `docs/`](https://github.com/redact-secret/redact-secret-benchmarks/tree/main/docs) |
| Adapter internals | [Adapters ARCHITECTURE.md](https://github.com/redact-secret/redact-secret-adapters/blob/main/ARCHITECTURE.md) |
| Security reporting | [SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md) |
