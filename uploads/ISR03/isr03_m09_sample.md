# [ISR03 - 미션 09] AAR 기반 비행 이상 오탐·미탐 사례 분석 및 이상 탐지 임계치 최적화

> **보안 및 활용 주의**: 본 자료는 교육용 가상 데이터(`isr03_m09_dataset.json`)만을 다룹니다. 실제 부대명, 좌표, 장비 제원 등 군사 비밀은 절대 입력하지 마세요.

## 1. 실습 준비물
- **[학습자용] 실습 노트북**: `isr03_m09_student.ipynb` (핵심 함수 `[TODO]` 직접 구현 및 실행)
- **[학습자용] 가상 데이터셋**: `isr03_m09_dataset.json` (`load_mission_dataset(9)`로 로드)
- *(안내) 교관·평가관 전용 해설 노트북(`isr03_m09_solution.ipynb`)은 별도 비공개로 관리됩니다.*

## 2. 직접 구현 대상 함수 및 수정 범위
| 구현 함수 | 입력 형식 | 출력 형식 | 수정 범위 |
| --- | --- | --- | --- |
| `predict(S, c)` | 비행별 통계 DataFrame `S`, 임계값 dict `c`(`turn,dive,ml`) | `pred` 컬럼 추가 DataFrame | `predict` 본문만 구현 |
| `summarize(S)` | `truth`, `pred` 컬럼 포함 DataFrame `S` | `{'재현율', '오경보율', '정확도'}` dict | `summarize` 본문만 구현(0 나눗셈 방지) |

## 3. JSON 데이터셋 활용 및 기준값 대조 방법
- **주요 참조 키**: `min_recall`(0.95), `ml_quantile`(0.995), `grid`(`turn:[30,45,60,90]`, `dive:[30,40,50]`, `ml:[1.0,1.2,1.5,2.0]`), `aar_false_positives`, `compare_targets`
- **대조 절차**: 1) `ds = load_mission_dataset(9)`의 `grid`·`min_recall=0.95`·`ml_quantile=0.995`를 코드와 대조하고, 2) 재보정 전후 종합 정확도 +10%p 이상 개선, 별도 회귀 시험(200건) 재현율 유지 및 `isr03_tuned_params.yaml` 출력을 검증합니다.

## 4. 필수 산출물
- `docs/isr03_aar_report.md (필수)`
- `configs/isr03_tuned_params.yaml (필수)`

## 5. 단계별 수행 및 검증 가이드
### Step 1. 미션9 코드를 실행해 초기 설정의 AAR 일지(오탐 원인별 건수)를 확인한다.
- 점검 포인트: `isr03_m09_student.ipynb`에서 `predict(S, c)`, `summarize(S)` `[TODO]`를 구현한 뒤 실행하여 `NotImplementedError` 없이 통과하는지 확인하고, 하단 `load_mission_dataset(9)` 대조 출력에서 기준값 일치 여부를 점검하세요.

### Step 2. 평시 학습 자료 보강(측량·강풍 로그) 후 격자 탐색 상위 조합과 재보정값을 확인한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m09_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 3. 재보정 전후 정확도와 회귀 시험 결과, 반복 오류를 비교한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m09_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 4. 도전 과제 및 파라미터 튜닝 최적화
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m09_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.
