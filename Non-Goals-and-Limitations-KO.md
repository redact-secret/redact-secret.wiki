# 비목표와 한계

🌐 [English](Non-Goals-and-Limitations) · **한국어**

이 페이지는 Redact Secret이 설계상, 또는 동작 방식 때문에 하지 않는 일을 다룹니다. 보안 판단에 이 라이브러리를 활용하기 전에 먼저 읽어 보십시오.

## 비목표

아래 항목은 설계상 범위 밖입니다. 다른 도구가 Redact Secret을 감싸거나 그 뒤에서 이런 기능을 제공할 수는 있지만, 결정적(deterministic) 코어를 약화시키거나 두 번째 탐지기(detector)를 추가해서는 안 됩니다.

| 제공하지 않는 것 | 이유 |
|---|---|
| **실시간 자격 증명 검증**(제공자를 호출해 키가 동작하는지 확인) | 코어는 네트워크 I/O를 하지 않으므로 같은 입력에는 항상 같은 답을 냅니다. 탐지 결과(finding)는 "자격 증명처럼 보인다"는 뜻이지 "살아 있다"는 뜻이 아닙니다. |
| **자격 증명 저장, 관리, 교체** | 이는 볼트(vault)의 역할입니다. Redact Secret은 자격 증명 경로가 아니라 텍스트 경로를 지킵니다([신뢰 모델](Trust-Model-KO) 참고). |
| **완전한 데이터 유출 방지(DLP)** | 자격 증명만 탐지합니다. PII 탐지, 프롬프트 인젝션 분석, 조직 데이터 정책은 없습니다. |
| **저장소 이력 스캔** | CLI는 전달받은 텍스트와 파일만 스캔합니다. 디렉터리나 git 이력을 순회하지 않습니다. 그런 용도에는 저장소 스캐너를 사용하십시오. |
| **UI 컴포넌트, 웹 프레임워크 미들웨어, 모델 또는 도구 호출** | 코어에는 호스트 I/O가 없습니다. 통합 기능은 [어댑터와 예제](Integrations-KO)에 있습니다. |
| **`block` 집행** | 라이브러리는 `block`을 보고할 뿐이며, 차단이 무엇을 의미하는지는 애플리케이션이 결정합니다. |
| **Go 바인딩, C ABI, Rust 외 대체 탐지기** | 구현은 하나, 적합성 계약도 하나입니다([설계 원칙](Design-Principles-KO#단일-구현) 참고). |

## 탐지 방식의 한계

### 정밀도 우선이므로 일부 실제 시크릿은 놓칩니다

탐지는 접두사, 길이, 문자 집합, URI 스킴, 이름이 붙은 할당 같은 구조에 의존합니다. 그 결과 다음을 놓칠 수 있습니다.

- **잘렸거나 비정상적으로 짧은** 자격 증명(짧은 개발용 키 포함)
- 문법이 고정된 뒤 제공자가 도입한 **새 형식이나 변형 형식**
- **지원하지 않는 계열**. 이유와 함께 [지원 매트릭스](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix.md#unsupported)에 나열되어 있습니다. 예: 안정적인 접두사가 없는 AWS secret access key, Stripe webhook secret.
- **문맥 없이 무작위처럼 보이는 값.** 엔트로피는 보조 신호일 뿐이며, 단독 이름 `token`은 무시됩니다.

### 입력을 디코딩하거나 정규화(folding)하지 않습니다

탐지는 보이지 않는 문자를 제거한 뒤, 작성된 그대로의 텍스트에서 실행됩니다. 다음은 하지 않습니다.

- base64, base64url, 퍼센트 인코딩, 백슬래시 이스케이프, hex 디코딩. base64로 인코딩된 서비스 계정 키는 놓치지만, 같은 JSON이 평문이면 잡아냅니다. [이유와 함께 보류되었습니다](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-20-defer-encoded-input-decoding.md).
- 혼동 가능 문자나 동형 이의 문자(homoglyph) 매칭(UTS #39)
- no-break 공백이나 전각(ideographic) 공백 같은 특이한 공백의 정규화
- Unicode Tags 블록 문자를 ASCII로 되돌리는 디코딩. 대신 제거합니다.

디코딩은 어휘적 의미와 마스킹이 의존하는 원본 좌표를 모두 바꾸게 됩니다. 각 제외 항목은 향후 작업 가능성을 위해 추적되고 있습니다.

### 일부 오탐은 감수합니다

- 지원 형식을 흉내 낸 합성 텍스트도 매칭됩니다. 탐지는 실제 자격 증명과 그럴듯한 가짜를 구분할 수 없습니다.
- 자격 증명처럼 보이는 이름에 할당된 무해한 값이 표시될 수 있습니다. 예를 들어 `password= followed by…` 같은 README 문장은 medium 신뢰도의 `warn`을 받습니다. 약한 실제 비밀번호도 같은 형태이므로 의도적으로 유지하는 동작입니다. [트레이드오프 철학](Tradeoff-Philosophy-KO#재현율-우선-산문-속-password)을 참고하십시오.

### 빈 결과가 안전하다는 보증은 아닙니다

탐지 결과가 없다는 것은 이 버전과 탐지기 프로파일에서 지원하는 패턴이 매칭되지 않았다는 뜻입니다. 텍스트에 시크릿이 없다고 보증하지는 않습니다.

## 운영상의 한계

- **기본 한도:** 전체 입력 호출은 입력이 64 MiB를 넘거나 탐지 결과가 50,000개를 넘으면 실패 시 차단(fail closed)됩니다. 더 필요하면 명시적으로 올리십시오. 라이브러리 한도는 최후의 안전장치이며, 서버는 여전히 전송, 출력, 동시성, 메모리를 직접 제한해야 합니다.
- **`warn`과 `allow`는 텍스트를 바꾸지 않습니다.** 마스킹된 출력에서는 `redact`와 `block` 구간만 제거됩니다. 마스킹이 성공했다고 해서 탐지된 모든 범위가 제거된 것은 아닙니다.
- **클라이언트 스캔은 집행이 아닙니다.** 누구나 클라이언트를 우회할 수 있습니다. 서버가 다시 스캔해야 합니다.
- **사용자 정의 확장은 신뢰되는 코드입니다.** 사용자 정의 탐지기는 평문을 봅니다. 라이브러리는 악의적인 확장이 이를 유출하는 것을 막을 수 없습니다.
- **CLI 경계 사례:** stdin 실행이 실패하면 stdout에 부분적으로 새니타이즈된 앞부분이 남을 수 있습니다. 아주 긴 한 줄은 파일로는 통과해도 스트리밍 한도 때문에 stdin에서는 실패할 수 있습니다.
- **정식 출시 전:** 모든 패키지는 `0.1.0` 베타입니다. 공개 API는 베타 사이에 여전히 바뀔 수 있으며, 지금까지 `stable` 근거에 도달한 자격 증명 계열은 세 개뿐입니다. 이 세 계열은 아직 코어의 고정된 매트릭스에 반영되지 않았습니다([지원 자격 증명](Supported-Credentials-KO#stable이-드문-이유) 참고).

## 출처

- [ARCHITECTURE.md: 의도적 제외 항목](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#deliberate-exclusions)
- [탐지 레퍼런스: 오탐과 미탐](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/detection.md#false-positives-and-false-negatives)
- [SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md)
- 결정 기록: [Normalize invisible characters before detection](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-normalize-invisible-characters-before-detection.md), [Defer encoded-input decoding](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-20-defer-encoded-input-decoding.md)
