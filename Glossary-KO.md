# 용어집

🌐 [English](Glossary) · **한국어**

이 프로젝트에서 사용하는 의미로 용어를 정리합니다. 다른 곳에서 더 일반적인 의미로 쓰이는 단어는 프로젝트 고유의 의미를 적었습니다.

## 탐지

**Candidate (후보).** 탐지기가 내부적으로 제안하는 결과로, 유형, 신뢰도, 구체성, 범위로 이루어집니다. 일치한 텍스트는 절대 담지 않습니다. 후보는 검증과 [겹침 해소](Overlap-Resolution-KO)를 거친 뒤에야 탐지 결과가 됩니다.

**Finding (탐지 결과).** 공개되는 결과로, `id`, `type`, `detector`, `confidence`, `action`, `obfuscation`, `start`, `end`로 이루어집니다. 일치한 값은 절대 포함하지 않습니다.

**Detector (탐지기).** `github-token`이나 `generic-token`처럼 안정적인 ID를 가진 탐지 로직 단위입니다. 탐지기 하나가 여러 탐지 결과 **유형**을 출력할 수 있습니다. 예를 들어 `github-token`은 6가지를 출력합니다.

**Finding type (탐지 결과 유형).** 탐지 결과에 붙는 분류로, `github_fine_grained_personal_access_token`이나 `contextual_secret` 같은 것입니다. 기본 정책은 이 값을 키로 사용합니다.

