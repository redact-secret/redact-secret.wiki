# 평가 철학

🌐 [English](Evaluation-Philosophy) · **한국어**

대부분의 시크릿 스캐너는 정확도 수치 하나를 내세웁니다. Redact Secret은 의도적으로 그렇게 하지 않습니다. 이 페이지는 그 이유와, 대신 무엇을 측정하는지 설명합니다.

## 정밀도, 재현율, F1, 종합 점수를 내지 않습니다

이 프로젝트는 정밀도(precision), 재현율(recall), F1, 종합 정확도 수치를 공개하지 않습니다. 벤치마크 대시보드는 이런 수치가 들어간 보고서를 **거부합니다**. 이유는 세 가지입니다.

**1. 계산할 대표 표본이 없습니다.** 정밀도와 재현율은 모집단에 대한 성능을 설명합니다. 실제 텍스트 속 실제 자격 증명으로 이루어진 중립적이고 대표성 있는 코퍼스는 존재하지 않으며, 이를 만들려면 살아 있는 시크릿을 수집해야 합니다. 여기의 모든 코퍼스는 합성이며, 특정 경계를 검사하도록 작성되었습니다. 그 위에서 계산한 백분율은 여러분의 트래픽이 아니라 해당 코퍼스를 설명할 뿐입니다.

**2. 양성만 있는 표본에서는 정밀도가 무의미합니다.** 자격 증명으로 가득하고 아슬아슬하게 빗나가는 음성 사례가 거의 없는 코퍼스는 탐지기(detector)가 얼마나 넓게 잡든 보기 좋은 정밀도를 냅니다. 이 프로젝트는 이를 **트윈 판별**(twin discrimination)로 대체했습니다. 모든 양성 사례를 최소한으로만 다른 비시크릿 값과 짝지어, 스캐너가 둘을 구분하는지 묻습니다.

**3. 정확한 범위 매칭은 마스킹을 잘못 채점합니다.** 이전 측정 방식에서는 라벨된 구간보다 1바이트 넓은 탐지 결과(finding)가 오탐(false positive)이자 미탐(false negative)으로 동시에 집계되었습니다. 아무것도 보고하지 않은 것과 같은 벌점입니다. 마스킹 도구라면 더 넓은 탐지 결과도 시크릿을 제거한 것입니다. 중요한 것은 시크릿 바이트가 하나라도 새어 나갔는지, 그리고 시크릿이 아닌 바이트를 얼마나 훼손했는지입니다.

커밋된 코어 평가(v4)도 같은 원칙을 실제로 보여 줍니다. 기대한 탐지 결과 26개 중 21개가 정확히 매칭되었다고 보고합니다. 이어서 이 비율이 "운영 트래픽에 대한 정밀도, 재현율, 정확도 추정치가 아니다"라고 분명히 밝힙니다. 점수를 올리려고 라벨을 바꾼 적은 한 번도 없습니다.

## 대신 측정하는 것

각 질문은 따로 유지되며, 합치지 않고 **종류 × 근거 등급**별로 보고합니다.

| 질문 | 지표 |
|---|---|
| 시크릿 바이트가 하나라도 새어 나갔는가? | **유출 구간 비율:** 유출된 바이트가 있는 구간 ÷ 시크릿 구간 |
| 비시크릿에는 조용한가? | **오경보 비율:** 표시된 대조군 파일 ÷ 대조군 파일 |
| 무고한 텍스트를 얼마나 훼손했는가? | **부수 피해 비율:** 허용 범위(envelope) 밖에서 마스킹된 바이트 ÷ 시크릿 바이트 |
| 시크릿과 그 쌍둥이를 구분할 수 있는가? | **트윈 판별:** 양성은 덮이고 트윈은 깨끗한 쌍 ÷ 전체 쌍 |

각 비율은 표본 크기와 보수적인 Wilson 하한과 함께 공개되므로, 5건에서의 100%가 500건에서의 100%처럼 읽히지 않습니다. 자세한 내용: [벤치마크](Benchmarks-KO).

## 신뢰 대신 근거 등급

모든 기대 결과에는 얼마나 근거가 탄탄한지를 나타내는 **근거 등급**(evidence tier)이 붙습니다.

- **T1:** 제공자가 문서화함
- **T2:** 다른 도구나 구조적 논거로 뒷받침됨
- **T3:** 이 프로젝트 자체의 정책
- **T0:** 아직 검토되지 않았으므로 채점하지 않음

