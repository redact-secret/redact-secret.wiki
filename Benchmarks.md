# Benchmarks

🌐 **English** · [한국어](Benchmarks-KO)

[redact-secret-benchmarks](https://github.com/redact-secret/redact-secret-benchmarks) is a separate repository. It runs Redact Secret and other scanners over the same synthetic corpus and records what each one reports.

Its job is **discovery**: finding where behavior is wrong or unproven. It is not a leaderboard and not a release gate.

## What is compared

| Scanner | How it runs |
|---|---|
| Redact Secret | The **published npm package**, pinned exactly as a consumer would install it |
| Gitleaks | External binary, default rules |
| TruffleHog | External binary, `--no-verification --no-update`, unverified results included |
| flare-redact | Pinned npm package |

No credential verification is ever requested. A scanner whose binary is missing is reported as **unavailable**, never as a zero score. TruffleHog is AGPL-licensed and is only invoked as an external process. It is never vendored or linked, which is one reason this work lives outside the product repo.

## How results are scored

**Ground truth has two ranges.** Each secret has an inner span (the secret bytes) and a cover envelope (the widest redaction that is still acceptable, such as a whole connection URI). Offsets are UTF-8 bytes.

**Each secret span gets an outcome:**

| Outcome | Meaning | Leaked? |
|---|---|---|
| `EXACT` | A finding equals the span | No |
| `COVERED` | One finding contains it, within the envelope | No |
| `OVERBROAD` | One finding contains it, beyond the envelope | No, but collateral damage |
| `PARTIAL` | Overlap, but no single finding contains it, including a secret straddled by two findings | **Yes** |
| `MISS` | Nothing | **Yes** |

**Headline metrics are reported per kind × tier**, never as scanner-wide totals:

- **Leaked span rate** (`must-redact` fixtures): `PARTIAL` + `MISS` spans ÷ secret spans
- **False alarm rate** (`must-not-flag` fixtures): flagged controls ÷ controls
- **Collateral ratio**: redacted bytes outside every envelope ÷ secret bytes
- **Twin discrimination**: pairs where the positive is covered and the twin is clean ÷ pairs

Fixture **kinds** are `must-redact`, `must-not-flag`, and `policy`. Policy rows are reported under their own heading, because a disagreement there is a policy difference, not a defect. **Tiers** are T0–T3 (see [Evidence tiers](Evidence-Tiers-and-Family-Qualification)). T0 rows are recorded but unscored.

## Accounting: the worst defensible number

Engine v1.1 publishes every rate as `{ point, bound, n, direction }`. `bound` is a Wilson score bound on the pessimistic side, so small samples cannot look better than they are. Two further rules keep the numbers honest:

- **Unmeasured cases stay in the denominator.** Anything unmeasured, unstable, or unreviewed counts against the scanner instead of disappearing.
- **Every scanner is replayed.** If two runs disagree, the result is `unstable`, never a pass.

When evidence is too thin, a rate is withheld with a reason (`insufficient-evidence`, `insufficient-coverage`) instead of published.

## What the numbers do not mean

- **Not a product ranking.** The corpora are project-maintained, partly generated from Redact Secret's own detector registry, and still in draft review. They cannot show one product is better than another.
- **Corpus-relative.** A leaked span rate describes this corpus. Cross-scanner comparison is valid only within one kind × tier group on one run.
- **Not accuracy on your traffic.** The corpus is not a representative sample of production credentials.
- **Not a speed benchmark.** Elapsed time includes adapter overhead and is diagnostic only.

## Corpora

| Corpus | Role |
|---|---|
| Development | Day-to-day discovery |
| Regression | Frozen comparison points (method 10) |
| Holdout | Isolated cases that ordinary development commands cannot read. Checked-in holdout cases are public controls and support no performance claim. |

Generated credential material is never committed. Only its SHA-256 manifest is.

## Where results go

- `npm run bench` writes per-category JSON under `public/results/`, served by a small site (`/report`, `/coverage`, `/support`, `/how-to-read`, …).
- `eval:publish` produces an allowlisted, schema-validated **public projection**. It contains no seeds, source paths, error text, or matched values.
- Per-release comparisons are written up in [`docs/`](https://github.com/redact-secret/redact-secret-benchmarks/tree/main/docs), for example [beta-5-results.md](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/reports/beta-5/results.md).
- Family evidence feeds the [support matrix](Supported-Credentials).
- Discovered defects enter the [finding promotion lifecycle](Finding-Promotion-Lifecycle).

## Evidence safety

- Results contain ranges and counts, never matched values, raw scanner output, or fixture content.
- Raw scanner output stays in memory. Each process has a 120-second timeout and a 16 MiB output cap, and stdout/stderr is suppressed on failure.
- Never paste raw output or matched values into an issue.
- No real or provider-issued credentials. Cryptographic controls use a fixed public test seed and are never deployed anywhere.

## Sources

- [Benchmarks README](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/README.md), [scanner adapters](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/scanners/README.md), [holdout lifecycle](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/holdout/README.md)
- [Measurement protocol v4](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/measurement-v4.md), [Evaluation engine v1.1](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/evaluation-engine-v1.1.md)
- Decisions: [Adopt measurement protocol v4](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-17-adopt-measurement-protocol-v4.md), [Tighten evaluation accounting](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-19-tighten-evaluation-accounting-v1-1.md)