**Credential family (자격 증명 계열).** 지원 여부를 주장하는 단위로, 한 공급자의 한 가지 자격 증명 종류를 말합니다. 예를 들면 "Slack bot token"입니다. 계열은 탐지기 ID가 아니라 벤치마크 분류 체계에서 나옵니다([근거 등급](Evidence-Tiers-and-Family-Qualification-KO#단위로서의-계열) 참고).

**Specificity (구체성).** 후보를 뒷받침하는 근거의 종류입니다. 약한 것부터 강한 순으로 `entropy`, `contextual`, `structural`, `provider`, `private-key`입니다([탐지 모델](Detection-Model-KO#근거-분류구체성) 참고).

**Confidence (신뢰도).** `low`, `medium`, `high` 중 하나로, 일치한 값이 자격 증명이라고 탐지기가 얼마나 강하게 판단하는지를 나타냅니다.

**Contextual detection (맥락 기반 탐지).** 값 자체의 형태가 아니라 값이 할당된 이름(`api_key=…`) 때문에 탐지하는 방식입니다. `generic-token`이 수행합니다.

**High-signal name / ambiguous name (고신호 이름 / 모호한 이름).** 자격 증명처럼 보이는 할당 이름입니다. 고신호 이름(`password`, `api_key`, `secret`, …)은 그것만으로 충분합니다. 모호한 이름(`auth`, `credential`, …)은 길고 엔트로피가 높은 값도 함께 필요합니다. 단독 이름 `token`은 무시합니다.

**Grammar / grammar freeze (문법 / 문법 고정).** 공급자 형식의 정확한 접두사, 문자 집합, 길이입니다. 문법 고정은 이를 고정하는 결정 기록으로, 이후 변경이 의도적으로만 이루어지게 합니다.

**Exclusion (제외 규칙).** `${VAR}`나 `op://…`처럼 탐지기가 의도적으로 무시하는 비시크릿 형태입니다. 접두사만이 아니라 참조 문법 전체와 일치해야 합니다.

**Obfuscation (난독화).** 탐지 전에 일치 구간 내부에서 폭 없는 문자나 서식 문자를 제거했다면 `invisible-characters`, 그렇지 않으면 `none`입니다.

**Scan copy (스캔 사본).** 보이지 않는 문자를 제거한 입력의 내부 사본으로, 탐지기가 실제로 읽는 대상입니다. 범위는 원본 기준으로 다시 변환됩니다.

**Detector profile (탐지기 프로파일).** 어떤 내장 탐지기를 실행할지 정합니다. `full`이 기본값입니다. `common`은 구조 기반과 맥락 기반 탐지만 수행해 더 작고 빠르며, 단독 공급자 토큰은 탐지하지 않습니다.

**Pack (팩).** 프로파일을 구성하는 내부 탐지기 묶음(`common`, `provider`)입니다.

## 정책과 출력

**Action (액션).** 탐지 결과에 적용되는 처리로, `block`, `redact`, `warn`, `allow` 중 하나입니다([정책과 액션](Policy-and-Actions-KO) 참고).

**Resolved action (결정된 액션).** *기본* 정책이 부여할 액션입니다. 호출자의 정책과 관계없이 겹침 해소에서 첫 번째 순위 키로 사용됩니다.

**Always-redact type (항상 마스킹 유형).** 기본 정책이 신뢰도와 관계없이 마스킹하는 탐지 결과 유형입니다(`ALWAYS_REDACT_TYPES`).

**Confidence-gated type (신뢰도 게이트 유형).** 형식만으로는 근거가 약해 `high` 신뢰도에서만 마스킹하는 공급자 유형입니다. 예: Twilio, Datadog, New Relic 라이선스 키.

**Placeholder (플레이스홀더).** 마스킹된 범위를 대신하는 텍스트로, 예를 들어 `<SECRET_1>`이나 `<GITHUB_TOKEN_1>`입니다. 인코딩이 아니라 레이블이므로 되돌릴 수 없습니다.

**Range unit (범위 단위).** 오프셋이 세는 단위입니다. JavaScript는 UTF-16 코드 유닛, Python은 코드 포인트, Rust와 CLI는 UTF-8 바이트입니다([오프셋과 유니코드](Offsets-and-Unicode-KO) 참고).

**Fail closed (실패 시 차단).** 어떤 실패가 발생하든 고정된 오류만 반환합니다. 부분 출력도, 입력도 절대 반환하지 않습니다.

## 스트리밍

**Incremental session / sanitizer (증분 세션 / 새니타이저).** 조각으로 나뉘어 도착하는 텍스트를 위한 상태 유지 스캐너입니다. 아직 끝나지 않았을 수 있는 자격 증명은 출력해도 안전하다고 입증될 때까지 보류합니다.

**Retained plaintext (보류된 평문).** 아직 자격 증명의 일부일 수 있어 세션이 붙잡고 있는 텍스트입니다. 어떤 실패가 발생하든 폐기됩니다.

**Partition invariance (분할 불변성).** 입력을 어떻게 청크로 나누든 출력이 동일하다는 보장입니다.

## 평가

**Conformance corpus (적합성 코퍼스).** 모든 표면이 정확히 통과해야 하는 언어 중립 픽스처 모음입니다([적합성 계약](Conformance-Contract-KO) 참고).

**Fixture tier (픽스처 등급, 적합성).** `canonical`, `contextual`, `negative`, `malformed`, `adversarial`, `regression` 중 하나입니다.

**Qualification (아티팩트 검증).** 배포 전에 `.node` 파일, WebAssembly, 휠, 바이너리 같은 *빌드된 아티팩트*에 대해 적합성 코퍼스를 실행하는 것입니다.

**Evidence tier (근거 등급, T0–T3).** 기대 결과가 얼마나 확실한 근거에 기반하는지를 나타냅니다.

- T1: 공급자가 문서화함
- T2: 도구로 확인됨
- T3: 프로젝트 정책
- T0: 보류 중

**Support status (지원 상태).** 자격 증명 계열에 대해 근거로부터 계산되는 `stable`, `provisional`, `pending`, `unsupported` 중 하나입니다([지원 자격 증명](Supported-Credentials-KO) 참고).

**Support matrix (지원 매트릭스).** 자동 생성되는 계열별 상태 표입니다. 벤치마크 저장소에서 생성되어 코어에 고정됩니다.

**Negative twin (네거티브 트윈).** 양성 픽스처와 정확히 한 가지 구조적 속성만 다른 비시크릿 값입니다. 탐지기가 둘을 구별할 수 있는지 시험합니다.

**Twin discrimination (트윈 판별률).** 양성은 탐지하고 트윈은 건드리지 않은 트윈 쌍의 비율입니다.

**Benign lookalike / benign control (유사 무해값 / 무해 대조군).** 시크릿과 닮았지만 시크릿이 아닌 값으로, 공개 ID, 플레이스홀더, 예시, 일반 문장 등입니다.

**Unprobeable (탐침 불가).** 공급자가 변경 가능한 부분을 전혀 문서화하지 않아 네거티브 트윈을 만들 수 없는 계열입니다. 이유와 날짜를 함께 기록합니다.

**Metamorphic test (변형 관계 테스트).** 결과가 바뀌면 안 되는 방식으로 값 주변의 맥락(따옴표, 컨테이너, 줄 끝)을 바꾸는 테스트입니다.

**Mutation test (뮤테이션 테스트).** 값을 결정적으로 변형(문자 집합, 길이, 구분자)해 문법이 강제되는지 확인하는 테스트입니다.

**Differential evaluation (차등 평가).** 동일한 입력을 여러 스캐너에 실행해 불일치를 드러내는 평가입니다. 불일치는 리뷰 입력일 뿐 결코 정답 기준이 아닙니다.

**Holdout (홀드아웃).** 일반 개발 명령으로는 읽을 수 없는 평가 사례로, 테스트에 맞춘 튜닝을 막기 위해 분리해 둡니다.

**Leaked span rate / false alarm rate / collateral ratio (유출 구간 비율 / 오경보 비율 / 부수 마스킹 비율).** 벤치마크의 대표 지표입니다([벤치마크](Benchmarks-KO#결과-채점-방식) 참고).

**Envelope (허용 범위).** 연결 URI 전체처럼, 시크릿 주변에서 허용되는 가장 넓은 마스킹 범위입니다. 이를 넘는 마스킹은 부수 마스킹으로 집계됩니다.

**Known-gap record (알려진 공백 기록).** 벤치마크에서 발견된 결함으로, `observed → reviewed → promoted → fixed → verified` 단계로 추적됩니다([탐지 결과 승격 수명주기](Finding-Promotion-Lifecycle-KO) 참고).

**Promotion (승격).** 리뷰를 마친 벤치마크 탐지 결과를 제품 저장소의 최소 합성 회귀 픽스처와 이슈로 전환하는 것입니다.

**Drift gate (드리프트 게이트).** 직전 릴리스 이후 어떤 계열이 `stable`을 잃었다면, 명시적으로 인정하지 않는 한 실패하는 릴리스 검사입니다.

## 프로젝트

**Lockstep release (동시 릴리스).** 모든 패키지가 하나의 버전, 소스 리비전, 태그를 공유합니다.

**RC branch (RC 브랜치).** `rc/<version>`: 릴리스를 배포하는 안정화 브랜치입니다.

**Release manifest (릴리스 매니페스트).** 모든 릴리스 실행이 기록하는 영구 기록으로, 소스 리비전, 코퍼스 식별 정보, 아티팩트 다이제스트, 레지스트리 상태를 담습니다.

**Reconcile Release (릴리스 조정).** 부분적으로 실패한 릴리스를 재배포 없이 완료하는, 별도로 승인되는 워크플로입니다.

**Decision record (결정 기록, ADR).** 승인된 설계 선택과 그 근거 및 트레이드오프를 기록한 문서입니다([결정 로그](Decision-Log-KO) 참고).

**Synthetic value (합성 값).** 누가 봐도 가짜인 자격 증명 형태의 문자열로, 예를 들어 `SYNTHETIC_REVOKED_CONTEXT_VALUE`입니다. 픽스처, 문서, 이슈에는 이런 값만 허용됩니다.
