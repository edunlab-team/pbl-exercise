# OPS02_M05 실습 및 검증 가이드
## 센서별 오탐 가중치 반영 및 항적 통합 신뢰도 지수 산출 엔진 개발

### 1. 미션 목표
- **과업 개요**: 기상 가중치 매트릭스와 NIS 통계 정합성 지표 기반 High/Med/Low 3단계 등급화 체계 구축
- **개발 환경**: Python 3.9+ 및 Google Colab 환경 ([학습자용] `ops02_m05_student.ipynb` / 통합본 `OPS02_student.ipynb` · [교관·평가관 전용] `ops02_m05_solution.ipynb`)
- **최종 산출물**: `src/verification/ops02_confidence_engine.py, 신뢰도 분석 보고서`

### 2. 가상 데이터셋 안내
- **참조 데이터 파일**: `ops02_m05_dataset.json`
- **군사 보안 유의사항**: 본 실습에 사용되는 모든 좌표, 센서 제원, 비행 궤적은 가상 좌표계(원점 기준 km 단위) 기반의 교육용 모의 데이터이며 실제 군사 작전 기밀과 무관합니다.

### 2-1. 사전 확인: 데이터 구조 및 노트북 구현 대상 함수 (AI 활용 전 필수)
- **데이터셋(`ops02_m05_dataset.json`) 주요 키**: `weather_sensor_weights` (기상별 가중치), `confidence_grades` (등급 기준), `target_metrics` (목표 지표)
- **노트북 핵심 자료구조**: 확정 항적 `trk`, 기상 가중치 `WMAT`, 특징 컬럼 `FEAT = ['life', 'rps', 'nsens', 'wsup', 'nis', 'eoir_only']`, 분류기 `eng`
- **직접 구현 대상 함수 (`# [TODO : 학생 실습]` 수정 범위)**:
  - `track_features(trk, weather) -> pd.DataFrame`: 확정 항적별 6개 특징 + `id`, `label`, `true` 테이블 생성
  - `grade(F) -> tuple[np.ndarray, np.ndarray]`: `eng.predict_proba(F[FEAT])[:, 1]` 기반 신뢰도 점수 `s` 및 등급 `g`(`High`/`Med`/`Low`) 산출
- **사전 제공 유틸리티 (수정 불필요)**: `_targets()`, `make_scenario()`, `prepare()`, `ekf_predict()`, `h_polar()`, `innovation()`, `Tracker`, `run_tracker()`, `dataset()`
- **AI 프롬프트 작성 원칙**: AI에게 코드를 요청할 때 위 **데이터셋 필드명·구현 대상 함수 시그니처·반환 형식**을 함께 명시해야 기존 노트북 코드와 충돌 없이 바로 실행·검증할 수 있습니다.

### 3. 세부 단계별 수행 가이드
1. **데이터 로드 및 요구 규격 분석**: 제공된 데이터셋을 파싱하고 입출력 필드의 무결성을 점검합니다.
2. **AI Co-pilot 협업 및 알고리즘 구현**: 프롬프트 질의 예시를 활용하여 핵심 모듈 코드를 작성하고 단위 테스트로 즉시 검증합니다.
3. **핵심 성능 지표 계측 및 디버깅**: 요구된 정량 지표와 로그를 대조하여 임계치 미달 원인을 보정합니다.
4. **심화 튜닝 및 도전과제 완수**: 극한 전술 환경(악천후, 전자전, 급선회 등)을 가정한 심화 파라미터를 최적화합니다.

### 4. 핵심 검증 지표 (PASS 판정 기준)
> **핵심 판정 기준**: 정밀도/재현율 90% 이상, 신뢰도 산출 시간 10ms 이하, High 경보 시 오경보율 40% 이상 감축
- 정량적 수치가 기준치에 도달하고 단위/통합 테스트가 에러 없이 100% 통과해야 합니다.
