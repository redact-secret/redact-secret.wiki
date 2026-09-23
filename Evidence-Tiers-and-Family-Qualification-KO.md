# 근거 등급과 계열 자격 판정

🌐 [English](Evidence-Tiers-and-Family-Qualification) · **한국어**

탐지기가 존재한다고 해서 프로젝트가 그 탐지기를 보증하는 것은 아닙니다. 이 페이지는 각 주장 뒤에 얼마나 많은 근거가 있는지, 그리고 자격 증명 계열(credential family)이 [지원 매트릭스](Supported-Credentials-KO)에서 어떻게 `stable` 상태를 얻는지 설명합니다.

## 근거 등급

벤치마크와 계열 계약 모두에서, 모든 기대 결과에는 등급이 붙습니다.

| 등급 | 이름 | 요구 사항 | 예시 |
|---|---|---|---|
| **T1** | 제공자 문서화 | `providerSource`: 관찰 날짜와 형식 버전이 포함된 제공자 자체 문서 | GitHub의 `ghp_` 접두사 체계, AWS IAM 식별자 접두사 |
| **T2** | 도구 뒷받침 | 쓸 만한 제공자 문서는 없지만, 독립적인 도구 등록이 하나 이상 있거나 구조적 논거가 있음 | OpenAI 키 형태, 구성상 잘못된 음성 사례 |
| **T3** | 프로젝트 정책 | 이 프로젝트 자체의 마스킹 또는 가리기 결정 | 무엇을 마스킹 허용 범위(envelope)로 볼지, 플레이스홀더 문장에 반응하지 않기 |
| **T0** | 대기 | 아직 검토된 것이 없음 | 채점하지 않음 |

등급을 정직하게 유지하기 위한 몇 가지 규칙이 있습니다.

- **도구 출처로는 T1이 되지 않습니다.** Gitleaks와 TruffleHog가 한 패턴에 동의하더라도 그것은 뒷받침일 뿐이며 T2에 머뭅니다. 계약을 T1로 만드는 것은 제공자의 문서뿐입니다.
- **T1은 유효성이 아니라 문서화된 형태를 뜻합니다.** 체크섬, 발급 여부, 키가 살아 있는지에 대해서는 아무것도 말하지 않습니다.
- **계약에는 날짜가 붙습니다.** 제공자 형식은 바뀌며, `observedAt` 날짜가 없는 계약은 조용히 낡아 갑니다.
- **등급은 절대 합산하지 않습니다.** T1 계약을 놓친 것과 T3 정책과 의견이 다른 것은 서로 다른 문제이므로 결과는 등급별로 보고합니다.
- **알 수 없는 것은 T0으로 실패 시 차단(fail closed)됩니다.** 분류되지 않은 픽스처는 대기 상태이며, 지원된다고 가정하지 않습니다.

## 단위로서의 계열

지원은 탐지기 단위가 아니라 **자격 증명 계열** 단위로 주장합니다. 탐지기 하나가 여러 계열을 다룰 수 있습니다. `digitalocean-token`은 OAuth, personal, refresh 토큰을 다룹니다. 한 제공자에게 지원 계열과 미지원 계열이 함께 있을 수도 있습니다. Slack bot token은 provisional이고, Slack app-level token은 unsupported입니다. 계열은 벤치마크 분류 체계에서 정의합니다.

## 네 가지 상태

순수 함수(`classifyFamilySupport`)가 각 계열의 근거를 상태로 바꿉니다. 같은 근거는 항상 같은 상태를 내며, 미달한 기준마다 이유를 함께 냅니다.

| 상태 | 규칙 |
|---|---|
| `stable` | 아래 기준을 **모두** 충족 |
| `provisional` | 탐지기는 있지만 기준을 하나 이상 미달 |
| `pending` | 양성 계약이 T0이거나, 탐지기가 없고 기록된 이유도 없음 |
| `unsupported` | 탐지기가 없고 **또한** 이유가 기록됨. 이유 없이는 절대 부여하지 않음. |

### stable 기준

| 기준 | 하한 | 이유 |
|---|---|---|
| 양성 계약 | 제공자 출처가 있는 T1 | 인증의 기준이 될 정답은 제공자 문서뿐입니다 |
| 네거티브 트윈 쌍 | ≥ 5 | 탐지기가 자격 증명과 거의 같은 비시크릿 값을 구분함을 보이는 최소 표본 |
| 트윈 실패 | 0 | 트윈 실패는 이 프로젝트가 존재하는 이유인 바로 그 구분에서 기록된 실패입니다 |
| 무해 대조군 | ≥ 5 | 인접한 비시크릿 형태에 반응하지 않음을 보이는 최소 표본 |
| 무해 오경보 | 0 | — |
| 메타모픽 치명적 실패 | 0 | 영향이 없어야 할 문맥 변경(따옴표, 컨테이너, 줄 끝) 뒤에 탐지를 잃는 것은 취약함을 보여 줍니다 |
| 미해결 치명적 변이 탐지 결과 | 0 | 아무도 검토하지 않은 픽스처와 탐지기 간 불일치. 표본 크기로 검토를 대신할 수 없습니다. |
| 미해결 차등 불일치 | 0 | 제공자 계약을 두고 동료 스캐너와 해결되지 않은 불일치가 있다면 계약 자체가 틀렸을 수 있습니다 |

