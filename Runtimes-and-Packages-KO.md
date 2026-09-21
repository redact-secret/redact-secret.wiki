# 런타임과 패키지

🌐 [English](Runtimes-and-Packages) · **한국어**

모든 인터페이스는 같은 Rust 코어를 실행합니다. 바인딩은 값, 범위, 오류를 변환할 뿐이며, 자체 탐지기를 가진 바인딩은 없습니다. 아래 내용은 `0.1.0-beta.5` 기준입니다.

## 패키지

모든 패키지는 하나의 lockstep 버전과 하나의 `v{version}` 태그를 공유합니다.

| 레지스트리 | 패키지 | 용도 |
|---|---|---|
| npm | `@redact-secret/core` | Node.js와 브라우저용 JavaScript API |
| npm | `@redact-secret/wasm` | WebAssembly 빌드(브라우저, 엣지, Node 폴백). `common` 프로파일은 `./common` |
| npm | `@redact-secret/node-<platform>` | 네이티브 N-API 애드온. 선택적 의존성으로 자동 설치됩니다 |
| crates.io | `redact-secret` | Rust 코어 라이브러리 |
| crates.io | `redact-secret-cli` | `redact-secret` 명령 |
| PyPI | `redact-secret` (임포트는 `redact_secret`) | Python 바인딩. beta.5는 `0.1.0b5`로 표기합니다 |

