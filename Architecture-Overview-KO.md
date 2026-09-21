# 아키텍처 개요

🌐 [English](Architecture-Overview) · **한국어**

탐지, 겹침 해소(overlap resolution), 정책 평가, 마스킹, 증분 새니타이즈는 모두 하나의 Rust 크레이트에 들어 있습니다. 나머지는 모두 그 위에 얹힌 얇은 표면입니다.

```mermaid
flowchart TB
    subgraph hosts["호스트 표면"]
        JS["JavaScript<br/>@redact-secret/core"]
        PY["Python<br/>redact_secret"]
        RS["Rust<br/>redact_secret 크레이트"]
        CLI["CLI<br/>redact-secret"]
    end

    JS --> NAPI["Node.js<br/>N-API 애드온"]
    JS --> WASM["브라우저, 엣지, Node 폴백<br/>WebAssembly"]
    PY --> PYO3["PyO3 확장"]

    subgraph CORE["crates/secret-scan-core"]
        direction LR
        D["탐지"] --> O["겹침 해소"] --> P["정책"] --> R["마스킹"]
    end

    NAPI --> CORE
    WASM --> CORE
    PYO3 --> CORE
    RS --> CORE
    CLI --> CORE
    CORE --> OUT["안전한 텍스트 + 안전한 메타데이터"]

    CONF[("conformance/<br/>공유 계약")] -. "모든 표면이 통과해야 함" .-> CORE
```

## 구성 요소

| 경로 | 역할 | 배포 이름 |
|---|---|---|
| `crates/secret-scan-core` | 표준 탐지기, 겹침 해소, 정책, 마스킹, 증분 새니타이저 | `redact-secret` (crates.io) |
| `crates/secret-scan-cli` | 인자, 파일, 표준 스트림, 보고서 형식, 종료 코드 | `redact-secret-cli` (crates.io) |
| `bindings/node` | Node.js용 N-API 변환 | `@redact-secret/node-<platform>` (패키지 8개) |
| `bindings/wasm` | 브라우저, 엣지, Node 폴백을 위한 `wasm-bindgen` 변환 | `@redact-secret/wasm` |
| `bindings/python` | PyO3 확장 | `redact-secret` (PyPI) |
| `packages/javascript` | 로드 시점에 알맞은 아티팩트를 고르는 타입 지정 JavaScript API 하나 | `@redact-secret/core` |
| `conformance/` | 모든 표면이 통과해야 하는 언어 중립 픽스처 | 저장소 계약 |
| `assessment/` | 언어 간 평가 프로토콜 | 저장소 프로토콜(릴리스 게이트 아님) |

크레이트 디렉터리에는 아직 예전 이름인 `secret-scan`이 남아 있습니다. 배포되는 이름은 `redact-secret`입니다.

## 바인딩이 하는 일과 하지 않는 일

바인딩(binding)은 다음을 합니다.

- 호스트 문자열을 UTF-8로 변환하고, 범위를 호스트 고유 단위로 되돌립니다([오프셋과 유니코드](Offsets-and-Unicode-KO) 참고)
- 코어 오류를 같은 고정 코드를 가진 호스트 고유의 예외로 매핑합니다
- 호스트의 정책 및 플레이스홀더 콜백을 안전한 메타데이터와 함께 호출합니다
- 스트림 배압(backpressure), 취소, 모듈 로딩 같은 호스트 쪽 관심사를 처리합니다

바인딩은 다음을 절대 하지 않습니다.

- 탐지기를 구현하거나 조정하기
- 전달받은 입력 외의 평문을 호스트 콜백에 넘기기
- 텔레메트리, I/O, 입력 캐싱 추가하기

