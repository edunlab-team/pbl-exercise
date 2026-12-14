# [ISR03 - 미션 03] 드론 통상 비행 패턴 정의 및 규칙 기반 이상 비행(급선회·호버링) 탐지 Baseline 구현

> **보안 및 활용 주의**: 본 자료는 교육용 가상 데이터(`isr03_m03_dataset.json`)만을 다룹니다. 실제 부대명, 좌표, 장비 제원 등 군사 비밀은 절대 입력하지 마세요.

## 1. 실습 준비물
- **[학습자용] 실습 노트북**: `isr03_m03_student.ipynb` (핵심 함수 `[TODO]` 직접 구현 및 실행)
- **[학습자용] 가상 데이터셋**: `isr03_m03_dataset.json` (`load_mission_dataset(3)`로 로드)
- *(안내) 교관·평가관 전용 해설 노트북(`isr03_m03_solution.ipynb`)은 별도 비공개로 관리됩니다.*

## 2. 직접 구현 대상 함수 및 수정 범위
| 구현 함수 | 입력 형식 | 출력 형식 | 수정 범위 |
| --- | --- | --- | --- |
| `rule_flags(d, plan, R=RULES)` | 전처리 DataFrame, 계획 경로(`np.ndarray`), 규칙 dict | 5개 규칙(`급선회/호버링/급강하/경로이탈/비인가구역`) bool 배열 dict | `rule_flags` 본문만 구현(`RULES`·`NFZ` 상수 활용) |
| `run_baseline(data, R=RULES)` | 비행 로그 목록(`list[(df, meta)]`), 규칙 dict | 비행별 판정 DataFrame(`id,kind,truth,pred,hits`) | `run_baseline` 본문만 구현(`clean -> rule_flags` 순차 호출) |

## 3. JSON 데이터셋 활용 및 기준값 대조 방법
- **주요 참조 키**: `rules`(`turn_rate:45.0, hover_speed:1.5, hover_sec:20, dive_m:30.0, xtrack_m:250.0`), `nfz`(`2500,2500,r=700`), `scenarios`, `compare_targets`
- **대조 절차**: 1) `ds = load_mission_dataset(3)`의 `ds['rules']`·`ds['nfz']`가 코드 상수와 일치하는지 확인하고, 2) 기본 5종(`basic_5`) 재현율 >= 85%·오경보율과 은밀 침투 5종(`hard_5`) 미탐 한계를 대조합니다.

## 4. 필수 산출물
- `src/models/isr03_baseline_model.py (필수)`
- `기본 추론 결과 보고서 (필수)`

## 5. 단계별 수행 및 검증 가이드
### Step 1. 미션3 코드를 실행해 통상 비행 기준과 기본 데이터셋 정확도를 확인한다.
- 점검 포인트: `isr03_m03_student.ipynb`에서 `rule_flags(d, plan, R=RULES)`, `run_baseline(data, R=RULES)` `[TODO]`를 구현한 뒤 실행하여 `NotImplementedError` 없이 통과하는지 확인하고, 하단 `load_mission_dataset(3)` 대조 출력에서 기준값 일치 여부를 점검하세요.

### Step 2. 유형별 탐지율 표에서 측량(survey) 비행이 오탐되는 이유를 적는다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m03_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 3. 선회율 임계값 표에서 정확도와 오탐이 바뀌는 구간을 찾는다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m03_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 4. 복합 이상 5종 탐지율이 낮은 이유를 규칙의 한계로 설명한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m03_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 5. 도전 과제 및 파라미터 튜닝 최적화
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m03_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.
