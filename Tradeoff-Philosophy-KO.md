# 트레이드오프 철학

🌐 [English](Tradeoff-Philosophy) · **한국어**

모든 탐지기는 두 가지 실패 사이에 놓여 있습니다. **오탐**(false positive)은 시크릿이 아닌 텍스트를 다시 쓰거나 표시합니다. **미탐**(false negative)은 실제 시크릿을 통과시킵니다. 둘 다 피하는 탐지기는 없으므로, 프로젝트의 규칙은 하나를 의도적으로 선택하고 그 선택을 기록하는 것입니다.

## 규칙

모든 동작 변경에는 [적합성 코퍼스](Conformance-Contract-KO)의 결정적 회귀 테스트와 오탐 및 미탐 트레이드오프에 대한 명시적 설명이 함께 있어야 합니다. 문법 변경과 제외 규칙 변경은 보통 [결정 기록](Decision-Log-KO)에도 남깁니다. 이 규칙은 [AGENTS.md](https://github.com/redact-secret/redact-secret/blob/main/AGENTS.md)와 [CONTRIBUTION.md](https://github.com/redact-secret/redact-secret/blob/main/CONTRIBUTION.md)에 있습니다.

## 트레이드오프를 따지는 방법

**1. 건수만큼 액션의 심각도도 중요합니다.** `warn`은 텍스트를 절대 다시 쓰지 않으므로 `warn` 수준의 오탐은 출력을 전혀 바꾸지 않습니다. `redact` 수준의 오탐은 누군가의 로그 줄이나 설정을 망가뜨립니다. 실제 자격 증명에 대한 미탐은 그것을 유출합니다. 그래서 프로젝트는 `redact` 수준의 오탐보다 `warn` 수준의 오탐을 더 쉽게 받아들이며, 둘 중 어느 것이든 잡을 수 있었던 자격 증명의 유출보다는 더 쉽게 받아들입니다.

**2. 임계값보다 구조적 신호를 우선합니다.** 접두사, 길이, 구분자, 참조 문법 같은 형태로 두 집단을 구분할 수 있다면 그 형태를 이용해 수정합니다. 구분할 수 없다면 엔트로피나 길이 임계값을 옮겨 봐야 한 실패를 다른 실패와 맞바꿀 뿐이므로, 임계값은 그대로 두고 한계를 문서화합니다.

**3. 접두사가 아니라 전체 문법으로 제외합니다.** 시크릿이 아닌 것을 제외하는 규칙은 참조의 첫 몇 글자만이 아니라 전체 형태와 일치해야 합니다. 예를 들어 `op://`만으로는 충분하지 않으며, 값이 `op://<vault>/<item>/<field>` 형태여야 합니다. 접두사만 보는 허용 목록이 있으면 공격자나 우연한 실수로 실제 값이 익숙한 접두사 뒤에 숨을 수 있습니다.

**4. 넓히기 전에 측정합니다.** base64 디코딩 같은 새로운 범위는 코퍼스에서 오탐 비용을 측정한 후에만 추가합니다. "경쟁 제품 X가 그렇게 한다"는 검토의 참고 자료일 뿐 그 자체로 이유가 되지 않습니다([평가 철학](Evaluation-Philosophy-KO) 참고).

**5. 잃은 것도 기록합니다.** 정밀도 수정으로 어떤 테스트가 기대하던 탐지 결과가 사라지면, 해당 사례를 삭제하지 않고 이유와 함께 레이블을 다시 붙여 보존합니다.

## 실제 사례

### 정밀도 우선: 시크릿이 아닌 참조

설정은 시크릿을 직접 담기보다 시크릿이 있는 위치를 가리키는 경우가 많습니다. `${API_KEY}`, `{{ secrets.TOKEN }}`, `%DB_PASSWORD%`, SQL 바인드 파라미터, `op://…`, `arn:aws:secretsmanager:…`, `@Microsoft.KeyVault(…)` 등이 그 예입니다.

이 중 어느 것도 인증에 쓸 수 없습니다. 이들을 탐지한 것은 순수한 오탐이었으며, 매일 실행되는 오탐 평가기가 찾아냈습니다. 이제 각각은 고유한 전체 문법으로 제외됩니다.

결정 기록: [template references](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md), [secret-manager references](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md), [Windows env and SQL bind parameters](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md), [interpolation and command substitution](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md).

### 재현율까지 고친 정밀도 수정: 할당은 줄 끝에서 멈춤

예전에는 `password:` 같은 문맥 기반 할당에서 현재 줄이 비어 있으면 다음 줄에서 값을 가져왔습니다. 이 때문에 Kubernetes `secret:` 블록, OpenAPI 스키마, 터미널 기록의 `Password:` 프롬프트에서 오탐이 발생했습니다.

값을 줄 종결자에서 멈추게 하자 이 오탐들이 해결되었습니다. 동시에 미탐 하나도 고쳐졌습니다. 지나치게 적극적인 건너뛰기가 다음 줄에 있는 자체 `password:` 키를 먹어 버리고 있었기 때문입니다. 결정 기록: [contextual assignment stops at the line](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-15-exclude-fully-delimited-template-references.md).

### 재현율 우선: 산문 속 `password=`

`secret: something`이나 `password= followed by…` 같은 README 산문은 중간 신뢰도의 `warn`으로 보고됩니다. 이는 오탐입니다.

그래도 유지합니다. `password=hunter2xyz` 같은 실제 약한 자격 증명도 짧고, 엔트로피가 낮고, 따옴표가 없는 똑같은 형태이기 때문입니다. 길이나 엔트로피 임계값으로는 둘을 구분할 수 없습니다. 산문을 걸러내려고 기준을 높이면 자격 증명도 함께 빠집니다. `warn`은 텍스트를 절대 다시 쓰지 않으므로 오탐의 비용은 작고, 미탐의 비용은 유출입니다.

이 결정은 조용히 바뀌지 않도록 테스트로 고정되어 있습니다. 결정 기록: [warn unconditionally on high-signal contextual names](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-20-warn-unconditionally-on-high-signal-contextual-names.md).

### 결정 대신 보류: 인코딩된 입력

CI 변수에 들어 있는 base64 인코딩된 서비스 계정 키는 현재 탐지되지 않지만, 같은 JSON이 평문이면 탐지됩니다. 팀은 두 가지 선택지를 검토했습니다.

- **탐지하되 마스킹하지 않음.** 한 번의 디코딩으로 시크릿을 복원할 수 있는 상태로 남으며, 마스킹 도구로서는 보여 주기식 탐지에 불과합니다.
- **인코딩된 블록 전체를 마스킹.** 오탐 비용이 측정되지 않았습니다.

아직은 어느 쪽도 받아들일 수 없었으므로 디코딩은 범위 밖으로 두었고, 이를 다시 논의하기 위한 기준으로 여섯 가지 명시적 질문을 정했습니다. 결정 기록: [defer encoded-input decoding](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-20-defer-encoded-input-decoding.md).

### 사용자가 선택하는 트레이드오프: `common` 프로파일

선택적으로 사용하는 `common` 프로파일은 제공자별 탐지기를 제외합니다. 오탐을 추가하지 않으며, 브라우저에서 약 16% 더 작고 3–6배 빠릅니다.

대가는 재현율입니다. `Bearer` 헤더나 이름이 붙은 할당 없이 단독으로 있는 제공자 토큰은 탐지되지 않으며, 문맥으로 잡힌 제공자 토큰은 `redact` 대신 `warn`으로 보고될 수 있습니다. 라이브러리는 두 프로파일을 모두 제공하고 차이를 명시하며, 선택은 사용자가 합니다. [README](https://github.com/redact-secret/redact-secret/blob/main/README.md#opt-in-detector-profiles)를 참고하세요.

## 문법 고정

제공자 토큰의 경우 트레이드오프는 계열마다 한 번 **문법 고정**(grammar freeze)으로 정리됩니다. 결정 기록이 제공자 문서에 근거해 정확한 접두사, 문자 집합, 길이를 고정하며, 양성, 네거티브 트윈, 경계 픽스처를 함께 둡니다.

고정된 후에는 그 문법을 바꾸는 일이 즉흥적인 정규식 수정이 아니라 검토를 거친 의도적인 사건이 됩니다. 예시: [OpenAI](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md), [Docker PAT/OAT](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md), [seven provider families](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-17-freeze-precision-contracts-for-seven-provider-families.md).

## 릴리스는 양방향으로 게이트를 통과해야 함

릴리스 후보는 재현율 손실 없이 정밀도가 향상되었음을 보여야 합니다. beta.5 게이트는 세 가지를 보여 주었습니다.

- 트윈 구분이 32/56에서 56/56으로 향상되었습니다.
- 필수 T1/T2 양성 사례가 모두 여전히 마스킹되었으며, 유출된 구간은 0개였습니다.
- 기존의 음성 사례 중 새로 탐지되기 시작한 것은 없었습니다.

의도된 동작 변경은 모두 목록으로 제시되었습니다. 게이트는 단일 정확도 점수를 발표하지 않았습니다. 결정 기록: [gate beta.5 on precision gains and positive preservation](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-18-gate-beta5-on-precision-gains-and-positive-preservation.md).
