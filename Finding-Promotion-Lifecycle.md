# Finding promotion lifecycle

🌐 **English** · [한국어](Finding-Promotion-Lifecycle-KO)

When the [benchmarks](Benchmarks) find a defect, it has to cross from one repository into the other without dragging the benchmark corpus along, and without either repo claiming more than it has proved. This lifecycle governs that crossing.

## Who owns what

| `redact-secret-benchmarks` owns | `redact-secret` owns |
|---|---|
| Evaluation truth: discovery fixtures, generated variants, holdout, differential runs | Detector implementation |
| Raw evidence and score reports | Minimal canonical regression fixtures |
| The known-gap record (`benchmarks/known-gaps.json`) | Cross-surface [conformance](Conformance-Contract) |
| Re-running fixed candidates | Release-blocking behavior contracts |

The benchmark corpus is **never** copied into the product repository. Only the smallest reproducer crosses over.

## States

```mermaid
stateDiagram-v2
    direction LR
    state "policy-decision" as policy_decision
    [*] --> observed
    observed --> reviewed
    reviewed --> promoted
    reviewed --> rejected: reason + evidence
    reviewed --> policy_decision: reason + evidence
    promoted --> fixed
    fixed --> verified: both gates passed
    verified --> [*]
    rejected --> [*]
    policy_decision --> [*]
```

| State | What it records | What it does *not* claim |
|---|---|---|
| **observed** | Benchmark fixture ID and corpus hash, exact package or candidate evaluated, expected vs. actual safe metadata, FP or FN, reproducible run link | That the expectation is right |
| **reviewed** | Evidence the expected result was authored and reviewed independently of any scanner's output | That the product must change |
| **promoted** | Link to a focused product issue, and the smallest deterministic synthetic reproducer plus controls | That a fix exists |
| **fixed** | The fixing product commit or version | That anything passed |
| **verified** | Canonical product regression fixture IDs, product conformance evidence on every supported surface, and a benchmark rerun against that exact fixed candidate | — |

Two review rules matter most:

- **A peer-scanner majority is review input, never ground truth.** If Gitleaks and TruffleHog both flag something and Redact Secret doesn't, that is a reason to look, not a verdict.
- **Never change an expectation to make a scanner pass.**

A disposition is never erased. If something materially changes later, it becomes a new observation.

## The two gates

```mermaid
sequenceDiagram
    autonumber
    participant B as redact-secret-benchmarks
    participant P as redact-secret
    B->>B: Observe gap (fixture ID, corpus hash, safe metadata)
    B->>B: Review the expectation independently of any scanner
    B->>P: Promote: focused issue + minimal synthetic reproducer
    P->>P: Add regression fixture and fix the detector
    P->>P: Gate 1 - conformance passes on every surface
    P-->>B: Fixing commit
    B->>B: Gate 2 - rerun the exact fixed candidate
    B-->>P: Rerun evidence link
    P->>P: Record both gates in benchmark-regressions.json
    B->>B: Mark the known-gap record verified
```

A record reaches `verified` only when **both** are linked:

1. **Product gate:** the canonical regression fixture passes across every required whole-input surface, and incremental surfaces where relevant. The product records this in [`conformance/benchmark-regressions.json`](https://github.com/redact-secret/redact-secret/blob/main/conformance/benchmark-regressions.json).
2. **Benchmark gate:** the benchmarks repo rebuilds the **exact fixed product revision** as immutable package tarballs and reruns against it:

   ```sh
   npm run benchmark:candidate -- --benchmark-ref <40-char benchmark commit> [--filter <detector-id>]
   ```

   Filtered runs are development-only and never substitute for a full-suite run. The evidence must identify candidate hashes, lockfile and corpus hashes, the command, scanner versions, and the run ID. A dirty worktree invalidates the comparison unless it is explicitly reviewed.

Benchmark discovery failures are **not** release gates for the product. This workflow does not authorize versioning, publishing, or closing issues.

## In the product repository

A promoted finding becomes:

- a minimal `tier: "regression"` fixture in `synchronous-corpus.json` with exact UTF-8 ranges and the smallest positive and negative controls
- an incremental fixture too, when chunking or finalization can affect the result
- a record in `benchmark-regressions.json` pinning the benchmark commit, fixing commit, and both gate statuses

Benchmark-only fields never enter canonical finding objects.

## Current records

See [Known gaps](Known-Gaps#open-benchmark-findings) for the live list. At the time of writing:

- Three records are fixed: Windows env and SQL bind references, Azure Key Vault references, nested quoted text.
- One is promoted: SendGrid partial redaction.
- Four are observed: OpenAI, Slack, Docker, and Cloudflare token shapes.

The `promote-finding` skill in the benchmarks repository drives a record through review and promotion. It stops at the product issue handoff.

## Sources

- [Govern benchmark promotion](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-18-govern-benchmark-promotion.md) (benchmarks decision)
- [Govern benchmark regression promotion](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-18-govern-benchmark-regression-promotion.md) (product decision)
- [Candidate evaluation](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/candidate-evaluation.md)
- [conformance/README.md: Benchmark-originated regressions](https://github.com/redact-secret/redact-secret/blob/main/conformance/README.md#benchmark-originated-regressions)
