# 증분 처리와 스트리밍

🌐 [English](Incremental-and-Streaming) · **한국어**

텍스트는 여러 조각으로 나뉘어 도착하는 경우가 많습니다. 토큰 단위로 스트리밍되는 LLM 응답, 도구의 stdout, 로그 파이프라인, HTTP 본문이 그렇습니다. 자격 증명은 어느 청크(chunk) 경계에든 걸칠 수 있으므로 조각을 하나씩 따로 스캔하는 것은 **안전하지 않습니다**.

```text
chunk 1: "api_key=SYNTHETIC_REVOKED_"
chunk 2: "INCREMENTAL_VALUE\nordinary text"
```

어느 청크도 단독으로는 값 전체를 담고 있지 않습니다. 이 문제는 Rust 코어의 상태 기반 세션인 **증분 새니타이저(incremental sanitizer)** 가 처리합니다.

## 불변 조건

> 세션의 제한 안에서 받아들인 모든 입력에 대해, 증분 세션이 내놓는 출력과 탐지 결과를 이어 붙인 것은 같은 텍스트에 전체 입력 `scanAndRedact`를 실행한 결과와 동일합니다. **텍스트를 어떻게 청크로 나누었는지와 무관합니다**.

이 조건은 마스킹된 텍스트, 탐지 결과, 범위, ID, 액션, 플레이스홀더 번호가 모두 같다는 뜻입니다. 적합성 테스트 스위트는 픽스처를 가능한 모든 분할 지점에서 나누어 이를 검증합니다([적합성 계약](Conformance-Contract-KO) 참고).

## 세션의 동작 방식

1. `append(chunk)`로 텍스트를 추가합니다. 세션은 안전하다고 증명할 수 있는 접두부를 모두 내보냅니다. 즉, 이후에 어떤 텍스트가 오더라도 분류가 바뀌지 않는 부분입니다.
2. 자격 증명의 시작일 가능성이 남아 있는 부분은 **보류(retained)** 됩니다. 아직 닫히지 않은 줄, 끝나지 않은 할당문, `END`가 없는 `BEGIN PRIVATE KEY` 등이 여기에 해당합니다. 따라서 `append`가 빈 텍스트를 반환할 수 있으며, 이는 정상입니다.
3. 정책은 탐지 결과가 확정될 때 탐지 결과마다 **정확히 한 번** 실행됩니다. 범위는 논리적 입력 전체 기준의 절대 위치이며, 플레이스홀더 번호는 여러 번의 출력에 걸쳐 이어집니다.
4. `finalize()`는 입력의 끝을 알리고 남은 내용을 모두 내보냅니다.
5. 모든 `append` 결과와 `finalize` 결과를 순서대로 이어 붙입니다.

```ts
const session = createIncrementalSanitizer({ limits });
const a = session.append("api_key=SYNTHETIC_REVOKED_");
const b = session.append("INCREMENTAL_VALUE\nordinary text");
const c = session.finalize();
// a.text + b.text + c.text === "api_key=<SECRET_1>\nordinary text"
```

```mermaid
sequenceDiagram
    participant App
    participant S as 증분 세션
    App->>S: append("api_key=SYNTHETIC_REVOKED_")
    Note right of S: 값이 이어질 수 있으므로 보류합니다
    S-->>App: 지금까지 안전이 증명된 텍스트 (비어 있을 수 있음)
    App->>S: append("INCREMENTAL_VALUE\nordinary text")
    Note right of S: 줄바꿈으로 값이 닫힙니다.<br/>탐지 결과가 확정되고 정책이 한 번 실행됩니다.
    S-->>App: 지금까지 안전이 증명된 텍스트
    App->>S: finalize()
    S-->>App: 아직 보류 중인 모든 내용
    Note over App,S: 이어 붙인 출력은 같은 텍스트의 전체 입력 스캔 결과와 같습니다
```

출력이 `append` 호출 사이에 정확히 어떻게 나뉘는지는 구현 세부 사항입니다. 계약으로 보장되는 것은 이어 붙인 결과뿐입니다.

## 수명주기

```mermaid
stateDiagram-v2
    direction LR
    state "accepting (청크 append)" as accepting
    [*] --> accepting
    accepting --> finalized: finalize()
    accepting --> aborted: abort()
    accepting --> failed: 제한 초과, 콜백 오류, 잘못된 입력
    finalized --> [*]
    aborted --> [*]
    failed --> [*]
    note right of failed
        보류 중인 평문은 폐기됩니다.
        이후의 모든 호출은 INVALID_STATE를 발생시킵니다.
    end note
```

