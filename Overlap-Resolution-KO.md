# 겹침 해소

🌐 [English](Overlap-Resolution) · **한국어**

탐지기는 독립적으로 실행되므로 여러 탐지기가 같은 텍스트를 동시에 주장하는 일이 흔합니다. `Authorization: Bearer ghp_…`는 bearer 후보, GitHub 후보, 그리고 경우에 따라 문맥 후보까지 만들어 냅니다. 겹침 해소(overlap resolution)는 이 중 어떤 후보가 탐지 결과가 될지 고릅니다. 탐지 결과는 절대 서로 겹치지 않습니다.

## 순위 키

각 후보는 다음 키로 순위가 매겨지며, 우선순위는 엄격하게 이 순서를 따릅니다.

1. **해소된 액션의 심각도:** `block` > `redact` > `warn` > `allow`. 후보의 유형과 신뢰도로 계산한, 기본 정책에서 그 후보가 *받게 될* 액션입니다.
2. **구체성:** `private-key` > `provider` > `structural` > `contextual` > `entropy`. [탐지 모델](Detection-Model-KO#근거-분류구체성)을 참고하세요.
3. **신뢰도:** `high` > `medium` > `low`.
4. **더 좁은 범위**
5. **탐지기 등록 순서**
6. **탐지기 내 생성 순서**

마지막 두 키 덕분에 다른 모든 키가 같더라도 결과가 완전히 결정적입니다.

두 후보가 경쟁하면 처음으로 값이 다른 키가 승패를 가릅니다. 동률이면 다음 키로 넘어갑니다.

```mermaid
flowchart LR
    K1["1. 해소된 액션<br/>block > redact ><br/>warn > allow"] -- 동률 --> K2["2. 구체성<br/>private-key > provider ><br/>structural > contextual ><br/>entropy"]
    K2 -- 동률 --> K3["3. 신뢰도<br/>high > medium > low"]
    K3 -- 동률 --> K4["4. 더 좁은<br/>범위"]
    K4 -- 동률 --> K5["5. 등록 순서<br/>6. 생성 순서"]
```

## 선택: 탐욕법이 아닌 최대 총 가중치

파이프라인은 순위가 가장 높은 후보를 고르고 그와 겹치는 것을 모두 버리는 단순한 방식을 쓰지 않습니다. 서로 겹치지 않는 후보들 가운데 근거 가중치의 **합**이 가장 큰 집합을 선택합니다. 이는 고전적인 가중 구간 스케줄링 문제이며, `O(n log n)`으로 정확하게 풉니다.

가중치는 약한 후보를 아무리 많이 모아도, 더 높은 키에서 더 강한 후보 하나를 넘어설 수 없도록 조정되어 있습니다. 그 결과는 다음과 같습니다.

- 더 약한 액션으로 해소될 후보는 더 엄격한 액션으로 해소될, 겹치는 후보를 **절대** 밀어내지 못합니다.
- 더 강한 키에서 동률인 경우, 서로 떨어진 두 개 이상의 후보가 함께 이 둘과 모두 겹치는 넓은 후보 하나를 이길 수 있습니다.

살아남은 후보는 탐지 결과가 되고, 위치순으로 정렬되어 `finding-1`부터 번호가 매겨집니다.

## 액션 심각도가 먼저인 이유

예전에는 순위가 구체성에서 시작했습니다. 이 때문에 실제 결함이 생겼습니다.

New Relic 라이선스 키는 `newrelic` 키워드 근처의 불투명한 16진수 값으로 인식됩니다. 이 탐지기는 `provider` 구체성이지만 신뢰도는 `medium`뿐이어서 기본적으로 경고만 합니다. `newrelic Authorization: Bearer <value>`에서 New Relic 후보가 구체성으로 `Bearer` 후보를 이겼습니다. 그 결과 값이 마스킹되지 않고 **경고**만 되었습니다.

근거가 더 많은데 보호는 더 약해진 것으로, 실패 시 차단(fail closed)을 지향하는 도구로서는 거꾸로 된 동작입니다. 이제는 심각도가 먼저이므로 `Bearer` 후보가 이기고 값이 마스킹됩니다. [Resolve overlap precedence by resolved-action severity](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-resolve-overlap-precedence-by-resolved-action-severity.md)를 참고하세요.

## 정책은 승자에 영향을 주지 않습니다

순위는 호출자의 정책이 아니라 라이브러리의 고정된 **기본** 액션 분류를 사용합니다. 겹침 해소는 어떤 정책도 호출되기 전에 끝납니다.

따라서 주어진 입력에 대해 어떤 정책에서든 같은 후보가 이깁니다. 더 엄격하거나 느슨한 사용자 정의 정책은 그 승자에 적용되는 액션만 바꿉니다. 이렇게 해서 [탐지와 정책의 분리](Design-Principles-KO#탐지와-정책의-분리)가 유지됩니다. 집행 방식을 바꿔도 탐지된 내용은 바뀌지 않습니다.

## 예시

각 행은 [적합성 코퍼스](https://github.com/redact-secret/redact-secret/blob/main/conformance/fixtures/synchronous-corpus.json)의 픽스처로 뒷받침됩니다.

| 입력 형태 | 후보 | 승자 | 이유 | 픽스처 |
|---|---|---|---|---|
| `access_token=ghp_…` | 문맥, GitHub(provider) | GitHub | 액션이 같고 provider가 더 구체적 | `github-overlap-context` |
| `Authorization: Bearer <datadog key>` | bearer(structural), Datadog API 키(provider, high) | Datadog | 액션이 같고 provider가 더 구체적 | `datadog-api-key-overlap-beats-bearer-token` |
| `Bearer <JWT>` | bearer(structural), JWT(structural) | JWT | 액션, 구체성, 신뢰도, 범위가 모두 같고 JWT가 등록 순서상 앞섬 | `bearer-overlap-jwt` |
| `newrelic Authorization: Bearer <hex>` | New Relic 라이선스 키(provider, medium → warn), bearer(structural → redact) | bearer | 구체성보다 더 엄격한 액션이 먼저 이김 | `bearer-token-overlap-beats-new-relic-license-key` |
| 자격 증명 이름에 할당된 PEM 블록 | 문맥, 개인 키 | 개인 키 | `block`이 가장 엄격한 액션 | `private-key-overlap-context` |

## 호출자가 제공한 탐지 결과

`redact(input, findings)`는 겹침을 해소하지 **않습니다**. 탐지 결과를 정렬한 뒤, 겹치거나(`INVALID_FINDINGS`), 경계를 벗어나거나, 문자 경계에 맞지 않는 것을 거부합니다. `scan`을 거치지 않을 때 충돌하는 탐지 결과를 정리하는 것은 호출자의 몫입니다.

## 출처

- [ARCHITECTURE.md: Canonical processing pipeline](https://github.com/redact-secret/redact-secret/blob/main/ARCHITECTURE.md#canonical-processing-pipeline)
- [API 개념: 겹침과 치환](https://github.com/redact-secret/redact-secret/blob/main/docs/reference/api-contract.md#overlap-and-replacement)
- 결정 기록: [Resolve overlap precedence by resolved-action severity](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-resolve-overlap-precedence-by-resolved-action-severity.md), [Select optimal disjoint candidates by total evidence weight](https://github.com/redact-secret/redact-secret/blob/main/docs/decisions/2026-09-19-select-optimal-disjoint-candidates-by-total-evidence-weight.md)
- 소스: [`pipeline.rs`](https://github.com/redact-secret/redact-secret/blob/main/crates/secret-scan-core/src/pipeline.rs)
