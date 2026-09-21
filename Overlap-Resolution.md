# Overlap resolution

🌐 **English** · [한국어](Overlap-Resolution-KO)

Detectors run independently, so several of them often claim the same text. `Authorization: Bearer ghp_…` produces a bearer candidate, a GitHub candidate, and possibly a contextual one. Overlap resolution picks which candidates become findings. Findings never overlap.

## Ranking keys

Each candidate is ranked by these keys, in strict priority order:

1. **Resolved-action severity:** `block` > `redact` > `warn` > `allow`. This is the action the candidate *would* get from the default policy, computed from its type and confidence.
2. **Specificity:** `private-key` > `provider` > `structural` > `contextual` > `entropy`. See [Detection model](Detection-Model#evidence-classes-specificity).
3. **Confidence:** `high` > `medium` > `low`.
4. **Narrower span**
5. **Detector registration order**
6. **Emission order within a detector**

The last two keys make the result fully deterministic even when everything else ties.

When two candidates compete, the first key that differs decides. A tie moves on to the next key:

```mermaid
flowchart LR
    K1["1. Resolved action<br/>block > redact ><br/>warn > allow"] -- tie --> K2["2. Specificity<br/>private-key > provider ><br/>structural > contextual ><br/>entropy"]
    K2 -- tie --> K3["3. Confidence<br/>high > medium > low"]
    K3 -- tie --> K4["4. Narrower<br/>span"]
    K4 -- tie --> K5["5. Registration order<br/>6. Emission order"]
```

## Selection: best total weight, not greedy

The pipeline does not simply take the top-ranked candidate and drop everything that overlaps it. It selects the set of mutually non-overlapping candidates whose **combined** evidence weight is highest. This is classic weighted-interval scheduling, solved exactly in `O(n log n)`.

The weights are scaled so that no number of weaker candidates can outweigh a single candidate that is stronger on a higher key. The consequences:

- A candidate that would resolve to a weaker action **never** displaces an overlapping one that would resolve to a stricter action.
- When candidates tie on the stronger keys, two or more disjoint candidates can together beat one wide candidate that overlaps both.

Surviving candidates become findings, sorted by position and numbered from `finding-1`.

## Why action severity comes first

Ranking used to start with specificity. That caused a real defect.

New Relic license keys are recognized from an opaque hex value near a `newrelic` keyword. The detector is `provider` specificity but only `medium` confidence, so by default it warns. In `newrelic Authorization: Bearer <value>`, the New Relic candidate beat the `Bearer` candidate on specificity. The value was then only **warned** about instead of redacted.

More evidence led to less protection, which is backwards for a tool meant to fail closed. Severity now comes first, so the `Bearer` candidate wins and the value is redacted. See [Resolve overlap precedence by resolved-action severity](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-resolve-overlap-precedence-by-resolved-action-severity.md).

## Policy does not affect the winner

Ranking uses the library's fixed **default** action classification, never the caller's policy. Overlap resolution finishes before any policy is called.

So for a given input, the same candidate wins under every policy. A stricter or looser custom policy changes only the action applied to that winner. This keeps [detection separate from policy](Design-Principles#detection-is-separate-from-policy): changing enforcement cannot change what was detected.

## Examples

Each row is backed by a fixture in the [conformance corpus](https://github.com/redact-secret/redact-secret/blob/main/conformance/fixtures/synchronous-corpus.json).

| Input shape | Candidates | Winner | Why | Fixture |
|---|---|---|---|---|
| `access_token=ghp_…` | contextual, GitHub (provider) | GitHub | Same action; provider is more specific | `github-overlap-context` |
| `Authorization: Bearer <datadog key>` | bearer (structural), Datadog API key (provider, high) | Datadog | Same action; provider is more specific | `datadog-api-key-overlap-beats-bearer-token` |
| `Bearer <JWT>` | bearer (structural), JWT (structural) | JWT | Same action, specificity, confidence, and span; JWT is earlier in registration order | `bearer-overlap-jwt` |
| `newrelic Authorization: Bearer <hex>` | New Relic license key (provider, medium → warn), bearer (structural → redact) | bearer | Stricter action wins before specificity | `bearer-token-overlap-beats-new-relic-license-key` |
| PEM block assigned to a credential name | contextual, private key | private key | `block` is the strictest action | `private-key-overlap-context` |

## Caller-supplied findings

`redact(input, findings)` does **not** resolve overlaps. It sorts the findings, then rejects any that overlap (`INVALID_FINDINGS`), are out of bounds, or sit off a character boundary. Resolving conflicting findings is the caller's job when bypassing `scan`.

## Sources

- [ARCHITECTURE.md: Canonical processing pipeline](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#canonical-processing-pipeline)
- [API concepts: Overlap and replacement](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/api-contract.md#overlap-and-replacement)
- Decisions: [Resolve overlap precedence by resolved-action severity](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-resolve-overlap-precedence-by-resolved-action-severity.md), [Select optimal disjoint candidates by total evidence weight](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-select-optimal-disjoint-candidates-by-total-evidence-weight.md)
- Source: [`pipeline.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/pipeline.rs)
