# 정책과 액션

🌐 [English](Policy-and-Actions) · **한국어**

탐지는 어떤 범위가 무엇처럼 보이는지 알려 줍니다. 그에 대해 무엇을 할지는 **정책**(policy)이 정합니다. 모든 탐지 결과는 네 가지 액션 중 정확히 하나를 받습니다.

| 액션 | `scanAndRedact` 출력의 텍스트 | 애플리케이션에서의 의미 |
|---|---|---|
| `block` | 플레이스홀더로 치환 | 이 입력이 더 진행되지 않게 하세요. 애플리케이션이 직접 집행해야 합니다. |
| `redact` | 플레이스홀더로 치환 | 새니타이즈된 텍스트로 진행해도 안전 |
| `warn` | **변경 없음** | 사용자나 검토자에게 알림. 재작성 없음 |
| `allow` | **변경 없음** | 알려져 있고 허용됨. 보고만 함 |

## 기본 정책

내장 정책은 Rust에서 실행되며 탐지 결과의 유형과 신뢰도에만 의존합니다.

```mermaid
flowchart TD
    F["탐지 결과<br/>유형 + 신뢰도"] --> Q1{"유형이<br/>private_key인가?"}
    Q1 -- 예 --> BL(["block"])
    Q1 -- 아니요 --> Q2{"항상 마스킹하는 유형인가?<br/>제공자 토큰, bearer,<br/>JWT, 연결 문자열, OTP"}
    Q2 -- 예 --> RD(["redact"])
    Q2 -- 아니요 --> Q3{"신뢰도가<br/>high인가?"}
    Q3 -- 예 --> RD
    Q3 -- 아니요 --> WN(["warn"])
```

1. **`private_key` → `block`**, 항상 그렇습니다.
2. **알려진 자격 증명 유형 → `redact`**, 신뢰도와 관계없습니다. 제공자 토큰, `bearer_token`, `authorization_credential`, `jwt`, `connection_string_password`, `otpauth_secret`이 해당합니다. 목록은 [`ALWAYS_REDACT_TYPES`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/policy.rs)에 있습니다.
3. **그 밖의 모든 것 → 신뢰도 `high`이면 `redact`, 아니면 `warn`.** 주로 문맥 탐지 결과(`contextual_secret`)와, 의도적으로 **신뢰도 게이트**를 둔 몇몇 제공자 유형이 해당합니다. Twilio 인증 토큰과 API 키 시크릿, Datadog API 키와 애플리케이션 키, New Relic 라이선스 키입니다. 이들의 형식은 그것만으로는 너무 약해서 medium 신뢰도에서 마스킹할 수 없습니다.

실제로는 다음과 같습니다.

- `api_key=<long random value>`는 마스킹됩니다.
- `password=hunter2xyz`는 경고를 받습니다.
- GitHub 토큰은 항상 마스킹됩니다.

## 사용자 정의 정책

사용자 정의 정책은 안전한 메타데이터를 입력으로 받는 함수입니다. 입력이나 매칭된 텍스트는 절대 보지 못합니다.

```ts
// JavaScript
const serverPolicy: SecretPolicy = {
  evaluate(finding, context) {
    if (finding.type === "private_key") return "block";
    return finding.confidence === "low" ? "warn" : "redact";
  },
};
scanAndRedact(text, { policy: serverPolicy });
```

```python
# Python
def server_policy(finding, context):
    return "redact"

redact_secret.scan_and_redact(text, policy=server_policy)
```

Rust에서는 `Policy` 트레이트를 구현합니다. 각 호출은 다음을 받습니다.

- **탐지 결과:** `id`, `type`, `detector`, `confidence`, `obfuscation`, `start`, `end`
- **컨텍스트:** 탐지 결과 중 0부터 시작하는 위치인 `findingIndex`, 그리고 입력 전체의 총개수인 `findingCount`. 증분 세션에서는 총개수를 아직 알 수 없으므로 `findingCount`를 생략합니다.

정책은 겹침 해소 이후 **탐지 결과마다 정확히 한 번** 호출됩니다. 증분 세션에서는 탐지 결과가 확정될 때 한 번 호출됩니다.

### 정책이 할 수 있는 것과 없는 것

- 액션을 더 엄격하게 또는 더 느슨하게 **만들 수 있습니다**. 모든 탐지 결과를 마스킹하거나, 모든 제공자 토큰을 차단하거나, 시스템이 허용하는 유형을 allow할 수 있습니다.
- 탐지 결과를 추가할 수 **없습니다**. 모든 것에 `redact`를 반환하는 정책도 탐지기가 찾은 것만 마스킹합니다.
- 겹침에서 어떤 후보가 이겼는지 바꿀 수 **없습니다**. 겹침 해소는 고정된 기본 분류를 사용하므로 어떤 정책에서든 같은 탐지 결과가 선택됩니다([겹침 해소](Overlap-Resolution-KO#정책은-승자에-영향을-주지-않습니다) 참고).
- 평문을 볼 수 **없으므로** 메타데이터 이상의 활성 여부나 내용을 판단할 수 없습니다.

### 실패

정책이 예외를 던지면 호출은 `POLICY_FAILURE`로 실패합니다. 네 가지 액션이 아닌 값을 반환하면 `INVALID_POLICY_ACTION`으로 실패합니다. 둘 다 고정된 메시지를 사용하며 콜백 자체의 오류 텍스트를 절대 전달하지 않습니다. 부분 결과는 없습니다. 하류 처리를 중단하고, 절대 원본 입력으로 대체하지 마세요.

## 브라우저 정책과 서버 정책

탐지는 어디서나 동일하므로, 같은 입력은 브라우저와 서버에서 같은 탐지 결과를 냅니다. 정책만 다릅니다.

- **브라우저:** 대개 더 관대합니다. 사용자에게 경고하거나, 평문이 기기 밖으로 나가지 않도록 마스킹합니다.
- **서버:** 최종 권한을 가집니다. 로깅, 저장, 모델 컨텍스트 투입 전에 마스킹하거나 차단합니다.

[신뢰 모델](Trust-Model-KO)과 [안전한 통합 패턴](Safe-Integration-Patterns-KO)을 참고하세요.

## `block` 집행하기

라이브러리는 `block`에 대해 예외를 던지지 않습니다. 액션을 직접 확인하세요.

```ts
const result = scanAndRedact(request.content, { policy: serverPolicy });
if (result.findings.some((f) => f.action === "block")) {
  throw new Error("Blocked sensitive input");
}
```

[어댑터](Integrations-KO#어댑터의-실패-방식)에서는 `block` 탐지 결과가 있으면 해당 범위뿐 아니라 로그에 남는 값 **전체**를 `[REDACTED:BLOCKED]`로 바꿉니다.

## 출처

- [ARCHITECTURE.md: Detection and policy separation](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#detection-and-policy-separation)
- 가이드: [JavaScript](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/javascript.md), [Python](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/python.md), [Rust](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/rust.md), [안전한 통합](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/safe-integration.md)
- 소스: [`policy.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/policy.rs), [`types.ts`](https://github.com/redact-secret/redact-secret/blob/main/packages/javascript/src/types.ts)
