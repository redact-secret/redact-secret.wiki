# 설계 원칙

🌐 [English](Design-Principles) · **한국어**

이 원칙들은 대부분의 설계 질문을 논쟁이 시작되기 전에 결정합니다. 제안된 변경이 어느 원칙과 충돌한다면, 그 변경에는 우회책이 아니라 결정 기록(ADR)이 필요합니다. 공식 문구는 [ARCHITECTURE.md](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md)와 [SECURITY.md](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md)를 참고하세요.

## 결정적이며 부수 효과가 없음

같은 입력, 탐지기 프로파일, 정책은 어떤 런타임에서든 항상 같은 탐지 결과와 같은 마스킹된 텍스트를 만듭니다.

코어는 네트워크나 파일 시스템 접근, 환경 변수 조회, 텔레메트리, 시크릿 저장, 모델 호출, UI 작업을 하지 않습니다. Rust 크레이트에는 동작을 바꾸는 Cargo feature가 없으며, 코어와 CLI에서는 `unsafe`가 금지됩니다.

**이유:** 브라우저, Lambda, CI 작업에서 서로 다르게 동작하는 탐지기는 추론할 수도 테스트할 수도 없습니다. 부수 효과가 없기 때문에 하나의 라이브러리가 이 모든 곳에서 실행될 수 있습니다. 실시간 자격 증명 검증이나 규칙 업데이트처럼 I/O가 필요한 기능은 코어 밖에 둡니다.

**결과:** 라이브러리는 자격 증명이 실제로 유효한지 결코 알 수 없습니다. 탐지 결과(finding)는 "이것이 자격 증명처럼 보인다"는 뜻이지 "이 자격 증명이 동작한다"는 뜻이 아닙니다.

## 평문은 라이브러리 밖으로 나가지 않음

탐지 결과에는 유형, 탐지기, 신뢰도, 액션, 원본 입력 범위가 담깁니다. 일치한 값은 절대 담기지 않습니다. 같은 규칙이 오류(고정된 형태이며 입력을 포함하지 않음)에도, 정책 콜백, 플레이스홀더 포매터, 적합성 픽스처, 스냅샷, 진단 정보에도 적용됩니다.

**이유:** 시크릿 스캐너 자체가 유출 경로가 될 수 있습니다. 탐지 결과에 일치한 텍스트가 들어 있다면, 탐지 결과를 로그로 남기는 모든 사용자가 라이브러리가 방금 잡아낸 시크릿을 다시 유출하게 됩니다.

**결과:** 무엇이 탐지되었는지 사용자에게 보여 주려는 호출자는 범위를 이용해 원본 입력을 직접 잘라내야 합니다. 이렇게 하면 평문을 다루겠다는 결정이 호출자의 코드에 드러난 채로 남습니다.

## 탐지와 정책의 분리

탐지는 "이 범위는 무엇으로 보이는가?"에 답합니다. 정책은 "이것을 어떻게 처리해야 하는가?"에 답하며 `allow`, `warn`, `redact`, `block` 중 하나를 고릅니다. 정책은 변경 불가능한 탐지 결과 메타데이터만 볼 뿐 입력은 절대 보지 못합니다.

겹침 해소는 호출자의 정책이 아니라 기본 액션 분류를 고정된 정렬 키로 사용합니다. 따라서 정책을 더 엄격하게 하든 느슨하게 하든 탐지 결과가 어떻게 처리되는지만 바뀔 뿐, 어떤 탐지 결과가 선택되는지는 바뀌지 않습니다.

**이유:** 브라우저와 서버는 동일한 탐지 결과에 대해 서로 다른 액션을 원합니다([신뢰 모델](Trust-Model-KO) 참고). 둘을 분리해 두면 탐지기의 정밀도 수정이 집행 방식을 몰래 바꾸는 일도, 정책 변경이 탐지를 몰래 바꾸는 일도 없습니다.

## 재현율보다 정밀도

탐지에는 구조적 또는 문맥적 근거가 필요합니다. 엄격한 접두사, 정확하거나 범위가 정해진 길이, 지원되는 URI 스킴, 이름이 붙은 할당이 그 근거입니다. 플레이스홀더, 템플릿, 참조 값은 명시적으로 제외합니다.

엔트로피는 보조 신호일 뿐입니다. 무작위처럼 보이는 텍스트만으로는 결코 탐지 결과가 되지 않으며, `token`이라는 이름 하나만 있는 경우는 의도적으로 무시합니다.

**이유:** 마스킹 도구는 사람과 프로그램이 의존하는 텍스트를 다시 씁니다. 과도한 마스킹은 로그를 망가뜨리고, 설정을 깨뜨리며, 사용자가 경고를 무시하도록 길들입니다. 부수 피해를 알 수 없는 넓은 탐지기보다 놓치는 부분이 문서화된 좁은 탐지기가 낫습니다.

