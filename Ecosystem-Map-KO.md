# 생태계 구성

🌐 [English](Ecosystem-Map) · **한국어**

Redact Secret은 세 개의 저장소로 이루어집니다. 각 저장소는 역할이 분명하며, 정해진 방식으로 한 방향으로만 연결됩니다.

```mermaid
flowchart TB
    subgraph core["redact-secret (제품)"]
        direction LR
        RC["Rust 코어"] --> BIND["바인딩:<br/>Node, WebAssembly, Python, CLI"]
        CONF["적합성 코퍼스"] -.-> BIND
    end

    subgraph reg["레지스트리"]
        NPM[("npm")]
        CRATES[("crates.io")]
        PYPI[("PyPI")]
    end

    subgraph adapters["redact-secret-adapters"]
        AD["pino, OpenTelemetry,<br/>Python logging 어댑터"]
    end

    subgraph bench["redact-secret-benchmarks"]
        BM["벤치마크, 근거,<br/>알려진 공백 기록"]
    end

    core -- "동일 버전 동시 릴리스" --> reg
    reg -- "게시된 코어에 의존" --> AD
    NPM -- "게시된 패키지를 설치" --> BM
    BM -. "승격된 회귀 사례,<br/>고정된 지원 매트릭스" .-> core
```

## 세 저장소

