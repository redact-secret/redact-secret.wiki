# 탐지 모델

🌐 [English](Detection-Model) · **한국어**

탐지기(detector)는 텍스트를 보고 **후보**(candidate)를 제안합니다. 즉, "이 범위는 자격 증명 유형 X로 보이며, 신뢰도와 근거 종류는 이렇다"고 말합니다. 이 페이지에서는 무엇이 근거로 인정되는지, 근거 종류별로 신뢰도가 어떻게 되는지 설명합니다.

탐지기가 다루는 대상은 [지원 자격 증명](Supported-Credentials-KO)에 정리되어 있습니다. 이 페이지는 탐지기가 어떻게 판단하는지를 다룹니다.

## 근거 분류(구체성)

모든 후보에는 **구체성(specificity)**, 즉 그 후보를 뒷받침하는 근거의 분류가 붙습니다. 분류는 약한 것부터 강한 것 순서입니다.

| 구체성 | 근거 | 예시 |
|---|---|---|
| `entropy` | 무작위성만 있음. 분류를 선언하지 않은 후보의 기본값이기도 하므로, 분류되지 않은 탐지기는 분류된 탐지기를 절대 밀어낼 수 없습니다. | 이것만으로 판단하는 내장 탐지기는 없음 |
| `contextual` | 자격 증명처럼 보이는 이름과 거기에 할당된 값 | `api_key=…`, `"password": "…"`, `AWS_SECRET_ACCESS_KEY=…` |
| `structural` | 정의상 자격 증명을 담는 구문 | `Authorization: Bearer …`, `Basic …`, `postgres://user:pass@host`, `otpauth://…`, 세 부분으로 된 JWT |
| `provider` | 발급자별 토큰 형식 | `ghp_…`, `AKIA…`, `xoxb-…`, `sk-proj-…`, `dop_v1_…` |
| `private-key` | 완전한 PEM/OpenSSH 개인 키 블록 | `-----BEGIN … PRIVATE KEY-----` … `-----END … PRIVATE KEY-----` |

구체성은 [겹침 해소](Overlap-Resolution-KO)의 키 중 하나입니다. 두 후보가 같은 텍스트를 덮고 같은 액션으로 해소되면 더 구체적인 쪽이 이깁니다. 따라서 `Authorization: Bearer ghp_…` 안의 GitHub 토큰은 일반 bearer 자격 증명이 아니라 GitHub 토큰으로 보고됩니다.

## 신뢰도

구체성과 별개로, 각 후보에는 `low`, `medium`, `high` 중 하나의 **신뢰도**(confidence)가 있습니다. 탐지기가 해당 매칭을 자격 증명이라고 얼마나 강하게 확신하는지를 나타냅니다.

- **제공자 탐지기와 구조적 탐지기**는 대개 `high`를 보고합니다. 문법이 충분히 엄격해서 매칭 자체가 강한 근거가 됩니다.
- **문맥 탐지**는 경우에 따라 다릅니다. 신호가 강한 이름에 길고 엔트로피가 높은 값이 할당되면 `high`입니다. 같은 이름에 짧거나 엔트로피가 낮은 값이 할당되면 `medium`입니다.
- 일부 제공자 형식은 문법만으로는 약하기 때문에 **신뢰도 게이트**가 적용됩니다. Twilio, Datadog, New Relic 라이선스 키는 불투명한 16진수 문자열이어서, 부분적으로 근처의 벤더 키워드로 인식됩니다. 이런 탐지기는 근거가 빈약하면 `medium`을 보고합니다.

