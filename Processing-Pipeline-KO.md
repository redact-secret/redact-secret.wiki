# 처리 파이프라인

🌐 [English](Processing-Pipeline) · **한국어**

모든 런타임에서 `scan`, `redact`, `scanAndRedact` 호출은 전부 Rust 코어 안에서 같은 순서로 실행됩니다.

```mermaid
flowchart TD
    IN[/"UTF-8 입력"/] --> LIM{{"입력 한도 검사"}}
    LIM --> S1

    subgraph scan["스캔 사본 좌표"]
        S1["1. 보이지 않는 문자를 제거해<br/>스캔 사본 생성"]
        S2["2. 탐지기가 후보 생성"]
        S1 --> S2
    end

    subgraph orig["원본 입력 좌표"]
        S3["3. 후보 검증 및<br/>범위 역변환"]
        S4["4. 순위 매기기 및 겹침 해소"]
        S5["5. 위치순 탐지 결과,<br/>안정적인 ID"]
        S6["6. 안전한 메타데이터에 정책 적용"]
        S7["7. 단일 패스 마스킹"]
        S3 --> S4 --> S5 --> S6 --> S7
    end

    S2 --> S3
    S6 -. "scan()은 여기서 반환" .-> F[/"탐지 결과"/]
    S7 --> OUT[/"새니타이즈된 텍스트 + 탐지 결과<br/>매칭된 값 없음"/]
```

1단계 전에, 입력 전체를 다루는 연산은 [입력 한도](Limits-and-Failure-Modes-KO)를 검사합니다. 탐지 결과 개수 한도는 탐지 결과가 확정된 뒤 한 번 검사합니다.

## 1. 보이지 않는 문자 제거

화면에 렌더링되지 않는 코드 포인트와 서식 코드 포인트를 제거한 별도의 스캔 사본(scan copy)을 만듭니다. 제로 폭 공백, 양방향(bidi) 제어 문자, Unicode Tags, 변형 선택자 등이 해당합니다. 원본 입력은 건드리지 않습니다.

탐지기는 스캔 사본만 보므로 정규화가 일어났는지 알 수 없습니다. 그래서 중간에 제로 폭 공백이 끼어 있는 `ghp_`도 여전히 탐지됩니다. 탐지 결과(finding)는 `obfuscation: "invisible-characters"`를 보고하고, 그 범위는 숨은 문자를 포함한 원본 텍스트를 덮습니다. [탐지 모델](Detection-Model-KO#보이지-않는-문자-정규화)을 참고하세요.

## 2. 후보 생성

등록된 각 탐지기(detector)는 텍스트를 독립적으로 스캔해 **후보**(candidate)를 냅니다. 후보는 유형, 신뢰도, 구체성, 범위로 이루어지며, 매칭된 텍스트는 절대 담지 않습니다.

탐지기끼리는 서로 조율하지 않습니다. 겹침은 당연히 생기며 4단계에서 처리합니다.

## 3. 검증

파이프라인은 비어 있거나, 범위를 벗어나거나, UTF-8 문자 경계에 맞지 않는 후보를 거부합니다. 잘못된 형식의 후보는 탐지기 버그이므로 호출이 `INVALID_CANDIDATE`로 실패합니다. 파이프라인이 조용히 버리지 않습니다.

유효한 범위는 스캔 사본 좌표에서 원본 입력 좌표로 역변환된 뒤 다시 검사됩니다. 이 단계 이후로는 모두 원본 좌표만 사용합니다.

## 4. 순위 매기기와 겹침 해소

후보가 겹치면 파이프라인은 근거 가중치 합이 가장 큰, 서로 겹치지 않는 부분집합을 고릅니다. 항상 더 엄격한 해소 액션이 먼저 이기고, 그다음 더 구체적인 근거가 이깁니다. 자세한 내용과 예시는 [겹침 해소](Overlap-Resolution-KO)를 참고하세요.

이 단계는 호출자의 정책을 참조하지 않으므로, 어떤 정책에서든 이기는 후보는 같습니다.

## 5. 탐지 결과 확정

살아남은 후보는 원본 위치순으로 정렬되고 `finding-1`, `finding-2`와 같이 번호가 매겨집니다. ID는 한 결과 안에서 안정적입니다. 서로 다른 입력이나 스캔에 걸쳐 유지되는 영구 식별자는 아닙니다.

## 6. 정책

정책(policy)은 탐지 결과마다 한 번 호출됩니다. 정책은 변경 불가능한 메타데이터(유형, 탐지기, 신뢰도, 범위, 목록 내 위치)만 받고 `allow`, `warn`, `redact`, `block` 중 하나를 반환합니다. [정책과 액션](Policy-and-Actions-KO)을 참고하세요.

정책이 예외를 던지거나 잘못된 액션을 반환하면 호출은 고정된 오류로 실패합니다. 부분 결과는 없습니다.

## 7. 마스킹

마스킹 처리기는 탐지 결과를 순서대로 한 번 훑습니다. `redact`와 `block` 범위는 플레이스홀더로 바꾸고 `warn`과 `allow` 범위는 그대로 둡니다. [마스킹과 플레이스홀더](Redaction-and-Placeholders-KO)를 참고하세요.

## 연산별 실행 단계

| 연산 | 단계 | 반환값 |
|---|---|---|
| `scan` | 1–6 | 액션이 붙은 탐지 결과 |
| `redact(input, findings)` | 7만, 호출자가 제공한 탐지 결과에 대해 | 새니타이즈된 텍스트 |
| `scanAndRedact` / `scan_and_redact` | 1–7 | 새니타이즈된 텍스트와 탐지 결과 |
| 증분 세션 | 텍스트가 도착할 때마다 안전 단위별로 1–7 | `append`/`finalize`마다 텍스트와 탐지 결과 |

호출자가 제공한 탐지 결과로 `redact`를 호출하면 그 탐지 결과를 신뢰합니다. 경계, 순서, 겹침은 검증하지만 탐지를 다시 실행하지는 않습니다([신뢰 모델](Trust-Model-KO#라이브러리가-신뢰하는-대상) 참고).

## 출처

- [ARCHITECTURE.md: Canonical processing pipeline](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#canonical-processing-pipeline)
- [API 개념과 계약](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/api-contract.md)
- 소스: [`pipeline.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/pipeline.rs), [`normalize.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/normalize.rs), [`redact.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/redact.rs)
