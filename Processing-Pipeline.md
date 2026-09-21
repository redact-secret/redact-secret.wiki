# Processing pipeline

🌐 **English** · [한국어](Processing-Pipeline-KO)

Every `scan`, `redact`, and `scanAndRedact` call, on every runtime, runs through the same sequence inside the Rust core.

```mermaid
flowchart TD
    IN[/"UTF-8 input"/] --> LIM{{"Input bound check"}}
    LIM --> S1

    subgraph scan["Scan-copy coordinates"]
        S1["1. Remove invisible characters<br/>into a scan copy"]
        S2["2. Detectors emit candidates"]
        S1 --> S2
    end

    subgraph orig["Original-input coordinates"]
        S3["3. Validate candidates and<br/>translate ranges back"]
        S4["4. Rank and resolve overlaps"]
        S5["5. Findings ordered by position,<br/>stable IDs"]
        S6["6. Policy over safe metadata"]
        S7["7. One-pass redaction"]
        S3 --> S4 --> S5 --> S6 --> S7
    end

    S2 --> S3
    S6 -. "scan() returns here" .-> F[/"findings"/]
    S7 --> OUT[/"sanitized text + findings<br/>no matched values"/]
```

Before step 1, whole-input operations check the [input bound](Limits-and-Failure-Modes). The finding-count bound is checked once findings are known.

## 1. Invisible-character removal

Zero-rendering and format code points are removed into a separate scan copy. Examples include zero-width spaces, bidi controls, Unicode Tags, and variation selectors. The original input is untouched.

Detectors see only the scan copy and cannot tell normalization happened. So `ghp_` with a zero-width space in the middle is still detected. The finding reports `obfuscation: "invisible-characters"`, and its range covers the original text including the hidden characters. See [Detection model](Detection-Model#invisible-character-normalization).

## 2. Candidate generation

Each registered detector scans the text independently and emits **candidates**. A candidate is a type, confidence, specificity, and range. It never contains the matched text.

Detectors do not coordinate with each other. Overlaps are expected and handled in step 4.

## 3. Validation

The pipeline rejects candidates that are empty, out of bounds, or not on UTF-8 character boundaries. A malformed candidate is a detector bug and fails the call with `INVALID_CANDIDATE`; the pipeline does not silently drop it.

Valid ranges are translated from scan-copy coordinates back to original-input coordinates and checked again. Everything after this step works in original coordinates only.

## 4. Ranking and overlap resolution

When candidates overlap, the pipeline picks the non-overlapping subset with the greatest total evidence weight. Stricter resolved action always wins first, then more specific evidence. Details and examples: [Overlap resolution](Overlap-Resolution).

This step does not consult the caller's policy, so which candidate wins is the same under every policy.

## 5. Detected findings

Surviving candidates are sorted by original position and numbered `finding-1`, `finding-2`, and so on. IDs are stable within one result. They are not persistent identities across different inputs or scans.

## 6. Policy

The policy is called once per finding. It receives only immutable metadata (type, detector, confidence, range, position in the list) and returns `allow`, `warn`, `redact`, or `block`. See [Policy and actions](Policy-and-Actions).

If the policy throws or returns an invalid action, the call fails with a fixed error. There is no partial result.

## 7. Redaction

The redactor walks the findings once, in order. It replaces `redact` and `block` ranges with placeholders and leaves `warn` and `allow` ranges unchanged. See [Redaction and placeholders](Redaction-and-Placeholders).

## What each operation runs

| Operation | Steps | Returns |
|---|---|---|
| `scan` | 1–6 | Findings with actions |
| `redact(input, findings)` | 7 only, on caller-supplied findings | Sanitized text |
| `scanAndRedact` / `scan_and_redact` | 1–7 | Sanitized text and findings |
| Incremental session | 1–7 per safe unit as text arrives | Text and findings per `append`/`finalize` |

`redact` with caller-supplied findings trusts those findings. It validates their bounds, ordering, and overlap, but does not rerun detection (see [Trust model](Trust-Model#who-the-library-trusts)).

## Sources

- [ARCHITECTURE.md: Canonical processing pipeline](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#canonical-processing-pipeline)
- [API concepts and contracts](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/api-contract.md)
- Source: [`pipeline.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/pipeline.rs), [`normalize.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/normalize.rs), [`redact.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/redact.rs)
