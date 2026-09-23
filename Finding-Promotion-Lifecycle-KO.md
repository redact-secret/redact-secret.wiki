# 탐지 결과 승격 수명주기

🌐 [English](Finding-Promotion-Lifecycle) · **한국어**

[벤치마크](Benchmarks-KO)에서 결함을 찾으면, 그 결함은 벤치마크 코퍼스를 끌고 가지 않고, 어느 저장소도 입증한 것 이상을 주장하지 않는 방식으로 한 저장소에서 다른 저장소로 넘어가야 합니다. 이 수명주기가 그 이동을 관리합니다.

## 소유 범위

| `redact-secret-benchmarks` 소유 | `redact-secret` 소유 |
|---|---|
| 평가 기준: 발견용 픽스처(fixture), 생성된 변형, holdout, 차등 실행 | 탐지기 구현 |
| 원본 근거와 점수 보고서 | 최소한의 정식 회귀 픽스처 |
| 알려진 공백 기록(`benchmarks/known-gaps.json`) | 모든 표면에 걸친 [적합성](Conformance-Contract-KO) |
| 수정된 후보 재실행 | 릴리스를 막는 동작 계약 |

벤치마크 코퍼스는 제품 저장소로 **절대** 복사하지 않습니다. 가장 작은 재현 사례만 넘어갑니다.

## 상태

```mermaid
stateDiagram-v2
    direction LR
    state "policy-decision" as policy_decision
    [*] --> observed
    observed --> reviewed
    reviewed --> promoted
    reviewed --> rejected: 사유와 근거
    reviewed --> policy_decision: 사유와 근거
    promoted --> fixed
    fixed --> verified: 두 게이트 모두 통과
    verified --> [*]
    rejected --> [*]
    policy_decision --> [*]
```

| 상태 | 기록하는 내용 | 주장하지 *않는* 것 |
|---|---|---|
| **observed** | 벤치마크 픽스처 ID와 코퍼스 해시, 평가한 정확한 패키지 또는 후보, 기대값과 실제값의 안전한 메타데이터, 오탐 또는 미탐 여부, 재현 가능한 실행 링크 | 기대값이 옳다는 것 |
| **reviewed** | 기대 결과를 어떤 스캐너 출력과도 독립적으로 작성하고 검토했다는 근거 | 제품을 바꿔야 한다는 것 |
| **promoted** | 범위를 좁힌 제품 이슈 링크, 그리고 대조군을 포함한 가장 작은 결정적 합성 재현 사례 | 수정이 존재한다는 것 |
| **fixed** | 수정한 제품 커밋 또는 버전 | 무언가가 통과했다는 것 |
| **verified** | 정식 제품 회귀 픽스처 ID, 지원하는 모든 표면에서의 제품 적합성 근거, 그리고 바로 그 수정된 후보에 대한 벤치마크 재실행 | — |

가장 중요한 검토 규칙은 두 가지입니다.

- **다른 스캐너 다수의 판단은 검토 입력일 뿐, 정답이 아닙니다.** Gitleaks와 TruffleHog가 모두 플래그하고 Redact Secret은 플래그하지 않았다면, 그것은 살펴볼 이유이지 판정이 아닙니다.
- **스캐너를 통과시키려고 기대값을 바꾸지 마십시오.**

처리 결과는 절대 지우지 않습니다. 나중에 중요한 변화가 생기면 새 관찰로 기록합니다.

## 두 개의 게이트

```mermaid
sequenceDiagram
    autonumber
    participant B as redact-secret-benchmarks
    participant P as redact-secret
    B->>B: 공백 관찰 (픽스처 ID, 코퍼스 해시, 안전한 메타데이터)
    B->>B: 어떤 스캐너와도 독립적으로 기대값 검토
    B->>P: 승격: 범위를 좁힌 이슈와 최소 합성 재현 사례
    P->>P: 회귀 픽스처 추가 및 탐지기 수정
    P->>P: 게이트 1 - 모든 표면에서 적합성 통과
    P-->>B: 수정 커밋
    B->>B: 게이트 2 - 수정된 바로 그 후보 재실행
    B-->>P: 재실행 근거 링크
    P->>P: benchmark-regressions.json에 두 게이트 기록
    B->>B: 알려진 공백 기록을 verified로 표시
```

기록은 **두 게이트가 모두** 연결되었을 때만 `verified`가 됩니다.

1. **제품 게이트:** 정식 회귀 픽스처가 필요한 모든 전체 입력 표면에서, 그리고 해당하는 경우 증분 표면에서도 통과합니다. 제품 저장소는 이를 [`conformance/benchmark-regressions.json`](https://github.com/redact-secret/redact-secret/blob/main/conformance/benchmark-regressions.json)에 기록합니다.
2. **벤치마크 게이트:** 벤치마크 저장소가 **수정된 바로 그 제품 리비전**을 변경 불가능한 패키지 tarball로 다시 빌드하고 그에 대해 재실행합니다.

   ```sh
   npm run benchmark:candidate -- --benchmark-ref <40-char benchmark commit> [--filter <detector-id>]
   ```

   필터링된 실행은 개발용일 뿐이며 전체 스위트 실행을 대신할 수 없습니다. 근거에는 후보 해시, lockfile과 코퍼스 해시, 실행 명령, 스캐너 버전, 실행 ID가 명시되어야 합니다. 작업 트리가 깨끗하지 않으면 명시적으로 검토하지 않는 한 비교는 무효입니다.

벤치마크의 발견 실패는 제품의 릴리스 게이트가 **아닙니다**. 이 워크플로는 버전 지정, 게시, 이슈 종료를 승인하지 않습니다.

## 제품 저장소에서

승격된 탐지 결과는 다음이 됩니다.

- `synchronous-corpus.json`의 최소 `tier: "regression"` 픽스처. 정확한 UTF-8 범위와 가장 작은 양성·음성 대조군을 포함합니다.
- 청크 분할이나 마무리 처리가 결과에 영향을 줄 수 있으면 증분 픽스처도 추가합니다.
- 벤치마크 커밋, 수정 커밋, 두 게이트 상태를 고정하는 `benchmark-regressions.json` 기록

벤치마크 전용 필드는 정식 탐지 결과 객체에 절대 들어가지 않습니다.

## 현재 기록

최신 목록은 [알려진 공백](Known-Gaps-KO#열려-있는-벤치마크-탐지-결과)을 참고하십시오. 작성 시점 기준 현황은 다음과 같습니다.

- 세 건은 fixed입니다: Windows env와 SQL 바인드 참조, Azure Key Vault 참조, 중첩된 인용 텍스트
- 한 건은 promoted입니다: SendGrid 부분 마스킹
- 네 건은 observed입니다: OpenAI, Slack, Docker, Cloudflare 토큰 형태

벤치마크 저장소의 `promote-finding` 스킬이 기록을 검토와 승격 단계로 진행시킵니다. 이 스킬은 제품 이슈로 넘기는 시점에서 멈춥니다.

## 출처

- [Govern benchmark promotion](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-18-govern-benchmark-promotion.md) (벤치마크 결정 기록)
- [Govern benchmark regression promotion](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-18-govern-benchmark-regression-promotion.md) (제품 결정 기록)
- [후보 평가](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/candidate-evaluation.md)
- [conformance/README.md: 벤치마크에서 비롯된 회귀](https://github.com/redact-secret/redact-secret/blob/main/conformance/README.md#benchmark-originated-regressions)
