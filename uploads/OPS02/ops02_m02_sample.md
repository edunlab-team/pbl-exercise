# OPS02_M02 실습 및 검증 가이드
## 이종 센서 시각 동기화(Time-sync) 및 공간 좌표계(ENU) 변환 전처리 구현

### 1. 미션 목표
- **과업 개요**: 센서 시계 오차(Median) 보정 및 국소 극좌표의 전술 직교좌표(ENU) 변환 파이프라인 구현
- **개발 환경**: Python 3.9+ 및 Google Colab 환경 ([학습자용] `ops02_m02_student.ipynb` / 통합본 `OPS02_student.ipynb` · [교관·평가관 전용] `ops02_m02_solution.ipynb`)
- **최종 산출물**: `src/preprocess/ops02_preprocessor.py, 전처리 전후 데이터셋`

### 2. 가상 데이터셋 안내
- **참조 데이터 파일**: `ops02_m02_dataset.json`
- **군사 보안 유의사항**: 본 실습에 사용되는 모든 좌표, 센서 제원, 비행 궤적은 가상 좌표계(원점 기준 km 단위) 기반의 교육용 모의 데이터이며 실제 군사 작전 기밀과 무관합니다.

### 2-1. 사전 확인: 데이터 구조 및 노트북 구현 대상 함수 (AI 활용 전 필수)
- **데이터셋(`ops02_m02_dataset.json`) 주요 키**: `reference_origin` (기준점), `sensor_clocks` (시계 오차), `high_speed_target` (고속 표적), `preprocessing_test_suite_6` (단위 테스트 6종)
- **노트북 핵심 자료구조**: `scn['heartbeats']` (`sensor`, `t_ref`, `t_sensor`), `scn['reports']` (`msg_id`, `sensor`, `t_sensor`, `range_km`, `az_deg`, `sr`, `saz`)
- **직접 구현 대상 함수 (`# [TODO : 학생 실습]` 수정 범위)**:
  - `estimate_offsets(heartbeats) -> dict[str, float]`: 센서별 `(t_sensor - t_ref)` 중앙값 추정
  - `clean(reports) -> tuple[list[dict], dict[str, int]]`: 중복(`msg_id`)·결측·범위 밖(`max_r * 1.1` 초과) 경보 필터링
  - `to_enu(r, offsets) -> dict`: 시계 오차 보정(`t`) 및 국소 극좌표(`range_km`, `az_deg`) → 전술 ENU(`x`, `y` km) 변환
- **사전 제공 유틸리티 (수정 불필요)**: `_targets()`, `make_scenario()`, `meas_cov()`, `prepare()`, `lla_to_ecef()`, `ecef_to_enu()`, `enu_to_ecef()`, `ecef_to_lla()`, `along_bias()`
- **AI 프롬프트 작성 원칙**: AI에게 코드를 요청할 때 위 **데이터셋 필드명·구현 대상 함수 시그니처·반환 형식**을 함께 명시해야 기존 노트북 코드와 충돌 없이 바로 실행·검증할 수 있습니다.

### 3. 세부 단계별 수행 가이드
1. **데이터 로드 및 요구 규격 분석**: 제공된 데이터셋을 파싱하고 입출력 필드의 무결성을 점검합니다.
2. **AI Co-pilot 협업 및 알고리즘 구현**: 프롬프트 질의 예시를 활용하여 핵심 모듈 코드를 작성하고 단위 테스트로 즉시 검증합니다.
3. **핵심 성능 지표 계측 및 디버깅**: 요구된 정량 지표와 로그를 대조하여 임계치 미달 원인을 보정합니다.
4. **심화 튜닝 및 도전과제 완수**: 극한 전술 환경(악천후, 전자전, 급선회 등)을 가정한 심화 파라미터를 최적화합니다.

### 4. 핵심 검증 지표 (PASS 판정 기준)
> **핵심 판정 기준**: 처리 속도 1,000건/초 이상, 전처리 오류율 0%, 단위 시험 6종 전체 PASS
- 정량적 수치가 기준치에 도달하고 단위/통합 테스트가 에러 없이 100% 통과해야 합니다.
