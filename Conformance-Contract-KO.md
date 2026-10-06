# 적합성 계약

🌐 [English](Conformance-Contract) · **한국어**

적합성 코퍼스(conformance corpus)는 올바른 동작을 정의하는 단 하나의 실행 가능한 정의입니다. Rust 코어, 모든 바인딩, 모든 빌드 아티팩트, CLI는 모든 픽스처에 대해 같은 탐지 결과를 내야 합니다. 그렇지 않으면 릴리스가 차단됩니다.

코퍼스는 코어 저장소의 [`conformance/`](https://github.com/redact-secret/redact-secret/tree/main/conformance)에 있습니다. 탐지기 구현이 아니라 사람이 직접 관리하는 데이터셋입니다.

## 무엇이 들어 있나

| 코퍼스 | 내용 | 크기(현재 `main`) |
|---|---|---|
| `synchronous-corpus.json` | 전체 입력 호출에서의 탐지기, 제외, 겹침, 적대적 동작 | 픽스처 1,419개 |
| `incremental-corpus.json` | 증분 세션이 모든 분할에서 재현해야 하는 기준 결과 | 픽스처 85개 |
| `incremental-lifecycle-corpus.json` | 세션 상태 기계: finalize, abort, 오용 | — |
| `unicode-conversion-corpus.json` | astral 문자 주변의 오프셋을 모든 범위 단위에서 확인 | — |
| `error-codes.json` | 안정적인 오류 코드 계약 | — |
| `common-profile-expectations.json` | `common` 프로파일에서의 기대 결과 | — |

### 등급별 동기 픽스처

| 등급 | 개수 | 목적 |
|---|---|---|
| `canonical` | 275 | 지원하는 각 형태의 가장 단순한 유효 형식 |
| `contextual` | 277 | 같은 자격 증명을 실제 호스트 문맥에 넣은 것: env, JSON, YAML, 로그, 헤더 |
| `negative` | 411 | 표시되면 **안 되는** 것: 플레이스홀더, 참조, 공개 식별자, 산문 |
| `malformed` | 337 | 아슬아슬하게 빗나가는 사례: 길이, 문자 집합, 경계가 틀림 |
| `adversarial` | 63 | 폭증을 유발하도록 설계된 입력과 보이지 않는 문자를 이용한 난독화 |
| `regression` | 56 | 확인된 과거 결함을 영구적으로 고정한 것 |

각 픽스처에는 **종류**(`positive`, `negative`, `boundary`, `overlap`, `adversarial`)도 있습니다. **지원** 값은 `supported`이거나, 문서화된 공백에 대해서는 `intentionally-unsupported`(픽스처 310개)입니다. 이런 공백도 픽스처이므로, 공백을 메우는 일은 눈에 보이는 의도적인 변경이 됩니다.

## 픽스처가 단언하는 것

픽스처는 입력과 정확한 기대 탐지 결과로 이루어집니다.

```json
{
  "id": "github-overlap-context",
  "detector": "github-token",
  "kind": "overlap",
  "tier": "contextual",
  "expected": [
    { "detector": "github-token", "type": "github_token",
      "confidence": "high", "specificity": "provider", "start": 13, "end": 53 }
  ],
  "note": "Provider evidence wins over an access-token assignment."
}
```

- **범위는 정규 UTF-8 바이트 오프셋입니다.** 각 실행기는 테스트 대상 바인딩과 독립적인 기준 변환을 사용해 자신의 단위로 변환합니다.
- **기대값에는 평문을 담을 수 없습니다.** 스키마에는 매칭된 값을 위한 필드가 없으며, 추가 키는 모두 거부합니다.
- **모든 입력은 누가 봐도 합성이거나 폐기된 값입니다.**

## 누가 실행하나

| 사용처 | 확인 내용 |
|---|---|
| Rust 코어 테스트 | 전체 코퍼스: 동기, 증분 분할, 적대적 한도 |
| Python 바인딩 테스트 | 전체 동기 코퍼스, 그리고 `scan_and_redact` = `scan` + `redact` |
| Node 애드온 검증 | 빌드된 `.node` 아티팩트로 전체 코퍼스 |
| 브라우저 검증 | Chromium, Firefox, WebKit에서 빌드된 WebAssembly로 전체 코퍼스 |
| CLI 검증 | 빌드된 바이너리로 전체 코퍼스 |
| 패키지 검증 | Node 20/22/24와 각 브라우저에서 패키징된 npm 패키지로 증분 코퍼스 |

아티팩트 검증(qualification)은 소스 트리가 아니라 **빌드된 아티팩트**를 대상으로 실행됩니다. 따라서 패키징 실수도 탐지기 버그와 똑같이 실패합니다. [qualification.md](https://github.com/redact-secret/redact-secret/blob/main/docs/qualification.md)를 참고하십시오.

## 특별한 보장

**분할 불변성.** 모든 증분 픽스처에 대해 실행기는 모든 UTF-8 바이트 경계(멀티바이트 문자 내부 포함), 모든 네이티브 문자열 경계, 단위당 청크 하나씩의 분할을 열거합니다. 각 분할에서 이어 붙인 출력, 탐지 결과, ID, 범위, 플레이스홀더 번호는 전체 입력 결과와 같아야 합니다. [증분 처리와 스트리밍](Incremental-and-Streaming-KO#불변-조건)을 참고하십시오.

**적대적 자원 한도.** 각 적대적 픽스처는 `maxInputBytes`, `maxFindings`, `maxRuntimeMs`를 선언합니다. 실행기는 전체 입력 호출과 조각난 증분 호출 모두에서 이를 단언합니다. 최적화 빌드는 시간 한도를 그대로 지켜야 합니다. 디버그 Rust 빌드에는 기계에 따라 달라지지 않는 고정된 8배 여유를 줍니다. 한도의 목적이 초선형 폭증을 잡아내는 데 있기 때문입니다.

**보이지 않는 문자.** `invisible-*` 픽스처는 자격 증명이나 그 키워드 안에 있는 zero-width, bidi, Tags, variation-selector, 한글 채움 문자(Hangul filler), soft-hyphen 문자가 탐지 결과를 바꾸지 않음을 보여 줍니다.

**변이 출처.** 생성된 경계 사례는 `(grammar, seed, operation, ordinal)`을 기록합니다. 저장소 안의 결정적 생성기가 테스트를 실행할 때마다 이를 바이트 단위로 똑같이 다시 생성하므로, 사례가 주장하는 그대로임이 증명됩니다.

**음성 형태 추적.** 문맥 기반 및 구조 기반 탐지기에서는 음성 커버리지를 원시 픽스처 개수가 아니라 제외된 *형태*별로 추적하며, 형태마다 양성과 음성 픽스처가 짝을 이룹니다. [형태 목록](https://github.com/redact-secret/redact-secret/blob/main/docs/contracts/precision/shape-inventory.json)을 참고하십시오.

## 결함이 픽스처가 되는 과정

확인된 모든 오탐(false positive)과 미탐(false negative)은 영구적인 `regression` 픽스처가 됩니다.

1. **보고된 값을 폐기합니다.** 문법, 경계, 문맥에 대한 안전한 설명만 남깁니다.
2. **합성 대체값을 처음부터 새로 만듭니다.** 보고된 값을 변환, 인코딩, 해시, 절단하지 않습니다.
3. 안정적인 ID, `regression` 등급, 안전한 기대 메타데이터, 동작을 설명하는 노트와 함께 **픽스처를 추가합니다**.
4. 가능하면 **수정 전에는 실패하고**, 수정 후에는 영향받는 모든 사용처에서 통과함을 보입니다.
5. **실패 출력을 확인합니다.** 픽스처 식별 정보와 메타데이터만 담겨 있어야 합니다.

벤치마크에서 발견된 결함도 같은 경로를 따릅니다. 이런 결함은 저장소 간 근거와 함께 [`benchmark-regressions.json`](https://github.com/redact-secret/redact-secret/blob/main/conformance/benchmark-regressions.json)에도 기록됩니다([탐지 결과 승격 수명주기](Finding-Promotion-Lifecycle-KO) 참고).

## 적합성이 아닌 것

적합성은 구현이 계약과 일치함을 증명합니다. 계약이 실제 텍스트에 맞는지는 증명하지 않습니다. 그것은 [근거 등급](Evidence-Tiers-and-Family-Qualification-KO)과 [벤치마크](Benchmarks-KO)의 몫입니다.

## 출처

- [conformance/README.md](https://github.com/redact-secret/redact-secret/blob/main/conformance/README.md)
- [합성 시크릿 회귀 규칙](https://github.com/redact-secret/redact-secret/blob/main/conventions/synthetic-secret-regressions.md)
- [아티팩트 검증](https://github.com/redact-secret/redact-secret/blob/main/docs/qualification.md)
- 결정 기록: [Govern cross-language conformance](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-09-govern-cross-language-conformance.md)
