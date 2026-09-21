# Incremental and streaming

🌐 **English** · [한국어](Incremental-and-Streaming-KO)

Text often arrives in pieces: an LLM response streaming token by token, a tool's stdout, a log pipeline, an HTTP body. Scanning each piece on its own is **unsafe**, because a credential can straddle any chunk boundary:

```text
chunk 1: "api_key=SYNTHETIC_REVOKED_"
chunk 2: "INCREMENTAL_VALUE\nordinary text"
```

Neither chunk alone holds the whole value. The **incremental sanitizer** is a stateful session in the Rust core that handles this.

## The invariant

> For any input accepted within the session's limits, the concatenated output and findings of an incremental session are identical to a whole-input `scanAndRedact` over the same text, **regardless of how the text was split into chunks**.

This covers identical sanitized text, findings, ranges, IDs, actions, and placeholder numbering. The conformance suite tests it by splitting fixtures at every partition (see [Conformance contract](Conformance-Contract)).

## How a session works

1. `append(chunk)` adds text. The session emits every prefix it can prove is safe: nothing later can change how that text is classified.
2. Anything that might still be the start of a credential stays **retained**. That includes an open line, an unterminated assignment, or a `BEGIN PRIVATE KEY` without its `END`. An `append` can therefore return empty text, which is normal.
3. The policy runs **exactly once** per finding, when it becomes final. Ranges are absolute positions in the whole logical input, and placeholder numbers continue across emissions.
4. `finalize()` signals end of input and flushes everything that is left.
5. Concatenate every `append` result and the `finalize` result, in order.

```ts
const session = createIncrementalSanitizer({ limits });
const a = session.append("api_key=SYNTHETIC_REVOKED_");
const b = session.append("INCREMENTAL_VALUE\nordinary text");
const c = session.finalize();
// a.text + b.text + c.text === "api_key=<SECRET_1>\nordinary text"
```

```mermaid
sequenceDiagram
    participant App
    participant S as Incremental session
    App->>S: append("api_key=SYNTHETIC_REVOKED_")
    Note right of S: The value may continue, so it is retained
    S-->>App: text proven safe so far (may be empty)
    App->>S: append("INCREMENTAL_VALUE\nordinary text")
    Note right of S: The line break closes the value.<br/>The finding is final and policy runs once.
    S-->>App: text proven safe so far
    App->>S: finalize()
    S-->>App: everything still retained
    Note over App,S: Concatenated output equals a whole-input scan of the same text
```

The exact split of output between `append` calls is an implementation detail. Only the concatenation is contractual.

## Lifecycle

```mermaid
stateDiagram-v2
    direction LR
    state "accepting (append chunks)" as accepting
    [*] --> accepting
    accepting --> finalized: finalize()
    accepting --> aborted: abort()
    accepting --> failed: limit, callback error, invalid input
    finalized --> [*]
    aborted --> [*]
    failed --> [*]
    note right of failed
        Retained plaintext is dropped.
        Every later call raises INVALID_STATE.
    end note
```

- `abort()` discards retained text. Leaving Python's context manager aborts an unfinished session.
- Any failure (limit, callback, invalid input such as a lone surrogate) moves the session to `failed` and **drops retained plaintext**. The plaintext is never attached to the error.
- After a session leaves `accepting`, every further call raises `INVALID_STATE`.

## Required limits

Unlike whole-input calls, sessions have **no default limits**. You must declare four:

| Limit | Bounds |
|---|---|
| `max_input_bytes` | Total text accepted across the whole session |
| `max_buffered_bytes` | Unresolved plaintext retained at any moment |
| `max_token_bytes` | One open single-line construct. This means any unterminated logical line, not just a credential, so long minified text can hit it. |
| `max_multiline_bytes` | One open PEM-style private-key block |

`max_buffered_bytes` must be at least `IncrementalLimits.minimum_buffered_bytes(token, multiline)`. Always use that helper instead of hard-coding arithmetic, because the internal lookaround reserve can change.

All four are enforced as **UTF-8 bytes** on every runtime. The JavaScript option names say `CodeUnits` (`maxInputCodeUnits`, …) for compatibility, but the ceilings are bytes. Size non-ASCII input with `TextEncoder`.

Exceeding a limit fails the session (`INPUT_LIMIT_EXCEEDED`, `BUFFER_LIMIT_EXCEEDED`, `TOKEN_LIMIT_EXCEEDED`, `MULTILINE_LIMIT_EXCEEDED`). Nothing is truncated or passed through.

## Streams

For byte streams, use the runtime adapters instead of decoding chunks yourself:

| Runtime | Import | Integrates with |
|---|---|---|
| Node.js | `@redact-secret/core/node-stream` → `createNodeStreamSanitizer` | `stream.Transform` / `pipeline` |
| Browsers, Workers | `@redact-secret/core/web-stream` → `createWebStreamSanitizer` | `TransformStream` / `pipeThrough` |
| `common` profile | `@redact-secret/core/common/node-stream`, `/common/web-stream` | same |
| Python | `IncrementalSanitizer` (text in; you own decoding) | — |
| CLI | standard input is incremental | — |

The stream adapters own one strict, stateful UTF-8 decoder, so a multibyte character split across byte chunks is neither corrupted nor a detection boundary. They also handle backpressure, cancellation, and destruction. The Rust core owns scan semantics and retained-plaintext safety.

## Where incremental sanitization is used

- **Model and tool output** before it reaches the user, a log, or another model's context. See [`examples/mcp-redact`](https://github.com/redact-secret/redact-secret/tree/main/examples/mcp-redact).
- **CLI pipelines:** `git diff --cached | redact-secret`.
- **Long-running logs** where buffering the whole input is impractical.

Adapters for pino and OpenTelemetry scan each log record or span attribute whole. They do not need sessions.

## Sources

- [ARCHITECTURE.md: Incremental and streaming behavior](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#incremental-and-streaming-behavior)
- [Streaming guide](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/streaming.md)
- Source: [`incremental.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/incremental.rs)
