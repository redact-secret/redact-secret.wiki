# Evaluation philosophy

🌐 **English** · [한국어](Evaluation-Philosophy-KO)

Most secret scanners advertise one accuracy number. Redact Secret deliberately does not. This page explains why, and what the project measures instead.

## No precision, recall, F1, or overall score

The project publishes no precision, recall, F1, or aggregate accuracy figure. The benchmark dashboard **rejects** any report that contains them. There are three reasons.

**1. There is no representative sample to compute them over.** Precision and recall describe performance on a population. No neutral, representative corpus of real credentials in real text exists, and building one would mean collecting live secrets. Every corpus here is synthetic and authored to probe specific boundaries. A percentage over it describes that corpus, not your traffic.

**2. Positive-only samples make precision meaningless.** A corpus full of credentials, with few near-miss negatives, gives a flattering precision no matter how broad the detector is. The project replaced that with **twin discrimination**: every positive is paired with a minimally different non-secret, and the question is whether the scanner tells them apart.

**3. Exact-range matching mis-scores redaction.** In older measurement, a finding one byte wider than the labelled span counted as both a false positive and a false negative. That is the same penalty as reporting nothing. For a redaction tool, the wider finding still removed the secret. What matters is whether any secret byte leaked, and how many non-secret bytes were destroyed.

The committed core assessment (v4) shows the same principle in practice. It reports 21 of 26 expected findings matched exactly. It then states plainly that these fractions "are not precision, recall, or accuracy estimates for production traffic". Labels were never changed to improve the score.

## What is measured instead

Each question is kept separate and reported per **kind × evidence tier**, never merged:

| Question | Metric |
|---|---|
| Did any secret byte leak? | **Leaked span rate:** spans with any leaked byte ÷ secret spans |
| Does it stay quiet on non-secrets? | **False alarm rate:** flagged control files ÷ control files |
| How much innocent text did it destroy? | **Collateral ratio:** redacted bytes outside the allowed envelope ÷ secret bytes |
| Can it tell a secret from its near-twin? | **Twin discrimination:** pairs where the positive is covered and the twin is clean ÷ pairs |

Each rate is published with its sample size and a pessimistic Wilson bound, so a 100% over five cases does not read like a 100% over five hundred. Details: [Benchmarks](Benchmarks).

## Evidence tiers instead of trust

Every expected result carries an **evidence tier** that says how well grounded it is:

- **T1:** documented by the provider
- **T2:** corroborated by another tool or a structural argument
- **T3:** this project's own policy
- **T0:** not yet reviewed, and therefore unscored

Results are never pooled across tiers. A miss against a provider-documented format and a disagreement with project policy are different kinds of problem. See [Evidence tiers and family qualification](Evidence-Tiers-and-Family-Qualification).

## Competitors are observations, not ground truth

The benchmarks compare Redact Secret with Gitleaks, TruffleHog, and flare-redact on identical inputs. Disagreements are useful because they point at something worth reviewing. But a peer-scanner majority is **review input, never ground truth**, and an expectation is never changed just to make a scanner pass.

Under T1, a format that every tool misses can still be a scored positive, because the provider's documentation is the reference, not the tools.

## Why evaluation lives in two places

| | Core repo (`redact-secret`) | Benchmarks repo (`redact-secret-benchmarks`) |
|---|---|---|
| Purpose | Prove behavior is correct and identical everywhere | Discover where behavior is wrong |
| Contents | [Conformance contract](Conformance-Contract), cross-language assessment, minimal regressions | Discovery corpora, generated variants, holdout, competitor comparison, known-gap lifecycle |
| Tests against | Source and built artifacts | The **published npm package**, like any consumer |
| Release gate? | Yes: conformance and qualification | No. Discovery failures become product issues, not release blockers. |

```mermaid
flowchart TB
    subgraph product["redact-secret: prove"]
        direction LR
        CONF["Conformance corpus"] --> QUAL["Artifact qualification"] --> GATE(["Release"])
    end

    NPM[("npm<br/>@redact-secret/core")]

    subgraph bench["redact-secret-benchmarks: discover"]
        direction LR
        CORP["Discovery corpora,<br/>variants, holdout"] --> RUN["Run published package<br/>and peer scanners"]
        RUN --> GAP["Known-gap records"]
        RUN --> EVID["Family support evidence"]
    end

    GATE -- publish --> NPM
    NPM -- "installed like any consumer" --> RUN
    GAP -. "promotion: minimal synthetic reproducer" .-> CONF
    EVID -. "pinned support matrix" .-> QUAL
```

The split also keeps the AGPL-licensed TruffleHog binary well away from the product repository. The two repos meet through the [finding promotion lifecycle](Finding-Promotion-Lifecycle). The benchmark corpus is never copied into the product.

## Evidence rules that apply everywhere

- **Synthetic only.** No real or provider-issued credential in any fixture, issue, or report. A suspected live credential is reported privately under [SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md#reporting-a-vulnerability), never added to a corpus.
- **No plaintext in results.** Reports contain ranges and counts only. They never contain matched values, raw scanner output, or fixture content.
- **Reproducible identity.** Every result records scanner versions, corpus and lockfile hashes, git revision, and run ID. A dirty worktree invalidates comparison unless it is explicitly reviewed.
- **Not a speed benchmark.** Elapsed time is diagnostic only. Performance is measured separately in the core's assessment protocol, with dedicated scale profiles.

## Sources

- Benchmarks: [README](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/README.md), [Measurement protocol v4](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/measurement-v4.md)
- Core: [Detection reliability](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/detection-reliability.md), [assessment/README.md](https://github.com/redact-secret/redact-secret/blob/main/assessment/README.md)
- Decisions: [Define the cross-language evaluation protocol](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-12-define-cross-language-evaluation-protocol.md), [Adopt measurement protocol v4](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-17-adopt-measurement-protocol-v4.md)
