# OPS04_M01 실습 및 검증 가이드
## 샤헤드 자폭드론 및 순항미사일 복합 비행 특성 분석 및 포화경보 데이터 규격 정의

### 1. 미션 목표
- **과업 개요**: 샤헤드 자폭드론 및 순항미사일 복합 비행 특성 분석 및 포화경보 데이터 규격 정의
- **개발 환경**: Python 3.10+ 및 Google Colab (학생 실습용 `ops04_m01_student.ipynb` (또는 전체 통합 `OPS04_student.ipynb`) · 정답 해설 `ops04_m01_solution.ipynb`은 **[교관·평가관 전용 / 사후 대조용]**)
- **최종 산출물**: `data/schema/ops04_input_schema.json, docs/ops04_data_spec.md`

### 2. 가상 데이터셋 안내
- **참조 데이터 파일**: `ops04_m01_dataset.json`
- **군사 보안 및 HITL 유의사항**: 본 실습의 모든 좌표(원점 기준 km), 비행체 유형(추상 범주), 위협 등급·대응 점수는 교육용 가상 데이터이며 실제 무기 제원·부대 정보는 사용하지 않습니다. 산출되는 대응 순위는 지휘관 승인을 위한 '권고'이며 자동 승인·자동 실행은 허용되지 않습니다.

### 2-1. 사전 확인: 데이터 구조·노트북 구현 대상 함수 및 산출물 저장 절차
- **데이터셋 주요 키 (`ops04_m01_dataset.json`)**: `schema_15_fields`(15개 표준 필드), `normal_samples_20`(정상 샘플 20건), `fault_injection_tests_5`(오류 5종)
- **직접 구현 대상 함수 (`[TODO]`)**: `validate(msg)` — 입력: 단일 경보 `dict` (15개 필수 키: `track_id, sensor_id, timestamp_ms, x_km, y_km, alt_m, speed_mps, heading_deg, approach_dir, class_hint, threat_grade, rcs, weather, pos_error_m, comm_delay_ms`) → 반환: 위반 사유 문자열 `list[str]` (정상이면 `[]`)
- **수정 범위 유의**: 노트북에 이미 제공된 공통 보조 함수(`make_raid`, `geometry`, `features` 등)는 수정하지 않고, `raise NotImplementedError`가 선언된 `[TODO]` 함수 본문만 구현한 뒤 셀을 실행하세요.
- **산출물 저장 절차**: `os.makedirs('data/schema', exist_ok=True); os.makedirs('docs', exist_ok=True)` 후 `data/schema/ops04_input_schema.json`, `docs/ops04_data_spec.md` 저장

### 3. 세부 단계별 수행 가이드
1. **validate(msg) 함수를 구현하고 정상 샘플 20건의 검증 결과를 확인한다.**: `guideSteps`의 수행 절차 및 AI 협업 가이드(프롬프트·검증 포인트)를 따라 실행·검증합니다.
2. **오류 주입 5종이 각각 어떤 규칙에 걸렸는지 표로 정리한다.**: `guideSteps`의 수행 절차 및 AI 협업 가이드(프롬프트·검증 포인트)를 따라 실행·검증합니다.
3. **데이터 명세 요약표에서 기상·위치오차·통신지연 필드가 포함되었는지 확인한다.**: `guideSteps`의 수행 절차 및 AI 협업 가이드(프롬프트·검증 포인트)를 따라 실행·검증합니다.
4. **도전 과제 및 파라미터 튜닝 최적화**: `guideSteps`의 수행 절차 및 AI 협업 가이드(프롬프트·검증 포인트)를 따라 실행·검증합니다.

### 4. 핵심 검증 지표 (PASS 판정 기준)
- 본 미션은 정량 기준, 진행 기준, AI 협업·검증(HITL) 기준을 모두 충족해야 PASS로 판정됩니다.
- `guideSteps` 각 단계의 핵심 확인 지표와 `evaluationText` 기준을 대조하여 누락 없이 실행 로그와 검증 기록을 제출하세요.
