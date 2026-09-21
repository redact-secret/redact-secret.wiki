# 시작하기

🌐 [English](Getting-Started) · **한국어**

이 페이지는 런타임별로 설치부터 첫 마스킹까지 안내합니다. 더 자세한 내용은 저장소의 언어별 가이드를 참고하십시오: [JavaScript](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/javascript.md), [Python](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/python.md), [Rust](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/rust.md), [CLI](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/cli.md).

모든 예제는 합성 값을 사용합니다. 실제 자격 증명(credential)으로 테스트하지 마십시오.

## 설치

모든 패키지는 공개 베타입니다. 정확한 버전을 고정하십시오. npm의 `latest` 태그는 아직 beta.1을 가리킵니다.

```bash
npm install @redact-secret/core@0.1.0-beta.5
```

```bash
python -m pip install redact-secret==0.1.0b5
```

```bash
cargo add redact-secret@0.1.0-beta.5
```

```bash
cargo install redact-secret-cli --version 0.1.0-beta.5 --locked
```

Node의 사전 빌드 애드온과 Python wheel은 Rust 툴체인이 필요 없습니다. 지원 런타임과 플랫폼은 [런타임과 패키지](Runtimes-and-Packages-KO)를 참고하십시오.

## JavaScript (Node.js, 브라우저, Cloudflare Workers)

```ts
import { initialize, scanAndRedact } from "@redact-secret/core";

await initialize(); // required once, before any other call

const result = scanAndRedact("API_KEY=SYNTHETIC_REVOKED_CONTEXT_VALUE");
console.log(result.text);     // API_KEY=<SECRET_1>
console.log(result.findings); // [{ id: "finding-1", type: "contextual_secret", detector: "generic-token",
                              //    confidence: "high", action: "redact", start: 8, end: 39, ... }]
```

- `initialize()`는 Node에서는 네이티브 애드온을, 그 밖의 환경에서는 WebAssembly를 로드합니다. `artifact()`로 어느 쪽이 로드되었는지(`"addon"` 또는 `"wasm"`) 확인할 수 있습니다.
- 오프셋은 **원본** 입력 기준의 UTF-16 코드 유닛입니다.
- 브라우저에서는 패키지 export 조건을 따르고 `.wasm` 에셋을 `application/wasm`으로 제공하는 번들러가 필요합니다.

## Python

```python
import redact_secret

result = redact_secret.scan_and_redact("API_KEY=SYNTHETIC_REVOKED_CONTEXT_VALUE")
assert result.text == "API_KEY=<SECRET_1>"
```

초기화 호출은 필요 없습니다. 오프셋은 유니코드 코드 포인트이므로 `str` 인덱싱과 일치합니다.

## Rust

```rust
use redact_secret::{
    default_placeholder_formatter, scan_and_redact, DefaultPolicy, DetectorRegistry, SecretScanError,
};

fn main() -> Result<(), SecretScanError> {
    let registry = DetectorRegistry::with_built_in([])?; // build once, reuse
    let result = scan_and_redact(
        "API_KEY=SYNTHETIC_REVOKED_CONTEXT_VALUE",
        &registry,
        &DefaultPolicy,
        &default_placeholder_formatter,
    )?;
    assert_eq!(result.text(), "API_KEY=<SECRET_1>");
    Ok(())
}
```

오프셋은 UTF-8 바이트입니다. 이 크레이트는 런타임 의존성이 없습니다.

## CLI

```bash
redact-secret config.txt                     # check; exit 1 if anything is found
redact-secret --json config.txt              # machine-readable metadata report
redact-secret --redact log.txt > safe.txt    # sanitize to a new file
git diff --cached | redact-secret            # check a staged diff (use set -o pipefail)
```

종료 코드: `0`은 깨끗함, `1`은 무언가를 찾았음(검사 모드), `2`는 오류를 뜻합니다. CLI는 일치한 내용을 절대 출력하지 않습니다.

## 세 가지 연산

| 원하는 것 | 호출 |
|---|---|
| 탐지 결과(finding)만 필요, 예: 사용자에게 경고 | `scan` |
| 정제된 텍스트와 탐지 결과 | `scanAndRedact` / `scan_and_redact` |
| 같은 텍스트에 대해 앞서 실행한 `scan`의 탐지 결과로 나중에 마스킹 | `redact(input, findings)` |
| 조각으로 나뉘어 도착하는 텍스트 처리 | `createIncrementalSanitizer` / `IncrementalSanitizer` 또는 스트림 어댑터([증분 처리와 스트리밍](Incremental-and-Streaming-KO) 참고) |

## 첫날부터 제대로 해야 할 세 가지

1. **`block`은 예외를 던지지 않습니다.** `findings.some(f => f.action === "block")`을 확인하고 요청을 직접 거부하십시오.
2. **`warn`은 텍스트를 바꾸지 않습니다.** 기본 정책에서 신뢰도 medium인 탐지 결과는 보고되지만 제거되지 않습니다. 제거해야 한다면 더 엄격한 정책을 쓰십시오([정책과 프로파일 선택](Choosing-a-Policy-and-Profile-KO) 참고).
3. **오류가 나면 멈추십시오.** 스캔하지 않은 입력으로 절대 되돌아가지 마십시오.

다음: [안전한 통합 패턴](Safe-Integration-Patterns-KO)
