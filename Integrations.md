# Integrations

🌐 **English** · [한국어](Integrations-KO)

Redact Secret's core does not import any logging, tracing, or AI framework. Integrations live in two places:

- **[redact-secret-adapters](https://github.com/redact-secret/redact-secret-adapters):** installable packages for logging and tracing hosts.
- **Examples in the core repository:** tested reference code for use cases that have no package.

> The core decides what a secret is. Adapters decide nothing. They carry text into the core and carry its answer back out.

## Adapter packages

| Package | Registry | Host | Status |
|---|---|---|---|
| `@redact-secret/adapter-pino` | npm | pino `^10.0.0` via `hooks.logMethod` | Beta, not yet published |
| `@redact-secret/adapter-otel` | npm | `@opentelemetry/sdk-trace-base` `^2.0.0`, as a `SpanProcessor` | Beta, not yet published |
| `redact-secret-adapters` | PyPI | stdlib `logging.Filter`; OpenTelemetry via the `[otel]` extra | Beta, not yet published |
| `@redact-secret/adapter` | npm | Shared base used by the others | Beta, not yet published |

Adapters version independently of the core, because hosts move on their own schedule. Each package's host range is exactly what CI installs and tests, at both ends of the range. Everything stays pre-1.0 while the core is.

### What each adapter does

- **pino:** redacts by value inside message strings, format arguments, and errors. pino's own `redact` option censors by object path and cannot see a token inside a string. Use both.
- **OpenTelemetry:** redacts every string attribute on a span and its events before the span reaches the next processor. Attribute names are not allowlisted, so GenAI and OpenInference attributes such as `gen_ai.prompt` and `input.value` are covered automatically.
- **Python `logging`:** adds value-based redaction, which the standard library lacks.
- **Langfuse and other masking callbacks:** no dedicated package. Pass `createMaskSecrets()` (JS) or `mask_secrets` (Python) as the host's `mask` function.

### How adapters are layered

Each adapter is a thin stack over the core. Only the top layer knows the host, and only the bottom layer calls the core, which is passed in rather than imported:

```mermaid
flowchart TB
    HOST["Host: pino, OpenTelemetry,<br/>Python logging, Langfuse"] --> L3["L3 host seam<br/>matches the host structurally,<br/>never imports it"]
    L3 --> L2["L2 value-tree walker<br/>depth, width, and leaf budgets"]
    L2 --> L1["L1 mask-leaf<br/>one string, fails closed"]
    L1 --> L0["L0 core scanAndRedact<br/>passed in"]
    L2 -. "over budget" .-> M1["[REDACTED:LIMIT_EXCEEDED]"]
    L2 -. "cycle" .-> M4["[REDACTED:CYCLE]"]
    L1 -. "block finding" .-> M2["[REDACTED:BLOCKED]"]
    L1 -. "any error" .-> M3["[REDACTED:ERROR]"]
```

### How adapters fail

Adapters walk structured values (objects, arrays, span attributes) under fixed budgets. They never let an error put text on the wire:

| Marker | When |
|---|---|
| `[REDACTED:BLOCKED]` | A `block` finding. The entire value is replaced, not just the span. |
| `[REDACTED:ERROR]` | Any failure in the core call, including an uninitialized core |
| `[REDACTED:LIMIT_EXCEEDED]` | A value beyond a walk budget. It is never passed through unscanned. |
| `[REDACTED:CYCLE]` | A self-referencing object |

The default budgets are depth 8, 1,000 array items, 200 object keys, 200,000-character strings, and 5,000 total leaves. The markers are public API and change only in a major version.

## Integrations in the core repository

| Use case | Where | Status |
|---|---|---|
| Streaming (Web Streams, Node streams) | `@redact-secret/core/web-stream`, `@redact-secret/core/node-stream` | Part of the core package. Streams need the incremental sanitizer, so they stay with the core. |
| MCP and model/tool context | [`examples/mcp-redact`](https://github.com/redact-secret/redact-secret/tree/main/examples/mcp-redact) | Tested example only; no package |
| Browser plus server pattern | [`examples/safe-integration`](https://github.com/redact-secret/redact-secret/tree/main/examples/safe-integration) | Example |
| Log and trace masking reference code | [`examples/logging-redaction`](https://github.com/redact-secret/redact-secret/tree/main/examples/logging-redaction), [`examples/tracing-masking`](https://github.com/redact-secret/redact-secret/tree/main/examples/tracing-masking) | Examples. Superseded by the adapter packages once those are published. |

## Not provided

- **LangChain:** no integration exists.
- **Web framework middleware** (Express, FastAPI, and so on): out of core scope. Call `scanAndRedact` in your own handler, following the [Trust model](Trust-Model).
- **Anything that makes its own detection decision:** an adapter that second-guesses the core would become a second detector, which the [one-implementation principle](Design-Principles#one-implementation) rules out.

## Sources

- [Adapters README](https://github.com/redact-secret/redact-secret-adapters/blob/main/README.md) and [ARCHITECTURE.md](https://github.com/redact-secret/redact-secret-adapters/blob/main/ARCHITECTURE.md)
- Decision: [Graduate adapters to a separate repository](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-graduate-adapters-to-a-separate-repository.md)
- [Streaming guide](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/streaming.md)
