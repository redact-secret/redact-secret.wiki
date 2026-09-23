# Supported credentials

🌐 **English** · [한국어](Supported-Credentials-KO)

This page explains how to read support claims. The authoritative per-family list is the generated [support matrix](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix.md). The figures below come from the matrix pinned in the repository after `0.1.0-beta.5`.

## Two separate questions

"Is X supported?" mixes two questions, and the project answers them separately:

1. **Does a detector exist for it?** This is a code fact. The [detector inventory](https://github.com/redact-secret/redact-secret/blob/main/docs/coverage/detector-inventory.json) lists 46 detectors.
2. **How strong is the evidence that the detector is right?** This is an evaluation fact. The support matrix records it per credential family. It is generated from [redact-secret-benchmarks](https://github.com/redact-secret/redact-secret-benchmarks) evidence and never written by hand.

A detector can exist while its family is still `provisional` or `pending`. One detector can also cover several families, and one provider can have both covered and uncovered families.

## Status levels

| Status | Count | Meaning |
|---|---|---|
| `stable` | 0 in the pinned matrix (see below) | Provider-documented (T1) contract, at least 5 negative twin pairs and 5 benign controls with zero failures, and no unresolved metamorphic, mutation, or peer-scanner disagreement. You can rely on both detection and precision. |
| `provisional` | 53 | A detector exists and is useful, but at least one stable floor is not met. Often the contract is tool-corroborated (T2) or project policy (T3) rather than provider-documented. This is a distinct state, not "almost stable", and it can last indefinitely if a provider never documents its format. |
| `pending` | 2 | No positive fixture has cleared review (T0). Do not rely on detection, or on its absence. Currently Supabase project secret key and Vercel access token. |
| `unsupported` | 17 | Deliberately not detected. Each family has a stated reason. |

The matrix covers 31 providers and 72 families. The evidence tiers and floors are explained in [Evidence tiers and family qualification](Evidence-Tiers-and-Family-Qualification).

### Why `stable` is rare

`stable` is deliberately expensive. In the matrix pinned after beta.5, every family misses at least one floor. The most common misses are:

- too few twin pairs or benign controls (fewer than 5)
- no provider-documented contract
- unresolved mutation findings nobody has reviewed yet

A family is not stable until its evidence proves it, so zero stable families does not mean detection is broken. Each row in the matrix lists exactly which floors that family misses.

**The first stable families.** On 2026-09-21 the benchmarks repository added the missing fixtures and triaged a backlog of 31 peer-scanner disagreements. Its own classification now reports three families as `stable`: **AWS access key IDs**, **JWT**, and **PEM private keys**. (PyPI was targeted too but did not qualify.) The core repository's pinned matrix will show them once it is refreshed from the benchmarks repo. See [Produce the first stable families](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-21-produce-first-four-stable-families.md).

## What the detectors cover

Grouped by kind of evidence. This is detector scope, not evidence strength:

- **Structural formats:** PEM private-key blocks, JWTs, `Bearer`/`Basic`/`Token` authorization credentials, credential-bearing database and queue URLs (PostgreSQL, MySQL, MariaDB, MongoDB, Redis, AMQP), and `otpauth://` URIs.
- **Provider tokens:**
  - AI: OpenAI, Anthropic, Hugging Face
  - Cloud: AWS access-key IDs, Cloudflare, DigitalOcean, Google Cloud/Gemini, Firebase server key, Microsoft Entra client secret
  - Code hosting and CI: GitHub, GitLab, Azure DevOps, npm, PyPI, Docker Hub, Terraform Cloud, Pulumi
  - Communication: Slack, Twilio, Telegram, Discord, SendGrid
  - SaaS: Stripe, Shopify, Linear, Notion, Atlassian, Supabase, Vercel
  - Observability: Datadog, Grafana, New Relic, Sentry
  - Secrets management: HashiCorp Vault
- **Contextual assignments:** a value assigned to a credential-like name, such as `api_key=…`, `password: …`, or AWS secret-access-key settings, in code, config, env files, and logs.

Every detector ties a finding to an original-input range and a confidence level. The default action per finding is described in [Policy and actions](Policy-and-Actions).

## Detector profiles

| Profile | Available in | What it runs |
|---|---|---|
| `full` (default) | All bindings and the CLI | Every built-in detector |
| `common` (opt-in) | JavaScript (`@redact-secret/core/common`) and Rust | Structural and contextual detectors only |

`common` adds no false positives. It trades recall for size and speed: about 16% smaller and 3–6× faster in the browser. A bare provider token with no header or named assignment is not detected under `common`. See [Choosing a policy and profile](Choosing-a-Policy-and-Profile).

## When the matrix and the code disagree

The matrix is a pinned snapshot of benchmark evidence, so it can lag the code. Its `unsupported` reasons describe the detector contract that the benchmark evaluated. As of this writing, the pinned matrix still lists these families as `unsupported`:

- **AWS STS temporary access keys (`ASIA`) and GitHub fine-grained PATs (`github_pat_`):** the core detectors already matched these in `0.1.0-beta.5`.
- **Slack user tokens (`xoxp-`):** the Slack detector was extended after beta.5.

Until the evidence is re-pinned, treat these as "detector present, support unclaimed". Neither the matrix nor the code is wrong on its own terms. The discrepancy is tracked in [Known gaps](Known-Gaps#matrix-lags-the-code).

## Sources

- [Support matrix](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix.md) and its [drift gate](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix-drift.md)
- [README: Detection coverage, Opt-in detector profiles](https://github.com/redact-secret/redact-secret/blob/main/README.md#detection-coverage)
- [Detection reference](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/detection.md)
- [Evidence requirements](https://github.com/redact-secret/redact-secret/blob/main/docs/coverage/evidence-requirements.md)
- Benchmarks: [support status criteria](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/support-status.md)
