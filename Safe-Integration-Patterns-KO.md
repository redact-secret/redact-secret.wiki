# 안전한 통합 패턴

🌐 [English](Safe-Integration-Patterns) · **한국어**

탐지는 라이브러리가 합니다. 하지만 시크릿(secret)이 실제로 로그, 데이터베이스, 모델 컨텍스트에 들어가지 않는지는 어디서 호출하고 결과로 무엇을 하는지에 달려 있습니다. 이 패턴들은 [신뢰 모델](Trust-Model-KO)을 따릅니다. 저장소에는 실행 가능하고 테스트된 예제가 [`examples/safe-integration`](https://github.com/redact-secret/redact-secret/tree/main/examples/safe-integration)으로 포함되어 있습니다.

## 1. 첫 번째 싱크 전에 스캔하기

<strong>싱크(sink)</strong>는 텍스트를 보관하거나 전달하는 모든 것입니다. 로그 한 줄, 데이터베이스 행, 검색 색인, 큐 메시지, 모델 프롬프트, 도구 호출, 분석 이벤트가 모두 해당합니다. 첫 번째 싱크 이후가 아니라 그 전에 스캔하십시오.

```mermaid
flowchart LR
    REQ[/"요청"/] --> B{"크기 한도<br/>이내인가?"}
    B -- 아니요 --> X1["거부<br/>코드만 로그에 기록"]
    B -- 예 --> S["scanAndRedact<br/>서버 정책"]
    S -- 오류 --> X2["중단<br/>원본 입력은 절대 전달하지 않음"]
    S --> E{"block이 있는가?"}
    E -- 예 --> X3["거부"]
    E -- 아니요 --> W{"warn이 있는가?"}
    W -- 예 --> WR["자체 warn<br/>규칙 적용"]
    W -- 아니요 --> SINK["로그, 저장, 색인,<br/>모델 또는 도구 컨텍스트"]
    WR --> SINK
```

가장 흔한 실수는 원본 요청 본문을 남기는 디버그 로그를 스캔 호출보다 위에 두는 것입니다.

## 2. 클라이언트가 스캔하더라도 서버에서 스캔하기

```ts
// Browser: preventive. Keep the secret on the device, tell the user.
const pre = scanAndRedact(userInput);
if (pre.findings.length > 0) showSecretNotice(pre.findings);
await fetch("/api/conversation", { method: "POST", body: JSON.stringify({ content: pre.text }) });
```

```ts
// Server: authoritative. Runs on every request, whoever sent it.
export function sanitizeForStorage(input: string): string {
  const result = scanAndRedact(input, { policy: serverPolicy });
  if (result.findings.some((f) => f.action === "block")) {
    throw new BlockedInputError(); // your own error type; do not include the input
  }
  return result.text;
}
```

서버는 클라이언트가 스캔했다고 믿을 수 없습니다. 직접 API 호출, 오래되었거나 수정된 클라이언트, CLI, SDK, 에이전트는 모두 클라이언트 코드를 거치지 않습니다.

## 3. 스캔 전에 크기 제한하기

비용이 클 수 있는 단계마다 그 앞에서, 다음 순서로 한도를 적용하십시오.

1. 본문을 디코딩하기 전에 전송 바이트
2. 스캔하기 전에 디코딩된 입력 길이
3. 전달하기 전에 탐지 결과(finding) 수와 출력 크기
4. 지연 시간을 보호하기 위해 동시 동기 스캔 수

라이브러리 기본값(64 MiB, 탐지 결과 50,000개)은 최후의 안전장치일 뿐, 여러분의 예산이 아닙니다. 대부분의 요청 경로는 훨씬 일찍 실패해야 합니다. `scan` 이후의 탐지 결과 수 검사로는 이미 일어난 메모리 할당을 되돌릴 수 없습니다.

## 4. 실패 시 차단하고, 안전하게 로그 남기기

```ts
try {
  safe = sanitizeForStorage(body);
} catch (err) {
  audit({ event: "scan_failed", code: err.code }); // code only
  return reject(422);                              // never: return body
}
```

- `catch` 블록에서 원본 입력을 반환하거나 전달하지 마십시오.
- 오류 **코드**와 안전한 개수만 로그에 남기십시오. 입력, `input.slice(start, end)`, 콜백 예외 메시지는 절대 로그에 남기지 마십시오.
- 라이브러리 오류는 고정 문자열이므로 로그에 남겨도 안전합니다. 그 주변의 여러분 코드는 그렇지 않을 수 있습니다.

## 5. `warn`이 무엇을 뜻할지 정하기

기본 정책에서 `warn` 탐지 결과는 텍스트에 그대로 남습니다. 안전 예제는 경고된 텍스트를 **전달하지 않습니다**. 대신 안전한 메타데이터를 UI에 돌려주고 사용자가 해결하게 합니다. 다음 중 하나를 의도적으로 고르십시오.

| 방식 | 적합한 경우 |
|---|---|
| 경고된 텍스트를 그대로 전달 | 위험이 낮은 싱크이고, 신뢰도 medium 미탐을 감수할 수 있을 때 |
| 사용자에게 확인하거나 수정하도록 요청 | 대화형 입력 |
| 탐지된 모든 것을 마스킹(더 엄격한 정책) | 로그, 텔레메트리, 모델 컨텍스트 등 오탐(false positive)의 비용이 플레이스홀더 하나뿐인 싱크 |
| 거부 | 높은 보증이 필요한 경로 |

## 6. 청크별 스캔이 아니라 세션으로 스트리밍하기

스트리밍되는 모델 출력, 도구 결과, stdin에는 증분 세션이나 스트림 어댑터를 쓰십시오. 청크마다 따로 스캔하면 두 청크에 걸쳐 나뉜 시크릿이 빠져나갈 수 있습니다.

세션은 이후 청크에서 실패하기 전에 안전한 앞부분을 먼저 내보낼 수 있습니다. 하류 쓰기가 전부 아니면 전무여야 한다면, 출력을 임시로 모아 두었다가 `finalize()`가 성공한 뒤에만 커밋하십시오. [증분 처리와 스트리밍](Incremental-and-Streaming-KO)을 참고하십시오.

## 7. 로그와 트레이스는 어댑터 뒤에 두기

pino, OpenTelemetry, Python `logging`, Langfuse 방식의 마스킹 콜백에는 [어댑터](Integrations-KO)를 쓰십시오. 어댑터는 고정된 예산 안에서 구조화된 레코드의 모든 문자열 값을 스캔하고, 실패하면 마커를 남기고 차단합니다. 직접 작성한 마스킹은 중첩된 값과 오류 메시지를 놓치기 쉽습니다.

## 8. 확장은 단조롭게 유지하기

- 정책과 포매터는 요청 내용이나 사용자가 수정할 수 있는 설정이 아니라, 검토를 거친 자체 코드에서 로드하십시오.
- 플레이스홀더는 짧게, 그리고 입력과 무관하게 유지하십시오.
- 사용자 정의 정책은 액션을 더 엄격하게 또는 더 느슨하게 만들 수 있지만, 탐지를 추가할 수는 없습니다. 탐지기가 지원하지 않는 형식을 잡는 데 정책에 의존하지 마십시오.

## 체크리스트

- [ ] 서버가 모든 요청을 어떤 싱크보다 먼저 스캔함
- [ ] 스캔 전 어디에서도 원본 본문을 로그에 남기지 않음
- [ ] 전송, 디코딩, 출력, 동시성 한도를 라이브러리 기본값보다 낮게 설정함
- [ ] `block`을 명시적으로 거부함
- [ ] `warn` 처리 방식을 의도적으로 선택함
- [ ] 오류가 나면 처리를 멈추고, 오류 코드만 로그에 남김
- [ ] 스트림은 세션 또는 스트림 어댑터를 사용하며, 싱크가 원자적이어야 하면 출력을 임시로 모아 둠
- [ ] 로깅과 트레이싱은 어댑터를 거침
- [ ] 테스트는 합성 값만 사용함

## 출처

- [안전한 통합 가이드](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/safe-integration.md)와 [예제](https://github.com/redact-secret/redact-secret/blob/main/examples/safe-integration/README.md)
- [README: 브라우저와 서버 경계](https://github.com/redact-secret/redact-secret/blob/main/README.md#browser-and-server-boundaries)
- [SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md)
