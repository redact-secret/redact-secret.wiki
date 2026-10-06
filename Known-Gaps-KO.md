# 알려진 공백

🌐 [English](Known-Gaps) · **한국어**

이 페이지는 설계상의 [비목표](Non-Goals-and-Limitations-KO)와 구분되는, 구체적으로 추적 중인 부족한 점을 다룹니다. 항목마다 담당 기록이 있으며, 자주 바뀌는 상태를 여기서 반복하지 않고 해당 기록으로 연결합니다. 기준 시점: `0.1.0-beta.5` 이후.

## 지원하지 않는 자격 증명 계열

[지원 매트릭스](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix.md#unsupported)는 17개 계열을 `unsupported`로 나열하며, 각각 이유가 붙어 있습니다. 제공자별로 묶으면 다음과 같습니다.

| 제공자 | 계열 | 대표적인 이유 |
|---|---|---|
| AWS | secret access key, STS 임시 키(`ASIA`), STS bearer token, 컨텍스트별 자격 증명 | secret key에는 기준으로 삼을 안정적인 접두사가 없습니다. 나머지 접두사는 평가된 계약 범위 밖입니다. |
| GitHub | fine-grained PAT(`github_pat_`) | 평가된 계약 범위 밖 |
| GitLab | routable PAT | 20자 본문 문법으로 다루지 못함 |
| Slack | app-level(`xapp-`), user(`xoxp-`), workflow webhook | bot token 문법만 평가됨 |
| Stripe | organization key(`sk_org_`), webhook secret(`whsec_`) | 변형마다 별도의 형식 계약이 필요함 |
| 기타 | Atlassian access token, Google OAuth2, Linear OAuth, Notion `ntn_`, npm legacy UUID, Supabase `sbp_` PAT | 관련 계열은 지원되지만 이 계열에는 검토된 계약이 없음 |

관련 계열이 탐지된다고 해서 변형 계열의 근거로 삼지는 않습니다. 변형마다 자체 형식 계약이 필요합니다.

## 매트릭스가 코드보다 늦습니다

매트릭스는 벤치마크 근거를 고정한 스냅샷입니다. 위 표의 세 행은 이미 코어에 탐지기가 있습니다.

- **`ASIA`(AWS STS 임시 키)와 `github_pat_`(GitHub fine-grained PAT):** `0.1.0-beta.5`에서 매칭됩니다.
- **`xoxp-`(Slack user token):** beta.5 이후 추가되었습니다. [Slack user and rotation token grammar](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md)를 참고하십시오.

이 항목들은 벤치마크 근거를 다시 생성하고 다시 고정할 때까지 매트릭스에서 `unsupported`로 남습니다. 그때까지는 "탐지는 되지만 지원을 아직 주장하지 않음"으로 취급하십시오.

## 열려 있는 벤치마크 탐지 결과

[벤치마크 저장소](https://github.com/redact-secret/redact-secret-benchmarks)가 `benchmarks/known-gaps.json`에 공식 목록을 관리합니다. 기록은 `observed → reviewed → promoted → fixed → verified` 순서로 이동합니다([탐지 결과 승격 수명주기](Finding-Promotion-Lifecycle-KO) 참고).

| 기록 | 상태 | 공백 |
|---|---|---|
| product-404 | promoted | CRLF나 유니코드 접두 콘텐츠 뒤의 SendGrid 키가 일부만 마스킹됨(3바이트 부족) |
| product-405 | observed | 일부 OpenAI 토큰 형태(단독, 따옴표로 감싼 경우, 유니코드/CRLF 뒤)가 탐지되지 않음 |
| product-406 | observed | 같은 문맥에서 한 Slack 토큰 형태가 탐지되지 않음 |
| product-407 | observed | 같은 문맥에서 한 Docker 토큰 형태가 탐지되지 않음 |
| product-408 | observed | 같은 문맥에서 한 Cloudflare 토큰 형태가 탐지되지 않음 |

`observed`는 벤치마크가 관찰했지만 아직 아무도 검토하지 않았다는 뜻입니다. 기대 동작 자체가 틀린 것으로 밝혀질 수도 있습니다. product-292, 293, 294 기록(Windows env 및 SQL 바인드 참조, Azure Key Vault 참조, 중첩된 따옴표 텍스트)은 수정되었습니다.

## 보류된 범위

다음 항목은 각각 재검토 조건을 명시한 결정 기록(ADR)이 있습니다.

- 인코딩된 입력 디코딩(base64, 퍼센트 인코딩, 이스케이프)
- 동형 이의 문자 매칭, 공백 정규화, Tags 블록 디코딩
- Vercel Edge 런타임 지원
- 선언형 탐지기 규칙 집합: 계약은 승인되었고 내부 파서도 들어왔지만, 아직 호출자가 사용할 수는 없습니다

## 품질과 근거 백로그

차단 사유가 아닌 엔지니어링 이슈는 코어 저장소에서 추적합니다.

- [Deferred quality backlog](https://github.com/redact-secret/redact-secret/blob/main/docs/audits/deferred-quality-backlog.md): 적합성, 바인딩, CLI, CI, 공급망 항목. 사용자가 체감할 수 있는 두 가지는 다음과 같습니다.
  - `redact(input, findings)` API는 호출자가 제공한 오프셋을 바인딩마다 다르게 처리합니다.
  - 기본 정책에 없는 새 제공자 유형은 조용히 `warn`으로 대체됩니다.
- [Residual detection-assurance evidence backlog](https://github.com/redact-secret/redact-secret/blob/2816897f96c405c3eb8c87a0c70eba5df273c121/docs/audits/detection-assurance-residual-evidence-backlog.md)
- [SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md#authoritative-server-limits)는 여전히 전체 입력 스캔을 한도 없는 것으로 설명합니다. 이는 beta.5의 기본 한도보다 앞선 내용입니다.

## 공백 보고하기

최소한의 **합성** 재현 예제, 런타임과 버전, 기대하는 탐지 결과 메타데이터(유형과 범위)를 담아 이슈를 여십시오. 이슈, 로그, 스크린샷에 실제 자격 증명, 매칭된 출력, 스캐너 원본 출력을 절대 포함하지 마십시오.
