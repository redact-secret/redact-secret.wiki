# 정책과 프로파일 선택

🌐 [English](Choosing-a-Policy-and-Profile) · **한국어**

통합할 때는 두 가지를 선택합니다.

- <strong>정책(policy)</strong>은 각 탐지 결과(finding)에 무슨 일이 일어날지 결정합니다.
- **탐지기 프로파일**은 어떤 탐지기를 실행할지 결정합니다.

어느 쪽도 다른 쪽의 동작을 바꾸지 않습니다.

## 정책

### 기본값에서 시작하기

기본 정책은 무난한 범용 설정입니다.

| 탐지 결과 | 기본 액션 |
|---|---|
| 개인 키 | `block` |
| 제공자 토큰, `Bearer`/`Basic`/`Token` 자격 증명, JWT, 연결 문자열 비밀번호, OTP 시드 | 신뢰도와 관계없이 `redact` |
| 문맥 기반 할당과 신뢰도에 따라 처리가 갈리는 제공자 유형(Twilio, Datadog, New Relic 라이선스 키) | `high`이면 `redact`, `medium` 또는 `low`이면 `warn` |

가장 중요한 특성은 **약한 근거만으로 텍스트를 다시 쓰지 않는다는 점**입니다. 문서 본문에 있는 `password: followed by the token` 같은 문장은 경고만 하고 치환하지 않습니다. [정책과 액션](Policy-and-Actions-KO#기본-정책)을 참고하십시오.

### 언제 바꿔야 하나

| 상황 | 권장 정책 | 이유 |
|---|---|---|
| **로그, 트레이스, 텔레메트리** | 탐지된 모든 것을 마스킹(`() => "redact"`)하고, 개인 키를 집계하고 싶다면 개인 키에는 `block` 유지 | 오탐(false positive)의 비용은 로그 한 줄의 플레이스홀더 하나입니다. 미탐의 비용은 많은 사람이 읽는 시스템에 시크릿이 유출되는 것입니다. |
| **모델과 도구 컨텍스트** | 탐지된 모든 것을 마스킹하고 개인 키는 차단 | 모델 컨텍스트는 복사되고, 캐시되고, 그대로 되풀이됩니다. 제거하는 쪽으로 기우십시오. |
| **영구 저장되는 사용자 콘텐츠**(채팅 기록, 티켓) | 기본 정책과 `warn`에 대한 사용자 확인 | 사용자가 쓴 글을 다시 쓰면 눈에 띄고 불쾌합니다. 신뢰도 medium인 경우는 사용자가 해결하게 하십시오. |
| **브라우저 제출 전 검사** | 기본값, 또는 더 관대하게(모두 `warn`으로 두고 사용자가 결정) | 이것은 UX입니다. 집행은 서버가 합니다. |
| **서버 집행** | 브라우저보다 엄격하게 | 실제로 중요한 경계는 여기입니다. |
| **CI / pre-commit** | CLI 검사 모드(탐지 결과가 하나라도 있으면 → exit 1) | 커밋 시점에는 사람이 검토하는 비용이 작습니다. |
| **높은 보증이 필요한 수집 경로** | 제공자 또는 개인 키 탐지 결과는 모두 차단하고 나머지는 마스킹 | 조용히 정제하지 말고 거부하십시오. |

언어별 전부 마스킹 정책:

```ts
const redactAll: SecretPolicy = {
  evaluate: (f) => (f.type === "private_key" ? "block" : "redact"),
};
```

```python
def redact_all(finding, context):
    return "block" if finding.type == "private_key" else "redact"
```

### 정책이 할 수 없는 것

- **탐지를 추가할 수 없습니다.** 모든 것에 `redact`를 적용해도 탐지기가 찾은 것만 다룹니다.
- **값을 볼 수 없습니다.** `type`, `detector`, `confidence`, 위치로만 결정합니다.
- **겹치는 후보 중 어느 것이 이길지 바꿀 수 없습니다.** 이는 정책이 실행되기 전에 확정됩니다.
- **증분 세션**은 전체 탐지 결과 수를 알 수 없으므로, `findingCount`에 의존하는 정책은 전체 입력 호출에서만 동작합니다.

## 탐지기 프로파일

| | `full` (기본값) | `common` (선택 사용) |
|---|---|---|
| 탐지기 | 모든 내장 탐지기 | 구조 기반과 문맥 기반만: 개인 키, JWT, `Bearer`, 연결 URI, `otpauth://`, 이름 있는 할당 |
| 단독 제공자 토큰(한 줄에 `ghp_…`만 있는 경우) | 탐지됨, `redact` | **탐지되지 않음** |
| `Bearer` 또는 `api_key=` 안의 제공자 토큰 | 제공자 유형, 대개 `redact` | 구조 기반 또는 문맥 기반 탐지기가 보고하며, `redact` 대신 `warn`일 수 있음 |
| `full` 대비 새로운 오탐 | — | 없음 |
| 크기 / 속도(브라우저) | 기준 | 약 16% 작고 3–6배 빠름 |
| 사용 가능한 환경 | JavaScript, Python, Rust, CLI | JavaScript(`@redact-secret/core/common`), Rust(`with_common_built_in`) |

### 다음 경우에는 `full`을 쓰십시오

- 서버나 모든 집행 경로에 있는 경우. 이런 경로는 항상 `full`을 써야 합니다.
- 단독 토큰이 흔한 로그, 도구 출력, 모델 컨텍스트를 처리하는 경우
- 확신이 서지 않는 경우

### 다음 경우에는 `common`을 고려하십시오

- 스캔이 브라우저 제출 전 검사나 작은 에이전트 프로세스처럼 **예방 목적일 뿐이고**, **동시에** 나중에 서버에서 전체 스캔이 이루어지는 경우
- 단독 토큰을 미리 잡는 것보다 브라우저의 번들 크기나 지연 시간이 더 중요한 경우

JavaScript에서는 import만 바꾸면 전환됩니다.

```ts
import { initialize, scanAndRedact, PROFILE } from "@redact-secret/core/common";
await initialize();
PROFILE; // "common"
```

`full` 아티팩트를 `common` 진입점과 섞거나 그 반대로 섞으면 `initialize()`가 `INITIALIZATION_FAILED`로 실패합니다. 잘못된 탐지기 세트를 조용히 실행하는 일은 없습니다.

## 플레이스홀더

| 포매터 | 출력 | 선택하는 경우 |
|---|---|---|
| 기본 | `<SECRET_1>` | 읽는 사람이 어떤 종류의 시크릿이었는지 알 필요가 없을 때 |
| 타입 표시 | `<GITHUB_TOKEN_1>` | 하류의 사람이나 모델이 유형을 아는 것이 도움이 될 때. 예: "사용자가 GitHub 토큰을 붙여 넣었습니다" |
| 사용자 정의 | 최대 256바이트의 자체 레이블 | 조직 고유의 형식이 필요할 때. 입력과 무관하게 유지하십시오. |

## 출처

- [JavaScript 가이드: 탐지기 프로파일](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/javascript.md#detector-profiles), [Rust 가이드: 탐지기 프로파일](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/rust.md#detector-profiles)
- [README: 선택 사용 탐지기 프로파일](https://github.com/redact-secret/redact-secret/blob/main/README.md#opt-in-detector-profiles)
- [안전한 통합 가이드](https://github.com/redact-secret/redact-secret/blob/main/docs/guides/safe-integration.md)
