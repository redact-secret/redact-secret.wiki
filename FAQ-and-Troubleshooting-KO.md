# FAQ와 문제 해결

🌐 [English](FAQ-and-Troubleshooting) · **한국어**

## 탐지

### 토큰이 탐지되지 않는 이유는 무엇입니까?

가능성이 높은 순서대로 확인하십시오.

1. **지원되는 계열입니까?** [지원 매트릭스](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix.md)에서 확인하십시오. 많은 공급자가 여러 토큰 계열을 가지고 있으며, 그중 일부만 지원됩니다([알려진 공백](Known-Gaps-KO) 참고).
2. **값이 온전합니까?** 잘리거나, 줄이거나, 형식이 바뀐 값은 엄격한 문법에 맞지 않습니다. `ghp_abc…`처럼 표기한 문서나 여러 줄에 걸쳐 줄바꿈된 키가 그 예입니다.
3. **다른 텍스트에 붙어 있습니까?** 공급자 문법은 양쪽에 경계가 있어야 합니다. 추가 문자가 붙은 `xghp_…`나 `ghp_…abc`는 일치하지 않습니다.
4. **인코딩되어 있습니까?** Base64, 퍼센트 인코딩, 이스케이프 시퀀스는 디코딩하지 않습니다([비목표](Non-Goals-and-Limitations-KO#입력을-디코딩하거나-정규화folding하지-않습니다) 참고).
5. **맥락 없이 무작위처럼 보이는 값뿐입니까?** 엔트로피만으로는 탐지 결과(finding)가 생성되지 않습니다. 인식되는 이름(`api_key=…`) 뒤에 두면 맥락 기반으로 탐지됩니다.
6. **이름이 그냥 `token`입니까?** 단독 이름 `token`은 의도적으로 무시합니다. `access_token`, `api_key`, `secret`, `password` 같은 이름은 동작합니다.
7. **`common` 프로파일을 사용하고 있습니까?** 이 프로파일은 단독 공급자 토큰을 탐지하지 않습니다([정책과 프로파일 선택](Choosing-a-Policy-and-Profile-KO#탐지기-프로파일) 참고).

어느 것에도 해당하지 않으면 **합성** 재현 예제와 함께 보고해 주십시오([보고](#문제-보고) 참고).

### 일반 텍스트가 탐지된 이유는 무엇입니까?

대개 자격 증명처럼 보이는 이름 뒤에 같은 줄에서 값이 이어지는 경우입니다. 문서 속 `password: see the vault`가 그 예입니다. 기본 정책은 이런 경우를 `warn`으로 보고하고 텍스트는 그대로 둡니다. 이는 [받아들인 트레이드오프](Tradeoff-Philosophy-KO#재현율-우선-산문-속-password)입니다. 약한 실제 비밀번호도 같은 형태이기 때문입니다.

오탐(false positive)이 경고가 아니라 **마스킹**되었다면 더 심각한 문제입니다. 보고해 주십시오.

### 키가 실제로 유효한지 확인합니까?

아닙니다. 라이브러리는 네트워크 I/O를 전혀 하지 않습니다. 탐지 결과는 텍스트가 해당 유형의 자격 증명처럼 *보인다*는 뜻입니다([비목표](Non-Goals-and-Limitations-KO#비목표) 참고).

### 결과가 비어 있습니다. 텍스트가 안전한 것입니까?

반드시 그렇지는 않습니다. 결과가 비어 있다는 것은 이 버전과 프로파일에서 지원하는 문법에 일치하는 것이 없었다는 뜻일 뿐입니다. 안전을 보증하는 인증서가 아닙니다.

## 동작

### `block` 탐지 결과가 나왔는데 예외가 발생하지 않았습니다.

설계상 그렇습니다. `block`은 애플리케이션이 집행해야 할 판정입니다. 해당 범위는 치환되지만 호출은 정상적으로 반환됩니다. `findings.some(f => f.action === "block")`을 확인하십시오.

### 일부 탐지 결과가 마스킹된 텍스트에 그대로 남아 있습니다.

그 탐지 결과의 액션이 `warn` 또는 `allow`이기 때문입니다. 이 액션들은 텍스트를 바꾸지 않습니다. 제거가 필요하다면 더 엄격한 정책을 사용하십시오([정책과 프로파일 선택](Choosing-a-Policy-and-Profile-KO) 참고).

### 오프셋이 마스킹된 텍스트와 맞지 않습니다.

오프셋은 항상 **원본 입력**을 기준으로 합니다. 마스킹은 길이를 바꿉니다.

### 같은 텍스트인데 Python과 JavaScript에서 오프셋이 다릅니다.

각 런타임은 고유한 단위로 셉니다. Python은 코드 포인트, JavaScript는 UTF-16 코드 유닛, Rust와 CLI는 UTF-8 바이트입니다. 선택되는 구간은 같습니다([오프셋과 유니코드](Offsets-and-Unicode-KO) 참고).

### 두 청크에 걸쳐 나뉜 시크릿이 유출되었습니다.

청크를 각각 독립적으로 스캔했을 가능성이 높습니다. 증분 세션이나 스트림 어댑터를 사용하십시오([증분 처리와 스트리밍](Incremental-and-Streaming-KO) 참고).

### `append`가 빈 텍스트를 반환했습니다.

정상입니다. 세션이 아직 자격 증명의 일부로 판명될 수 있는 텍스트를 보류하고 있는 것입니다. 안전해지면, 또는 `finalize()` 시점에 출력됩니다.

### 직접 만든 탐지기를 추가할 수 있습니까?

- **Rust:** 가능합니다. `Detector` 트레이트와 `DetectorRegistry`를 사용합니다.
- **JavaScript, Python, CLI:** 아직 불가능합니다. 사용자 정의 탐지기 콜백은 의도적으로 바인딩 경계 너머로 노출하지 않습니다. 계획된 방향은 선언형 규칙 세트입니다. 그 계약은 승인되었고 구현도 시작되었지만 아직 사용할 수는 없습니다.

그동안에는 사용자 정의 **정책**으로 액션을 바꿀 수는 있지만 탐지를 추가할 수는 없습니다.

## 오류

| 코드 | 확인할 사항 |
|---|---|
| `NOT_INITIALIZED` (JS) | 다른 호출보다 먼저 `await initialize()`를 실행했는지 |
| `INITIALIZATION_FAILED` (Node) | Node 20/22/24인지, 선택적 의존성이 제거되지 않았는지, 패키지 버전이 서로 일치하는지, 진입점(`core` 대 `core/common`)이 설치된 아티팩트와 맞는지 |
| `INITIALIZATION_FAILED` (browser) | 번들러가 브라우저 조건을 따르는지, `.wasm` 에셋이 예상 URL에서 `application/wasm`으로 제공되는지, 버전과 프로파일이 일치하는지 |
| Node가 `"addon"` 대신 `"wasm"`으로 실행됨 | 일치하는 `@redact-secret/node-<platform>` 패키지가 설치되지 않았거나(예: 선택적 의존성을 건너뜀) 애드온 로드에 실패했습니다. 대체 경로로 여전히 동작합니다. |
| `UNPAIRED_SURROGATE` (JS) | 상류의 문자열 처리를 수정하십시오. 입력에 잘못된 단독 서로게이트가 있습니다. |
| `INPUT_LIMIT_EXCEEDED` / `FINDING_LIMIT_EXCEEDED` | 64 MiB 또는 탐지 결과 50,000개를 넘었습니다. `limits`를 명시적으로 올리거나 입력을 증분 처리하십시오. |
| `TOKEN_LIMIT_EXCEEDED` | 증분 세션이 압축된 코드처럼 끊김 없이 매우 긴 줄을 만났습니다. `max_token_bytes`를 올리고 `minimum_buffered_bytes`로 버퍼 크기를 산출하십시오. |
| `INVALID_LIMITS` | 세션 제한이 없거나 0이거나, 버퍼가 `minimum_buffered_bytes(token, multiline)`보다 작습니다 |
| `INVALID_STATE` | 세션이 이미 종료, 중단 또는 실패 상태입니다. 새 세션을 만드십시오. |
| `INVALID_FINDINGS` | `redact`에 전달한 탐지 결과가 서로 겹치거나, 범위를 벗어나거나, 다른 텍스트에서 나온 것입니다 |
| `INVALID_PLACEHOLDER` | 포매터 출력이 비어 있거나, 256바이트를 넘거나, 마스킹된 값을 그대로 재현합니다 |
| `POLICY_FAILURE` / `PLACEHOLDER_FAILURE` | 콜백에서 예외가 발생했습니다. 라이브러리는 원래 예외를 의도적으로 숨기므로 합성 입력으로 디버깅하십시오. |
| CLI 종료 코드 `2` | 고정된 stderr 메시지를 읽으십시오. 부분 출력은 모두 폐기하십시오. |

오류 메시지에는 입력이나 로더 세부 정보가 절대 포함되지 않습니다. 의도된 설계이므로 입력을 로그로 남기지 말고 설치 상태와 합성 재현으로 진단하십시오. 전체 목록은 [제한과 실패 모드](Limits-and-Failure-Modes-KO#오류-코드)에 있습니다.

## 설치

### `npm install @redact-secret/core`로 오래된 버전이 설치되었습니다.

npm의 `latest` 태그는 여전히 beta.1을 가리킵니다. `@redact-secret/core@beta`를 설치하거나 `0.1.0-beta.5`로 고정하십시오.

### Alpine, Bun, Deno, Cloudflare Workers에서 동작합니까?

- **Alpine (musl):** beta.5부터 네이티브 애드온으로 동작합니다.
- **Bun과 Deno:** WebAssembly 대체 경로로 동작합니다.
- **Cloudflare Workers:** 지원합니다.
- **Vercel Edge:** 지원하지 않습니다.

[런타임과 패키지](Runtimes-and-Packages-KO)를 참고하십시오.

### pino와 OpenTelemetry 어댑터는 어디에 있습니까?

[redact-secret-adapters](https://github.com/redact-secret/redact-secret-adapters)에 있으며 아직 배포되지 않았습니다. 배포되기 전까지는 코어 저장소의 `examples/` 디렉터리에 테스트된 참조 코드가 있습니다.

## 문제 보고

- **누락되거나 잘못된 탐지:** 최소한의 **합성** 재현 예제, 런타임과 버전, 기대한 탐지 결과(유형과 범위)를 담아 이슈를 등록하십시오. 실제 자격 증명, 일치한 출력, 스캐너 원시 출력은 절대 붙여 넣지 마십시오.
- **보안 취약점:** [SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md#reporting-a-vulnerability)를 따르십시오. 실수로 보고서에 유효한 자격 증명이 들어갔다면 먼저 해당 자격 증명을 교체한 뒤 비공개로 보고하십시오.

## 출처

- [문제 해결](https://github.com/redact-secret/redact-secret/blob/main/docs/troubleshooting.md), [탐지 범위와 한계](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/detection.md), [JavaScript 가이드](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/javascript.md)
