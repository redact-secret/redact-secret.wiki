# Redact Secret

🌐 **English** · [한국어](Home-KO)

Redact Secret detects and redacts credentials in text deterministically before that text is logged, stored, indexed, passed to a tool, or placed in model context. One Rust core does the detection, policy, and redaction; JavaScript (Node and WASM), Python, and a CLI are thin bindings over it.

> **Status:** public beta, `0.1.0-beta.5`. This wiki explains the design, scope, and evaluation of the project. Per-language API details live in the core repository's `docs/`.

## Repositories

| Repository | Owns |
|---|---|
| [redact-secret](https://github.com/redact-secret/redact-secret) | Core engine, bindings, CLI, conformance contract, decisions |
| [redact-secret-adapters](https://github.com/redact-secret/redact-secret-adapters) | pino, OpenTelemetry, and Python logging adapters |
| [redact-secret-benchmarks](https://github.com/redact-secret/redact-secret-benchmarks) | Comparative benchmarks, known-gap lifecycle, family support evidence |

## Where to start

- **Evaluating whether to adopt it:** [What is Redact Secret](What-Is-Redact-Secret), [Design principles](Design-Principles), [Non-goals and limitations](Non-Goals-and-Limitations), [Supported credentials](Supported-Credentials)
- **Integrating it:** [Getting started](Getting-Started), [Trust model](Trust-Model), [Safe integration patterns](Safe-Integration-Patterns), [Integrations](Integrations)
- **Contributing:** [Evaluation philosophy](Evaluation-Philosophy), [Contributing a detector](Contributing-a-Detector), [Decision log](Decision-Log)
