# 제한과 실패 모드

🌐 [English](Limits-and-Failure-Modes) · **한국어**

Redact Secret은 **실패 시 차단(fail closed)** 하도록 설계되었습니다. 안전하게 끝낼 수 없으면 고정된 오류 하나만 반환합니다. 일부만 처리된 텍스트, 잘린 탐지 결과, 입력의 반향(echo)은 반환하지 않습니다.

## 전체 입력 제한

`scan`, `redact`, `scanAndRedact`에는 기본적으로 상한이 있습니다. 이는 `0.1.0-beta.5`부터 적용됩니다.

| 상한 | 기본값 | 초과 시 오류 |
|---|---|---|
| 입력 크기 | 64 MiB (UTF-8 바이트) | `INPUT_LIMIT_EXCEEDED` |
| 탐지 결과 수 | 50,000 | `FINDING_LIMIT_EXCEEDED` |

두 상한은 서로 독립적입니다. 의도적으로 촘촘하게 만든 적대적 입력은 바이트 상한에 한참 못 미치는 크기로도 엄청난 수의 탐지 결과를 만들 수 있기 때문에 탐지 결과 수 상한이 따로 존재합니다.

변경 방법은 다음과 같습니다.

- **JavaScript:** `{ limits: { maxInputBytes, maxFindings } }`
- **Python:** `limits=WholeInputLimits(...)`
- **Rust:** `scan_with_limits`, `redact_with_limits`, `scan_and_redact_with_limits`와 함께 `WholeInputLimits` 사용

