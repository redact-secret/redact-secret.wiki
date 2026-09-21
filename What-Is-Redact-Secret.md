# What is Redact Secret

🌐 **English** · [한국어](What-Is-Redact-Secret-KO)

Redact Secret finds credentials in text and replaces them with placeholders **before that text goes somewhere it should not**: a log, a database, a search index, a tool call, or a language model's context.

```text
input:   Deploying with API_KEY=SYNTHETIC_REVOKED_CONTEXT_VALUE to prod
output:  Deploying with API_KEY=<SECRET_1> to prod
finding: { type: "contextual_secret", confidence: "high", action: "redact", start: 23, end: 54 }
```

It is a library for JavaScript (Node.js, browsers, Cloudflare Workers), Python, and Rust, plus a CLI. A single Rust core does all the work. Every language gets the same result for the same input.

## The problem it solves

Credentials leak into ordinary text all the time:

- a user pastes an API key into a chat or support ticket
- a stack trace or debug log prints an `Authorization` header
- a tool or MCP server returns a config file with a database URL
- a model echoes a token it saw earlier in the conversation

Vaults protect secrets that were **meant** to be stored. They do nothing for the ones that ended up in conversation history, logs, telemetry, or model context by accident. Redact Secret guards that second path: it scans text at the trust boundary, before it is kept or forwarded.

```mermaid
flowchart LR
    SRC["Chat, tool output,<br/>logs, requests"] --> RS{{"Redact Secret"}}
    RS --> SAFE["Sanitized text"]
    SAFE --> SINKS[("Logs, storage, search,<br/>model context")]
    RS -. "findings: type, action, range,<br/>never the secret" .-> APP["Your application:<br/>warn, reject, audit"]
```

## What makes it different

| | |
|---|---|
| **Deterministic** | Same input, same output, on every runtime. No network calls, no model, no randomness, no telemetry. |
| **Never re-leaks** | Findings, errors, and callbacks carry type and position only, never the matched value. Logging a finding is safe. |
| **Precision first** | Strict provider grammars, named assignments, and structural formats. Random-looking text alone is never flagged, and placeholders, templates, and secret-manager references are excluded. |
| **Streaming-safe** | An incremental sanitizer catches secrets split across chunks, with a guarantee that output matches a whole-input scan. |
| **Honest about limits** | Every credential family has a published evidence status. The project publishes no accuracy percentage, and states what it misses. |
| **One implementation** | Bindings never reimplement detection, and one conformance corpus proves every surface agrees. |

The reasoning behind each choice is in [Design principles](Design-Principles).

## Where it fits

**Good fits:**

- **LLM and agent applications:** sanitize user input, tool results, and model output before they enter context or history
- **Server request handling:** scan request bodies before logging, persistence, or forwarding
- **Logging and tracing pipelines:** redact log records and span attributes by value, through the [adapters](Integrations)
- **Browser pre-submit checks:** warn users before a pasted secret leaves the device, backed by a server scan
- **CI and pre-commit:** the CLI checks files or diffs and exits non-zero on a finding

**Not the right tool for:**

- **Scanning git history or whole repositories.** Use a repository scanner such as Gitleaks or TruffleHog.
- **Checking whether a key is live.** Redact Secret never calls providers.
- **Detecting PII, or doing general data-loss prevention.** It only looks for credentials.
- **Being your only control.** Client-side scanning can be bypassed, and the server must scan too (see [Trust model](Trust-Model)).

See [Non-goals and limitations](Non-Goals-and-Limitations) for the full list.

## What it detects

- **Provider tokens:** GitHub, GitLab, AWS access key IDs, OpenAI, Anthropic, Stripe, Slack, Google Cloud, Cloudflare, Datadog, Sentry, and 20+ more providers
- **Structural formats:** PEM private keys, JWTs, `Bearer`/`Basic`/`Token` headers, database connection URLs with passwords, `otpauth://` seeds
- **Contextual assignments:** `api_key=…`, `"password": "…"`, `AWS_SECRET_ACCESS_KEY=…`, and similar names

How much evidence stands behind each family is published per family. See [Supported credentials](Supported-Credentials).

## Status

Public beta: `0.1.0-beta.5`, released 2026-09-20. The API and detection behavior can still change between betas. Pin exact versions. See [Versioning and release status](Versioning-and-Release-Status).

## Next steps

- **Try it:** [Getting started](Getting-Started)
- **Integrate it safely:** [Safe integration patterns](Safe-Integration-Patterns)
- **Understand it:** [Processing pipeline](Processing-Pipeline) and [Detection model](Detection-Model)
- **Evaluate it:** [Evaluation philosophy](Evaluation-Philosophy)