이것이 [단일 구현 원칙](Design-Principles-KO#단일-구현)입니다. 동작은 Rust 코어에서만 바뀔 수 있고, [적합성 계약](Conformance-Contract-KO)이 모든 표면의 동작이 일치함을 증명합니다.

## 확장 지점

| 확장 | Rust | JavaScript | Python | CLI |
|---|---|---|---|---|
| 사용자 정의 정책 | `Policy` 트레이트 | `policy` 옵션 | `policy=` | — |
| 사용자 정의 플레이스홀더 포매터 | `PlaceholderFormatter` 트레이트 | `placeholderFormatter` 옵션 | `formatter=` | — |
| 사용자 정의 탐지기 | `Detector` 트레이트 + `DetectorRegistry` | — | — | — |
| 선언형 규칙 집합 | 진행 중, 아직 사용 불가 | 동일 | 동일 | 동일 |

사용자 정의 탐지기 콜백은 의도적으로 FFI 경계 너머에 제공하지 않습니다. 그렇게 하면 모든 후보마다 평문을 호스트 코드에 넘기게 되고, 언어별로 탐지 동작이 달라질 수 있기 때문입니다.

Rust 이외 언어에서 확장하는 공식 경로는 **선언형 규칙 집합**입니다. 이는 코어가 자체 선형 시간 패턴 엔진으로 파싱하고 매칭하는 데이터이며, 비용 상한이 있습니다. 계약은 승인되었습니다. 첫 단계인 내부 파서는 `main`에 들어가 있습니다(#556). 아직 이를 사용하는 곳은 없고, 호출자에게 노출되지도 않습니다. 파싱된 규칙 집합으로 탐지기를 만드는 작업은 #495에서 추적합니다. [Define a declarative detector ruleset contract](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-define-declarative-detector-ruleset-contract.md)를 참고하세요.

모든 확장은 샌드박스가 아니라 신뢰된 프로세스 내부 코드입니다([신뢰 모델](Trust-Model-KO#라이브러리가-신뢰하는-대상) 참고).

## 탐지기 프로파일

내장 탐지기는 두 개의 내부 팩으로 나뉩니다.

- **`common`:** 구조적 탐지기와 문맥 탐지기입니다. 개인 키, JWT, `otpauth://` URI, 연결 URI, `Bearer` 헤더, 문맥상 할당을 다룹니다.
- **`provider`:** 발급자별 탐지기 전부입니다.

`full` 프로파일(모든 곳의 기본값)은 두 팩을 모두 포함합니다. `common` 프로파일은 첫 번째 팩만 포함합니다.

더 작은 프로파일의 크기는 Cargo 기능 플래그가 아니라 자기 레지스트리 생성자만 링크하는 방식으로 줄어듭니다. 각 탐지기는 두 프로파일에서 똑같이 동작합니다. JavaScript는 `common`을 `@redact-secret/core/common`에서, Rust는 `DetectorRegistry::with_common_built_in`으로 제공합니다. Python과 CLI는 `full`만 지원합니다.

어떤 것을 고를지는 [정책과 프로파일 선택](Choosing-a-Policy-and-Profile-KO)을 참고하세요.

## 설계를 결정하는 빌드 제약

- **코어에는 Cargo 기능이 없습니다.** 동작은 크레이트를 어떻게 컴파일했는지에 절대 좌우되지 않습니다.
- **`unsafe`는 금지됩니다.** 코어와 CLI 모두 해당합니다.
- **유니코드 데이터를 위한 런타임 의존성이 없습니다.** 보이지 않는 문자 테이블은 고정된 UCD 버전에서 생성되어 저장소에 커밋됩니다.
- **선형 시간 패턴 매칭.** 탐지기는 백트래킹이 없는 직접 작성한 엔진(`detectors/pattern.rs`)을 사용하므로 ReDoS 공격 표면이 없습니다.
- **MSRV:** Rust 1.88.

## 출처

- [ARCHITECTURE.md: System topology, Public API and extension boundary, Detector profiles](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#system-topology)
- [Rust 워크스페이스 정책](https://github.com/redact-secret/redact-secret/blob/main/docs/rust-workspace.md)
- 결정 기록: [Adopt a Rust-core monorepo](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-adopt-rust-core-monorepo.md), [Define runtime bindings](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-define-runtime-bindings.md), [Detector profile and pack contract](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-18-define-detector-profile-and-pack-contract.md)