결과는 등급을 넘나들며 합산하지 않습니다. 제공자가 문서화한 형식을 놓친 것과 프로젝트 정책과 의견이 다른 것은 서로 다른 종류의 문제입니다. [근거 등급과 계열 자격 판정](Evidence-Tiers-and-Family-Qualification-KO)을 참고하십시오.

## 경쟁 도구는 관찰 대상이지 정답이 아닙니다

벤치마크는 동일한 입력에서 Redact Secret을 Gitleaks, TruffleHog, flare-redact와 비교합니다. 의견 불일치는 검토할 가치가 있는 지점을 가리키므로 유용합니다. 하지만 동료 스캐너의 다수 의견은 **검토 입력일 뿐 결코 정답이 아니며**, 스캐너를 통과시키려고 기대값을 바꾸는 일은 없습니다.

T1에서는 모든 도구가 놓치는 형식도 채점 대상 양성이 될 수 있습니다. 기준은 도구가 아니라 제공자의 문서이기 때문입니다.

## 평가가 두 곳에 있는 이유

| | 코어 저장소(`redact-secret`) | 벤치마크 저장소(`redact-secret-benchmarks`) |
|---|---|---|
| 목적 | 동작이 올바르고 어디서나 동일함을 증명 | 동작이 틀린 곳을 발견 |
| 내용 | [적합성 계약](Conformance-Contract-KO), 언어 간 평가, 최소 회귀 사례 | 발견용 코퍼스, 생성된 변형, 홀드아웃, 경쟁 도구 비교, 알려진 공백 수명주기 |
| 테스트 대상 | 소스와 빌드된 아티팩트 | 일반 사용자처럼 **배포된 npm 패키지** |
| 릴리스 게이트 여부 | 예: 적합성과 아티팩트 검증 | 아니요. 발견된 실패는 릴리스 차단 사유가 아니라 제품 이슈가 됩니다. |

```mermaid
flowchart TB
    subgraph product["redact-secret: 증명"]
        direction LR
        CONF["적합성 코퍼스"] --> QUAL["아티팩트 검증"] --> GATE(["릴리스"])
    end

    NPM[("npm<br/>@redact-secret/core")]

    subgraph bench["redact-secret-benchmarks: 발견"]
        direction LR
        CORP["발견용 코퍼스,<br/>변형, 홀드아웃"] --> RUN["배포된 패키지와<br/>동료 스캐너 실행"]
        RUN --> GAP["알려진 공백 기록"]
        RUN --> EVID["계열 지원 근거"]
    end

    GATE -- 배포 --> NPM
    NPM -- "일반 사용자처럼 설치" --> RUN
    GAP -. "승격: 최소 합성 재현 예제" .-> CONF
    EVID -. "고정된 지원 매트릭스" .-> QUAL
```

이렇게 나누면 AGPL 라이선스인 TruffleHog 바이너리를 제품 저장소에서 멀리 떼어 둘 수도 있습니다. 두 저장소는 [탐지 결과 승격 수명주기](Finding-Promotion-Lifecycle-KO)를 통해 만납니다. 벤치마크 코퍼스는 제품에 복사되지 않습니다.

## 어디에나 적용되는 근거 규칙

- **합성 값만 사용합니다.** 어떤 픽스처, 이슈, 보고서에도 실제 또는 제공자가 발급한 자격 증명을 넣지 않습니다. 살아 있는 것으로 의심되는 자격 증명은 [SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md#reporting-a-vulnerability)에 따라 비공개로 보고하며, 코퍼스에 추가하지 않습니다.
- **결과에 평문을 넣지 않습니다.** 보고서에는 범위와 개수만 들어갑니다. 매칭된 값, 스캐너 원본 출력, 픽스처 내용은 절대 포함하지 않습니다.
- **재현 가능한 식별 정보.** 모든 결과는 스캐너 버전, 코퍼스와 lockfile 해시, git 리비전, 실행 ID를 기록합니다. 작업 트리가 더러우면 명시적으로 검토하지 않는 한 비교가 무효가 됩니다.
- **속도 벤치마크가 아닙니다.** 경과 시간은 진단용일 뿐입니다. 성능은 코어의 평가 프로토콜에서 전용 규모 프로파일로 따로 측정합니다.

## 출처

- 벤치마크: [README](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/README.md), [측정 프로토콜 v4](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/measurement-v4.md)
- 코어: [탐지 신뢰성](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/detection-reliability.md), [assessment/README.md](https://github.com/redact-secret/redact-secret/blob/main/assessment/README.md)
- 결정 기록: [Define the cross-language evaluation protocol](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-12-define-cross-language-evaluation-protocol.md), [Adopt measurement protocol v4](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-17-adopt-measurement-protocol-v4.md)
