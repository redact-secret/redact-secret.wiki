# Redact Secret

🌐 [English](Home) · **한국어**

Redact Secret은 텍스트가 로그에 기록되거나, 저장되거나, 색인되거나, 도구에 전달되거나, 모델 컨텍스트에 들어가기 전에 그 안의 자격 증명(credential)을 결정적으로 탐지하고 마스킹합니다. 탐지, 정책, 마스킹은 하나의 Rust 코어가 모두 수행하며, JavaScript(Node와 WASM), Python, CLI는 그 위에 얹힌 얇은 바인딩입니다.

> **상태:** 공개 베타, `0.1.0-beta.5`. 이 위키는 프로젝트의 설계, 범위, 평가 방식을 설명합니다. 언어별 API 세부 사항은 코어 저장소의 `docs/`에 있습니다.

## 저장소

| 저장소 | 담당 영역 |
|---|---|
| [redact-secret](https://github.com/redact-secret/redact-secret) | 코어 엔진, 바인딩, CLI, 적합성 계약, 결정 기록 |
| [redact-secret-adapters](https://github.com/redact-secret/redact-secret-adapters) | pino, OpenTelemetry, Python logging 어댑터 |
| [redact-secret-benchmarks](https://github.com/redact-secret/redact-secret-benchmarks) | 비교 벤치마크, 알려진 공백 수명주기, 계열별 지원 근거 |

## 어디서부터 볼까요

- **도입 여부를 검토한다면:** [Redact Secret 소개](What-Is-Redact-Secret-KO), [설계 원칙](Design-Principles-KO), [비목표와 한계](Non-Goals-and-Limitations-KO), [지원 자격 증명](Supported-Credentials-KO)
- **통합한다면:** [시작하기](Getting-Started-KO), [신뢰 모델](Trust-Model-KO), [안전한 통합 패턴](Safe-Integration-Patterns-KO), [통합](Integrations-KO)
- **기여한다면:** [평가 철학](Evaluation-Philosophy-KO), [탐지기 기여하기](Contributing-a-Detector-KO), [결정 로그](Decision-Log-KO)
