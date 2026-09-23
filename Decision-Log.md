# Decision log

🌐 **English** · [한국어](Decision-Log-KO)

Significant choices in Redact Secret are recorded as **decision records** (ADRs) in the repositories, not in chat threads or issue comments. This page is a topical index. The records themselves are authoritative, and the wiki pages link to them where they explain a behavior.

## How decisions work

- **A boundary change needs a record.** Examples are a new trust boundary, a new detector grammar, a new exclusion class, or a new release gate. Undocumented conventions do not count.
- **Records state their tradeoff.** For detection, that means the false-positive and false-negative cost, the evidence, and the rejected alternatives (see [Tradeoff philosophy](Tradeoff-Philosophy)).
- **Grammar freezes** pin a provider's token shape so later changes are deliberate (see [Evidence tiers](Evidence-Tiers-and-Family-Qualification#grammar-freezes-the-product-side)).
- **Deferrals are decisions too.** Out-of-scope work, such as [decoding encoded input](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-20-defer-encoded-input-decoding.md), gets a record with the conditions for reopening it.
- **Records do not authorize releases.** Publishing still needs explicit human approval (see [Versioning and release status](Versioning-and-Release-Status)).

The complete list lives in [`docs/decisions/DECISIONS.md`](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/DECISIONS.md) (core) and [`docs/decisions/`](https://github.com/redact-secret/redact-secret-benchmarks/tree/main/docs/decisions) (benchmarks). The adapters repository keeps its design in its [ARCHITECTURE.md](https://github.com/redact-secret/redact-secret-adapters/blob/main/ARCHITECTURE.md).

## Core repository (65 records)

### Architecture and public API (7)

The shape of the product: one Rust core, thin bindings, and what the API promises.

| Date | Decision |
|---|---|
| 2026-09-09 | [Adopt a Rust-core monorepo](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-adopt-rust-core-monorepo.md) |
| 2026-09-09 | [Define runtime bindings](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-define-runtime-bindings.md) |
| 2026-09-10 | [Adopt the Redact Secret naming contract](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-10-adopt-redact-secret-naming-contract.md) |
| 2026-09-18 | [Define the detector profile and pack contract](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-18-define-detector-profile-and-pack-contract.md) |
| 2026-09-19 | [Bound whole-input operations by default](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-bound-whole-input-operations-by-default.md) |
| 2026-09-19 | [Define the declarative detector ruleset contract](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-define-declarative-detector-ruleset-contract.md) |
| 2026-09-19 | [Graduate logging and tracing adapters to a separate repository](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-graduate-adapters-to-a-separate-repository.md) |

### Detection engine (5)

How candidates are normalized, ranked, and resolved, and what input transformation is deliberately left out.

| Date | Decision |
|---|---|
| 2026-09-19 | [Normalize invisible characters before detection](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-normalize-invisible-characters-before-detection.md) |
| 2026-09-19 | [Resolve overlap precedence by resolved-action severity](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-resolve-overlap-precedence-by-resolved-action-severity.md) |
| 2026-09-19 | [Select optimal disjoint candidates by total evidence weight](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-select-optimal-disjoint-candidates-by-total-evidence-weight.md) |
| 2026-09-20 | [connection-string and jwt need no incremental retention hint of their own](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md) |
| 2026-09-20 | [Defer encoded-input decoding out of scope, with reasoning](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-20-defer-encoded-input-decoding.md) |

### Precision exclusions and contextual rules (14)

Shapes that look like secrets but are not, and the one place recall deliberately wins.

| Date | Decision |
|---|---|
| 2026-09-15 | [Match placeholder words on token boundaries, not exact-string equality](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md) |
| 2026-09-15 | [A contextual assignment's value never crosses a line terminator](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md) |
| 2026-09-15 | [Exclude a value fully delimited by `{{` and `}}` as a template reference](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md) |
| 2026-09-16 | [Exclude unquoted source-code expressions from generic-token's contextual values](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md) |
| 2026-09-16 | [Exclude secret-manager reference strings resolved at runtime](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md) |
| 2026-09-16 | [Exclude interpolation and command-substitution references beyond `${...}`, `$name`, and `{{...}}`](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md) |
| 2026-09-16 | [Exclude cmd-style Windows environment references (`%VAR%`) and SQL named bind parameters (`:identifier`)](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md) |
| 2026-09-16 | [Bound the Azure Key Vault SecretUri reference by host shape, not domain identity](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md) |
| 2026-09-16 | [Detect a nested contextual assignment with no separator inside an enclosing quote](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md) |
| 2026-09-20 | [Exclude closed-call source-code expressions from generic-token's contextual values](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md) |
| 2026-09-20 | [Share generic-token's interpolation and environment-reference exclusions with connection-string's password check](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md) |
| 2026-09-20 | [Scope a payload-trusting exclusion for the legacy Supabase anon JWT to iss+role together](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-20 | [Warn unconditionally on high-signal contextual-name assignments despite prose false positives](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-20-warn-unconditionally-on-high-signal-contextual-names.md) |
| 2026-09-20 | [Exclude repeated-character filler and whole-value placeholder vocabulary from bearer-token](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md) |

### Provider grammars and credential families (24)

Frozen grammars per provider, and how families map onto detectors and finding types.

| Date | Decision |
|---|---|
| 2026-09-16 | [Freeze the Microsoft Entra application client-secret grammar as an unprefixed digit-Q-tilde marker](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-16 | [Freeze the Azure DevOps personal access token grammar as the documented 84-byte AZDO-signature shape](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-16 | [Freeze the Notion integration token grammar as two exact-length prefixed shapes](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-16 | [Freeze the Atlassian Cloud API token grammar as a minimum-length ATAT-prefixed body](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-16 | [Freeze the Twilio Auth Token and API Key Secret grammar as context-gated 32-byte values](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-16 | [Freeze the Telegram Bot API token grammar as a minimum-length digit-colon-secret shape](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-16 | [Freeze the Discord bot token grammar as a three-segment digit-decoding snowflake token](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-16 | [Freeze the New Relic User API Key and License Key grammar as an exact-length prefixed shape and a keyword-gated bare hex shape](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-16 | [Freeze the Sentry user and organization auth token grammar as two unambiguous prefixed shapes](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-16 | [Freeze the Grafana service account and Cloud access policy token grammar, and exclude the legacy API key](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-16 | [Freeze the Datadog API Key and Application Key grammar as marker-gated lowercase-hex values](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-17 | [Freeze the Docker Hub access token grammar as two separately-sized exact-length prefixed shapes](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-17 | [Freeze reviewed precision contracts for seven provider families and refine their default rules in place](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-17 | [Freeze the OpenAI API key grammar as a marker-gated shape with exact segment lengths](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-17 | [Freeze the Slack bot token grammar as a three-section dash-separated shape](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-20 | [Add Firebase FCM legacy server key detection, and discriminate the public Web SDK client config from google-api-key](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-20 | [Adopt the Cloudflare account-token prefix under the frozen cfut_ contract](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-20 | [Adopt the Hugging Face organization-token prefix under hf_'s frozen body grammar, re-tiered to T2](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-20 | [Complete the Slack credential family by freezing the user-token grammar and the rotation family's version section](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-20 | [Separate the Supabase management-token credential class from the secret-key class, and keep each class's evidence independent](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-20 | [Map GitHub's six token families onto six independent finding types under one detector](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-20-map-github-token-families-onto-independent-finding-types.md) |
| 2026-09-20 | [Inventory the GitLab token-prefix table and contract the two undeclared prefixes](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-21 | [Add Terraform Cloud/Enterprise API token detection](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |
| 2026-09-21 | [Freeze the Pulumi access token grammar as a documented-prefix, tool-corroborated exact-length hex shape](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md) |

### Runtimes, packaging, and release (5)

Which artifacts ship, where they run, and how they are versioned.

| Date | Decision |
|---|---|
| 2026-09-09 | [Release bindings in lockstep](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-release-bindings-in-lockstep.md) |
| 2026-09-10 | [Ship the first release's full artifact set](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-10-ship-first-release-artifact-set.md) |
| 2026-09-19 | [Publish the musl Node addon packages](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-10-ship-first-release-artifact-set.md) |
| 2026-09-19 | [Add a Node WebAssembly fallback when the native addon is unusable](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-add-node-webassembly-fallback.md) |
| 2026-09-19 | [Verify @redact-secret/core on Cloudflare Workers and Vercel Edge](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-verify-edge-runtimes.md) |

### Evaluation, quality gates, and governance (10)

How behavior is proven, how evidence reaches the product, and which gates block a release.

| Date | Decision |
|---|---|
| 2026-09-09 | [Govern cross-language conformance](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-govern-cross-language-conformance.md) |
| 2026-09-10 | [Pin OpenGrep and establish a reviewed SAST baseline](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-10-pin-opengrep-and-establish-a-reviewed-sast-baseline.md) |
| 2026-09-10 | [Enforce OpenGrep in CI as a required, SARIF-integrated gate](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-10-pin-opengrep-and-establish-a-reviewed-sast-baseline.md) |
| 2026-09-12 | [Define the cross-language evaluation protocol](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-12-define-cross-language-evaluation-protocol.md) |
| 2026-09-12 | [Measure JavaScript performance externally](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-12-measure-javascript-performance-externally.md) |
| 2026-09-18 | [Govern benchmark-originated product regressions](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-18-govern-benchmark-regression-promotion.md) |
| 2026-09-18 | [Gate beta.5 on precision gains and positive preservation](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-18-gate-beta5-on-precision-gains-and-positive-preservation.md) |
| 2026-09-18 | [Resolve real-looking twin fixtures as unmistakably synthetic](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-18-resolve-real-looking-twin-fixtures-as-unmistakably-synthetic.md) |
| 2026-09-21 | [Project the generated support matrix into docs and release notes via a pinned copy](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-21-gate-releases-on-support-matrix-drift.md) |
| 2026-09-21 | [Gate release qualification on support-matrix drift, with recorded acknowledgement to override](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-21-gate-releases-on-support-matrix-drift.md) |

## Benchmarks repository (8 records)

| Date | Decision |
|---|---|
| 2026-09-17 | [Adopt measurement protocol v4](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-17-adopt-measurement-protocol-v4.md) |
| 2026-09-17 | [Build the Evaluation Engine as benchmark infrastructure now](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-17-build-evaluation-engine-now.md) |
| 2026-09-18 | [Govern benchmark-to-product regression promotion](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-18-govern-benchmark-promotion.md) |
| 2026-09-19 | [Redesign the benchmark site on the Redact Secret design system](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-19-redesign-benchmark-site.md) |
| 2026-09-19 | [Tighten evaluation accounting (engine v1.1)](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-19-tighten-evaluation-accounting-v1-1.md) |
| 2026-09-20 | [Extend negative twins to the assignment context, and publish un-probeable families](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-20-extend-twins-to-assignment-context.md) |
| 2026-09-20 | [Fill per-family twin coverage below the stable threshold](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-20-fill-per-family-twin-coverage.md) |
| 2026-09-21 | [Produce the first stable families](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-21-produce-first-four-stable-families.md) |

## Where to start

If you read only a few records, read these:

1. [Adopt a Rust-core monorepo](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-adopt-rust-core-monorepo.md): why one implementation
2. [Govern cross-language conformance](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-govern-cross-language-conformance.md): how "correct" is defined
3. [Resolve overlap precedence by resolved-action severity](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-resolve-overlap-precedence-by-resolved-action-severity.md): a security defect found in a passing test
4. [Warn unconditionally on high-signal contextual names](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-20-warn-unconditionally-on-high-signal-contextual-names.md): an accepted false positive, argued
5. [Defer encoded-input decoding](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-20-defer-encoded-input-decoding.md): a deferral with a reopening bar
6. [Adopt measurement protocol v4](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-17-adopt-measurement-protocol-v4.md): why there is no accuracy score
7. [Govern benchmark-to-product regression promotion](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-18-govern-benchmark-promotion.md): how the two repositories cooperate
