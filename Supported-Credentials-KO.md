# 지원 자격 증명

🌐 [English](Supported-Credentials) · **한국어**

이 페이지는 지원 여부 주장을 읽는 방법을 설명합니다. 자격 증명 계열(credential family)별 공식 목록은 자동 생성되는 [지원 매트릭스](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix.md)입니다. 아래 수치는 `0.1.0-beta.5` 이후 저장소에 고정된 매트릭스에서 가져왔습니다.

## 서로 다른 두 가지 질문

"X를 지원하나요?"라는 질문에는 두 가지 질문이 섞여 있으며, 프로젝트는 이를 따로 답합니다.

1. **이를 위한 탐지기가 있는가?** 이는 코드상의 사실입니다. [탐지기 목록](https://github.com/redact-secret/redact-secret/blob/main/docs/coverage/detector-inventory.json)에는 탐지기 46개가 있습니다.
2. **그 탐지기가 옳다는 근거는 얼마나 강한가?** 이는 평가상의 사실입니다. 지원 매트릭스가 자격 증명 계열별로 이를 기록합니다. 매트릭스는 [redact-secret-benchmarks](https://github.com/redact-secret/redact-secret-benchmarks)의 근거로부터 생성되며 절대 손으로 작성하지 않습니다.

탐지기가 있더라도 해당 계열은 여전히 `provisional`이나 `pending`일 수 있습니다. 또한 탐지기 하나가 여러 계열을 다룰 수 있고, 한 제공자에 지원되는 계열과 지원되지 않는 계열이 함께 있을 수 있습니다.

## 상태 등급

| 상태 | 개수 | 의미 |
|---|---|---|
| `stable` | 고정된 매트릭스에서 0개 (아래 참고) | 제공자가 문서화한(T1) 계약, 실패 없는 네거티브 트윈 쌍 5개 이상과 무해 대조군 5개 이상, 그리고 해결되지 않은 metamorphic, mutation, 동종 스캐너 간 불일치가 없어야 합니다. 탐지와 정밀도 모두를 신뢰할 수 있습니다. |
| `provisional` | 53 | 탐지기가 있고 유용하지만 `stable` 기준 중 하나 이상을 충족하지 못합니다. 계약이 제공자 문서가 아니라 도구로 교차 확인된 것(T2)이거나 프로젝트 정책(T3)인 경우가 많습니다. 이는 "거의 stable"이 아니라 별개의 상태이며, 제공자가 형식을 끝내 문서화하지 않으면 무기한 지속될 수 있습니다. |
| `pending` | 2 | 검토를 통과한 양성 픽스처가 없습니다(T0). 탐지 결과에도, 탐지되지 않았다는 사실에도 의존하지 마십시오. 현재 Supabase 프로젝트 시크릿 키와 Vercel 액세스 토큰이 해당합니다. |
| `unsupported` | 17 | 의도적으로 탐지하지 않습니다. 계열마다 명시된 이유가 있습니다. |

매트릭스는 제공자 31곳과 계열 72개를 다룹니다. 근거 등급과 기준은 [근거 등급과 계열 자격 판정](Evidence-Tiers-and-Family-Qualification-KO)에서 설명합니다.

### `stable`이 드문 이유

`stable`은 의도적으로 달성하기 어렵게 만들었습니다. beta.5 이후 고정된 매트릭스에서는 모든 계열이 최소 한 가지 기준을 충족하지 못합니다. 가장 흔한 미충족 항목은 다음과 같습니다.

- 트윈 쌍이나 무해 대조군이 너무 적음(5개 미만)
- 제공자가 문서화한 계약이 없음
- 아직 아무도 검토하지 않은 미해결 mutation 탐지 결과

근거가 증명하기 전까지 계열은 stable이 되지 않으므로, stable 계열이 0개라고 해서 탐지가 고장 났다는 뜻은 아닙니다. 매트릭스의 각 행에는 해당 계열이 어떤 기준을 충족하지 못했는지 정확히 나와 있습니다.

**최초의 stable 계열.** 2026-09-21에 벤치마크 저장소가 부족한 픽스처를 추가하고, 밀려 있던 동종 스캐너 간 불일치 31건을 분류했습니다. 그 결과 벤치마크 저장소 자체의 분류에서는 이제 세 계열이 `stable`입니다. **AWS 액세스 키 ID**, **JWT**, **PEM 개인 키**입니다. (PyPI도 목표였지만 기준을 충족하지 못했습니다.) 코어 저장소의 고정 매트릭스는 벤치마크 저장소에서 갱신되면 이를 반영할 것입니다. [Produce the first stable families](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-21-produce-first-four-stable-families.md)를 참고하십시오.

## 탐지기가 다루는 범위

근거의 종류별로 묶었습니다. 이는 근거의 강도가 아니라 탐지기의 범위입니다.

- **구조적 형식:** PEM 개인 키 블록, JWT, `Bearer`/`Basic`/`Token` 인증 자격 증명, 자격 증명을 포함한 데이터베이스 및 큐 URL(PostgreSQL, MySQL, MariaDB, MongoDB, Redis, AMQP), `otpauth://` URI.
- **제공자 토큰:**
  - AI: OpenAI, Anthropic, Hugging Face
  - 클라우드: AWS 액세스 키 ID, Cloudflare, DigitalOcean, Google Cloud/Gemini, Firebase 서버 키, Microsoft Entra 클라이언트 시크릿
  - 코드 호스팅과 CI: GitHub, GitLab, Azure DevOps, npm, PyPI, Docker Hub, Terraform Cloud, Pulumi
  - 커뮤니케이션: Slack, Twilio, Telegram, Discord, SendGrid
  - SaaS: Stripe, Shopify, Linear, Notion, Atlassian, Supabase, Vercel
  - 관측성: Datadog, Grafana, New Relic, Sentry
  - 시크릿 관리: HashiCorp Vault
- **문맥 기반 할당:** 코드, 설정, env 파일, 로그에서 `api_key=…`, `password: …`, AWS 시크릿 액세스 키 설정처럼 자격 증명 같은 이름에 할당된 값.

모든 탐지기는 탐지 결과를 원본 입력의 범위와 신뢰도 수준에 연결합니다. 탐지 결과별 기본 액션은 [정책과 액션](Policy-and-Actions-KO)에서 설명합니다.

## 탐지기 프로파일

| 프로파일 | 사용 가능한 곳 | 실행하는 탐지기 |
|---|---|---|
| `full` (기본값) | 모든 바인딩과 CLI | 모든 내장 탐지기 |
| `common` (선택) | JavaScript(`@redact-secret/core/common`)와 Rust | 구조적 탐지기와 문맥 기반 탐지기만 |

`common`은 오탐(false positive)을 추가로 만들지 않습니다. 재현율을 포기하는 대신 크기와 속도를 얻습니다. 브라우저에서 약 16% 더 작고 3–6배 빠릅니다. 헤더나 이름 있는 할당 없이 단독으로 있는 제공자 토큰은 `common`에서 탐지되지 않습니다. [정책과 프로파일 선택](Choosing-a-Policy-and-Profile-KO)을 참고하십시오.

## 매트릭스와 코드가 다를 때

매트릭스는 벤치마크 근거의 고정 스냅샷이므로 코드보다 뒤처질 수 있습니다. 매트릭스의 `unsupported` 사유는 벤치마크가 평가한 탐지기 계약을 설명합니다. 이 글을 쓰는 시점에 고정 매트릭스는 여전히 다음 계열을 `unsupported`로 표시합니다.

- **AWS STS 임시 액세스 키(`ASIA`)와 GitHub fine-grained PAT(`github_pat_`):** 코어 탐지기는 `0.1.0-beta.5`에서 이미 이들을 매칭했습니다.
- **Slack 사용자 토큰(`xoxp-`):** beta.5 이후 Slack 탐지기가 확장되었습니다.

근거가 다시 고정될 때까지 이들은 "탐지기는 있지만 지원을 주장하지 않음"으로 취급하십시오. 매트릭스와 코드 모두 각자의 기준에서는 틀리지 않았습니다. 이 불일치는 [알려진 공백](Known-Gaps-KO#매트릭스가-코드보다-늦습니다)에서 추적합니다.

## 출처

- [지원 매트릭스](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix.md)와 그 [드리프트 게이트](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix-drift.md)
- [README: 탐지 범위, 선택형 탐지기 프로파일](https://github.com/redact-secret/redact-secret/blob/main/README.md#detection-coverage)
- [탐지 레퍼런스](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/detection.md)
- [근거 요구 사항](https://github.com/redact-secret/redact-secret/blob/main/docs/coverage/evidence-requirements.md)
- 벤치마크: [지원 상태 기준](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/support-status.md)