등급만으로는 `stable`이 되지 않습니다. 트윈 쌍이 0개인 T1 계열은 `provisional`입니다. 기준값은 검토 가능한 데이터(`status-criteria.json`)에 있으며, 각 기준에 근거가 붙어 있습니다. 상태를 바꾸는 유일한 방법은 그곳의 숫자를 바꾸는 것입니다.

beta.5 이후 고정된 매트릭스에는 stable 계열이 없습니다. 벤치마크 저장소 자체의 분류는 2026-09-21에 처음으로 세 계열에 도달했습니다: AWS access key ID, JWT, PEM private key. [지원 자격 증명](Supported-Credentials-KO#stable이-드문-이유)을 참고하십시오.

## 근거를 만드는 평가 방법

벤치마크의 Evaluation Engine은 기준 뒤의 근거를 만드는 여섯 가지 방법을 실행합니다.

| 엔진 방법 | 하는 일 | 연결되는 stable 기준 |
|---|---|---|
| `twin` | 각 양성을 구조적 속성(접두사, 길이, 문자 집합, 경계, 공개 대 비밀 접두사) 하나만 다른 비시크릿 값과 짝지음 | 트윈 쌍과 트윈 실패 |
| `benign` | 공개 식별자, 플레이스홀더, 예시, 산문, 잘못된 형태를 실행 | 무해 대조군과 오경보 |
| `metamorphic` | 같은 값을 탐지 결과가 바뀌면 안 되는 다른 컨테이너, 따옴표 스타일, 줄 끝으로 옮김 | 메타모픽 치명적 실패 |
| `mutation` | 검토된 픽스처 근처에 문자 집합 교체, 길이 변경 같은 결정적 연산자를 적용 | 미해결 치명적 변이 |
| `differential` | 같은 입력을 등록된 모든 스캐너로 실행하고 불일치를 드러냄 | 미해결 차등 불일치 |
| `holdout` | 일반 개발 명령으로는 읽을 수 없는 격리된 사례를 실행 | 독립 검사. 저장소에 체크인된 사례는 공개 대조군일 뿐입니다 |

[열 가지 방법 정의](https://github.com/redact-secret/redact-secret-benchmarks/tree/main/docs/evaluation-methods)는 정규 양성, 경계 사례, 회귀 고정을 포함해 이 방법들의 원칙을 설명합니다.

## 문법 고정: 제품 쪽

코어 저장소에서 계열의 탐지기 문법은 **문법 고정 결정 기록**(ADR)으로 확정됩니다. 이 기록은 정확한 접두사, 문자 집합, 길이를 기록하고, 제공자나 도구 출처를 인용하며, 오탐과 미탐의 트레이드오프를 밝히고, [적합성 코퍼스](Conformance-Contract-KO)에 양성, 트윈, 경계 픽스처를 추가합니다.

문법 고정이 계열을 stable로 만들지는 않습니다. 탐지기의 동작을 의도적이고 검토된 계약으로 만들고, 벤치마크 근거가 그 계약을 측정하게 할 뿐입니다. 행 단위 요구 사항은 [evidence-requirements.md](https://github.com/redact-secret/redact-secret/blob/main/docs/coverage/evidence-requirements.md)에 있습니다.

## 근거에서 문서까지

```mermaid
flowchart LR
    subgraph bench["redact-secret-benchmarks"]
        EV["엔진 근거<br/>twin, benign, metamorphic,<br/>mutation, differential"] --> CL["classifyFamilySupport<br/>+ status-criteria.json"] --> SM["생성된<br/>지원 매트릭스"]
    end

    subgraph core["redact-secret"]
        PIN["benchmarks/support-matrix.json<br/>벤치마크 커밋에 고정"] --> DOCS["README +<br/>docs/support-matrix.md"]
        PIN --> DRIFT{"릴리스 드리프트 게이트<br/>stable 상실?"}
        DRIFT -- "예, 승인되지 않음" --> BLK(["검증 실패"])
        DRIFT -- 아니요 --> NOTES(["릴리스 노트"])
    end

    SM -- 고정 --> PIN
```

지원 매트릭스는 네 단계를 거칩니다.

1. 벤치마크 저장소에서 이 근거로부터 생성됩니다.
2. 특정 벤치마크 커밋 기준으로 코어 저장소에 `benchmarks/support-matrix.json`으로 **고정**됩니다.
3. README와 `docs/support-matrix.md`로 **렌더링**됩니다. 둘 중 하나라도 고정 파일과 어긋나면 CI가 실패합니다.
4. 릴리스 시 드리프트 게이트가 **확인**합니다. 지난 릴리스 이후 `stable`을 잃은 계열이 있으면, 근거와 함께 명시적으로 승인하지 않는 한 검증이 차단됩니다.

매트릭스는 고정되어 있으므로 코드보다 늦을 수 있습니다. [알려진 공백](Known-Gaps-KO#매트릭스가-코드보다-늦습니다)을 참고하십시오.

## 출처

- 벤치마크: [support-status.md](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/support-status.md), [measurement-v4.md §2.6](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/measurement-v4.md), [taxonomy.md](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/taxonomy.md), [evaluation-engine.md](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/evaluation-engine.md)
- 코어: [지원 매트릭스](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix.md), [드리프트 게이트](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix-drift.md), [근거 요구 사항](https://github.com/redact-secret/redact-secret/blob/main/docs/coverage/evidence-requirements.md)
- 결정 기록: [Project the support matrix into docs](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-21-gate-releases-on-support-matrix-drift.md), [Gate releases on support-matrix drift](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-21-gate-releases-on-support-matrix-drift.md)
