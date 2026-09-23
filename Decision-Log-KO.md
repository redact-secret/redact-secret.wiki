# 결정 로그

🌐 [English](Decision-Log) · **한국어**

Redact Secret의 주요 선택은 채팅 스레드나 이슈 댓글이 아니라 저장소 안의 <strong>결정 기록(ADR)</strong>으로 남깁니다. 이 페이지는 주제별 색인입니다. 공식적인 근거는 기록 자체이며, 위키 페이지는 동작을 설명할 때 해당 기록을 링크합니다.

## 결정이 이루어지는 방식

- **경계를 바꾸는 변경에는 기록이 필요합니다.** 새 신뢰 경계, 새 탐지기 문법, 새 제외 유형, 새 릴리스 게이트가 그 예입니다. 문서화되지 않은 관례는 인정되지 않습니다.
- **기록은 트레이드오프를 명시합니다.** 탐지의 경우 오탐과 미탐의 비용, 근거, 기각된 대안을 뜻합니다([트레이드오프 철학](Tradeoff-Philosophy-KO) 참고).
- <strong>문법 고정(grammar freeze)</strong>은 공급자의 토큰 형태를 고정해, 이후 변경이 의도적으로만 이루어지게 합니다([근거 등급](Evidence-Tiers-and-Family-Qualification-KO#문법-고정-제품-쪽) 참고).
- **보류도 결정입니다.** [인코딩된 입력 디코딩](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-20-defer-encoded-input-decoding.md)처럼 범위 밖의 작업도 다시 논의할 조건과 함께 기록으로 남깁니다.
- **기록은 릴리스를 승인하지 않습니다.** 배포에는 여전히 사람의 명시적 승인이 필요합니다([버전 관리와 릴리스 현황](Versioning-and-Release-Status-KO) 참고).

전체 목록은 [`docs/decisions/DECISIONS.md`](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/DECISIONS.md)(코어)와 [`docs/decisions/`](https://github.com/redact-secret/redact-secret-benchmarks/tree/main/docs/decisions)(벤치마크)에 있습니다. 어댑터 저장소는 설계를 [ARCHITECTURE.md](https://github.com/redact-secret/redact-secret-adapters/blob/main/ARCHITECTURE.md)에 정리합니다.

## 코어 저장소 (기록 65건)

### 아키텍처와 공개 API (7)

제품의 형태, 즉 하나의 Rust 코어와 얇은 바인딩, 그리고 API가 약속하는 것을 다룹니다.

| 날짜 | 결정 |
|---|---|
| 2026-09-09 | [Adopt a Rust-core monorepo](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-adopt-rust-core-monorepo.md) |
| 2026-09-09 | [Define runtime bindings](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-define-runtime-bindings.md) |
| 2026-09-10 | [Adopt the Redact Secret naming contract](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-10-adopt-redact-secret-naming-contract.md) |
| 2026-09-18 | [Define the detector profile and pack contract](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-18-define-detector-profile-and-pack-contract.md) |
| 2026-09-19 | [Bound whole-input operations by default](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-bound-whole-input-operations-by-default.md) |
| 2026-09-19 | [Define the declarative detector ruleset contract](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-define-declarative-detector-ruleset-contract.md) |
| 2026-09-19 | [Graduate logging and tracing adapters to a separate repository](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-graduate-adapters-to-a-separate-repository.md) |

### 탐지 엔진 (5)

후보를 정규화하고, 순위를 매기고, 해소하는 방법과 의도적으로 제외한 입력 변환을 다룹니다.

| 날짜 | 결정 |
|---|---|
| 2026-09-19 | [Normalize invisible characters before detection](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-normalize-invisible-characters-before-detection.md) |
| 2026-09-19 | [Resolve overlap precedence by resolved-action severity](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-resolve-overlap-precedence-by-resolved-action-severity.md) |
| 2026-09-19 | [Select optimal disjoint candidates by total evidence weight](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-select-optimal-disjoint-candidates-by-total-evidence-weight.md) |
| 2026-09-20 | [connection-string and jwt need no incremental retention hint of their own](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md) |
| 2026-09-20 | [Defer encoded-input decoding out of scope, with reasoning](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-20-defer-encoded-input-decoding.md) |

### 정밀도 제외 규칙과 맥락 규칙 (14)

시크릿처럼 보이지만 시크릿이 아닌 형태들, 그리고 재현율을 의도적으로 우선하는 단 한 가지 경우를 다룹니다.

| 날짜 | 결정 |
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

### 공급자 문법과 자격 증명 계열 (24)

공급자별로 고정한 문법과, 계열이 탐지기 및 탐지 결과 유형에 대응하는 방식을 다룹니다.

| 날짜 | 결정 |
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

### 런타임, 패키징, 릴리스 (5)

어떤 아티팩트를 배포하는지, 어디에서 실행되는지, 버전을 어떻게 관리하는지 다룹니다.

| 날짜 | 결정 |
|---|---|
| 2026-09-09 | [Release bindings in lockstep](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-release-bindings-in-lockstep.md) |
| 2026-09-10 | [Ship the first release's full artifact set](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-10-ship-first-release-artifact-set.md) |
| 2026-09-19 | [Publish the musl Node addon packages](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-10-ship-first-release-artifact-set.md) |
| 2026-09-19 | [Add a Node WebAssembly fallback when the native addon is unusable](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-add-node-webassembly-fallback.md) |
| 2026-09-19 | [Verify @redact-secret/core on Cloudflare Workers and Vercel Edge](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-verify-edge-runtimes.md) |

### 평가, 품질 게이트, 거버넌스 (10)

동작을 입증하는 방법, 근거가 제품에 반영되는 경로, 릴리스를 막는 게이트를 다룹니다.

| 날짜 | 결정 |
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

## 벤치마크 저장소 (기록 8건)

| 날짜 | 결정 |
|---|---|
| 2026-09-17 | [Adopt measurement protocol v4](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-17-adopt-measurement-protocol-v4.md) |
| 2026-09-17 | [Build the Evaluation Engine as benchmark infrastructure now](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-17-build-evaluation-engine-now.md) |
| 2026-09-18 | [Govern benchmark-to-product regression promotion](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-18-govern-benchmark-promotion.md) |
| 2026-09-19 | [Redesign the benchmark site on the Redact Secret design system](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-19-redesign-benchmark-site.md) |
| 2026-09-19 | [Tighten evaluation accounting (engine v1.1)](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-19-tighten-evaluation-accounting-v1-1.md) |
| 2026-09-20 | [Extend negative twins to the assignment context, and publish un-probeable families](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-20-extend-twins-to-assignment-context.md) |
| 2026-09-20 | [Fill per-family twin coverage below the stable threshold](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-20-fill-per-family-twin-coverage.md) |
| 2026-09-21 | [Produce the first stable families](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-21-produce-first-four-stable-families.md) |

## 어디서부터 읽을까요

기록을 몇 개만 읽는다면 다음을 읽으십시오.

1. [Adopt a Rust-core monorepo](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-adopt-rust-core-monorepo.md): 하나의 구현만 두는 이유
2. [Govern cross-language conformance](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-govern-cross-language-conformance.md): "올바름"을 정의하는 방법
3. [Resolve overlap precedence by resolved-action severity](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-resolve-overlap-precedence-by-resolved-action-severity.md): 통과하던 테스트에서 발견된 보안 결함
4. [Warn unconditionally on high-signal contextual names](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-20-warn-unconditionally-on-high-signal-contextual-names.md): 논증을 거쳐 받아들인 오탐
5. [Defer encoded-input decoding](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-20-defer-encoded-input-decoding.md): 재개 기준을 갖춘 보류
6. [Adopt measurement protocol v4](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-17-adopt-measurement-protocol-v4.md): 정확도 점수가 없는 이유
7. [Govern benchmark-to-product regression promotion](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-18-govern-benchmark-promotion.md): 두 저장소가 협력하는 방식
