# Security assurance

🌐 **English** · [한국어](Security-Assurance-KO)

A secret scanner handles the exact data it is meant to protect, so it is itself an attack surface. This page lists the controls that keep Redact Secret from becoming the leak, the crash, or the supply-chain weak point.

## No plaintext exposure by construction

- Findings, errors, callbacks, and diagnostics carry metadata and offsets only (see [Design principles](Design-Principles#no-plaintext-leaves-the-library)).
- Error messages are fixed strings per code. Exceptions thrown by user callbacks are replaced, not forwarded.
- A detector candidate whose matched text equals its own type name or ID is rejected, so plaintext cannot be smuggled out through metadata.
- Placeholders that would reproduce a redacted value are rejected.
- Incremental sessions drop retained plaintext on any failure or abort.
- Conformance fixtures and benchmark reports have no field that can hold a matched value, and their schemas reject extra keys.
- The core and bindings emit **no telemetry**.

## No ReDoS surface

The core uses **no regular-expression engine**. Provider grammars run on a small hand-written matcher (`detectors/pattern.rs`): a literal prefix, a bounded run of an allowed alphabet, then a boundary check. Contextual and structural detectors are hand-written parsers.

With no backtracking, matching is linear in input size by construction. Overlap resolution is `O(n log n)`.

This is backed by evidence, not just reasoning. Every `adversarial` [conformance](Conformance-Contract#special-guarantees) fixture declares a byte, finding, and runtime cap. Those caps are asserted on whole-input and fragmented incremental calls, specifically to catch superlinear blowup.

The planned declarative ruleset keeps this property. Rules are data matched by the same engine, with capped cost, such as a minimum prefix length.

## Bounded resource use

- Whole-input calls fail closed above 64 MiB or 50,000 findings by default.
- Incremental sessions require explicit input, buffer, token, and multiline limits.
- Adapters bound depth, width, string length, and total leaves.

See [Limits and failure modes](Limits-and-Failure-Modes).

## Memory safety and dependencies

- **`unsafe` is forbidden** (`#![forbid(unsafe_code)]`) in the core and CLI crates, and denied workspace-wide by lint policy.
- **The core crate has zero external dependencies.** Its allowed-dependency list is empty, and a workspace check enforces it. That is why it ships its own pattern engine and a checked-in Unicode table.
- **`cargo deny`** checks the whole workspace: no yanked crates, no known advisories, and an explicit license allowlist, across every release target including `wasm32`.
- **No Cargo features on the core**, so no build configuration can change behavior.

## Static analysis gate

[OpenGrep](https://github.com/redact-secret/redact-secret/blob/main/sast/README.md) is a **required CI gate**:

- **One pinned tool version and rule set.** The binary and rules are pinned by a lock file, so results are reproducible rather than dependent on a contributor's local install.
- **Project rules** cover Bash, JavaScript, Python, Rust, TypeScript, and YAML (CI workflows).
- **A reviewed baseline.** New findings fail the build, and existing ones are acknowledged individually.
- **Release candidates must include SAST evidence** at the reviewed revision. Running the gate's own unit tests does not count.

## Release qualification

Before publication, every built artifact goes through [qualification](https://github.com/redact-secret/redact-secret/blob/main/docs/qualification.md):

- Each artifact (8 Node addons, WebAssembly in three browser engines, Cloudflare `workerd`, Python wheels per platform, CLI binaries) runs the full conformance corpus from a clean install.
- Python wheels install with no index and no source fallback. That proves no Rust toolchain was silently needed.
- The release workflow asks the built WebAssembly artifact its profile before publishing it under the default package name.
- The [support-matrix drift gate](Evidence-Tiers-and-Family-Qualification#from-evidence-to-documentation) blocks a silent regression from `stable`.
- Publication requires explicit human approval. Tags are created only after every publication job and registry-install check succeeds, and every run, including failed runs, leaves a durable release manifest.

## Evidence hygiene

- Only synthetic or revoked values appear in fixtures, docs, tests, issues, and agent context. A suspected live credential is reported privately, never added to a corpus.
- Benchmark evidence is sanitized: ranges and counts only, raw output kept in memory, bounded processes, and suppressed failure output.

## Known open items

The [deferred quality backlog](https://github.com/redact-secret/redact-secret/blob/main/docs/audits/deferred-quality-backlog.md) tracks non-blocking supply-chain and CI hardening. Examples:

- npm trusted publishing with provenance
- pinning remaining floating CI inputs
- a scheduled advisory review
- explicit job timeouts

These are known and tracked, not unknown.

## Reporting a vulnerability

Follow [SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md#reporting-a-vulnerability). Never include a live credential in a public issue.

## Sources

- [SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md), [sast/README.md](https://github.com/redact-secret/redact-secret/blob/main/sast/README.md), [qualification.md](https://github.com/redact-secret/redact-secret/blob/main/docs/qualification.md), [rust-workspace.md](https://github.com/redact-secret/redact-secret/blob/main/docs/rust-workspace.md), [`deny.toml`](https://github.com/redact-secret/redact-secret/blob/main/deny.toml)
- Source: [`detectors/pattern.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/detectors/pattern.rs)
- Decisions: [Pin OpenGrep and establish a reviewed SAST baseline](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-10-pin-opengrep-and-establish-a-reviewed-sast-baseline.md), [Enforce OpenGrep in CI as a required gate](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-10-pin-opengrep-and-establish-a-reviewed-sast-baseline.md)
