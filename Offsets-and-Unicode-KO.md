# 오프셋과 유니코드

🌐 [English](Offsets-and-Unicode) · **한국어**

모든 탐지 결과는 **원본 입력** 기준의 `start`와 `end`를 보고합니다. 코어는 UTF-8 바이트 단위로 동작합니다. 각 바인딩은 호스트 언어가 문자열을 인덱싱하는 단위로 변환하므로, 네이티브 방식 그대로 잘라낼 수 있습니다.

## 런타임별 범위 단위

| 인터페이스 | 단위 | `RANGE_UNIT` 상수 | 잘라내는 방법 |
|---|---|---|---|
| JavaScript (Node, 브라우저, Workers) | UTF-16 코드 유닛 | `utf16-code-units` | `text.slice(start, end)` |
| Python | 유니코드 코드 포인트 | `unicode-code-points` | `text[start:end]` |
| Rust | UTF-8 바이트 | `utf8-bytes` | `&text[start..end]` |
| CLI (`--json`) | 소스 파일별 UTF-8 바이트 | `utf8-bytes` | 바이트 오프셋 |

범위는 반열린 구간입니다. `start`는 포함하고 `end`는 포함하지 않습니다.

### 같은 구간, 다른 숫자

탐지 결과 앞에 `🔑`와 공백이 있으면 런타임마다 오프셋이 다르게 밀립니다.

| 런타임 | 이동량 |
|---|---|
| JavaScript | 3 (이모지 UTF-16 코드 유닛 2개 + 공백) |
| Python | 2 (이모지 코드 포인트 1개 + 공백) |
| Rust / CLI | 5 (이모지 UTF-8 바이트 4개 + 공백) |

선택되는 **구간**은 어디서나 동일하며 숫자만 다릅니다. 따라서 Python 서비스에서 JavaScript 클라이언트로 넘기는 경우처럼 런타임 사이에 숫자 오프셋을 그대로 복사하지 마십시오. 대상 런타임에서 같은 텍스트를 기준으로 다시 구하십시오.

## 오프셋은 항상 원본을 가리킵니다

- **마스킹 후:** 오프셋은 길이가 바뀐 `result.text`가 아니라 여전히 입력을 가리킵니다.
- **보이지 않는 문자 제거 후:** 탐지는 폭 없는 문자와 서식 문자를 제거한 사본에서 실행되지만, 오프셋은 원본 기준으로 다시 변환됩니다. 탐지 결과의 범위에는 매치 안의 숨은 문자도 포함되며, 마스킹할 때 이 문자들도 함께 제거됩니다. 해당 탐지 결과는 `obfuscation: "invisible-characters"`를 보고합니다([탐지 모델](Detection-Model-KO#보이지-않는-문자-정규화) 참고).
- **증분 세션에서:** 오프셋은 청크 안의 위치가 아니라 논리적 스트림 전체 기준의 절대 위치입니다.

오프셋은 평문을 가진 프로세스 안에서만 의미가 있습니다. 무엇이 탐지되었는지 사용자에게 보여 주려고 입력을 잘라내면 평문을 다시 손에 쥐게 됩니다. 이는 사용자 쪽의 의도적인 결정입니다([설계 원칙](Design-Principles-KO#평문은-라이브러리-밖으로-나가지-않음) 참고).

## 유니코드 처리 규칙

- **입력은 유효한 텍스트여야 합니다.** JavaScript는 짝 없는 서로게이트를 거부합니다(`UNPAIRED_SURROGATE`). 바이트 스트림 어댑터는 엄격한 UTF-8로 디코딩하며 대체 문자를 절대 삽입하지 않습니다.
- **청크에 걸친 멀티바이트 문자:** 스트림 어댑터는 상태 기반 디코더 하나를 유지하므로, 바이트 청크에 걸쳐 나뉜 문자를 경계로 취급하지 않고 다시 조립합니다.
- **범위 경계:** 탐지기에서 왔든 호출자에게서 왔든 모든 범위는 문자 경계에 맞아야 합니다. 그렇지 않으면 호출이 실패합니다(`INVALID_CANDIDATE` 또는 `INVALID_FINDINGS`).
- **그 밖의 정규화 없음:** 대소문자 접기, NFKC, 동형 문자(homoglyph) 접기, 공백 접기, 디코딩을 하지 않습니다([비목표와 한계](Non-Goals-and-Limitations-KO#입력을-디코딩하거나-정규화folding하지-않습니다) 참고).

## 제한은 문자가 아니라 바이트 기준입니다

입력 제한과 세션 제한은 JavaScript 옵션 이름이 `CodeUnits`로 되어 있는 경우에도 모든 런타임에서 UTF-8 바이트 기준으로 적용됩니다. 비ASCII 텍스트는 문자 수보다 바이트 수가 많으므로, 상한을 정할 때는 `TextEncoder`(JS)나 `len(s.encode())`(Python)로 측정하십시오.

## 출처

- [API 개념: 탐지 결과와 좌표](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/api-contract.md#findings-and-coordinates)
- [ARCHITECTURE.md: 런타임 인터페이스와 범위 단위](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#runtime-surfaces-and-range-units)
- 결정: [Normalize invisible characters before detection](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-normalize-invisible-characters-before-detection.md)
