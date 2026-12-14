# OPS02_M10 실습 및 검증 가이드
## 다중 센서 중복 항적 통합 시뮬레이터 최종 빌드 및 통합 방공망 브리핑 패키지 완성

### 1. 미션 목표
- **과업 개요**: 전처리-EKF융합-신뢰도-COP-HITL 전 파이프라인 통합 빌드 및 지휘관 5줄 브리핑 패키지 완성
- **개발 환경**: Python 3.9+ 및 Google Colab 환경 ([학습자용] `ops02_m10_student.ipynb` / 통합본 `OPS02_student.ipynb` · [교관·평가관 전용] `ops02_m10_solution.ipynb`)
- **최종 산출물**: `src/main_ops02.py, README.md, docs/ops02_final_report.md`

### 2. 가상 데이터셋 안내
- **참조 데이터 파일**: `ops02_m10_dataset.json`
- **군사 보안 유의사항**: 본 실습에 사용되는 모든 좌표, 센서 제원, 비행 궤적은 가상 좌표계(원점 기준 km 단위) 기반의 교육용 모의 데이터이며 실제 군사 작전 기밀과 무관합니다.

### 2-1. 사전 확인: 데이터 구조 및 노트북 구현 대상 함수 (AI 활용 전 필수)
- **데이터셋(`ops02_m10_dataset.json`) 주요 키**: `self_check_10_items` (자체 점검 10항목), `briefing_metrics` (브리핑 기준 지표)
- **노트북 핵심 자료구조**: `CONFIG` (`tracker`, `high`), `@traced`, `Queue`, `clean()`, `estimate_offsets()`, `to_enu()`, `fuse()`, `evaluate()`
- **직접 구현 대상 함수 (`# [TODO : 학생 실습]` 수정 범위)**:
  - `validate(r) -> list[str]`: 미등록 센서 및 `t_sensor`/`range_km`/`az_deg` 결측·비유한 값 검증
  - `ingest(scn) -> tuple`: `validate()` 격리 → `clean()` → `estimate_offsets()` → `to_enu()` 시간순 정렬
  - `grade(t) -> str`: `CONFIG['high']` 기준 `'High'`/`'Med'` 판정
  - `main(scn) -> tuple`: `ingest` → `fuse` → `evaluate` → 등급화 및 `'Med'` HITL `Queue` 상정 후 8개 결과 튜플 반환
- **사전 제공 유틸리티 (수정 불필요)**: `_targets()`, `make_scenario()`, `estimate_offsets()`, `clean()`, `to_enu()`, `ekf_predict()`, `h_polar()`, `innovation()`, `Tracker`, `run_tracker()`, `evaluate()`, `traced()`, `fuse()`, `Queue`
- **AI 프롬프트 작성 원칙**: AI에게 코드를 요청할 때 위 **데이터셋 필드명·구현 대상 함수 시그니처·반환 형식**을 함께 명시해야 기존 노트북 코드와 충돌 없이 바로 실행·검증할 수 있습니다.

### 3. 세부 단계별 수행 가이드
1. **데이터 로드 및 요구 규격 분석**: 제공된 데이터셋을 파싱하고 입출력 필드의 무결성을 점검합니다.
2. **AI Co-pilot 협업 및 알고리즘 구현**: 프롬프트 질의 예시를 활용하여 핵심 모듈 코드를 작성하고 단위 테스트로 즉시 검증합니다.
3. **핵심 성능 지표 계측 및 디버깅**: 요구된 정량 지표와 로그를 대조하여 임계치 미달 원인을 보정합니다.
4. **심화 튜닝 및 도전과제 완수**: 극한 전술 환경(악천후, 전자전, 급선회 등)을 가정한 심화 파라미터를 최적화합니다.

### 4. 핵심 검증 지표 (PASS 판정 기준)
> **핵심 판정 기준**: End-to-End 파이프라인 실행 성공률 100%, 테스트 커버리지 85% 이상, 브리핑 수치 일치율 100%
- 정량적 수치가 기준치에 도달하고 단위/통합 테스트가 에러 없이 100% 통과해야 합니다.
