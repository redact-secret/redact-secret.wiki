# Safe integration patterns

🌐 **English** · [한국어](Safe-Integration-Patterns-KO)

The library does the detection. Whether secrets actually stay out of your logs, databases, and model context depends on where you call it and what you do with the result. These patterns follow the [trust model](Trust-Model). The repository ships a runnable, tested version as [`examples/safe-integration`](https://github.com/redact-secret/redact-secret/tree/main/examples/safe-integration).

## 1. Scan before the first sink

A **sink** is anything that keeps or forwards text: a log line, a database row, a search index, a queue message, a model prompt, a tool call, an analytics event. Scan before the first one, not after.

```mermaid
flowchart LR
    REQ[/"Request"/] --> B{"Within size<br/>limits?"}
    B -- no --> X1["Reject<br/>log the code only"]
    B -- yes --> S["scanAndRedact<br/>server policy"]
    S -- error --> X2["Stop<br/>never forward raw input"]
    S --> E{"Any block?"}
    E -- yes --> X3["Reject"]
    E -- no --> W{"Any warn?"}
    W -- yes --> WR["Apply your<br/>warn rule"]
    W -- no --> SINK["Log, store, index,<br/>model or tool context"]
    WR --> SINK
```

The most common mistake is a debug log of the raw request body placed above the scan call.

## 2. Scan on the server, even if the client scans

```ts
// Browser: preventive. Keep the secret on the device, tell the user.
const pre = scanAndRedact(userInput);
if (pre.findings.length > 0) showSecretNotice(pre.findings);
await fetch("/api/conversation", { method: "POST", body: JSON.stringify({ content: pre.text }) });
```

```ts
// Server: authoritative. Runs on every request, whoever sent it.
export function sanitizeForStorage(input: string): string {
  const result = scanAndRedact(input, { policy: serverPolicy });
  if (result.findings.some((f) => f.action === "block")) {
    throw new BlockedInputError(); // your own error type; do not include the input
  }
  return result.text;
}
```

The server cannot trust that the client scanned. Direct API calls, old or modified clients, CLIs, SDKs, and agents all skip client code.

## 3. Bound size before scanning

Enforce limits in order, each before the step that could be expensive:

1. transport bytes, before decoding the body
2. decoded input length, before scanning
3. finding count and output size, before forwarding
4. concurrent synchronous scans, to protect latency

The library's defaults (64 MiB, 50,000 findings) are a backstop, not your budget. Most request paths should fail far earlier. A finding-count check after `scan` cannot undo the allocation that already happened.

## 4. Fail closed, and log safely

```ts
try {
  safe = sanitizeForStorage(body);
} catch (err) {
  audit({ event: "scan_failed", code: err.code }); // code only
  return reject(422);                              // never: return body
}
```

- Never return or forward the raw input from a `catch` block.
- Log the error **code** and safe counts. Never log the input, `input.slice(start, end)`, or callback exception messages.
- Library errors are fixed strings, so they are safe to log. Your own code around them may not be.

## 5. Decide what `warn` means for you

Under the default policy, `warn` findings stay in the text. The safe example **does not forward** warned text. It returns the safe metadata to the UI and lets the user resolve it. Pick one of these deliberately:

| Approach | When |
|---|---|
| Forward warned text as is | Low-risk sinks, and you accept medium-confidence misses |
| Ask the user to confirm or edit | Interactive input |
| Redact everything detected (stricter policy) | Logs, telemetry, model context: any sink where a false positive only costs a placeholder |
| Reject | High-assurance paths |

## 6. Stream with sessions, never with per-chunk scans

For streamed model output, tool results, or stdin, use an incremental session or a stream adapter. Scanning each chunk separately can let a secret split across two chunks through.

A session may emit a safe prefix before failing on a later chunk. If the downstream write must be all-or-nothing, stage the output and commit only after `finalize()` succeeds. See [Incremental and streaming](Incremental-and-Streaming).

## 7. Put logs and traces behind an adapter

For pino, OpenTelemetry, Python `logging`, and Langfuse-style masking callbacks, use the [adapters](Integrations). They scan every string value in structured records under fixed budgets and fail closed with markers. Hand-written masking tends to miss nested values and error messages.

## 8. Keep extensions boring

- Load policies and formatters from your own reviewed code, never from request content or configuration users can edit.
- Keep placeholders short and unrelated to the input.
- A custom policy can make actions stricter or looser. It cannot add detection. Don't rely on it to catch formats the detectors don't support.

## Checklist

- [ ] Server scans every request, before any sink
- [ ] No raw body logged anywhere before the scan
- [ ] Transport, decoded, output, and concurrency limits set below library defaults
- [ ] `block` rejected explicitly
- [ ] `warn` handling chosen deliberately
- [ ] Errors stop processing, and only error codes are logged
- [ ] Streams use sessions or stream adapters, with output staged if the sink must be atomic
- [ ] Logging and tracing go through adapters
- [ ] Tests use synthetic values only

## Sources

- [Safe integration guide](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/safe-integration.md) and [example](https://github.com/redact-secret/redact-secret/blob/main/examples/safe-integration/README.md)
- [README: Browser and server boundaries](https://github.com/redact-secret/redact-secret/blob/main/README.md#browser-and-server-boundaries)
- [SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md)
