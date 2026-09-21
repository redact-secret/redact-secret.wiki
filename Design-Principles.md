# Design principles

🌐 **English** · [한국어](Design-Principles-KO)

These principles decide most design questions before anyone argues about them. When a proposed change conflicts with one, the change needs a decision record, not a workaround. For the formal statements, see [ARCHITECTURE.md](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md) and [SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md).

## Deterministic and side-effect free

The same input, detector profile, and policy always produce the same findings and the same redacted text, on every runtime.

The core performs no network or filesystem access, environment lookup, telemetry, secret storage, model invocation, or UI work. The Rust crates have no Cargo features that change behavior, and `unsafe` is forbidden in the core and CLI.

**Why:** a detector that behaves differently in the browser, in a Lambda, and in a CI job cannot be reasoned about or tested. Side-effect freedom is also what lets one library run in all of those places. Anything that needs I/O, such as live credential validation or rule updates, belongs outside the core.

**Consequence:** the library never knows whether a credential is live. A finding means "this looks like a credential", not "this credential works".

## No plaintext leaves the library

Findings carry a type, detector, confidence, action, and original-input range. They never carry the matched value. The same rule applies to errors, which are fixed and input-free, and to policy callbacks, placeholder formatters, conformance fixtures, snapshots, and diagnostics.

**Why:** a secret scanner is itself a leak path. If findings contained the matched text, every consumer that logs findings would re-leak the secret the library just caught.

**Consequence:** a caller who wants to show the user what was flagged must slice the original input using the range. That keeps the decision to handle plaintext in the caller's code, where it is visible.

## Detection is separate from policy

Detection answers "what does this range appear to be?" Policy answers "what should happen to it?" and picks one of `allow`, `warn`, `redact`, or `block`. Policy sees only immutable finding metadata, never the input.

Overlap resolution uses the default action classification as a fixed ordering key, not the caller's policy. So a stricter or looser policy changes what happens to a finding, never which finding wins.

**Why:** browsers and servers need different actions over identical findings (see [Trust model](Trust-Model)). Keeping the two apart also means a precision fix in a detector never silently changes enforcement, and a policy change never silently changes detection.

## Precision over recall

Detection requires structural or contextual evidence: strict prefixes, exact or bounded lengths, supported URI schemes, and named assignments. Placeholder, template, and reference values are excluded explicitly.

Entropy is only a supporting signal. Random-looking text on its own is never a finding, and the bare name `token` is deliberately ignored.

**Why:** a redaction tool rewrites text that people and programs depend on. Over-redaction corrupts logs, breaks configuration, and trains users to ignore warnings. A narrow detector with a documented miss is preferable to a broad one with unknown collateral damage.

**Consequence:** truncated, short, new, or unsupported credential formats can be missed. Those misses are documented rather than hidden (see [Non-goals and limitations](Non-Goals-and-Limitations) and [Known gaps](Known-Gaps)). How this tradeoff is decided case by case is covered in [Tradeoff philosophy](Tradeoff-Philosophy).

## One implementation

The Rust core is the only detector implementation. The Node, WASM, and Python bindings and the CLI translate host values, ranges, and errors. They do not reimplement detection, and there are no detector callbacks across the FFI boundary. The earlier TypeScript core was removed once the Rust core became canonical.

**Why:** two implementations drift. With one, a fix lands everywhere at once, and the [conformance corpus](Conformance-Contract) can be a single behavioral contract that every surface must pass.

**Consequence:** there is no pure-Python or pure-JavaScript fallback detector. Runtimes that cannot load a native addon use the WebAssembly build of the same core.

## Fail closed

When the library cannot finish safely, it fails with a fixed error instead of returning a partial result. This covers input or finding limits, an invalid placeholder, a throwing policy, and a broken incremental session.

- Whole-input operations default to a 64 MiB input bound and a 50,000-finding bound as of `0.1.0-beta.5`. Exceeding either returns `INPUT_LIMIT_EXCEEDED` or `FINDING_LIMIT_EXCEEDED`, never truncated output.
- Incremental sanitizers require explicit limits and fail the session on overflow.
- Adapters apply the same rule per value. For example, they replace a value with `[REDACTED:ERROR]` or `[REDACTED:LIMIT_EXCEEDED]` rather than pass it through.

**Why:** a truncated scan that looks complete is worse than an error, because the caller cannot tell which part went unscanned.

## Synthetic evidence only

No real or provider-issued credential appears in source, fixtures, tests, documentation, issues, or agent context. Every example value is unmistakably synthetic or revoked, for example `SYNTHETIC_REVOKED_CONTEXT_VALUE`.

When benchmark twin fixtures looked too real, they were regenerated with visible synthetic markers rather than kept with a provenance note. Byte lengths were preserved so range assertions still held.

**Why:** a test corpus full of real-looking secrets trips other scanners, confuses reviewers, and invites the question "is this one live?"

## Humans approve releases

A green build or a closed issue is not release approval. Choosing a version, tagging, and publishing all require explicit human approval after qualification, SAST, and changelog review. See [releasing.md](https://github.com/redact-secret/redact-secret/blob/main/docs/releasing.md).

## Sources

- [ARCHITECTURE.md: Overview, Security boundaries, Detection and policy separation](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md)
- [SECURITY.md: Security model](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md)
- Decisions: [Adopt a Rust-core monorepo](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-adopt-rust-core-monorepo.md), [Govern cross-language conformance](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-govern-cross-language-conformance.md), [Bound whole-input operations by default](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-bound-whole-input-operations-by-default.md), [Resolve overlap precedence by resolved-action severity](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-resolve-overlap-precedence-by-resolved-action-severity.md), [Resolve real-looking twin fixtures as unmistakably synthetic](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-18-resolve-real-looking-twin-fixtures-as-unmistakably-synthetic.md)
