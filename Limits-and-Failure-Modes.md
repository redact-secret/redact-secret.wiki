# Limits and failure modes

🌐 **English** · [한국어](Limits-and-Failure-Modes-KO)

Redact Secret is built to **fail closed**. When it cannot finish safely, it returns a fixed error and nothing else: no partial text, no truncated findings, and no echo of the input.

## Whole-input limits

`scan`, `redact`, and `scanAndRedact` are bounded by default. This applies from `0.1.0-beta.5`:

| Bound | Default | Error when exceeded |
|---|---|---|
| Input size | 64 MiB (UTF-8 bytes) | `INPUT_LIMIT_EXCEEDED` |
| Finding count | 50,000 | `FINDING_LIMIT_EXCEEDED` |

The two bounds are independent. The finding bound exists because a deliberately dense adversarial input could produce an enormous number of findings well below the byte bound.

To change them:

- **JavaScript:** `{ limits: { maxInputBytes, maxFindings } }`
- **Python:** `limits=WholeInputLimits(...)`
- **Rust:** `WholeInputLimits` with `scan_with_limits`, `redact_with_limits`, or `scan_and_redact_with_limits`

These defaults are a **backstop**. An authoritative server still needs its own tighter bounds on transport bytes, decoded length, output size, concurrency, and memory, based on measured latency (see [Trust model](Trust-Model#what-the-application-still-owns)).

## Incremental limits

Incremental sessions have no defaults. You must declare total input, retained buffer, open-token, and open-multiline limits, and overflow fails the session. See [Incremental and streaming](Incremental-and-Streaming#required-limits).

## Adapter limits

The adapters walk structured values under their own budgets:

- depth 8
- 1,000 array items
- 200 object keys
- 200,000-character strings
- 5,000 total leaves

A value beyond a budget becomes `[REDACTED:LIMIT_EXCEEDED]` and is never passed through unscanned. See [Integrations](Integrations#how-adapters-fail).

## Error codes

Every surface uses the same stable codes. JavaScript adds a few that come from its loader and stream adapters. JavaScript throws `SecretScanError` with a `code`. Python raises subclasses of `SecretScanError`, for example `InputLimitExceededError`. Rust returns `SecretScanError` in a `Result`.

| Code | Cause |
|---|---|
| `NOT_INITIALIZED` | JavaScript only. A call was made before `await initialize()`. |
| `INITIALIZATION_FAILED` | JavaScript only. No usable artifact could load, or the loaded artifact's version or profile does not match the entry point. |
| `INVALID_INPUT` | The input is not text |
| `UNPAIRED_SURROGATE` | JavaScript only. The input contains a lone UTF-16 surrogate. |
| `INVALID_CHUNK`, `INVALID_UTF8` | JavaScript stream adapters only. A chunk is not bytes, or the byte stream is not valid UTF-8. |
| `INVALID_OPTIONS` | An options object could not be interpreted |
| `INVALID_LIMITS` | Limits are zero, inconsistent, or below the minimum buffer |
| `INPUT_LIMIT_EXCEEDED` | Input is over the byte bound (whole-input or session total) |
| `FINDING_LIMIT_EXCEEDED` | Too many findings (whole-input only) |
| `BUFFER_LIMIT_EXCEEDED` | A session's retained plaintext is over its bound |
| `TOKEN_LIMIT_EXCEEDED` | An open single-line construct is over its bound |
| `MULTILINE_LIMIT_EXCEEDED` | An open private-key block is over its bound |
| `INVALID_STATE` | A session call after `finalize`, `abort`, or a failure |
| `INVALID_DETECTOR` | Rust only. A malformed or duplicate detector registration. |
| `DETECTOR_FAILURE` | Rust only. A custom detector reported failure. |
| `INVALID_CANDIDATE` | A detector emitted a candidate that breaks the [candidate contract](Detection-Model#the-candidate-contract) |
| `POLICY_FAILURE` | A custom policy threw |
| `INVALID_POLICY_ACTION` | A custom policy returned something other than the four actions |
| `INVALID_FINDINGS` | Caller-supplied findings to `redact` overlap, are out of range, or are off a character boundary |
| `PLACEHOLDER_FAILURE` | A custom formatter threw |
| `INVALID_PLACEHOLDER` | A formatter returned an empty placeholder, one over 256 bytes, or one that reproduces a redacted value |

## What errors never contain

Error messages are fixed strings per code. They never include:

- the input or any fragment of it
- a matched value
- the message or stack of an exception thrown by your policy or formatter
- any "cause" that could carry plaintext

That means an error is always safe to log. It also means an error message cannot tell you where in the input the problem was. Reproduce the problem with a synthetic input instead.

## Handling failures

- **Stop downstream processing.** A failed scan means the text was not proven safe.
- **Never fall back to the raw input.** That turns a scanner error into a leak.
- **Log the code, not the body.** Don't log the request body "for debugging" when rejecting oversized input.
- For sessions, discard the session after any failure and start a new one.

## The CLI

The CLI maps all of these to exit code **2**. In redact mode, output written before a failure may be a partial sanitized prefix, so accept the output only after exit 0. See [Runtimes and packages](Runtimes-and-Packages#the-cli).

## Sources

- [ARCHITECTURE.md: Error and telemetry constraints](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#error-and-telemetry-constraints)
- [API concepts](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/api-contract.md), [Troubleshooting](https://github.com/redact-secret/redact-secret/blob/main/docs/troubleshooting.md)
- Decision: [Bound whole-input operations by default](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-bound-whole-input-operations-by-default.md)
- Source: [`error.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/error.rs), [`limits.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/limits.rs)
