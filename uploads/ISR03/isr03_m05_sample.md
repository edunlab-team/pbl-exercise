# [ISR03 - 미션 05] 운용 주체(적/아군/민간) 성급한 단정 방지를 위한 불확실성 지표 및 신뢰도 엔진 개발

> **보안 및 활용 주의**: 본 자료는 교육용 가상 데이터(`isr03_m05_dataset.json`)만을 다룹니다. 실제 부대명, 좌표, 장비 제원 등 군사 비밀은 절대 입력하지 마세요.

## 1. 실습 준비물
- **[학습자용] 실습 노트북**: `isr03_m05_student.ipynb` (핵심 함수 `[TODO]` 직접 구현 및 실행)
- **[학습자용] 가상 데이터셋**: `isr03_m05_dataset.json` (`load_mission_dataset(5)`로 로드)
- *(안내) 교관·평가관 전용 해설 노트북(`isr03_m05_solution.ipynb`)은 별도 비공개로 관리됩니다.*

## 2. 직접 구현 대상 함수 및 수정 범위
| 구현 함수 | 입력 형식 | 출력 형식 | 수정 범위 |
| --- | --- | --- | --- |
| `grade(p, H, q_ok)` | 적대 확률 `p`, 정규화 엔트로피 `H`, 품질 충족 `q_ok`(`bool`) | 신뢰도 등급(`'High'|'Medium'|'Low'`) | `grade` 본문만 구현(`P_HIGH=0.60, H_MAX=0.80, P_MED=0.25`, 단정 표현 금지) |
| `assess(eng, rows, noise=None, rng=None)` | 분류 파이프라인, 특징·품질 리스트, 잡음 표준편차, 난수기 | (`ph`, `H`, `G`) 튜플 | `assess` 본문만 구현(확률 예측 → 정규화 엔트로피 → `grade` 호출) |

## 3. JSON 데이터셋 활용 및 기준값 대조 방법
- **주요 참조 키**: `thresholds`(`p_high:0.60, h_max:0.80, p_med:0.25, quality_spoof_pts_max:10, quality_missing_max:15`), `cases`, `compare_targets`
- **대조 절차**: 1) `ds = load_mission_dataset(5)`의 `ds['thresholds']`와 코드 상수를 대조하고, 2) 단정형 규칙 대비 오경보율 40% 이상 감축, ±2% 잡음 일관성 >= 90%, 분석 의견 문구 내 단정 표현 0건 여부를 확인합니다.

## 4. 필수 산출물
- `src/verification/isr03_confidence_engine.py (필수)`

## 5. 단계별 수행 및 검증 가이드
### Step 1. 미션5 코드를 실행해 단정형 규칙과 신뢰도 엔진의 오경보율을 비교한다.
- 점검 포인트: `isr03_m05_student.ipynb`에서 `grade(p, H, q_ok)`, `assess(eng, rows, noise=None, rng=None)` `[TODO]`를 구현한 뒤 실행하여 `NotImplementedError` 없이 통과하는지 확인하고, 하단 `load_mission_dataset(5)` 대조 출력에서 기준값 일치 여부를 점검하세요.

### Step 2. 적대 확률과 불확실성(정규화 엔트로피)·데이터 품질 조건을 결합한 등급 분류 근거와 임계값 민감도를 분석한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m05_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 3. 분석 의견 문구 예시가 확률·불확실성·근거·검토 필요를 모두 담고 있는지 점검한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m05_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 4. 도전 과제 및 파라미터 튜닝 최적화
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m05_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.
