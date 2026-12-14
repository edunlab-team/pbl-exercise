# OPS02_M04 실습 및 검증 가이드
## 칼만 필터(Kalman Filter) 기반 다중 센서 항적 추적 및 궤적 통합 고도화

### 1. 미션 목표
- **과업 개요**: 확장 칼만 필터(EKF)와 헝가리안 GNN 데이터 연관을 통한 10종 복합 위협 추적
- **개발 환경**: Python 3.9+ 및 Google Colab 환경 ([학습자용] `ops02_m04_student.ipynb` / 통합본 `OPS02_student.ipynb` · [교관·평가관 전용] `ops02_m04_solution.ipynb`)
- **최종 산출물**: `src/models/ops02_advanced_detector.py, 예외 탐지 테스트 결과`

### 2. 가상 데이터셋 안내
- **참조 데이터 파일**: `ops02_m04_dataset.json`
- **군사 보안 유의사항**: 본 실습에 사용되는 모든 좌표, 센서 제원, 비행 궤적은 가상 좌표계(원점 기준 km 단위) 기반의 교육용 모의 데이터이며 실제 군사 작전 기밀과 무관합니다.

### 2-1. 사전 확인: 데이터 구조 및 노트북 구현 대상 함수 (AI 활용 전 필수)
- **데이터셋(`ops02_m04_dataset.json`) 주요 키**: `ekf_params` (초기 EKF 파라미터), `evaluation_scenarios` (10종 시나리오), `target_performance` (목표 지표)
- **노트북 핵심 자료구조**: 상태벡터 `x = [px, py, vx, vy]` (4차원), 공분산 `P` (4×4), 경보 `rep` (`sensor`, `range_km`, `az_deg`, `sr`, `saz`)
- **직접 구현 대상 함수 (`# [TODO : 학생 실습]` 수정 범위)**:
  - `ekf_predict(x, P, dt, q) -> tuple[np.ndarray, np.ndarray]`: 등속도(CV) 상태·공분산 예측
  - `h_polar(x, spos) -> tuple[np.ndarray, np.ndarray]`: 극좌표 관측 예측 `[r, arctan2(dx, dy)]` 및 2×4 야코비안 `H` 계산
  - `innovation(x, P, rep) -> tuple[np.ndarray, np.ndarray, np.ndarray, float]`: 잔차 `y`(방위 `-π~π` 래핑)·`H`·`S`·`NIS` 계산
- **사전 제공 유틸리티 (수정 불필요)**: `_targets()`, `make_scenario()`, `prepare()`, `Tracker`, `run_tracker()`, `label_track()`, `evaluate()`
- **AI 프롬프트 작성 원칙**: AI에게 코드를 요청할 때 위 **데이터셋 필드명·구현 대상 함수 시그니처·반환 형식**을 함께 명시해야 기존 노트북 코드와 충돌 없이 바로 실행·검증할 수 있습니다.

### 3. 세부 단계별 수행 가이드
1. **데이터 로드 및 요구 규격 분석**: 제공된 데이터셋을 파싱하고 입출력 필드의 무결성을 점검합니다.
2. **AI Co-pilot 협업 및 알고리즘 구현**: 프롬프트 질의 예시를 활용하여 핵심 모듈 코드를 작성하고 단위 테스트로 즉시 검증합니다.
3. **핵심 성능 지표 계측 및 디버깅**: 요구된 정량 지표와 로그를 대조하여 임계치 미달 원인을 보정합니다.
4. **심화 튜닝 및 도전과제 완수**: 극한 전술 환경(악천후, 전자전, 급선회 등)을 가정한 심화 파라미터를 최적화합니다.

### 4. 핵심 검증 지표 (PASS 판정 기준)
> **핵심 판정 기준**: F1-Score 0.85 이상(Baseline 대비 +0.15p), 항적 단절률 5% 이하, 위치오차 50m 이하
- 정량적 수치가 기준치에 도달하고 단위/통합 테스트가 에러 없이 100% 통과해야 합니다.
