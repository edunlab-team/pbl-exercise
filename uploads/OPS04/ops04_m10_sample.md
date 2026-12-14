# OPS04_M10 실습 및 검증 가이드
## 샤헤드·미사일 포화경보 우선순위 시스템 최종 통합 및 방공작전 브리핑 패키지 완성

### 1. 미션 목표
- **과업 개요**: 샤헤드·미사일 포화경보 우선순위 시스템 최종 통합 및 방공작전 브리핑 패키지 완성
- **개발 환경**: Python 3.10+ 및 Google Colab (학생 실습용 `ops04_m10_student.ipynb` (또는 전체 통합 `OPS04_student.ipynb`) · 정답 해설 `ops04_m10_solution.ipynb`은 **[교관·평가관 전용 / 사후 대조용]**)
- **최종 산출물**: `src/main_ops04.py, README.md, docs/ops04_final_report.pdf(md)`

### 2. 가상 데이터셋 안내
- **참조 데이터 파일**: `ops04_m10_dataset.json`
- **군사 보안 및 HITL 유의사항**: 본 실습의 모든 좌표(원점 기준 km), 비행체 유형(추상 범주), 위협 등급·대응 점수는 교육용 가상 데이터이며 실제 무기 제원·부대 정보는 사용하지 않습니다. 산출되는 대응 순위는 지휘관 승인을 위한 '권고'이며 자동 승인·자동 실행은 허용되지 않습니다.

### 2-1. 사전 확인: 데이터 구조·노트북 구현 대상 함수 및 산출물 저장 절차
- **데이터셋 주요 키 (`ops04_m10_dataset.json`)**: `virtual_assets`, `integrated_situations_count`(5종), `self_check_7_items`, `config_challenge_param`, `briefing_summary_template_5`
- **직접 구현 대상 함수 (`[TODO]`)**: `assess(df, clf)` → 8개 컬럼(`asset, tti_s, p, spoof_flag, index_, level, conf, grade`) 추가 `pd.DataFrame` 및 `run(seed, clf)` → 결과 딕셔너리(`raw, df, bad, a, rec, q, ms`) 반환
- **수정 범위 유의**: 노트북에 이미 제공된 공통 보조 함수(`make_raid`, `geometry`, `features` 등)는 수정하지 않고, `raise NotImplementedError`가 선언된 `[TODO]` 함수 본문만 구현한 뒤 셀을 실행하세요.
- **산출물 저장 절차**: `os.makedirs('src', exist_ok=True); os.makedirs('docs', exist_ok=True)` 후 `src/main_ops04.py`, `README.md`, `docs/ops04_final_report.md` 저장

### 3. 세부 단계별 수행 가이드
1. **assess(df, clf)와 run(seed, clf) 통합 파이프라인을 구현하고 5개 상황 통합 결과를 확인한다.**: `guideSteps`의 수행 절차 및 AI 협업 가이드(프롬프트·검증 포인트)를 따라 실행·검증합니다.
2. **자체 점검 7개 항목의 PASS/FAIL을 확인한다.**: `guideSteps`의 수행 절차 및 AI 협업 가이드(프롬프트·검증 포인트)를 따라 실행·검증합니다.
3. **브리핑 요약 5개 항목을 실행 결과 수치와 대조한다.**: `guideSteps`의 수행 절차 및 AI 협업 가이드(프롬프트·검증 포인트)를 따라 실행·검증합니다.
4. **도전 과제 및 파라미터 튜닝 최적화**: `guideSteps`의 수행 절차 및 AI 협업 가이드(프롬프트·검증 포인트)를 따라 실행·검증합니다.

### 4. 핵심 검증 지표 (PASS 판정 기준)
- 본 미션은 정량 기준, 진행 기준, AI 협업·검증(HITL) 기준을 모두 충족해야 PASS로 판정됩니다.
- `guideSteps` 각 단계의 핵심 확인 지표와 `evaluationText` 기준을 대조하여 누락 없이 실행 로그와 검증 기록을 제출하세요.