- `abort()`는 보류 중인 텍스트를 폐기합니다. Python의 컨텍스트 매니저를 벗어나면 끝나지 않은 세션이 중단됩니다.
- 어떤 실패든(제한 초과, 콜백 오류, 짝 없는 서로게이트 같은 잘못된 입력) 세션을 `failed`로 전환하고 **보류 중인 평문을 폐기합니다**. 평문은 오류에 절대 첨부되지 않습니다.
- 세션이 `accepting` 상태를 벗어나면 이후의 모든 호출은 `INVALID_STATE`를 발생시킵니다.

## 필수 제한

전체 입력 호출과 달리 세션에는 **기본 제한이 없습니다**. 다음 네 가지를 반드시 선언해야 합니다.

| 제한 | 범위 |
|---|---|
| `max_input_bytes` | 세션 전체에서 받아들이는 텍스트의 총량 |
| `max_buffered_bytes` | 임의의 시점에 보류 중인 미해결 평문의 양 |
| `max_token_bytes` | 열려 있는 단일 줄 구성 요소 하나. 자격 증명뿐 아니라 끝나지 않은 모든 논리적 줄을 뜻하므로, 긴 minified 텍스트도 이 제한에 걸릴 수 있습니다. |
| `max_multiline_bytes` | 열려 있는 PEM 형식 개인 키 블록 하나 |

`max_buffered_bytes`는 `IncrementalLimits.minimum_buffered_bytes(token, multiline)` 이상이어야 합니다. 내부 lookaround 예비 공간은 바뀔 수 있으므로 계산식을 하드코딩하지 말고 항상 이 헬퍼를 사용하십시오.

네 가지 제한은 모든 런타임에서 **UTF-8 바이트** 기준으로 적용됩니다. JavaScript 옵션 이름은 호환성을 위해 `CodeUnits`(`maxInputCodeUnits`, …)라고 되어 있지만 상한은 바이트입니다. 비ASCII 입력의 크기는 `TextEncoder`로 측정하십시오.

제한을 넘으면 세션이 실패합니다(`INPUT_LIMIT_EXCEEDED`, `BUFFER_LIMIT_EXCEEDED`, `TOKEN_LIMIT_EXCEEDED`, `MULTILINE_LIMIT_EXCEEDED`). 잘라내거나 그대로 통과시키는 일은 없습니다.

## 스트림

바이트 스트림에서는 청크를 직접 디코딩하지 말고 런타임 어댑터를 사용하십시오.

| 런타임 | 임포트 | 연동 대상 |
|---|---|---|
| Node.js | `@redact-secret/core/node-stream` → `createNodeStreamSanitizer` | `stream.Transform` / `pipeline` |
| 브라우저, Workers | `@redact-secret/core/web-stream` → `createWebStreamSanitizer` | `TransformStream` / `pipeThrough` |
| `common` 프로파일 | `@redact-secret/core/common/node-stream`, `/common/web-stream` | 동일 |
| Python | `IncrementalSanitizer` (텍스트 입력, 디코딩은 사용자 책임) | — |
| CLI | 표준 입력은 증분 방식으로 처리 | — |

스트림 어댑터는 엄격한 상태 기반 UTF-8 디코더 하나를 소유합니다. 그래서 바이트 청크에 걸쳐 나뉜 멀티바이트 문자가 손상되지 않고, 탐지 경계로 취급되지도 않습니다. 어댑터는 백프레셔, 취소, 소멸도 처리합니다. 스캔 의미론과 보류 평문의 안전성은 Rust 코어가 담당합니다.

## 증분 마스킹이 쓰이는 곳

- **모델과 도구의 출력**이 사용자, 로그, 다른 모델의 컨텍스트에 도달하기 전. [`examples/mcp-redact`](https://github.com/redact-secret/redact-secret/tree/main/examples/mcp-redact)를 참고하십시오.
- **CLI 파이프라인:** `git diff --cached | redact-secret`.
- 입력 전체를 버퍼링하기 어려운 **장시간 실행 로그**.

pino와 OpenTelemetry 어댑터는 로그 레코드나 span 속성을 하나씩 통째로 스캔하므로 세션이 필요하지 않습니다.

## 출처

- [ARCHITECTURE.md: 증분 및 스트리밍 동작](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#incremental-and-streaming-behavior)
- [스트리밍 가이드](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/streaming.md)
- 소스: [`incremental.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/incremental.rs)
