# 벤치마크

🌐 [English](Benchmarks) · **한국어**

[redact-secret-benchmarks](https://github.com/redact-secret/redact-secret-benchmarks)는 별도 저장소입니다. 같은 합성 코퍼스에 Redact Secret과 다른 스캐너를 실행하고, 각 스캐너가 보고한 내용을 기록합니다.

이 저장소의 목적은 **발견**, 즉 동작이 잘못되었거나 아직 입증되지 않은 지점을 찾는 것입니다. 순위표도 아니고 릴리스 게이트(release gate)도 아닙니다.

## 비교 대상

| 스캐너 | 실행 방식 |
|---|---|
| Redact Secret | **게시된 npm 패키지**를 소비자가 설치하는 것과 똑같이 버전을 고정해 사용 |
| Gitleaks | 외부 바이너리, 기본 규칙 |
| TruffleHog | 외부 바이너리, `--no-verification --no-update`, 미검증 결과 포함 |
| flare-redact | 버전을 고정한 npm 패키지 |

자격 증명 검증은 어떤 경우에도 요청하지 않습니다. 바이너리가 없는 스캐너는 0점이 아니라 <strong>사용 불가(unavailable)</strong>로 보고합니다. TruffleHog는 AGPL 라이선스이므로 외부 프로세스로만 호출합니다. 소스를 포함하거나 링크하지 않으며, 이 작업을 제품 저장소 밖에서 하는 이유 중 하나도 이것입니다.

## 결과 채점 방식

**정답 데이터에는 범위가 두 개 있습니다.** 각 시크릿(secret)에는 내부 구간(시크릿 바이트)과 커버 허용 범위(envelope, 연결 URI 전체처럼 여전히 허용되는 가장 넓은 마스킹)가 있습니다. 오프셋은 UTF-8 바이트 기준입니다.

**시크릿 구간마다 결과가 하나 매겨집니다.**

| 결과 | 의미 | 유출 여부 |
|---|---|---|
| `EXACT` | 탐지 결과가 구간과 정확히 일치 | 아니요 |
| `COVERED` | 하나의 탐지 결과가 허용 범위 안에서 구간을 포함 | 아니요 |
| `OVERBROAD` | 하나의 탐지 결과가 허용 범위를 넘어서 구간을 포함 | 아니요, 다만 부수 피해 발생 |
| `PARTIAL` | 겹치지만 구간 전체를 포함하는 단일 탐지 결과가 없음(두 탐지 결과에 걸친 시크릿 포함) | **예** |
| `MISS` | 아무것도 없음 | **예** |

**핵심 지표는 종류 × 등급별로 보고하며**, 스캐너 전체 합계로는 보고하지 않습니다.

- **유출 구간 비율** (`must-redact` 픽스처): `PARTIAL` + `MISS` 구간 ÷ 시크릿 구간
- **오경보 비율** (`must-not-flag` 픽스처): 플래그된 대조군 ÷ 대조군
- **부수 피해 비율**: 모든 허용 범위 밖에서 마스킹된 바이트 ÷ 시크릿 바이트
- **트윈 판별률**: 양성은 커버되고 트윈은 깨끗한 쌍 ÷ 전체 쌍

픽스처 **종류**는 `must-redact`, `must-not-flag`, `policy`입니다. policy 행은 별도 제목 아래에 보고합니다. 여기서 불일치는 결함이 아니라 정책 차이이기 때문입니다. **등급**은 T0–T3입니다([근거 등급](Evidence-Tiers-and-Family-Qualification-KO) 참고). T0 행은 기록하되 채점하지 않습니다.

## 집계: 방어 가능한 가장 나쁜 숫자

엔진 v1.1은 모든 비율을 `{ point, bound, n, direction }` 형태로 게시합니다. `bound`는 비관적인 쪽의 Wilson 점수 경계이므로, 표본이 작다고 실제보다 좋아 보이지 않습니다. 숫자를 정직하게 유지하는 규칙이 두 가지 더 있습니다.

- **측정되지 않은 사례도 분모에 남습니다.** 측정되지 않았거나, 불안정하거나, 검토되지 않은 항목은 사라지지 않고 스캐너에 불리하게 집계됩니다.
- **모든 스캐너를 재실행합니다.** 두 실행 결과가 다르면 결과는 통과가 아니라 `unstable`입니다.

근거가 너무 부족하면 비율을 게시하지 않고 사유(`insufficient-evidence`, `insufficient-coverage`)와 함께 보류합니다.

## 숫자가 의미하지 않는 것

- **제품 순위가 아닙니다.** 코퍼스는 프로젝트가 관리하고, 일부는 Redact Secret 자체 탐지기 레지스트리에서 생성되었으며, 아직 초안 검토 중입니다. 한 제품이 다른 제품보다 낫다는 것을 보여 줄 수 없습니다.
- **코퍼스 상대적입니다.** 유출 구간 비율은 이 코퍼스를 기준으로 한 값입니다. 스캐너 간 비교는 한 번의 실행에서 같은 종류 × 등급 그룹 안에서만 유효합니다.
- **실제 트래픽에서의 정확도가 아닙니다.** 코퍼스는 운영 환경 자격 증명(credential)의 대표 표본이 아닙니다.
- **속도 벤치마크가 아닙니다.** 경과 시간에는 어댑터 오버헤드가 포함되며 진단 용도로만 씁니다.

## 코퍼스

| 코퍼스 | 역할 |
|---|---|
| Development | 일상적인 발견 작업 |
| Regression | 고정된 비교 기준점(method 10) |
| Holdout | 일반 개발 명령으로는 읽을 수 없는 격리된 사례. 저장소에 커밋된 holdout 사례는 공개 대조군이며 어떤 성능 주장의 근거도 되지 않습니다. |

생성된 자격 증명 자료는 절대 커밋하지 않습니다. SHA-256 매니페스트만 커밋합니다.

## 결과가 전달되는 곳

- `npm run bench`는 카테고리별 JSON을 `public/results/` 아래에 쓰고, 작은 사이트(`/report`, `/coverage`, `/support`, `/how-to-read`, …)가 이를 제공합니다.
- `eval:publish`는 허용 목록 기반이고 스키마 검증을 거친 **공개 투영본**을 만듭니다. 시드, 소스 경로, 오류 텍스트, 일치한 값은 들어 있지 않습니다.
- 릴리스별 비교는 [`docs/`](https://github.com/redact-secret/redact-secret-benchmarks/tree/main/docs)에 정리되어 있습니다. 예: [beta-5-results.md](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/reports/beta-5/results.md)
- 계열 근거는 [지원 매트릭스](Supported-Credentials-KO)에 반영됩니다.
- 발견된 결함은 [탐지 결과 승격 수명주기](Finding-Promotion-Lifecycle-KO)로 들어갑니다.

## 근거 안전성

- 결과에는 범위와 개수만 들어가며, 일치한 값, 스캐너 원본 출력, 픽스처 내용은 절대 포함하지 않습니다.
- 스캐너 원본 출력은 메모리에만 머뭅니다. 각 프로세스에는 120초 타임아웃과 16 MiB 출력 상한이 있으며, 실패 시 stdout/stderr를 표시하지 않습니다.
- 원본 출력이나 일치한 값을 이슈에 붙여 넣지 마십시오.
- 실제 자격 증명이나 제공자가 발급한 자격 증명은 쓰지 않습니다. 암호학적 대조군은 고정된 공개 테스트 시드를 사용하며 어디에도 배포하지 않습니다.

## 출처

- [Benchmarks README](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/README.md), [스캐너 어댑터](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/scanners/README.md), [holdout 수명주기](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/holdout/README.md)
- [측정 프로토콜 v4](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/measurement-v4.md), [평가 엔진 v1.1](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/specs/evaluation-engine-v1.1.md)
- 결정 기록: [Adopt measurement protocol v4](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-17-adopt-measurement-protocol-v4.md), [Tighten evaluation accounting](https://github.com/redact-secret/redact-secret-benchmarks/blob/main/docs/decisions/2026-09-19-tighten-evaluation-accounting-v1-1.md)
