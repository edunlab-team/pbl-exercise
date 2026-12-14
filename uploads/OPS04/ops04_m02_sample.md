# OPS04_M02 실습 및 검증 가이드
## 다방향 동시 침투 항적 데이터 정제 및 센서별 경보 메시지 큐잉 전처리 구현

### 1. 미션 목표
- **과업 개요**: 다방향 동시 침투 항적 데이터 정제 및 센서별 경보 메시지 큐잉 전처리 구현
- **개발 환경**: Python 3.10+ 및 Google Colab (학생 실습용 `ops04_m02_student.ipynb` (또는 전체 통합 `OPS04_student.ipynb`) · 정답 해설 `ops04_m02_solution.ipynb`은 **[교관·평가관 전용 / 사후 대조용]**)
- **최종 산출물**: `src/preprocess/ops04_preprocessor.py, 전처리 전후 데이터셋`

### 2. 가상 데이터셋 안내
- **참조 데이터 파일**: `ops04_m02_dataset.json`
- **군사 보안 및 HITL 유의사항**: 본 실습의 모든 좌표(원점 기준 km), 비행체 유형(추상 범주), 위협 등급·대응 점수는 교육용 가상 데이터이며 실제 무기 제원·부대 정보는 사용하지 않습니다. 산출되는 대응 순위는 지휘관 승인을 위한 '권고'이며 자동 승인·자동 실행은 허용되지 않습니다.

### 2-1. 사전 확인: 데이터 구조·노트북 구현 대상 함수 및 산출물 저장 절차
- **데이터셋 주요 키 (`ops04_m02_dataset.json`)**: `sensors`(4개 센서), `stream_summary`, `preprocess_parameters`(`snr_min=0.25, jump_ratio=3.0, gap_ms=5000`), `sample_raw_messages`
- **직접 구현 대상 함수 (`[TODO]`)**: `preprocess(queues, snr_min=0.25, jump_ratio=3.0, gap_ms=5000)` — 입력: 센서별 메시지 리스트 `dict` → 반환: `(out, stats, merged)` 3-튜플
- **수정 범위 유의**: 노트북에 이미 제공된 공통 보조 함수(`make_raid`, `geometry`, `features` 등)는 수정하지 않고, `raise NotImplementedError`가 선언된 `[TODO]` 함수 본문만 구현한 뒤 셀을 실행하세요.
- **산출물 저장 절차**: `os.makedirs('src/preprocess', exist_ok=True)` 후 `%%writefile src/preprocess/ops04_preprocessor.py` 및 전처리 전후 데이터셋 저장

### 3. 세부 단계별 수행 가이드
1. **preprocess(queues, snr_min, jump_ratio, gap_ms) 함수를 구현하고 전처리 결과를 확인한다.**: `guideSteps`의 수행 절차 및 AI 협업 가이드(프롬프트·검증 포인트)를 따라 실행·검증합니다.
2. **중복·반사파·스푸핑·센서 단절 처리 건수를 기록한다.**: `guideSteps`의 수행 절차 및 AI 협업 가이드(프롬프트·검증 포인트)를 따라 실행·검증합니다.
3. **처리 속도와 오류율이 목표를 넘는지 확인한다.**: `guideSteps`의 수행 절차 및 AI 협업 가이드(프롬프트·검증 포인트)를 따라 실행·검증합니다.
4. **도전 과제 및 파라미터 튜닝 최적화**: `guideSteps`의 수행 절차 및 AI 협업 가이드(프롬프트·검증 포인트)를 따라 실행·검증합니다.

### 4. 핵심 검증 지표 (PASS 판정 기준)
- 본 미션은 정량 기준, 진행 기준, AI 협업·검증(HITL) 기준을 모두 충족해야 PASS로 판정됩니다.
- `guideSteps` 각 단계의 핵심 확인 지표와 `evaluationText` 기준을 대조하여 누락 없이 실행 로그와 검증 기록을 제출하세요.