이 기본값은 **최후의 안전장치**입니다. 권한을 가진 서버라면 측정한 지연 시간을 바탕으로 전송 바이트, 디코딩된 길이, 출력 크기, 동시성, 메모리에 대해 더 엄격한 자체 상한을 두어야 합니다([신뢰 모델](Trust-Model-KO#애플리케이션이-여전히-책임지는-것) 참고).

## 증분 제한

증분 세션에는 기본값이 없습니다. 총 입력, 보류 버퍼, 열린 토큰, 열린 여러 줄 블록에 대한 제한을 반드시 선언해야 하며, 초과하면 세션이 실패합니다. [증분 처리와 스트리밍](Incremental-and-Streaming-KO#필수-제한)을 참고하십시오.

## 어댑터 제한

어댑터는 자체 예산 안에서 구조화된 값을 순회합니다.

- 깊이 8
- 배열 항목 1,000개
- 객체 키 200개
- 200,000자 문자열
- 전체 리프 5,000개

예산을 넘는 값은 `[REDACTED:LIMIT_EXCEEDED]`로 바뀌며, 스캔되지 않은 채 통과하는 일은 없습니다. [통합](Integrations-KO#어댑터의-실패-방식)을 참고하십시오.

## 오류 코드

모든 인터페이스가 같은 안정적인 코드를 사용합니다. JavaScript에는 로더와 스트림 어댑터에서 비롯된 코드가 몇 가지 더 있습니다. JavaScript는 `code`를 가진 `SecretScanError`를 throw합니다. Python은 `InputLimitExceededError`처럼 `SecretScanError`의 하위 클래스를 raise합니다. Rust는 `Result` 안에 `SecretScanError`를 반환합니다.

| 코드 | 원인 |
|---|---|
| `NOT_INITIALIZED` | JavaScript 전용. `await initialize()` 전에 호출했습니다. |
| `INITIALIZATION_FAILED` | JavaScript 전용. 사용할 수 있는 아티팩트를 로드하지 못했거나, 로드한 아티팩트의 버전 또는 프로파일이 엔트리 포인트와 맞지 않습니다. |
| `INVALID_INPUT` | 입력이 텍스트가 아닙니다 |
| `UNPAIRED_SURROGATE` | JavaScript 전용. 입력에 짝 없는 UTF-16 서로게이트가 있습니다. |
| `INVALID_CHUNK`, `INVALID_UTF8` | JavaScript 스트림 어댑터 전용. 청크가 바이트가 아니거나 바이트 스트림이 유효한 UTF-8이 아닙니다. |
| `INVALID_OPTIONS` | 옵션 객체를 해석할 수 없습니다 |
| `INVALID_LIMITS` | 제한이 0이거나, 서로 모순되거나, 최소 버퍼보다 작습니다 |
| `INPUT_LIMIT_EXCEEDED` | 입력이 바이트 상한을 넘었습니다(전체 입력 또는 세션 총량) |
| `FINDING_LIMIT_EXCEEDED` | 탐지 결과가 너무 많습니다(전체 입력 전용) |
| `BUFFER_LIMIT_EXCEEDED` | 세션의 보류 평문이 상한을 넘었습니다 |
| `TOKEN_LIMIT_EXCEEDED` | 열린 단일 줄 구성 요소가 상한을 넘었습니다 |
| `MULTILINE_LIMIT_EXCEEDED` | 열린 개인 키 블록이 상한을 넘었습니다 |
| `INVALID_STATE` | `finalize`, `abort` 또는 실패 이후에 세션을 호출했습니다 |
| `INVALID_DETECTOR` | Rust 전용. 형식이 잘못되었거나 중복된 탐지기 등록입니다. |
| `DETECTOR_FAILURE` | Rust 전용. 사용자 정의 탐지기가 실패를 보고했습니다. |
| `INVALID_CANDIDATE` | 탐지기가 [후보 계약](Detection-Model-KO#후보-계약)을 위반하는 후보를 내보냈습니다 |
| `POLICY_FAILURE` | 사용자 정의 정책이 예외를 던졌습니다 |
| `INVALID_POLICY_ACTION` | 사용자 정의 정책이 네 가지 액션 이외의 값을 반환했습니다 |
| `INVALID_FINDINGS` | 호출자가 `redact`에 전달한 탐지 결과가 서로 겹치거나, 범위를 벗어나거나, 문자 경계에 맞지 않습니다 |
| `PLACEHOLDER_FAILURE` | 사용자 정의 포매터가 예외를 던졌습니다 |
| `INVALID_PLACEHOLDER` | 포매터가 빈 플레이스홀더, 256바이트를 넘는 플레이스홀더, 또는 마스킹된 값을 재현하는 플레이스홀더를 반환했습니다 |

## 오류에 절대 포함되지 않는 것

오류 메시지는 코드별로 고정된 문자열입니다. 다음은 절대 포함하지 않습니다.

- 입력 또는 그 일부
- 매칭된 값
- 사용자 정책이나 포매터가 던진 예외의 메시지 또는 스택
- 평문을 담을 수 있는 모든 "cause"

따라서 오류는 언제나 안전하게 로그에 남길 수 있습니다. 반대로 오류 메시지로는 입력의 어느 위치에서 문제가 생겼는지 알 수 없습니다. 대신 합성 입력으로 문제를 재현하십시오.

## 실패 처리

- **하류 처리를 중단하십시오.** 스캔이 실패했다는 것은 텍스트가 안전하다고 증명되지 않았다는 뜻입니다.
- **원본 입력으로 절대 대체하지 마십시오.** 그렇게 하면 스캐너 오류가 곧 유출이 됩니다.
- **본문이 아니라 코드를 로그에 남기십시오.** 크기 초과 입력을 거부할 때 "디버깅용"으로 요청 본문을 로그에 남기지 마십시오.
- 세션은 실패 후 폐기하고 새로 시작하십시오.

## CLI

CLI는 이 모든 오류를 종료 코드 **2**로 매핑합니다. redact 모드에서는 실패 전에 기록된 출력이 마스킹된 접두부 일부일 수 있으므로, 종료 코드 0을 확인한 뒤에만 출력을 받아들이십시오. [런타임과 패키지](Runtimes-and-Packages-KO#cli)를 참고하십시오.

## 출처

- [ARCHITECTURE.md: 오류 및 텔레메트리 제약](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#error-and-telemetry-constraints)
- [API 개념](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/api-contract.md), [문제 해결](https://github.com/redact-secret/redact-secret/blob/main/docs/troubleshooting.md)
- 결정: [Bound whole-input operations by default](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-bound-whole-input-operations-by-default.md)
- 소스: [`error.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/error.rs), [`limits.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/limits.rs)
