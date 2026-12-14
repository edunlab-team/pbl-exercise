# OPS02_M07 실습 및 검증 가이드
## 중복 항적 강제 분리 및 통합 확정을 위한 조작관 HITL 검토/승인 체계 구축

### 1. 미션 목표
- **과업 개요**: 상충 항적 충돌 감지, 조작관 검토 대기열 우선순위 큐 및 SHA-256 해시 체인 감사 로그 구축
- **개발 환경**: Python 3.9+ 및 Google Colab 환경 ([학습자용] `ops02_m07_student.ipynb` / 통합본 `OPS02_student.ipynb` · [교관·평가관 전용] `ops02_m07_solution.ipynb`)
- **최종 산출물**: `src/hitl/ops02_approval_workflow.py, docs/ops02_hitl_guide.md`

### 2. 가상 데이터셋 안내
- **참조 데이터 파일**: `ops02_m07_dataset.json`
- **군사 보안 유의사항**: 본 실습에 사용되는 모든 좌표, 센서 제원, 비행 궤적은 가상 좌표계(원점 기준 km 단위) 기반의 교육용 모의 데이터이며 실제 군사 작전 기밀과 무관합니다.

### 2-1. 사전 확인: 데이터 구조 및 노트북 구현 대상 함수 (AI 활용 전 필수)
- **데이터셋(`ops02_m07_dataset.json`) 주요 키**: `hitl_actions` (조치 4종), `validation_rules` (검증 규칙), `violation_test_cases_5` (위반 5종)
- **노트북 핵심 자료구조**: `WorkflowError`, `ACTIONS`, `ReviewQueue` (`tracks`, `items`, `log`, `clock`), `FakeClock`
- **직접 구현 대상 함수 (`# [TODO : 학생 실습]` 수정 범위)**:
  - `ReviewQueue.verify_log(self) -> tuple[bool, int]`: SHA-256 해시체인(`prev`, `hash`) 무결성 검증 및 변조 위치 탐지
  - `ReviewQueue.decide(self, cid, action, operator, reason)`: 5종 규칙 위반 차단(`WorkflowError`) 및 `MERGE`/`SPLIT`/`HOLD`/`DISMISS` 상태 갱신·감사 로그 기록
- **사전 제공 유틸리티 (수정 불필요)**: `ReviewQueue.__init__`, `_record`, `submit`, `pending`, `check_holds`, `commander_feedback`, `FakeClock`
- **AI 프롬프트 작성 원칙**: AI에게 코드를 요청할 때 위 **데이터셋 필드명·구현 대상 함수 시그니처·반환 형식**을 함께 명시해야 기존 노트북 코드와 충돌 없이 바로 실행·검증할 수 있습니다.

### 3. 세부 단계별 수행 가이드
1. **데이터 로드 및 요구 규격 분석**: 제공된 데이터셋을 파싱하고 입출력 필드의 무결성을 점검합니다.
2. **AI Co-pilot 협업 및 알고리즘 구현**: 프롬프트 질의 예시를 활용하여 핵심 모듈 코드를 작성하고 단위 테스트로 즉시 검증합니다.
3. **핵심 성능 지표 계측 및 디버깅**: 요구된 정량 지표와 로그를 대조하여 임계치 미달 원인을 보정합니다.
4. **심화 튜닝 및 도전과제 완수**: 극한 전술 환경(악천후, 전자전, 급선회 등)을 가정한 심화 파라미터를 최적화합니다.

### 4. 핵심 검증 지표 (PASS 판정 기준)
> **핵심 판정 기준**: 조작관 판단 반영 정확도 100%, 감사 로그 누락 0건, 비인가 조작 5건 100% 차단
- 정량적 수치가 기준치에 도달하고 단위/통합 테스트가 에러 없이 100% 통과해야 합니다.