신뢰도는 [기본 정책](Policy-and-Actions-KO#기본-정책)에 반영됩니다. 대부분의 제공자 유형은 신뢰도와 상관없이 마스킹됩니다. 나머지는 `high`일 때만 마스킹되고, 그 외에는 경고합니다.

## 탐지기의 종류

### 제공자(알려진 형식) 탐지기

각 제공자가 문서화했거나 교차 확인된 형식, 즉 접두사, 문자 집합, 정확하거나 범위가 정해진 길이, 필수 토큰 경계로 만든 문법 매처입니다. 각 계열의 문법은 검토를 거치면 결정 기록(ADR)에 **고정**되므로 이후 변경은 의도적으로만 이루어집니다([트레이드오프 철학](Tradeoff-Philosophy-KO#문법-고정) 참고).

경계가 엄격하므로 더 긴 단어 안에 박힌 토큰이나, 잘렸거나 너무 짧은 토큰은 매칭되지 않습니다. 이는 의도적으로 재현율보다 정밀도를 우선한 것입니다.

### 구조적 탐지기

- **개인 키:** 완전한 `BEGIN … END` 블록이 필요합니다. 헤더만 있거나 잘린 블록은 탐지 결과가 아닙니다. 기본 액션은 `block`입니다.
- **JWT:** 헤더와 페이로드가 JSON 객체 접두사로 디코딩되는 세 개의 base64url 세그먼트입니다.
- **Authorization:** `Bearer`, `Basic`, `Token` 자격 증명입니다. `Bearer <token>`이나 `Bearer xxx` 같은 채움 값과 플레이스홀더 값은 제외됩니다.
- **연결 문자열:** 비밀번호가 포함된 PostgreSQL, MySQL, MariaDB, MongoDB, Redis, AMQP URL입니다. 비밀번호 부분만 탐지 결과가 됩니다.
- **OTP 프로비저닝:** base32 공유 시크릿이 있는 `otpauth://totp` 및 `otpauth://hotp` URI입니다.

### 문맥 탐지

`generic-token` 탐지기입니다. 같은 줄에서 자격 증명처럼 보이는 **이름**, 할당 연산자(`=`, `:`, 그리고 이에 해당하는 JSON/YAML/env 표기), **값**을 찾습니다.

- **신호가 강한 이름**(`api_key`, `secret`, `password`, `client_secret`, `access_token`, `aws_secret_access_key`, …)은 값이 8자 이상이면 그것만으로 충분합니다.
- **모호한 이름**(`auth`, `auth_token`, `credential`, `signing_key`, …)은 값이 16자 이상이면서 엔트로피 임계값도 넘어야 합니다. 그래도 `medium`만 보고하므로 기본 액션은 `warn`입니다.
- 이름이 **`token`** 하나뿐이면 무시합니다. 일반 코드에 너무 흔하기 때문입니다.
- 값은 8자에서 4,096자 사이여야 합니다. 더 긴 값은 더 구체적인 탐지기에 맡깁니다.
- 값은 줄 종결자를 절대 넘지 않습니다. 줄에서 키 뒤에 아무것도 없으면 다음 줄을 가져가지 않습니다.
- **시크릿이 아닌 참조는 완전한 문법으로 제외합니다:** `${VAR}`, `$(cmd)`, `%VAR%`, `{{ template }}`, `<placeholder>`, SQL 바인드 매개변수, 파일 시스템 경로, 따옴표 없는 코드 표현식이나 닫힌 호출 코드 표현식, 시크릿 관리자 참조(`op://…`, `arn:aws:secretsmanager:…`, `@Microsoft.KeyVault(…)`, `vault:…#…` 등)가 해당합니다.

문맥 탐지는 가장 넓은 범위를 다루는 탐지기입니다. 동시에 [트레이드오프 철학](Tradeoff-Philosophy-KO#재현율-우선-산문-속-password)에서 설명하는, 감수하기로 한 오탐(false positive)을 만드는 탐지기이기도 합니다.

### 엔트로피

값의 섀넌 엔트로피는 문맥 탐지에서 두 가지 방식으로 쓰입니다. 신호가 강한 이름에서는 `high`와 `medium` 중 무엇인지 결정합니다. 모호한 이름에서는 탐지 결과가 있는지 여부 자체를 결정합니다. 값 주변에 이름이나 구조가 없으면 엔트로피만으로 탐지 결과를 만들지 않습니다. 구조나 문맥 없이 무작위처럼 보이는 텍스트는 보고되지 않습니다.

## 보이지 않는 문자 정규화

탐지기가 실행되기 전에 코어는 `Default_Ignorable_Code_Point ∪ Cf`에 속하는 모든 코드 포인트를 제거한 스캔 사본(scan copy)을 만듭니다. 이 집합은 직접 선별한 것이 아니라 고정된 유니코드 버전에서 도출됩니다. 다음을 포함합니다.

- 제로 폭 공백과 결합자
- Trojan Source 양방향(bidi) 제어 문자
- Unicode Tags(ASCII 밀반입에 쓰임)
- 변형 선택자
- 한글 채움 문자

탐지기는 스캔 사본에서 매칭합니다. 탐지 결과의 범위는 역변환되어 매칭 안의 숨은 문자까지 포함한 원본 텍스트를 덮고, 탐지 결과는 `obfuscation: "invisible-characters"`를 보고합니다. 따라서 마스킹할 때 자격 증명과 함께 숨은 문자도 제거됩니다.

코어는 대소문자 통합, NFKC 적용, 동형 문자 통합, 공백 통합을 하지 **않으며**, base64, 퍼센트 인코딩, 이스케이프도 디코딩하지 않습니다. [비목표와 한계](Non-Goals-and-Limitations-KO#입력을-디코딩하거나-정규화folding하지-않습니다)를 참고하세요.

## 후보 계약

탐지기의 후보는 유형 이름, 신뢰도, 구체성, 스캔 사본 안의 범위를 담습니다. 매칭된 텍스트는 절대 담지 않습니다. 후보가 다음 중 하나에 해당하면 파이프라인은 호출 전체를 거부합니다(`INVALID_CANDIDATE`).

- 유형 이름의 형식이 잘못됨
- 범위가 비어 있거나, 경계를 벗어나거나, 문자 경계에 맞지 않음
- 매칭된 텍스트가 자기 유형 이름이나 탐지기 ID와 같음. 이 방어 장치는 탐지기가 메타데이터를 통해 평문을 몰래 내보내는 것을 막습니다.

## 출처

- [ARCHITECTURE.md: Canonical processing pipeline](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#canonical-processing-pipeline)
- [탐지 범위와 한계](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/detection.md)
- 소스: [`types.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/types.rs) (`Confidence`, `Specificity`, `Candidate`), [`detectors/`](https://github.com/redact-secret/redact-secret/tree/main/crates/secret-scan-core/src/detectors), [`generic_token.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/detectors/generic_token.rs)
- 결정 기록: [Normalize invisible characters before detection](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-normalize-invisible-characters-before-detection.md), [Contextual assignment stops at the line](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md), [Exclude filler and placeholder bearer values](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md), [Exclude secret-manager references](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md)
