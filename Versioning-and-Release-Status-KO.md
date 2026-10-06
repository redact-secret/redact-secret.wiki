# 버전 관리와 릴리스 현황

🌐 [English](Versioning-and-Release-Status) · **한국어**

Redact Secret은 **공개 베타** 단계입니다. 모든 패키지가 `0.1.0-beta.N` 버전이며, 아직 안정(stable) 릴리스는 없습니다. 이 페이지는 버전이 어떻게 관리되는지, 무엇이 배포되었는지, `0.1.0` 안정 버전에 도달하려면 무엇이 필요한지 설명합니다.

배포된 각 버전의 공식 기록은 [릴리스 현황](https://github.com/redact-secret/redact-secret/blob/main/docs/releases/status.md)을 참고하십시오.

## 모든 패키지에 하나의 버전

모든 제품 패키지는 **하나의 SemVer 버전**, **하나의 소스 리비전**, **하나의 `v{version}` 태그**를 공유합니다.

| 레지스트리 | 패키지 |
|---|---|
| npm | `@redact-secret/core`, `@redact-secret/wasm`, `@redact-secret/node-<platform>` 애드온 8개 |
| crates.io | `redact-secret`, `redact-secret-cli` |
| PyPI | `redact-secret`: abi3 휠 8개와 sdist 1개 |

Python은 같은 버전을 PEP 440 형식으로 표기하므로 `0.1.0-beta.5`는 `0.1.0b5`가 됩니다.

버전을 함께 올리는(lockstep) 방식이므로 탐지 수정이 모든 언어에 동시에 반영됩니다. 또한 "npm의 beta.5"와 "PyPI의 beta.5"는 항상 똑같이 동작합니다. 이를 검증하는 것이 [적합성 계약](Conformance-Contract-KO)입니다.

아티팩트 하나를 배포했다고 제품이 릴리스된 것은 아닙니다. 모든 아티팩트가 배포되고 태그가 생성되어야 비로소 릴리스된 버전으로 간주합니다.

### 어댑터는 별도로 버전을 관리합니다

[어댑터 패키지](Integrations-KO)는 자체 버전을 가집니다. 코어가 아니라 호스트(pino, OpenTelemetry)의 변화에 맞춰 버전이 바뀝니다. 각 어댑터는 호환되는 코어 범위를 선언합니다. 예를 들어 `@redact-secret/core ^0.1.0-beta.4`입니다. 코어가 1.0 미만인 동안에는 어댑터도 1.0 미만에 머뭅니다.

## 배포된 버전

| 버전 | 날짜 | 주요 내용 |
|---|---|---|
| `0.1.0-beta.1` | 2026-09-11 | npm, crates.io, PyPI 전반에 걸친 첫 공개 아티팩트 세트. Rust 코어가 TypeScript 구현을 대체 |
| `0.1.0-beta.2` | 2026-09-13 | 잘못된 증분 입력이 종료 상태가 됨. 실행 가능한 브라우저/서버 안전 통합 예제 |
| `0.1.0-beta.3` | 2026-09-16 | SendGrid 탐지기. 보간 및 명령 치환 참조를 더 이상 탐지하지 않음 |
| `0.1.0-beta.4` | 2026-09-17 | 공급자 10곳(New Relic, Sentry, Grafana, Datadog, Twilio, Telegram, Discord, Atlassian, Notion, Google)의 탐지기 추가. pino와 Python logging 예제 수정 |
| `0.1.0-beta.5` | 2026-09-20 | 기본 전체 입력 제한(호환성 깨짐), 정밀도 수정 7건, `common` 프로파일, Node WebAssembly 대체 경로, musl 애드온, Cloudflare Workers |

전체 내용은 [CHANGELOG.md](https://github.com/redact-secret/redact-secret/blob/main/CHANGELOG.md)에 있습니다. `main`에 있는 미배포 작업에는 Pulumi 탐지기, 자동 생성된 지원 매트릭스, 신규 탐지기를 위한 근거 도착 체크리스트가 포함됩니다.

### npm dist-tag

| 태그 | 가리키는 버전 |
|---|---|
| `beta` | `0.1.0-beta.5` |
| `latest` | `0.1.0-beta.1` (갱신되지 않음) |

따라서 버전 없이 `npm install @redact-secret/core`를 실행하면 beta.1이 설치됩니다. 버전을 고정하거나 `@beta`를 사용하십시오.

### GitHub Releases

GitHub Release 페이지가 있는 버전은 beta.1뿐입니다. 이후 버전은 레지스트리에 모두 배포되고 태그도 생성되었으며, 저장소에 영구 릴리스 기록이 있습니다. 다만 릴리스 페이지는 만들어지지 않았습니다. 레지스트리 배포, 태그, GitHub Release 페이지는 각각 별개의 사실입니다.

## 베타 기간의 호환성

- **공개 API와 동작은 베타 사이에 바뀔 수 있습니다.** 예를 들어 beta.5는 기본 입력 제한을 추가해, 이전에 성공하던 호출이 실패하게 되었습니다. 호환성을 깨는 변경은 변경 로그의 "Breaking and compatibility changes" 항목에 나열됩니다.
- **탐지 동작은 릴리스마다 바뀝니다.** 정밀도 수정은 탐지 결과를 줄이고, 새 탐지기는 탐지 결과를 늘립니다. lockfile에 정확한 버전을 고정하고, 업그레이드 전에 변경 로그의 "Changed detection"과 "Reduced false positives" 항목을 읽으십시오.
- **보안 수정은 최신 베타에만 적용됩니다.** 업그레이드가 곧 수정입니다. 백포트나 응답 시간 약속은 없습니다.

## 릴리스 진행 방식

```mermaid
flowchart LR
    MAIN["리뷰를 거친 main"] --> RC["rc/VERSION 브랜치"]
    RC --> Q["아티팩트 검증<br/>+ SAST + 드리프트 게이트"]
    Q --> A{"사람의 명시적<br/>승인"}
    A -- 예 --> REL["Release 워크플로가<br/>모든 것을 배포"]
    REL -- 성공 --> TAG["주석 달린 vVERSION 태그<br/>+ 릴리스 매니페스트"]
    REL -- 부분 실패 --> REC["Reconcile Release<br/>드라이 런 후 누락분 채움"]
    REC --> TAG
    TAG --> BACK["릴리스 변경 사항을<br/>main에 다시 병합"]
```

- **릴리스 권한은 사람에게 있습니다.** 빌드 성공이나 이슈 종료는 승인이 아닙니다. 버전 선택, 태그 생성, 배포는 모두 테스트, API 리뷰, 변경 로그 리뷰를 거친 뒤 명시적 승인이 필요합니다.
- **한 번 빌드하고, 바로 그 아티팩트를 검증하고, 바로 그 아티팩트를 배포합니다.** 아티팩트 검증(qualification)은 실제로 배포될 아티팩트에 대해 적합성 코퍼스를 실행합니다.
- **모든 실행은 실패한 실행까지 포함해 영구 릴리스 매니페스트를 남깁니다.** 여기에는 소스 리비전, 코퍼스 식별 정보, 아티팩트 다이제스트, 레지스트리 상태가 담깁니다.
- **복구는 별도로 승인되는 워크플로입니다.** 부분 실패 후 `Release`를 다시 실행하면 이미 배포된 패키지와 충돌합니다. `Reconcile Release`는 누락된 것만 배포하고, 이미 존재하는 것은 해시로 검증합니다.

전체 절차는 [릴리스 런북](https://github.com/redact-secret/redact-secret/blob/main/docs/releasing.md)에 있습니다.

## `0.1.0` 안정 버전까지의 길

[v0.1.0 릴리스 준비 체크리스트](https://github.com/redact-secret/redact-secret/blob/main/docs/releases/release-readiness-v0.1.0.md)는 확인 가능한 릴리스 엔지니어링 기준 6가지를 제시합니다. beta.5 기준 현황은 다음과 같습니다.

| # | 기준 | 상태 |
|---|---|---|
| 1 | 모든 아티팩트에서 빌드, 검증, 배포된 다이제스트가 동일함 | 코드에서 수정됨. 실제 릴리스에서는 아직 입증되지 않음 |
| 2 | 매니페스트로 아티팩트 식별을 입증할 수 있음 | 코드에서 수정됨. 실제 환경에서는 아직 입증되지 않음 |
| 3 | 레지스트리 검증에 미탐이 없음 | 코드에서 수정됨. 실제 환경에서는 아직 입증되지 않음 |
| 4 | 복구 실행 없이 릴리스가 완료됨 | **충족하지 못함.** beta.5는 복구가 필요했음 |
| 5 | 복구 경로를 의도적으로 실행해 봄 | **충족하지 못함** |
| 6 | 실패한 실행을 포함한 모든 릴리스 실행이 영구 매니페스트를 기록함 | 코드에서 수정됨. 실제 환경에서는 아직 입증되지 않음 |

이 체크리스트는 릴리스 엔지니어링만 다룹니다. 탐지 성숙도는 [지원 매트릭스](Supported-Credentials-KO)로 별도 추적하며, 2026-09-21에 벤치마크 저장소에서 처음으로 3개 계열이 `stable`에 도달했습니다. 체크리스트도, 이 페이지도 릴리스를 승인하지 않습니다.

## 출처

- [릴리스 현황](https://github.com/redact-secret/redact-secret/blob/main/docs/releases/status.md), [릴리스 런북](https://github.com/redact-secret/redact-secret/blob/main/docs/releasing.md), [CHANGELOG.md](https://github.com/redact-secret/redact-secret/blob/main/CHANGELOG.md)
- [v0.1.0 릴리스 준비 체크리스트](https://github.com/redact-secret/redact-secret/blob/main/docs/releases/release-readiness-v0.1.0.md), [beta.5 회고](https://github.com/redact-secret/redact-secret/blob/2816897f96c405c3eb8c87a0c70eba5df273c121/docs/audits/beta5-release-retrospective.md)
- [SECURITY.md: 지원 버전](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md#supported-versions)
- 결정: [Release bindings in lockstep](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-release-bindings-in-lockstep.md)