| | [redact-secret](https://github.com/redact-secret/redact-secret) | [redact-secret-adapters](https://github.com/redact-secret/redact-secret-adapters) | [redact-secret-benchmarks](https://github.com/redact-secret/redact-secret-benchmarks) |
|---|---|---|---|
| **역할** | 제품: 탐지, 정책, 마스킹, 스트리밍 | 로깅 및 트레이싱 호스트를 코어에 연결 | 제품이 틀리거나 아직 입증되지 않은 부분을 찾음 |
| **담당** | Rust 코어, 바인딩, CLI, [적합성 코퍼스](Conformance-Contract-KO), 결정 기록 | 호스트 어댑터와 그 실패 시 차단(fail closed) 마커 및 순회 예산 | 탐색용 코퍼스, [근거 등급](Evidence-Tiers-and-Family-Qualification-KO), [알려진 공백 기록](Finding-Promotion-Lifecycle-KO), 지원 매트릭스 생성 |
| **의존 대상** | 런타임 의존성 없음(의존성 없는 코어) | *게시된* 코어 패키지 | *게시된* npm 패키지, 그리고 외부 바이너리로 실행하는 비교 스캐너 |
| **버전 관리** | 모든 패키지가 하나의 버전을 동시에 사용 | 패키지별로 독립적이며 호스트 릴리스를 따름 | 게시하지 않음 |
| **상태** | 공개 베타, `0.1.0-beta.5` | 베타, 아직 게시 전 | 운영 중이나 릴리스 게이트는 아님 |

## 패키지

### `redact-secret`에서 제공

모두 하나의 버전을 공유합니다([버전 관리](Versioning-and-Release-Status-KO) 참고).

| 레지스트리 | 패키지 | import / 명령 | 용도 |
|---|---|---|---|
| npm | `@redact-secret/core` | `import … from "@redact-secret/core"` | JavaScript API. `./common`은 더 작은 프로파일이고, `./node-stream`과 `./web-stream`은 스트림 어댑터입니다. |
| npm | `@redact-secret/wasm` | (의존성) | 브라우저, 엣지 런타임, Node 폴백용 WebAssembly 빌드 |
| npm | `@redact-secret/node-<platform>` × 8 | (선택적 의존성) | macOS, Windows, Linux glibc/musl용 네이티브 애드온, 각각 x64와 arm64 |
| crates.io | `redact-secret` | `use redact_secret::…` | Rust 코어 |
| crates.io | `redact-secret-cli` | `redact-secret` | 명령줄 도구 |
| PyPI | `redact-secret` | `import redact_secret` | Python 바인딩(abi3 wheel, CPython 3.10+) |

Rust 크레이트 디렉터리는 프로젝트의 이전 이름을 따라 아직 `crates/secret-scan-*`로 되어 있습니다. 게시되는 이름은 모두 `redact-secret`입니다.

### `redact-secret-adapters`에서 제공

| 레지스트리 | 패키지 | 호스트 |
|---|---|---|
| npm | `@redact-secret/adapter` | 공통 기반: 값 순회기와 Langfuse 방식 마스크 콜백용 `createMaskSecrets` |
| npm | `@redact-secret/adapter-pino` | pino `^10` |
| npm | `@redact-secret/adapter-otel` | OpenTelemetry `sdk-trace-base` `^2` |
| PyPI | `redact-secret-adapters` | 표준 라이브러리 `logging`, `[otel]`을 통한 OpenTelemetry |

아직 게시되지 않았습니다. [통합](Integrations-KO)을 참고하세요.

## 구성 요소의 연결 방식

**코어 → 레지스트리 → 어댑터.** 어댑터는 코어의 **공개되고 게시된** API만을 대상으로 빌드합니다. 이 API는 네 항목으로 된 계약입니다. `initialize()`, `scanAndRedact` 결과 형태, `finding.action`, 배열인 `findings`입니다. 그래서 호스트 SDK 릴리스가 코어 릴리스를 강제하는 일은 없으며, 어댑터를 깨뜨리는 코어 변경은 어댑터 CI에서 타입 오류로 드러납니다.

**레지스트리 → 벤치마크.** 벤치마크는 일반 사용자와 똑같은 방식으로 코어를 설치합니다. 따라서 모든 벤치마크 실행이 실제 설치 및 사용 테스트를 겸합니다. 벤치마크는 코어의 소스를 절대 import하지 않습니다.

**벤치마크 → 코어, 검토를 거쳐서만.** 탐지 결과는 [승격 수명주기](Finding-Promotion-Lifecycle-KO)를 통해 되돌아옵니다. 검토를 거친 결함은 코어 적합성 코퍼스의 최소한의 합성 픽스처가 되며, 벤치마크 코퍼스를 복사한 것이 되는 일은 없습니다. 계열별 근거는 **고정된** 지원 매트릭스 파일로 되돌아오며, 코어는 이를 문서로 렌더링하고 릴리스 시 검사합니다.

**코어 저장소에 남는 것.** 스트리밍(`node-stream`, `web-stream`)은 증분 새니타이저가 필요하므로 코어에 남습니다. MCP와 모델 컨텍스트 연결은 어댑터 패키지가 아니라 테스트를 거친 예제(`examples/mcp-redact`)로 유지합니다. 네 항목 계약 이상의 것에 의존하기 때문입니다.

## 문서 안내

| 찾는 내용 | 참고 문서 |
|---|---|
| 왜 이렇게 설계되었는지 | 이 위키: [철학](Design-Principles-KO), [동작 방식](Architecture-Overview-KO) |
| 계열별로 무엇을 지원하는지 | [지원 매트릭스](https://github.com/redact-secret/redact-secret/blob/main/docs/support-matrix.md)(자동 생성) |
| 언어별 API 세부 사항 | 코어 저장소 `docs/guides/`와 `docs/reference/` |
| 정확한 동작 | [`conformance/`](https://github.com/redact-secret/redact-secret/tree/main/conformance) 픽스처 |
| 특정 규칙이 존재하는 이유 | [결정 로그](Decision-Log-KO) |
| 벤치마크 결과와 방법론 | [벤치마크 저장소 `docs/`](https://github.com/redact-secret/redact-secret-benchmarks/tree/main/docs) |
| 어댑터 내부 구조 | [어댑터 ARCHITECTURE.md](https://github.com/redact-secret/redact-secret-adapters/blob/main/ARCHITECTURE.md) |
| 보안 문제 신고 | [SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md) |