> npm의 `latest` 태그는 아직 beta.1을 가리킵니다. `@redact-secret/core@beta`로 설치하거나 정확한 버전을 고정하십시오. [릴리스 현황](https://github.com/redact-secret/redact-secret/blob/main/docs/releases/status.md)을 참고하십시오.

## 런타임 지원

| 런타임 | 로드 방식 | 범위 단위 | 상태 |
|---|---|---|---|
| Node.js 20, 22, 24 | 네이티브 애드온: macOS, Windows, Linux glibc 및 musl, 각각 x64와 arm64 | UTF-16 코드 유닛 | 지원 |
| 그 밖의 플랫폼의 Node.js, 또는 애드온 로드 실패 시 | WebAssembly 빌드로 폴백. `artifact()`가 `"wasm"`을 보고 | UTF-16 코드 유닛 | 지원 |
| 브라우저(Chromium, Firefox, WebKit) | WebAssembly | UTF-16 코드 유닛 | 지원 |
| Cloudflare Workers (`workerd`) | 전용 `workerd` export 조건을 통한 WebAssembly | UTF-16 코드 유닛 | 지원 |
| Vercel Edge | — | — | **미지원** (아래 참고) |
| CPython 3.10+ | abi3 휠: manylinux, musllinux, macOS, Windows, 각각 x64와 arm64 | 유니코드 코드 포인트 | 지원. 소스 빌드에는 Rust가 필요 |
| Rust 1.88+ (MSRV) | 크레이트 직접 사용 | UTF-8 바이트 | 지원 |
| CLI | 네이티브 바이너리: macOS, Windows, Linux glibc, 각각 x64와 arm64 | UTF-8 바이트 | 지원. musl 빌드 없음 |

**범위 단위는 의도적으로 런타임마다 다릅니다.** 각 바인딩은 호스트 언어가 문자열을 인덱싱하는 단위로 오프셋을 보고하므로 `text.slice(start, end)`가 네이티브 방식 그대로 동작합니다. 선택되는 구간은 모든 런타임에서 동일하며 숫자만 다릅니다. [오프셋과 유니코드](Offsets-and-Unicode-KO)를 참고하십시오.

### JavaScript가 아티팩트를 고르는 방식

```mermaid
flowchart TD
    I["await initialize()"] --> C{"패키지 export<br/>조건"}
    C -- node --> A{"일치하는 네이티브 애드온이<br/>설치되어 있고 로드 가능한가?"}
    A -- 예 --> AD["네이티브 애드온<br/>artifact() = addon"]
    A -- 아니요 --> WF["WebAssembly 폴백<br/>artifact() = wasm"]
    C -- browser --> WB["WebAssembly<br/>글루 코드가 가져옴"]
    C -- workerd --> WW["WebAssembly<br/>번들러가 컴파일한 모듈"]
    AD --> P{"버전과 프로파일이<br/>엔트리 포인트와 일치하는가?"}
    WF --> P
    WB --> P
    WW --> P
    P -- 예 --> OK(["준비 완료"])
    P -- 아니요 --> ERR(["INITIALIZATION_FAILED"])
```

Vercel Edge는 `browser` 조건으로 해석되지만 그곳에서는 초기화가 실패합니다(아래 참고).

**JavaScript는 항상 `await initialize()`를 먼저 호출합니다.** 네이티브 애드온이 있는 Node에서는 사실상 아무 일도 하지 않습니다. 그래도 공통 계약에 포함해 두어 애플리케이션 코드가 모든 런타임에서 수정 없이 동작하고, 로드 실패가 한곳에서 드러나게 합니다.

### Vercel Edge를 지원하지 않는 이유

Vercel의 레퍼런스 Edge 엔진(`@edge-runtime/vm`)은 ES 모듈 로더 없이 클래식 스크립트를 평가합니다. 코드가 실행되기 전에 `.wasm` 모듈을 포함한 모든 임포트를 Vercel의 빌드 도구가 인라인해야 합니다. 패키지는 이 단계를 제어하거나 검증할 수 없습니다. 실제 Vercel 프로덕션 빌드가 동작하는 것을 확인한 사람이 없으므로 프로젝트는 지원을 주장하지 않습니다. 결정 기록(ADR) [Verify edge runtimes](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-verify-edge-runtimes.md)를 참고하십시오.

## CLI

```bash
redact-secret config.txt              # check a file
redact-secret --json config.txt       # JSON metadata report
redact-secret --redact input.txt > sanitized.txt
```

| 종료 코드 | 검사 모드 | redact 모드 |
|---|---|---|
| 0 | 탐지 결과 없음 | 출력 기록됨 |
| 1 | `warn`과 `allow`를 포함해 탐지 결과가 하나 이상 | — |
| 2 | 사용법, 읽기, UTF-8, 제한, 쓰기 실패 | 실패. 출력이 일부만 기록되었을 수 있음 |

CLI는 매칭된 내용을 절대 출력하지 않습니다. 디렉터리를 순회하지 않으며 파일을 제자리에서 수정하지도 않습니다. 파이프라인에서 stdin을 사용할 때는 `set -o pipefail`을 켜고 종료 코드 0을 확인한 뒤에만 출력을 받아들이십시오. [CLI 가이드](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/cli.md)를 참고하십시오.

## 제공하지 않는 것

- Go 바인딩 또는 안정적인 C ABI
- 순수 Python 또는 순수 JavaScript 탐지기 폴백. Node는 대신 같은 코어의 WebAssembly 빌드를 사용합니다.
- Python 또는 CLI의 `common` 프로파일
- musl CLI 바이너리

## 출처

- [README: 아키텍처 한눈에 보기](https://github.com/redact-secret/redact-secret/blob/main/README.md#architecture-at-a-glance)
- [ARCHITECTURE.md: 런타임 인터페이스와 범위 단위](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#runtime-surfaces-and-range-units)
- [Python 패키징](https://github.com/redact-secret/redact-secret/blob/main/docs/python-packaging.md), [Rust 워크스페이스](https://github.com/redact-secret/redact-secret/blob/main/docs/rust-workspace.md)
- 결정: [Define runtime bindings](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-define-runtime-bindings.md), [Node WebAssembly fallback](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-add-node-webassembly-fallback.md), [musl Node addons](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-publish-musl-node-addon-packages.md), [Verify edge runtimes](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-verify-edge-runtimes.md)
