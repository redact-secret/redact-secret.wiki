# Architecture overview

One Rust crate holds all detection, overlap resolution, policy evaluation, redaction, and incremental sanitization. Everything else is a thin surface over it.

```text
JavaScript                      Python          Rust          CLI
   |                               |              |             |
   +-> Node: N-API addon           +-> PyO3       |             |
   +-> Browser/edge: WebAssembly       binding    |             |
   |                               |              |             |
   +-------------------------------+--------------+-------------+
                                   |
                                   v
                         crates/secret-scan-core
             detection -> overlap -> policy -> redaction
                                   |
                                   v
                      safe text + safe metadata

                  conformance/ is the shared contract
```

## Components

| Path | Responsibility | Published as |
|---|---|---|
| `crates/secret-scan-core` | Canonical detectors, overlap resolution, policy, redaction, incremental sanitizer | `redact-secret` (crates.io) |
| `crates/secret-scan-cli` | Arguments, files, standard streams, report formats, exit codes | `redact-secret-cli` (crates.io) |
| `bindings/node` | N-API conversion for Node.js | `@redact-secret/node-<platform>` (8 packages) |
| `bindings/wasm` | `wasm-bindgen` conversion for browsers, edge, and Node fallback | `@redact-secret/wasm` |
| `bindings/python` | PyO3 extension | `redact-secret` (PyPI) |
| `packages/javascript` | One typed JavaScript API that picks the right artifact at load time | `@redact-secret/core` |
| `conformance/` | Language-neutral fixtures every surface must pass | Repository contract |
| `assessment/` | Cross-language evaluation protocol | Repository protocol, not a release gate |

The crate directories still carry the old `secret-scan` name. The published names are `redact-secret`.

## What a binding does, and does not do

A binding:

- converts host strings to UTF-8 and ranges back to the host's native unit (see [Offsets and Unicode](Offsets-and-Unicode))
- maps core errors to idiomatic host exceptions with the same fixed codes
- calls the host's policy and placeholder callbacks with safe metadata
- handles host concerns: stream backpressure, cancellation, module loading

A binding never:

- implements or adjusts a detector
- passes plaintext to a host callback, other than the input it was given
- adds telemetry, I/O, or caching of input

This is the [one-implementation principle](Design-Principles#one-implementation): behavior can only change in the Rust core, and the [conformance contract](Conformance-Contract) proves every surface agrees.

## Extension points

| Extension | Rust | JavaScript | Python | CLI |
|---|---|---|---|---|
| Custom policy | `Policy` trait | `policy` option | `policy=` | — |
| Custom placeholder formatter | `PlaceholderFormatter` trait | `placeholderFormatter` option | `formatter=` | — |
| Custom detector | `Detector` trait + `DetectorRegistry` | — | — | — |
| Declarative ruleset | Contract accepted, not implemented | same | same | same |

Custom detector callbacks are deliberately not offered across the FFI boundary. They would hand plaintext to host code for every candidate and would let detection behavior diverge per language.

The accepted path for non-Rust extension is a **declarative ruleset**: data that the core parses and matches with its own linear-time pattern engine, with capped cost. Its contract is accepted, but it has not shipped. See [Define a declarative detector ruleset contract](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-define-declarative-detector-ruleset-contract.md).

All extensions are trusted in-process code, not a sandbox (see [Trust model](Trust-Model#who-the-library-trusts)).

## Detector profiles

Built-in detectors are split into two internal packs:

- **`common`:** structural and contextual detectors. These cover private keys, JWTs, `otpauth://` URIs, connection URIs, `Bearer` headers, and contextual assignments.
- **`provider`:** every issuer-specific detector.

The `full` profile (the default everywhere) includes both packs. The `common` profile includes only the first.

A smaller profile gets its size from linking only its own registry constructor, not from Cargo feature flags. Each detector behaves identically in both profiles. JavaScript exposes `common` at `@redact-secret/core/common`, and Rust through `DetectorRegistry::with_common_built_in`. Python and the CLI are `full` only.

When to pick which: [Choosing a policy and profile](Choosing-a-Policy-and-Profile).

## Build constraints that shape the design

- **No Cargo features on the core.** Behavior never depends on how the crate was compiled.
- **`unsafe` is forbidden** in the core and CLI.
- **No runtime dependencies for Unicode data.** The invisible-character table is generated from a pinned UCD version and checked in.
- **Linear-time pattern matching.** Detectors use a hand-written engine (`detectors/pattern.rs`) with no backtracking, so there is no ReDoS surface.
- **MSRV:** Rust 1.88.

## Sources

- [ARCHITECTURE.md: System topology, Public API and extension boundary, Detector profiles](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#system-topology)
- [Rust workspace policy](https://github.com/redact-secret/redact-secret/blob/main/docs/rust-workspace.md)
- Decisions: [Adopt a Rust-core monorepo](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-adopt-rust-core-monorepo.md), [Define runtime bindings](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-define-runtime-bindings.md), [Detector profile and pack contract](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-18-define-detector-profile-and-pack-contract.md)
