# Contributing a detector

🌐 **English** · [한국어](Contributing-a-Detector-KO)

Adding a credential family is the most common contribution, and the easiest way to lose precision. Recall goes up, and false positives go up faster, unless the detector arrives with the evidence that keeps it honest. This page walks through what a new detector family needs. The authoritative checklist is in [CONTRIBUTION.md](https://github.com/redact-secret/redact-secret/blob/main/CONTRIBUTION.md#new-detector-family-checklist).

Other kinds of change are covered by the same guide: fixing a false positive or false negative, bindings, and packaging. For those, the short version is: a behavior change needs a synthetic [conformance](Conformance-Contract) regression and an explicit false-positive and false-negative tradeoff.

## Before you start

- **Is it a real gap?** Check the [support matrix](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix.md) and [Known gaps](Known-Gaps). The family may be `unsupported` with a stated reason, or a detector may already exist while the matrix lags.
- **Is there a documented format?** Look for the provider's own docs on prefix, alphabet, and length. Without them, the contract can only be T2 (tool-corroborated), and the family cannot become `stable` (see [Evidence tiers](Evidence-Tiers-and-Family-Qualification)).
- **Use synthetic values only.** Never commit, paste, or transform a real token, even an expired one. If you hold a live credential, report it privately first (see [SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md#reporting-a-vulnerability)).

## The work spans two repositories

A detector and its evidence **land together**. The support matrix derives its family list from contracts in the benchmarks repository. A detector merged without one is not `provisional`: it simply doesn't exist in the matrix.

```mermaid
flowchart LR
    subgraph bench["redact-secret-benchmarks PR"]
        direction TB
        TAX["Taxonomy entry<br/>family ID"] --> CON["Contract in assessment.ts<br/>provider or tool source"]
        CON --> FIX["Fixtures: positives, twins,<br/>benign, metamorphic, mutation"]
        FIX --> CHK{{"arrival:check"}}
    end

    subgraph core["redact-secret PR"]
        direction TB
        ADR["Grammar-freeze<br/>decision record"] --> DET["Detector in<br/>crates/secret-scan-core"]
        DET --> CONF["Conformance fixtures<br/>canonical, twin, boundary"]
        CONF --> POL["Default policy entry"]
    end

    bench <-. "land in the same window" .-> core
```

## In the benchmarks repository

The `arrival:check` script (`scripts/check-evidence-arrival.mjs`) is a **merge gate**. Satisfy all seven items:

| # | Evidence | What it proves |
|---|---|---|
| 1 | **Provider or tool source.** A `providerSource` with URL, `observedAt`, and `formatVersion`, or at least one `corroboration` entry. Without provider docs, the contract is T2 and must say so. | The shape is real, not guessed |
| 2 | **Canonical positive** in a realistic context | It detects the simplest valid form |
| 3 | **Negative twin**: a near-identical non-secret that must not flag. If the provider documents nothing mutable, record the family as `unprobeable`, with a reason and a date. | It can tell the credential from its lookalike |
| 4 | **Benign control**: a public ID, placeholder, reference, or prose | It stays quiet on adjacent shapes |
| 5 | **Metamorphic case**: CRLF, Unicode, whitespace, encoding, or chunk-boundary variant | Context changes don't break it |
| 6 | **Mutation case**: prefix, length, alphabet, or separator can be mutated | The grammar is actually enforced |
| 7 | **Differential observation**: the fixture is assigned to the family so it runs against peer scanners | Disagreements get surfaced for review |

A new provider or family also needs a **taxonomy entry** first, because contracts are keyed by the benchmark taxonomy's family ID, not the core's detector ID.

## In the core repository

1. **Write a grammar-freeze decision record.** Use an existing one as a template, such as [Pulumi](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) (T1 prefix, T2 body) or [Docker](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md). Record:
   - the exact prefix, alphabet, and lengths, with sources and observation dates
   - what is deliberately out of scope, such as wrong case or a legacy format
   - the false-positive and false-negative tradeoff
2. **Implement the detector** in `crates/secret-scan-core/src/detectors/`, using the shared linear-time `pattern.rs` primitives. No regular expressions and no dependencies.
   - Emit `Specificity::Provider` and an honest confidence.
   - Never put matched text in a candidate.
   - Register it in the built-in registry, in the right pack (`provider` for issuer-specific formats).
3. **Add conformance fixtures** to `conformance/fixtures/synchronous-corpus.json`:
   - canonical positives
   - negative twins
   - boundary and malformed cases (one byte short or long, wrong alphabet, glued to adjacent text)
   - overlap cases against `generic-token` and `bearer-token`

   Use exact UTF-8 ranges. Add incremental fixtures if chunking could matter. If you use a generator, commit it with its provenance.
4. **Decide the default action.** Add the type to `ALWAYS_REDACT_TYPES` in `policy.rs` if the format alone is strong enough to redact. Leave it confidence-gated only with a documented reason, as Twilio, Datadog, and New Relic license keys are. A type missing from both paths silently defaults to `warn`, which is a [known backlog item](Known-Gaps#quality-and-evidence-backlogs).
5. **Update docs:** the changelog entry under "Changed detection", the detection reference, and any affected guide.
6. **Run the checks** for every package you touched. See [developer onboarding](https://github.com/redact-secret/redact-secret/blob/main/docs/onboarding.md) and the [workspace verification](https://github.com/redact-secret/redact-secret/blob/main/docs/rust-workspace.md#verification) commands. Conformance must pass on every surface.

## What "done" means

- **Merged:** the detector, fixtures, decision record, and benchmark evidence are all in.
- **`provisional`:** once the evidence exists and the matrix is re-pinned. This is the realistic outcome for most new families.
- **`stable`:** only when the evidence clears every [stable floor](Evidence-Tiers-and-Family-Qualification#stable-floors). That means a T1 contract, at least 5 twins, at least 5 benign controls, and zero unresolved failures. The checklist is necessary, never sufficient, for `stable`.

## Fixing a false positive or false negative

1. Reproduce it with a **synthetic** value built from scratch. Never transform the reported one.
2. Add a `regression`-tier fixture that fails before your fix (see [Conformance contract](Conformance-Contract#how-a-defect-becomes-a-fixture)).
3. For an exclusion, match the **whole reference grammar**, not a prefix. Add its shape to the [shape inventory](https://github.com/redact-secret/redact-secret/blob/main/docs/contracts/precision/shape-inventory.json) with paired fixtures.
4. State the tradeoff. If the fix removes findings some test used to expect, keep those cases with a new label and reason; don't delete them.
5. If the benchmarks found it, follow the [finding promotion lifecycle](Finding-Promotion-Lifecycle) and record both gates.

## Pull requests

- Explain the observable change, how you verified it, and any compatibility impact.
- Work on a branch and merge to `main` through a PR. `rc/<version>` branches are for release stabilization only.
- Contributions are MIT-licensed.

## Sources

- [CONTRIBUTION.md](https://github.com/redact-secret/redact-secret/blob/main/CONTRIBUTION.md), [CONVENTIONS.md](https://github.com/redact-secret/redact-secret/blob/main/CONVENTIONS.md), [synthetic regressions convention](https://github.com/redact-secret/redact-secret/blob/main/conventions/synthetic-secret-regressions.md)
- [Evidence requirements](https://github.com/redact-secret/redact-secret/blob/main/docs/coverage/evidence-requirements.md), [detector inventory](https://github.com/redact-secret/redact-secret/blob/main/docs/coverage/detector-inventory.json)
- Benchmarks: [support-status criteria](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/support-status.md), [taxonomy](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/taxonomy.md)
