# 보안 보증

🌐 [English](Security-Assurance) · **한국어**

시크릿(secret) 스캐너는 보호하려는 바로 그 데이터를 다루므로, 스캐너 자체가 공격 표면입니다. 이 페이지는 Redact Secret이 유출 경로, 장애 원인, 공급망 약점이 되지 않도록 하는 통제 수단을 정리합니다.

## 설계상 평문 노출 없음

- 탐지 결과(finding), 오류, 콜백, 진단 정보에는 메타데이터와 오프셋만 담깁니다([설계 원칙](Design-Principles-KO#평문은-라이브러리-밖으로-나가지-않음) 참고).
- 오류 메시지는 코드마다 고정된 문자열입니다. 사용자 콜백이 던진 예외는 그대로 전달하지 않고 대체합니다.
- 일치한 텍스트가 자신의 타입 이름이나 ID와 같은 탐지기 후보는 거부합니다. 메타데이터를 통해 평문을 몰래 빼낼 수 없게 하기 위해서입니다.
- 마스킹된 값을 재현하게 되는 플레이스홀더는 거부합니다.
- 증분 세션은 실패하거나 중단되면 보관 중인 평문을 폐기합니다.
- 적합성 픽스처와 벤치마크 보고서에는 일치한 값을 담을 수 있는 필드가 없으며, 스키마가 추가 키를 거부합니다.
- 코어와 바인딩은 **텔레메트리를 전혀 보내지 않습니다**.

## ReDoS 공격 표면 없음

코어는 **정규 표현식 엔진을 사용하지 않습니다**. 제공자 문법은 직접 작성한 작은 매처(`detectors/pattern.rs`)에서 실행됩니다. 리터럴 접두사, 허용된 문자 집합으로 이루어진 길이 제한 구간, 그리고 경계 검사로 구성됩니다. 문맥 기반 탐지기와 구조 기반 탐지기는 직접 작성한 파서입니다.

백트래킹이 없으므로 매칭 시간은 설계상 입력 크기에 선형입니다. 겹침 해소(overlap resolution)는 `O(n log n)`입니다.

이는 추론만이 아니라 근거로도 뒷받침됩니다. 모든 `adversarial` [적합성](Conformance-Contract-KO#특별한-보장) 픽스처는 바이트, 탐지 결과 수, 실행 시간 상한을 선언합니다. 초선형 폭증을 잡아내기 위해, 이 상한은 전체 입력 호출과 조각난 증분 호출 모두에서 검증됩니다.

계획 중인 선언형 규칙 세트도 이 특성을 유지합니다. 규칙은 같은 엔진이 매칭하는 데이터이며, 최소 접두사 길이 같은 방식으로 비용이 제한됩니다.

## 자원 사용 상한

- 전체 입력 호출은 기본적으로 64 MiB 또는 탐지 결과 50,000개를 넘으면 실패 시 차단(fail closed)합니다.
- 증분 세션은 입력, 버퍼, 토큰, 여러 줄 한도를 명시적으로 지정해야 합니다.
- 어댑터는 깊이, 너비, 문자열 길이, 전체 리프 수를 제한합니다.

[제한과 실패 모드](Limits-and-Failure-Modes-KO)를 참고하십시오.

## 메모리 안전성과 의존성

- 코어와 CLI 크레이트에서는 **`unsafe`가 금지되어 있으며**(`#![forbid(unsafe_code)]`), 워크스페이스 전체에서도 린트 정책으로 거부됩니다.
- **코어 크레이트는 외부 의존성이 전혀 없습니다.** 허용 의존성 목록이 비어 있고 워크스페이스 검사가 이를 강제합니다. 그래서 자체 패턴 엔진과 저장소에 포함된 유니코드 테이블을 함께 제공합니다.
- <strong>`cargo deny`</strong>가 워크스페이스 전체를 검사합니다. `wasm32`를 포함한 모든 릴리스 대상에서 yank된 크레이트가 없고, 알려진 보안 권고가 없으며, 명시적 라이선스 허용 목록을 지키는지 확인합니다.
- **코어에는 Cargo feature가 없으므로**, 어떤 빌드 설정도 동작을 바꿀 수 없습니다.

## 정적 분석 게이트

[OpenGrep](https://github.com/redact-secret/redact-secret/blob/main/sast/README.md)은 **필수 CI 게이트**입니다.

- **도구 버전과 규칙 세트를 하나로 고정합니다.** 바이너리와 규칙을 lock 파일로 고정하므로, 결과가 기여자의 로컬 설치에 좌우되지 않고 재현 가능합니다.
- **프로젝트 규칙**은 Bash, JavaScript, Python, Rust, TypeScript, YAML(CI 워크플로)을 다룹니다.
- **검토된 기준선이 있습니다.** 새 탐지 결과는 빌드를 실패시키고, 기존 결과는 개별적으로 확인 처리합니다.
- **릴리스 후보에는 검토된 리비전의 SAST 근거가 있어야 합니다.** 게이트 자체의 단위 테스트를 실행한 것은 인정되지 않습니다.

## 릴리스 검증

게시 전에 빌드된 모든 아티팩트는 [검증(qualification)](https://github.com/redact-secret/redact-secret/blob/main/docs/qualification.md)을 거칩니다.

- 각 아티팩트(Node 애드온 8개, 세 가지 브라우저 엔진의 WebAssembly, Cloudflare `workerd`, 플랫폼별 Python wheel, CLI 바이너리)는 깨끗한 설치 상태에서 전체 적합성 코퍼스를 실행합니다.
- Python wheel은 인덱스도, 소스 대체 경로도 없이 설치합니다. 이로써 Rust 툴체인이 몰래 필요하지 않았음을 입증합니다.
- 릴리스 워크플로는 빌드된 WebAssembly 아티팩트를 기본 패키지 이름으로 게시하기 전에 그 프로파일을 확인합니다.
- [지원 매트릭스 드리프트 게이트](Evidence-Tiers-and-Family-Qualification-KO#근거에서-문서까지)는 `stable`에서 조용히 후퇴하는 것을 막습니다.
- 게시에는 사람의 명시적 승인이 필요합니다. 태그는 모든 게시 작업과 레지스트리 설치 확인이 성공한 뒤에만 만들어지며, 실패한 실행을 포함한 모든 실행이 영구적인 릴리스 매니페스트를 남깁니다.

## 근거 위생

- 픽스처, 문서, 테스트, 이슈, 에이전트 컨텍스트에는 합성 값이나 폐기된 값만 들어갑니다. 실제로 유효한 자격 증명이 의심되면 비공개로 보고하며, 코퍼스에 추가하지 않습니다.
- 벤치마크 근거는 정제됩니다. 범위와 개수만 남기고, 원본 출력은 메모리에만 두며, 프로세스는 제한되고, 실패 출력은 표시하지 않습니다.

## 알려진 미해결 항목

[지연된 품질 백로그](https://github.com/redact-secret/redact-secret/blob/main/docs/audits/deferred-quality-backlog.md)가 릴리스를 막지 않는 공급망 및 CI 강화 항목을 추적합니다. 예시는 다음과 같습니다.

- provenance를 포함한 npm 신뢰 게시(trusted publishing)
- 남아 있는 유동적인 CI 입력 고정
- 정기적인 보안 권고 검토
- 명시적인 작업 타임아웃

이 항목들은 모르는 문제가 아니라, 알고 있고 추적 중인 문제입니다.

## 취약점 보고

[SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md#reporting-a-vulnerability)를 따르십시오. 공개 이슈에 실제 유효한 자격 증명을 절대 포함하지 마십시오.

## 출처

- [SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md), [sast/README.md](https://github.com/redact-secret/redact-secret/blob/main/sast/README.md), [qualification.md](https://github.com/redact-secret/redact-secret/blob/main/docs/qualification.md), [rust-workspace.md](https://github.com/redact-secret/redact-secret/blob/main/docs/rust-workspace.md), [`deny.toml`](https://github.com/redact-secret/redact-secret/blob/main/deny.toml)
- 소스: [`detectors/pattern.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/detectors/pattern.rs)
- 결정 기록: [Pin OpenGrep and establish a reviewed SAST baseline](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-10-pin-opengrep-and-establish-a-reviewed-sast-baseline.md), [Enforce OpenGrep in CI as a required gate](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-10-pin-opengrep-and-establish-a-reviewed-sast-baseline.md)
