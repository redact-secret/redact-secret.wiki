# Safe redaction

**State: current**

## What it does and why

`redact` and `scanAndRedact` replace sensitive ranges while preserving the surrounding text. This prevents detected plaintext from reaching logs, storage, context, models, or tools while leaving enough structure for downstream use.

## How it works

The redactor validates and orders non-overlapping findings, then reconstructs output in one pass from original-input offsets. Findings with `redact` or `block` actions receive numbered placeholders; `warn` and `allow` findings remain unchanged.

## Supported now

- Default placeholders such as `<SECRET_1>`.
- Typed placeholders derived from safe finding types.
- Custom formatters that receive only immutable finding metadata and a one-based replacement index.
- Deterministic handling of repeated and adjacent values.
- Original-input offsets retained in findings even when replacement length differs.
- Fixed, input-free errors for invalid findings, formatters, and placeholders.

## Planned or considered

- **planned:** Safe incremental semantics (work item `secret-scan-00010`) will specify buffering and emission rules before incremental redaction (work item `secret-scan-00011`) is implemented.
- **unknown:** Framework-specific adapters remain outside the committed scope.

## Boundaries and tradeoffs

Redaction is non-recoverable and does not provide reversible masking or credential storage. Custom placeholders must be non-empty and at most 256 characters. Callers must not reproduce any detected value; the implementation rejects placeholders containing a replaced matched text of at least four characters, and formatters never receive the input or matched plaintext. Callers that select `warn` or `allow` intentionally leave the corresponding text present.

The API accepts trusted finding ranges against the same original input and rejects overlaps or invalid bounds. Sanitized output should be used before a trust boundary, but the package does not supply UI review components or request middleware.

## Evidence and references

- Source: [redaction engine and formatters](https://github.com/omiologic/secret-scan/blob/main/src/redact.ts), [scan-and-redact orchestration](https://github.com/omiologic/secret-scan/blob/main/src/scan.ts), and [redaction types](https://github.com/omiologic/secret-scan/blob/main/src/types.ts)
- Tests: [redaction invariants, formatters, offsets, and safe errors](https://github.com/omiologic/secret-scan/blob/main/test/integration/policy-redaction.test.ts) and [README examples](https://github.com/omiologic/secret-scan/blob/main/test/readme-examples.test.ts)
- Architecture: [redaction engine](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#redaction-engine), [public result safety](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#public-result-safety), and [core invariants](https://github.com/omiologic/secret-scan/blob/main/ARCHITECTURE.md#core-invariants)
- Completed work item: `secret-scan-00005`
