# Conformance contract

🌐 **English** · [한국어](Conformance-Contract-KO)

The conformance corpus is the single, executable definition of correct behavior. The Rust core, every binding, every built artifact, and the CLI must produce the same findings for every fixture. If they don't, the release is blocked.

It lives in [`conformance/`](https://github.com/redact-secret/redact-secret/tree/main/conformance) in the core repository. It is a hand-maintained dataset, not a detector implementation.

## What is in it

| Corpus | Contents | Size (current `main`) |
|---|---|---|
| `synchronous-corpus.json` | Detector, exclusion, overlap, and adversarial behavior for whole-input calls | 1,419 fixtures |
| `incremental-corpus.json` | References that incremental sessions must reproduce at every partition | 85 fixtures |
| `incremental-lifecycle-corpus.json` | Session state machine: finalize, abort, misuse | — |
| `unicode-conversion-corpus.json` | Offsets around astral characters, checked in every range unit | — |
| `error-codes.json` | The stable error-code contract | — |
| `common-profile-expectations.json` | Expected results under the `common` profile | — |

### Synchronous fixtures by tier

| Tier | Count | Purpose |
|---|---|---|
| `canonical` | 275 | The simplest valid form of each supported shape |
| `contextual` | 277 | The same credentials inside real host contexts: env, JSON, YAML, logs, headers |
| `negative` | 411 | Things that must **not** be flagged: placeholders, references, public identifiers, prose |
| `malformed` | 337 | Near-misses: wrong length, alphabet, or boundary |
| `adversarial` | 63 | Inputs designed to cause blowup, plus invisible-character obfuscation |
| `regression` | 56 | Confirmed past defects, frozen permanently |

Each fixture also has a **kind** (`positive`, `negative`, `boundary`, `overlap`, `adversarial`). Its **support** is either `supported`, or `intentionally-unsupported` (310 fixtures) for documented gaps. Those gaps are fixtures too, so closing one is a visible, deliberate change.

## What a fixture asserts

A fixture is an input plus the exact expected findings:

```json
{
  "id": "github-overlap-context",
  "detector": "github-token",
  "kind": "overlap",
  "tier": "contextual",
  "expected": [
    { "detector": "github-token", "type": "github_token",
      "confidence": "high", "specificity": "provider", "start": 13, "end": 53 }
  ],
  "note": "Provider evidence wins over an access-token assignment."
}
```

- **Ranges are canonical UTF-8 byte offsets.** Each runner converts them to its own unit with a reference conversion that is independent of the binding under test.
- **Expectations cannot carry plaintext.** The schema has no field for a matched value and rejects any extra key.
- **Every input is unmistakably synthetic or revoked.**

## Who runs it

| Consumer | Checks |
|---|---|
| Rust core tests | Whole corpus: synchronous, incremental partitions, adversarial bounds |
| Python binding tests | Whole synchronous corpus, plus `scan_and_redact` = `scan` + `redact` |
| Node addon qualification | Whole corpus through the built `.node` artifact |
| Browser qualification | Whole corpus through the built WebAssembly in Chromium, Firefox, and WebKit |
| CLI qualification | Whole corpus through the built binary |
| Package qualification | Incremental corpus through the packed npm package on Node 20/22/24 and each browser |

Artifact qualification runs against **built artifacts**, not the source tree. So a packaging mistake fails the same way a detector bug does. See [qualification.md](https://github.com/redact-secret/redact-secret/blob/main/docs/qualification.md).

## Special guarantees

**Partition invariance.** For every incremental fixture, runners enumerate every UTF-8 byte boundary (including ones inside multibyte characters), every native string boundary, and the one-chunk-per-unit split. At each partition, the concatenated output, findings, IDs, ranges, and placeholder numbers must equal the whole-input result. See [Incremental and streaming](Incremental-and-Streaming#the-invariant).

**Adversarial resource caps.** Each adversarial fixture declares `maxInputBytes`, `maxFindings`, and `maxRuntimeMs`. Runners assert them on whole-input and fragmented incremental calls. An optimized build must meet the time cap exactly. A debug Rust build gets a fixed 8× allowance, never a machine-dependent one, because the caps exist to catch superlinear blowup.

**Invisible characters.** `invisible-*` fixtures show that zero-width, bidi, Tags, variation-selector, Hangul-filler, and soft-hyphen characters inside a credential or its keyword do not change the finding.

**Mutation provenance.** Generated boundary cases record `(grammar, seed, operation, ordinal)`. A deterministic generator in the repository regenerates them byte-for-byte on every test run, which proves they are what they claim to be.

**Negative-shape tracking.** For contextual and structural detectors, negative coverage is tracked per excluded *shape*, each with a paired positive and negative fixture, not by raw fixture count. See the [shape inventory](https://github.com/redact-secret/redact-secret/blob/main/docs/audits/evidence/475/shape-inventory.json).

## How a defect becomes a fixture

Every confirmed false positive or false negative becomes a permanent `regression` fixture:

1. **Discard the reported value.** Keep only a safe description of the grammar, boundary, and context.
2. **Construct a synthetic replacement from scratch.** Never transform, encode, hash, or truncate the reported value.
3. **Add the fixture** with a stable ID, the `regression` tier, safe expected metadata, and a note describing the behavior.
4. **Show it fails before the fix** when practical, and passes after on every affected consumer.
5. **Check that failure output** contains only fixture identity and metadata.

Defects found by the benchmarks follow the same path. They are also recorded in [`benchmark-regressions.json`](https://github.com/redact-secret/redact-secret/blob/main/conformance/benchmark-regressions.json) with their cross-repository evidence (see [Finding promotion lifecycle](Finding-Promotion-Lifecycle)).

## What conformance is not

It proves the implementation matches the contract. It does not prove the contract is right for real-world text. That is the job of [evidence tiers](Evidence-Tiers-and-Family-Qualification) and [benchmarks](Benchmarks).

## Sources

- [conformance/README.md](https://github.com/redact-secret/redact-secret/blob/main/conformance/README.md)
- [Synthetic secret regressions convention](https://github.com/redact-secret/redact-secret/blob/main/conventions/synthetic-secret-regressions.md)
- [Artifact qualification](https://github.com/redact-secret/redact-secret/blob/main/docs/qualification.md)
- Decision: [Govern cross-language conformance](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-govern-cross-language-conformance.md)
