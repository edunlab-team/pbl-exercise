# [ISR03 - 미션 08] 장거리 전술 비행 대량 로그 주입 시뮬레이션 및 이상 탐지 처리 성능 테스트

> **보안 및 활용 주의**: 본 자료는 교육용 가상 데이터(`isr03_m08_dataset.json`)만을 다룹니다. 실제 부대명, 좌표, 장비 제원 등 군사 비밀은 절대 입력하지 마세요.

## 1. 실습 준비물
- **[학습자용] 실습 노트북**: `isr03_m08_student.ipynb` (핵심 함수 `[TODO]` 직접 구현 및 실행)
- **[학습자용] 가상 데이터셋**: `isr03_m08_dataset.json` (`load_mission_dataset(8)`로 로드)
- *(안내) 교관·평가관 전용 해설 노트북(`isr03_m08_solution.ipynb`)은 별도 비공개로 관리됩니다.*

## 2. 직접 구현 대상 함수 및 수정 범위
| 구현 함수 | 입력 형식 | 출력 형식 | 수정 범위 |
| --- | --- | --- | --- |
| `process(batch, model, budget_ms, prof)` | 배치 목록, `FlightAnomalyModel`, 예산(`ms`), 프로파일 dict | (`done`, `quar`, `degraded`) 튜플 | `process` 본문만 구현(손상 로그 격리, 배치 ML 추론, 예산 60% 초과 시 ML 지연처리 Fail-safe) |

## 3. JSON 데이터셋 활용 및 기준값 대조 방법
- **주요 참조 키**: `scenarios`(4종: 40건 기준, 240건 500%, 손상5%/잡음30%, 예산1200ms), `chunk_size`(40), `degrade_budget_ratio`(0.6), `memory_leak_limit_mb`(5.0)
- **대조 절차**: 1) `ds = load_mission_dataset(8)`의 4개 부하 시나리오 조건을 코드 `cases`와 대조하고, 2) 시스템 다운 0건, 데이터 유실률 0%(처리+격리=수신), 성능저하 모드 전환, 5회 반복 메모리 증가폭 5MB 이내 여부를 검증합니다.

## 4. 필수 산출물
- `tests/isr03_stress_test.py (필수)`
- `스트레스 테스트 분석 보고서 (필수)`

## 5. 단계별 수행 및 검증 가이드
### Step 1. 미션8 코드를 실행해 상황별 수신·처리·격리·유실·다운을 확인한다.
- 점검 포인트: `isr03_m08_student.ipynb`에서 `process(batch, model, budget_ms, prof)` `[TODO]`를 구현한 뒤 실행하여 `NotImplementedError` 없이 통과하는지 확인하고, 하단 `load_mission_dataset(8)` 대조 출력에서 기준값 일치 여부를 점검하세요.

### Step 2. 메모리 반복 측정 결과로 누수 여부를 판단한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m08_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 3. 병목 구간 비율을 보고 우선 최적화할 단계를 정한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m08_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 4. 처리 예산 부족 시 성능저하 모드(ML 지연처리)가 표시되는지 확인한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m08_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 5. 도전 과제 및 파라미터 튜닝 최적화
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m08_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.
