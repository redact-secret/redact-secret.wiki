# 마스킹과 플레이스홀더

🌐 [English](Redaction-and-Placeholders) · **한국어**

마스킹(redaction)은 `redact`와 `block` 탐지 결과를 순서대로 한 번 훑으며 각각 플레이스홀더(placeholder)로 바꿉니다. `warn`과 `allow` 범위는 그대로 남습니다.

```text
API_KEY=SYNTHETIC_REVOKED_CONTEXT_VALUE   ->   API_KEY=<SECRET_1>
```

## 플레이스홀더

| 포매터 | 출력 | 사용 방법 |
|---|---|---|
| 기본 | `<SECRET_1>`, `<SECRET_2>`, … | 포매터를 지정하지 않으면 사용 |
| 유형 표시 | `<GITHUB_TOKEN_1>`, `<CONTEXTUAL_SECRET_1>`, … (유형 이름을 대문자로 변환) | `typedPlaceholderFormatter` (JS), `typed_placeholder_formatter` (Python, Rust) |
| 사용자 정의 | 검증을 통과하는 모든 값 | `(finding, { placeholderIndex })`를 받는 함수 |

`N`은 1부터 시작하며 **치환된 탐지 결과만** 셉니다. 두 마스킹 사이에 있는 `warn` 탐지 결과는 번호를 소비하지 않습니다. 증분 세션에서는 청크가 바뀌어도 번호가 이어집니다.

플레이스홀더는 인코딩이 아니라 레이블입니다. 되돌려서 제거된 텍스트를 복원할 수 없습니다. 유형 표시 레이블은 자격 증명의 유형을 드러내고, 기본 레이블은 드러내지 않습니다. 모델이나 로그 검토자 같은 하류 독자가 어떤 종류의 시크릿이 있었는지 알아야 하는지에 따라 고르세요.

### 플레이스홀더 검증

코어는 포매터의 출력이 다음에 해당하면 `INVALID_PLACEHOLDER`로 거부합니다.

- 비어 있음
- **256 UTF-8 바이트**보다 김
- 치환된 범위의 내용을 재현함. 포매터는 실수로라도 시크릿을 출력에 다시 써넣을 수 없습니다.

예외를 던지는 포매터는 호출을 `PLACEHOLDER_FAILURE`로 실패시킵니다. 정책과 마찬가지로 포매터는 안전한 메타데이터만 받으며, 신뢰된 프로세스 내부 코드입니다.

## 마스킹 후의 오프셋

탐지 결과의 범위는 마스킹된 텍스트가 아니라 항상 **원본 입력**을 가리킵니다. 마스킹 후에는 텍스트 길이가 달라지므로, 탐지 결과의 `start`와 `end`를 `result.text`에 사용하지 마세요.

## 호출자가 제공한 탐지 결과 마스킹하기

`redact(input, findings)`는 이미 가지고 있는 탐지 결과를 적용합니다. 예를 들어 `scan` 결과를 보관해 두었다가 나중에 마스킹할 수 있습니다. 이 함수는 다음과 같이 동작합니다.

- 탐지 결과를 어떤 순서로든 받아 정렬합니다
- 겹치거나, 경계를 벗어나거나, 문자 경계에 맞지 않는 범위를 거부합니다(`INVALID_FINDINGS`)
- 탐지를 다시 실행하거나 탐지 결과가 이 입력에서 나왔는지 확인하지 **않습니다**

스캔했던 것과 같은 원본 입력을 전달하세요. 검증만으로는 탐지 결과가 길이가 호환되는 다른 문자열의 것인지 구별할 수 없습니다.

> 알려진 공백: 현재 바인딩마다 호출자가 제공한 오프셋을 조금씩 다르게 해석합니다. [알려진 공백](Known-Gaps-KO#품질과-근거-백로그)을 참고하세요.

## 마스킹이 보장하지 않는 것

- **탐지된 모든 것이 제거되는 것은 모든 것을 마스킹하는 정책에서뿐입니다.** 기본 정책에서는 `warn` 탐지 결과가 텍스트에 남습니다. CLI의 `--redact` 모드도 똑같이 동작합니다.
- **부분적인 시크릿은 추측하지 않습니다.** 탐지 결과의 범위만 치환됩니다. 자격 증명이 줄바꿈으로 나뉘어 절반만 문법에 매칭되면 나머지 절반은 남습니다.

## 출처

- [ARCHITECTURE.md: Detection and policy separation](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#detection-and-policy-separation)
- [API 개념: 겹침과 치환](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/api-contract.md#overlap-and-replacement)
- 소스: [`redact.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/redact.rs)
