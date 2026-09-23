# 탐지기 기여하기

🌐 [English](Contributing-a-Detector) · **한국어**

자격 증명 계열(credential family)을 추가하는 것은 가장 흔한 기여이자 정밀도(precision)를 잃기 가장 쉬운 길입니다. 탐지기(detector)가 스스로를 검증할 근거를 함께 갖추지 않으면, 재현율(recall)이 오르는 것보다 오탐(false positive)이 더 빠르게 늘어납니다. 이 페이지는 새 탐지기 계열에 필요한 것을 차례로 설명합니다. 공식 체크리스트는 [CONTRIBUTION.md](https://github.com/redact-secret/redact-secret/blob/main/CONTRIBUTION.md#new-detector-family-checklist)에 있습니다.

오탐이나 미탐 수정, 바인딩, 패키징 같은 다른 종류의 변경도 같은 가이드에서 다룹니다. 요약하면, 동작을 바꾸는 변경에는 합성 [적합성](Conformance-Contract-KO) 회귀 테스트와 오탐·미탐 트레이드오프에 대한 명시적 설명이 필요합니다.

## 시작하기 전에

- **실제 공백입니까?** [지원 매트릭스](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix.md)와 [알려진 공백](Known-Gaps-KO)을 확인하십시오. 해당 계열이 이유와 함께 `unsupported`로 되어 있을 수도 있고, 탐지기는 이미 있는데 매트릭스가 뒤처져 있을 수도 있습니다.
- **문서화된 형식이 있습니까?** 접두사, 문자 집합, 길이에 관한 공급자 자체 문서를 찾으십시오. 그런 문서가 없으면 계약은 T2(도구로 확인됨)까지만 가능하며, 해당 계열은 `stable`이 될 수 없습니다([근거 등급](Evidence-Tiers-and-Family-Qualification-KO) 참고).
- **합성 값만 사용하십시오.** 실제 토큰은 만료된 것이라도 커밋하거나, 붙여 넣거나, 변형하지 마십시오. 유효한 자격 증명을 가지고 있다면 먼저 비공개로 보고하십시오([SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md#reporting-a-vulnerability) 참고).

## 작업은 두 저장소에 걸쳐 있습니다

탐지기와 그 근거는 **함께 반영됩니다**. 지원 매트릭스는 벤치마크 저장소의 계약에서 계열 목록을 가져옵니다. 계약 없이 병합된 탐지기는 `provisional`이 되는 것이 아니라, 매트릭스에 아예 존재하지 않습니다.

```mermaid
flowchart LR
    subgraph bench["redact-secret-benchmarks PR"]
        direction TB
        TAX["분류 체계 항목<br/>계열 ID"] --> CON["assessment.ts의 계약<br/>공급자 또는 도구 출처"]
        CON --> FIX["픽스처: 양성, 트윈,<br/>무해, 변형 관계, 뮤테이션"]
        FIX --> CHK{{"arrival:check"}}
    end

    subgraph core["redact-secret PR"]
        direction TB
        ADR["문법 고정<br/>결정 기록"] --> DET["crates/secret-scan-core의<br/>탐지기"]
        DET --> CONF["적합성 픽스처<br/>정규, 트윈, 경계"]
        CONF --> POL["기본 정책 항목"]
    end

    bench <-. "같은 시기에 반영" .-> core
```

## 벤치마크 저장소에서

`arrival:check` 스크립트(`scripts/check-evidence-arrival.mjs`)는 **병합 게이트**입니다. 7개 항목을 모두 충족해야 합니다.

| # | 근거 | 입증하는 것 |
|---|---|---|
| 1 | **공급자 또는 도구 출처.** URL, `observedAt`, `formatVersion`을 갖춘 `providerSource`, 또는 최소 하나의 `corroboration` 항목. 공급자 문서가 없으면 계약은 T2이며 그 사실을 명시해야 합니다. | 형태가 추측이 아니라 실제임 |
| 2 | 현실적인 맥락 속 **정규 양성** | 가장 단순한 유효 형태를 탐지함 |
| 3 | **네거티브 트윈(negative twin)**: 탐지되면 안 되는, 거의 동일한 비시크릿 값. 공급자가 변경 가능한 부분을 전혀 문서화하지 않았다면 해당 계열을 이유와 날짜와 함께 `unprobeable`로 기록합니다. | 자격 증명과 유사 무해값을 구별할 수 있음 |
| 4 | **무해 대조군(benign control)**: 공개 ID, 플레이스홀더, 참조, 또는 일반 문장 | 인접한 형태에는 반응하지 않음 |
| 5 | **변형 관계(metamorphic) 사례**: CRLF, 유니코드, 공백, 인코딩, 또는 청크 경계 변형 | 맥락이 바뀌어도 깨지지 않음 |
| 6 | **뮤테이션 사례**: 접두사, 길이, 문자 집합, 또는 구분자를 변형할 수 있음 | 문법이 실제로 강제됨 |
| 7 | **차등 관찰**: 픽스처를 해당 계열에 할당해 동종 스캐너와 비교 실행함 | 불일치가 리뷰 대상으로 드러남 |

새 공급자나 계열에는 먼저 **분류 체계 항목**도 필요합니다. 계약은 코어의 탐지기 ID가 아니라 벤치마크 분류 체계의 계열 ID를 키로 사용하기 때문입니다.

## 코어 저장소에서

1. **문법 고정 결정 기록을 작성합니다.** [Pulumi](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md)(접두사 T1, 본문 T2)나 [Docker](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md)처럼 기존 기록을 템플릿으로 사용하십시오. 다음을 기록합니다.
   - 정확한 접두사, 문자 집합, 길이와 그 출처 및 관찰 날짜
   - 잘못된 대소문자나 레거시 형식처럼 의도적으로 범위에서 제외한 것
   - 오탐과 미탐 사이의 트레이드오프
2. **탐지기를 구현합니다.** 위치는 `crates/secret-scan-core/src/detectors/`이며, 공용 선형 시간 `pattern.rs` 기본 요소를 사용합니다. 정규 표현식과 의존성은 사용하지 않습니다.
   - `Specificity::Provider`와 정직한 신뢰도를 출력합니다.
   - 후보(candidate)에 일치한 텍스트를 절대 넣지 않습니다.
   - 내장 레지스트리의 올바른 팩에 등록합니다(발급자 고유 형식은 `provider`).
3. **적합성 픽스처를 추가합니다.** 대상 파일은 `conformance/fixtures/synchronous-corpus.json`입니다.
   - 정규 양성
   - 네거티브 트윈
   - 경계 및 잘못된 형식 사례(1바이트 짧거나 김, 잘못된 문자 집합, 인접 텍스트에 붙음)
   - `generic-token` 및 `bearer-token`과의 겹침 사례

   정확한 UTF-8 범위를 사용하십시오. 청크 분할이 영향을 줄 수 있다면 증분 픽스처도 추가하십시오. 생성기를 사용했다면 출처 정보와 함께 커밋하십시오.
4. **기본 액션을 정합니다.** 형식만으로 마스킹하기에 충분히 강하다면 `policy.rs`의 `ALWAYS_REDACT_TYPES`에 해당 유형을 추가하십시오. Twilio, Datadog, New Relic 라이선스 키처럼 신뢰도에 따라 결정되도록 남겨 두려면 문서화된 이유가 있어야 합니다. 두 경로 모두에 없는 유형은 조용히 `warn`이 기본값이 되며, 이는 [알려진 백로그 항목](Known-Gaps-KO#품질과-근거-백로그)입니다.
5. **문서를 갱신합니다.** "Changed detection" 아래의 변경 로그 항목, 탐지 레퍼런스, 영향을 받는 가이드를 갱신하십시오.
6. **변경한 모든 패키지의 검사를 실행합니다.** [개발자 온보딩](https://github.com/redact-secret/redact-secret/blob/main/docs/onboarding.md)과 [워크스페이스 검증](https://github.com/redact-secret/redact-secret/blob/main/docs/rust-workspace.md#verification) 명령을 참고하십시오. 적합성 검사는 모든 표면에서 통과해야 합니다.

## "완료"의 의미

- **병합됨:** 탐지기, 픽스처, 결정 기록, 벤치마크 근거가 모두 반영된 상태입니다.
- **`provisional`:** 근거가 갖춰지고 매트릭스가 다시 고정되면 도달합니다. 대부분의 새 계열에서 현실적으로 기대할 수 있는 결과입니다.
- **`stable`:** 근거가 모든 [stable 하한선](Evidence-Tiers-and-Family-Qualification-KO#stable-기준)을 통과할 때만 도달합니다. 즉 T1 계약, 트윈 5개 이상, 무해 대조군 5개 이상, 미해결 실패 0건이 필요합니다. 체크리스트는 `stable`의 필요조건일 뿐 결코 충분조건이 아닙니다.

## 오탐 또는 미탐 수정하기

1. 처음부터 만든 **합성** 값으로 재현하십시오. 보고된 값을 변형해서는 절대 안 됩니다.
2. 수정 전에는 실패하는 `regression` 등급 픽스처를 추가하십시오([적합성 계약](Conformance-Contract-KO#결함이-픽스처가-되는-과정) 참고).
3. 제외 규칙은 접두사가 아니라 **참조 문법 전체**와 일치시키십시오. 해당 형태를 짝지은 픽스처와 함께 [형태 목록](https://github.com/redact-secret/redact-secret/blob/main/docs/audits/evidence/475/shape-inventory.json)에 추가하십시오.
4. 트레이드오프를 명시하십시오. 수정으로 인해 기존 테스트가 기대하던 탐지 결과가 사라진다면, 해당 사례를 삭제하지 말고 새 레이블과 이유를 붙여 유지하십시오.
5. 벤치마크에서 발견된 문제라면 [탐지 결과 승격 수명주기](Finding-Promotion-Lifecycle-KO)를 따르고 두 게이트를 모두 기록하십시오.

## 풀 리퀘스트

- 관찰 가능한 변경 사항, 검증 방법, 호환성 영향을 설명하십시오.
- 브랜치에서 작업하고 PR을 통해 `main`에 병합하십시오. `rc/<version>` 브랜치는 릴리스 안정화 전용입니다.
- 기여물은 MIT 라이선스를 따릅니다.

## 출처

- [CONTRIBUTION.md](https://github.com/redact-secret/redact-secret/blob/main/CONTRIBUTION.md), [CONVENTIONS.md](https://github.com/redact-secret/redact-secret/blob/main/CONVENTIONS.md), [합성 회귀 규약](https://github.com/redact-secret/redact-secret/blob/main/conventions/synthetic-secret-regressions.md)
- [근거 요구 사항](https://github.com/redact-secret/redact-secret/blob/main/docs/coverage/evidence-requirements.md), [탐지기 목록](https://github.com/redact-secret/redact-secret/blob/main/docs/coverage/detector-inventory.json)
- 벤치마크: [지원 상태 기준](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/support-status.md), [분류 체계](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/taxonomy.md)