**결과:** 잘렸거나, 짧거나, 새롭거나, 지원되지 않는 자격 증명 형식은 놓칠 수 있습니다. 이런 미탐(false negative)은 숨기지 않고 문서화합니다([비목표와 한계](Non-Goals-and-Limitations-KO)와 [알려진 공백](Known-Gaps-KO) 참고). 이 트레이드오프를 사례별로 어떻게 결정하는지는 [트레이드오프 철학](Tradeoff-Philosophy-KO)에서 다룹니다.

## 단일 구현

탐지기 구현은 Rust 코어 하나뿐입니다. Node, WASM, Python 바인딩과 CLI는 호스트 값, 범위, 오류를 변환할 뿐입니다. 탐지를 다시 구현하지 않으며, FFI 경계를 넘나드는 탐지기 콜백도 없습니다. 이전의 TypeScript 코어는 Rust 코어가 기준 구현이 된 후 제거되었습니다.

**이유:** 구현이 둘이면 서로 어긋나게 됩니다. 하나뿐이면 수정 사항이 한 번에 모든 곳에 반영되고, [적합성 코퍼스](Conformance-Contract-KO)가 모든 인터페이스가 통과해야 하는 단일한 동작 계약이 될 수 있습니다.

**결과:** 순수 Python이나 순수 JavaScript로 된 대체 탐지기는 없습니다. 네이티브 애드온을 로드할 수 없는 런타임은 같은 코어의 WebAssembly 빌드를 사용합니다.

## 실패 시 차단(fail closed)

라이브러리가 작업을 안전하게 끝낼 수 없을 때는 부분 결과를 반환하는 대신 고정된 오류로 실패합니다. 입력 또는 탐지 결과 한도, 잘못된 플레이스홀더, 예외를 던지는 정책, 손상된 증분 세션이 여기에 해당합니다.

- `0.1.0-beta.5` 기준으로 전체 입력 작업의 기본 한도는 입력 64 MiB, 탐지 결과 50,000개입니다. 둘 중 하나를 넘으면 잘린 출력이 아니라 `INPUT_LIMIT_EXCEEDED` 또는 `FINDING_LIMIT_EXCEEDED`를 반환합니다.
- 증분 새니타이저는 명시적인 한도를 요구하며, 한도를 넘으면 세션을 실패시킵니다.
- 어댑터도 값 단위로 같은 규칙을 적용합니다. 예를 들어 값을 그대로 통과시키지 않고 `[REDACTED:ERROR]`나 `[REDACTED:LIMIT_EXCEEDED]`로 대체합니다.

**이유:** 완료된 것처럼 보이는 잘린 스캔은 오류보다 나쁩니다. 호출자가 어느 부분이 스캔되지 않았는지 알 수 없기 때문입니다.

## 합성 근거만 사용

실제 자격 증명이나 제공자가 발급한 자격 증명은 소스, 픽스처, 테스트, 문서, 이슈, 에이전트 컨텍스트 어디에도 등장하지 않습니다. 모든 예시 값은 `SYNTHETIC_REVOKED_CONTEXT_VALUE`처럼 누가 봐도 합성 값이거나 폐기된 값입니다.

벤치마크 트윈 픽스처가 지나치게 진짜처럼 보였을 때는, 출처 메모를 붙여 그대로 두는 대신 눈에 보이는 합성 표식을 넣어 다시 생성했습니다. 범위 검증이 계속 유효하도록 바이트 길이는 유지했습니다.

**이유:** 진짜처럼 보이는 시크릿으로 가득한 테스트 코퍼스는 다른 스캐너를 작동시키고, 리뷰어를 혼란스럽게 하며, "이건 실제로 유효한 건가?"라는 질문을 불러옵니다.

## 릴리스는 사람이 승인

빌드 통과나 이슈 종료가 릴리스 승인을 뜻하지는 않습니다. 버전 선택, 태깅, 게시는 모두 아티팩트 검증(qualification), SAST, 변경 로그 검토를 거친 뒤 사람의 명시적 승인이 필요합니다. [releasing.md](https://github.com/redact-secret/redact-secret/blob/main/docs/releasing.md)를 참고하세요.

## 출처

- [ARCHITECTURE.md: 개요, 보안 경계, 탐지와 정책의 분리](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md)
- [SECURITY.md: 보안 모델](https://github.com/redact-secret/redact-secret/blob/main/SECURITY.md)
- 결정 기록: [Adopt a Rust-core monorepo](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-adopt-rust-core-monorepo.md), [Govern cross-language conformance](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-govern-cross-language-conformance.md), [Bound whole-input operations by default](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-bound-whole-input-operations-by-default.md), [Resolve overlap precedence by resolved-action severity](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-resolve-overlap-precedence-by-resolved-action-severity.md), [Resolve real-looking twin fixtures as unmistakably synthetic](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-18-resolve-real-looking-twin-fixtures-as-unmistakably-synthetic.md)
