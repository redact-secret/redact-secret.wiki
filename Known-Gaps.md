# Known gaps

🌐 **English** · [한국어](Known-Gaps-KO)

These are specific, tracked shortfalls, as distinct from the by-design [non-goals](Non-Goals-and-Limitations). Each one has an owner record, and this page links to it rather than restating status that changes often. Snapshot: after `0.1.0-beta.5`.

## Unsupported credential families

The [support matrix](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix.md#unsupported) lists 17 families as `unsupported`, each with a reason. Grouped by provider:

| Provider | Families | Typical reason |
|---|---|---|
| AWS | secret access key, STS temporary key (`ASIA`), STS bearer token, context-specific credential | The secret key has no stable prefix to anchor on. The other prefixes are outside the evaluated contract. |
| GitHub | fine-grained PAT (`github_pat_`) | Outside the evaluated contract |
| GitLab | routable PAT | Not covered by the 20-character-body grammar |
| Slack | app-level (`xapp-`), user (`xoxp-`), workflow webhook | Only the bot-token grammar was evaluated |
| Stripe | organization key (`sk_org_`), webhook secret (`whsec_`) | Each variant needs its own format contract |
| Others | Atlassian access token, Google OAuth2, Linear OAuth, Notion `ntn_`, npm legacy UUID, Supabase `sbp_` PAT | A related family is covered; this one has no reviewed contract |

A related family being detected is never taken as evidence for a variant. Each variant needs its own format contract.

## Matrix lags the code

The matrix is a pinned snapshot of benchmark evidence. Three rows above already have detectors in the core:

- **`ASIA` (AWS STS temporary key) and `github_pat_` (GitHub fine-grained PAT):** matched in `0.1.0-beta.5`.
- **`xoxp-` (Slack user token):** added after beta.5; see the [Slack user and rotation token grammar](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md).

These stay `unsupported` in the matrix until benchmark evidence is regenerated and re-pinned. Until then, treat them as "detected, but support not yet claimed".

## Open benchmark findings

The [benchmarks repository](https://github.com/redact-secret/redact-secret-benchmarks) keeps the authoritative list in `benchmarks/known-gaps.json`. Records move `observed → reviewed → promoted → fixed → verified` (see [Finding promotion lifecycle](Finding-Promotion-Lifecycle)).

| Record | State | Gap |
|---|---|---|
| product-404 | promoted | SendGrid key after CRLF or Unicode-prefixed content is only partially redacted (3 bytes short) |
| product-405 | observed | Some OpenAI token shapes (bare, quoted, or after Unicode/CRLF) are not detected |
| product-406 | observed | A Slack token shape is not detected in the same contexts |
| product-407 | observed | A Docker token shape is not detected in the same contexts |
| product-408 | observed | A Cloudflare token shape is not detected in the same contexts |

`observed` means the benchmark saw it and nobody has reviewed it yet. The expected behavior may still turn out to be wrong. Records product-292, 293, and 294 (Windows env and SQL bind references, Azure Key Vault references, nested quoted text) are fixed.

## Deferred scope

Each of these has a decision record with explicit conditions for reopening:

- Decoding encoded input (base64, percent-encoding, escapes)
- Homoglyph matching, whitespace folding, and Tags-block decoding
- Vercel Edge runtime support
- The declarative detector ruleset: the contract is accepted and an internal parser has landed, but it is not yet usable by callers

## Quality and evidence backlogs

Non-blocking engineering findings are tracked in the core repository:

- [Deferred quality backlog](https://github.com/redact-secret/redact-secret/blob/main/docs/audits/deferred-quality-backlog.md): conformance, binding, CLI, CI, and supply-chain items. Two that a consumer can notice:
  - The `redact(input, findings)` API treats caller-supplied offsets differently across bindings.
  - A new provider type not listed in the default policy would silently fall back to `warn`.
- [Residual detection-assurance evidence backlog](https://github.com/redact-secret/redact-secret/blob/2816897f96c405c3eb8c87a0c70eba5df273c121/docs/audits/detection-assurance-residual-evidence-backlog.md)
- [SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md#authoritative-server-limits) still describes whole-input scanning as unbounded. That predates the beta.5 default bounds.

## Reporting a gap

Open an issue with a minimal **synthetic** reproducer, the runtime and version, and the expected finding metadata (type and range). Never include a live credential, matched output, or raw scanner output in an issue, log, or screenshot.
