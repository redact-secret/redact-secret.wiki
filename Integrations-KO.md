# 통합

🌐 [English](Integrations) · **한국어**

Redact Secret의 코어는 로깅, 트레이싱, AI 프레임워크를 전혀 임포트하지 않습니다. 통합은 두 곳에 있습니다.

- **[redact-secret-adapters](https://github.com/redact-secret/redact-secret-adapters):** 로깅 및 트레이싱 호스트용으로 설치할 수 있는 패키지입니다.
- **코어 저장소의 예제:** 패키지가 없는 사용 사례를 위한, 테스트를 거친 레퍼런스 코드입니다.

> 무엇이 시크릿인지는 코어가 결정합니다. 어댑터는 아무것도 결정하지 않습니다. 텍스트를 코어로 전달하고 코어의 답을 다시 가지고 나올 뿐입니다.

## 어댑터 패키지

| 패키지 | 레지스트리 | 호스트 | 상태 |
|---|---|---|---|
| `@redact-secret/adapter-pino` | npm | `hooks.logMethod`를 통한 pino `^10.0.0` | 베타, 아직 게시되지 않음 |
| `@redact-secret/adapter-otel` | npm | `SpanProcessor`로 동작하는 `@opentelemetry/sdk-trace-base` `^2.0.0` | 베타, 아직 게시되지 않음 |
| `redact-secret-adapters` | PyPI | 표준 라이브러리 `logging.Filter`, `[otel]` extra를 통한 OpenTelemetry | 베타, 아직 게시되지 않음 |
| `@redact-secret/adapter` | npm | 다른 어댑터가 공유하는 기반 패키지 | 베타, 아직 게시되지 않음 |

호스트는 자체 일정에 따라 바뀌므로 어댑터는 코어와 별개로 버전을 관리합니다. 각 패키지의 호스트 버전 범위는 CI가 범위의 양 끝에서 실제로 설치하고 테스트하는 범위와 정확히 같습니다. 코어가 1.0 이전인 동안에는 모두 1.0 이전 버전으로 유지됩니다.

### 각 어댑터의 역할

- **pino:** 메시지 문자열, 포맷 인자, 오류 안에서 값 기준으로 마스킹합니다. pino 자체의 `redact` 옵션은 객체 경로 기준으로 가리기 때문에 문자열 안에 든 토큰은 볼 수 없습니다. 둘 다 사용하십시오.
- **OpenTelemetry:** span이 다음 프로세서에 도달하기 전에 span과 그 이벤트의 모든 문자열 속성을 마스킹합니다. 속성 이름에 허용 목록을 두지 않으므로 `gen_ai.prompt`, `input.value` 같은 GenAI 및 OpenInference 속성도 자동으로 처리됩니다.
- **Python `logging`:** 표준 라이브러리에 없는 값 기준 마스킹을 추가합니다.
- **Langfuse 및 기타 마스킹 콜백:** 전용 패키지는 없습니다. `createMaskSecrets()`(JS)나 `mask_secrets`(Python)를 호스트의 `mask` 함수로 전달하십시오.

### 어댑터의 계층 구조

각 어댑터는 코어 위에 얹은 얇은 계층입니다. 호스트를 아는 것은 최상위 계층뿐이고, 코어를 호출하는 것은 최하위 계층뿐입니다. 코어는 임포트하지 않고 인자로 전달받습니다.

```mermaid
flowchart TB
    HOST["호스트: pino, OpenTelemetry,<br/>Python logging, Langfuse"] --> L3["L3 호스트 접점<br/>호스트를 구조적으로 맞추며<br/>임포트하지 않음"]
    L3 --> L2["L2 값 트리 순회기<br/>깊이, 폭, 리프 예산"]
    L2 --> L1["L1 mask-leaf<br/>문자열 하나, 실패 시 차단"]
    L1 --> L0["L0 코어 scanAndRedact<br/>인자로 전달받음"]
    L2 -. "예산 초과" .-> M1["[REDACTED:LIMIT_EXCEEDED]"]
    L2 -. "순환" .-> M4["[REDACTED:CYCLE]"]
    L1 -. "block 탐지 결과" .-> M2["[REDACTED:BLOCKED]"]
    L1 -. "모든 오류" .-> M3["[REDACTED:ERROR]"]
```

### 어댑터의 실패 방식

어댑터는 고정된 예산 안에서 구조화된 값(객체, 배열, span 속성)을 순회합니다. 오류 때문에 텍스트가 외부로 나가는 일은 절대 없습니다.

| 마커 | 사용 시점 |
|---|---|
| `[REDACTED:BLOCKED]` | `block` 탐지 결과. 해당 구간만이 아니라 값 전체를 대체합니다. |
| `[REDACTED:ERROR]` | 초기화되지 않은 코어를 포함해 코어 호출에서 발생한 모든 실패 |
| `[REDACTED:LIMIT_EXCEEDED]` | 순회 예산을 넘는 값. 스캔되지 않은 채 통과하는 일은 없습니다. |
| `[REDACTED:CYCLE]` | 자기 자신을 참조하는 객체 |

기본 예산은 깊이 8, 배열 항목 1,000개, 객체 키 200개, 200,000자 문자열, 전체 리프 5,000개입니다. 마커는 공개 API이며 메이저 버전에서만 바뀝니다.

## 코어 저장소의 통합

| 사용 사례 | 위치 | 상태 |
|---|---|---|
| 스트리밍(Web Streams, Node 스트림) | `@redact-secret/core/web-stream`, `@redact-secret/core/node-stream` | 코어 패키지의 일부입니다. 스트림에는 증분 새니타이저가 필요하므로 코어에 남아 있습니다. |
| MCP 및 모델/도구 컨텍스트 | [`examples/mcp-redact`](https://github.com/redact-secret/redact-secret/tree/main/examples/mcp-redact) | 테스트를 거친 예제만 있으며 패키지는 없음 |
| 브라우저와 서버 패턴 | [`examples/safe-integration`](https://github.com/redact-secret/redact-secret/tree/main/examples/safe-integration) | 예제 |
| 로그 및 트레이스 마스킹 레퍼런스 코드 | [`examples/logging-redaction`](https://github.com/redact-secret/redact-secret/tree/main/examples/logging-redaction), [`examples/tracing-masking`](https://github.com/redact-secret/redact-secret/tree/main/examples/tracing-masking) | 예제. 어댑터 패키지가 게시되면 이를 대체합니다. |

## 제공하지 않는 것

- **LangChain:** 통합이 없습니다.
- **웹 프레임워크 미들웨어**(Express, FastAPI 등): 코어의 범위 밖입니다. [신뢰 모델](Trust-Model-KO)에 따라 직접 작성한 핸들러에서 `scanAndRedact`를 호출하십시오.
- **자체적으로 탐지 결정을 내리는 모든 것:** 코어의 판단을 재검토하는 어댑터는 두 번째 탐지기가 되며, 이는 [단일 구현 원칙](Design-Principles-KO#단일-구현)에 따라 허용되지 않습니다.

## 출처

- [어댑터 README](https://github.com/redact-secret/redact-secret-adapters/blob/main/README.md)와 [ARCHITECTURE.md](https://github.com/redact-secret/redact-secret-adapters/blob/main/ARCHITECTURE.md)
- 결정: [Graduate adapters to a separate repository](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-graduate-adapters-to-a-separate-repository.md)
- [스트리밍 가이드](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/streaming.md)
