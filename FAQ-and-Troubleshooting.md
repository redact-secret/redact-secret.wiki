# FAQ and troubleshooting

🌐 **English** · [한국어](FAQ-and-Troubleshooting-KO)

## Detection

### Why wasn't my token detected?

Check these, most likely first:

1. **Is the family supported?** Look it up in the [support matrix](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix.md). Many providers have several token families, and only some are covered (see [Known gaps](Known-Gaps)).
2. **Is it complete?** Truncated, shortened, or reformatted values fall outside the strict grammars. Examples are docs that show `ghp_abc…`, or a key wrapped across lines.
3. **Is it glued to other text?** Provider grammars need a boundary on both sides. `xghp_…` or `ghp_…abc` with extra characters does not match.
4. **Is it encoded?** Base64, percent-encoding, and escape sequences are not decoded (see [Non-goals](Non-Goals-and-Limitations#input-is-not-decoded-or-folded)).
5. **Is it only a random-looking value with no context?** Entropy alone never creates a finding. Put it behind a recognized name (`api_key=…`) and it is detected contextually.
6. **Is the name just `token`?** The bare name `token` is ignored deliberately. `access_token`, `api_key`, `secret`, `password`, and similar names work.
7. **Are you using the `common` profile?** It does not detect bare provider tokens (see [Choosing a policy and profile](Choosing-a-Policy-and-Profile#detector-profile)).

If none apply, report it with a **synthetic** reproducer (see [Reporting](#reporting-a-problem)).

### Why was ordinary text flagged?

Usually a credential-like name followed by a value on the same line, as in `password: see the vault` in documentation. The default policy reports these as `warn` and leaves the text unchanged. This is an [accepted tradeoff](Tradeoff-Philosophy#recall-wins-password-in-prose): a weak real password has the same shape.

If a false positive is **redacted** rather than warned, that is more serious. Please report it.

### Does it check whether a key is live?

No. The library does no network I/O. A finding means the text *looks like* a credential of that type (see [Non-goals](Non-Goals-and-Limitations#non-goals)).

### My result is empty. Is the text safe?

Not necessarily. An empty result means nothing matched the supported grammars in this version and profile. It is not a certificate.

## Behavior

### I got a `block` finding but nothing threw.

That is by design. `block` is a verdict for your application to enforce. The range is replaced, but the call returns normally. Check `findings.some(f => f.action === "block")`.

### Some findings are still in the redacted text.

Those findings have `warn` or `allow` actions, which leave text unchanged. Use a stricter policy if you need them removed (see [Choosing a policy and profile](Choosing-a-Policy-and-Profile)).

### The offsets don't match my redacted text.

Offsets always refer to the **original input**. Redaction changes the length.

### The same text gives different offsets in Python and JavaScript.

Each runtime counts in its own unit: code points in Python, UTF-16 code units in JavaScript, UTF-8 bytes in Rust and the CLI. The selected span is the same (see [Offsets and Unicode](Offsets-and-Unicode)).

### A secret split across two chunks leaked.

You probably scanned chunks independently. Use an incremental session or a stream adapter (see [Incremental and streaming](Incremental-and-Streaming)).

### An `append` returned empty text.

That is normal. The session is holding text that might still turn out to be part of a credential. It is emitted once safe, or at `finalize()`.

### Can I add my own detector?

- **Rust:** yes, through the `Detector` trait and `DetectorRegistry`.
- **JavaScript, Python, and the CLI:** not yet. Custom detector callbacks are deliberately not exposed across the binding boundary. A declarative ruleset is the planned path; its contract is accepted and implementation has started, but it is not usable yet.

In the meantime, a custom **policy** can change actions but cannot add detection.

## Errors

| Code | Check |
|---|---|
| `NOT_INITIALIZED` (JS) | `await initialize()` before any other call |
| `INITIALIZATION_FAILED` (Node) | Node 20/22/24, optional dependencies not stripped, matching package versions, and entry point (`core` vs `core/common`) matching the installed artifact |
| `INITIALIZATION_FAILED` (browser) | Bundler honors browser conditions, the `.wasm` asset is served with `application/wasm` at the expected URL, and versions and profiles match |
| Node runs `"wasm"` instead of `"addon"` | No matching `@redact-secret/node-<platform>` package installed, for example because optional dependencies were skipped, or the addon failed to load. It still works, just on the fallback. |
| `UNPAIRED_SURROGATE` (JS) | Fix upstream string handling. The input contains an invalid lone surrogate. |
| `INPUT_LIMIT_EXCEEDED` / `FINDING_LIMIT_EXCEEDED` | Over 64 MiB or 50,000 findings. Raise `limits` explicitly, or process the input incrementally. |
| `TOKEN_LIMIT_EXCEEDED` | An incremental session met a very long unbroken line, such as minified code. Raise `max_token_bytes` and derive the buffer with `minimum_buffered_bytes`. |
| `INVALID_LIMITS` | Session limits missing or zero, or the buffer is below `minimum_buffered_bytes(token, multiline)` |
| `INVALID_STATE` | The session already finalized, aborted, or failed. Create a new one. |
| `INVALID_FINDINGS` | Findings passed to `redact` overlap, are out of range, or came from different text |
| `INVALID_PLACEHOLDER` | Formatter output is empty, over 256 bytes, or reproduces a redacted value |
| `POLICY_FAILURE` / `PLACEHOLDER_FAILURE` | Your callback threw. Debug it with synthetic input, because the library hides the original exception on purpose. |
| CLI exit `2` | Read the fixed stderr message. Discard any partial output. |

Error messages never include input or loader details. That is deliberate, so diagnose from installation state and synthetic reproductions, not by logging the input. Full list: [Limits and failure modes](Limits-and-Failure-Modes#error-codes).

## Installation

### `npm install @redact-secret/core` gave me an old version.

npm's `latest` tag still points at beta.1. Install `@redact-secret/core@beta` or pin `0.1.0-beta.5`.

### Does it work on Alpine, Bun, Deno, or Cloudflare Workers?

- **Alpine (musl):** yes, with a native addon from beta.5.
- **Bun and Deno:** work through the WebAssembly fallback.
- **Cloudflare Workers:** supported.
- **Vercel Edge:** not supported.

See [Runtimes and packages](Runtimes-and-Packages).

### Where are the pino and OpenTelemetry adapters?

They are in [redact-secret-adapters](https://github.com/redact-secret/redact-secret-adapters) and not yet published. Until they are, the core repository's `examples/` directory has tested reference code.

## Reporting a problem

- **Missed or wrong detection:** open an issue with a minimal **synthetic** reproducer, the runtime and version, and the expected finding (type and range). Never paste a real credential, matched output, or raw scanner output.
- **Security vulnerability:** follow [SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md#reporting-a-vulnerability). If you accidentally hold a live credential in a report, rotate it and report privately first.

## Sources

- [Troubleshooting](https://github.com/redact-secret/redact-secret/blob/main/docs/troubleshooting.md), [Detection coverage and limits](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/detection.md), [JavaScript guide](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/javascript.md)
