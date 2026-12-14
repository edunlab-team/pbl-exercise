# [ISR03 - 미션 07] 운용 주체 최종 판정을 위한 정보분석관 심층 검토(HITL) 워크플로우 설계

> **보안 및 활용 주의**: 본 자료는 교육용 가상 데이터(`isr03_m07_dataset.json`)만을 다룹니다. 실제 부대명, 좌표, 장비 제원 등 군사 비밀은 절대 입력하지 마세요.

## 1. 실습 준비물
- **[학습자용] 실습 노트북**: `isr03_m07_student.ipynb` (핵심 함수 `[TODO]` 직접 구현 및 실행)
- **[학습자용] 가상 데이터셋**: `isr03_m07_dataset.json` (`load_mission_dataset(7)`로 로드)
- *(안내) 교관·평가관 전용 해설 노트북(`isr03_m07_solution.ipynb`)은 별도 비공개로 관리됩니다.*

## 2. 직접 구현 대상 함수 및 수정 범위
| 구현 함수 | 입력 형식 | 출력 형식 | 수정 범위 |
| --- | --- | --- | --- |
| `ReviewQueue.check_integrity(self, fid, analyst, log_bytes)` | 비행 ID, 분석관 ID, 원본 로그 바이트 | 해시 일치 여부(`bool`) | `check_integrity` 메서드만 구현(해시 대조·상태 갱신·감사 로그 기록) |
| `ReviewQueue.decide(self, fid, action, analyst, reason)` | 비행 ID, 조치(`ADOPT/HOLD/REJECT`), 분석관 ID, 근거 | 없음(위반 시 `WorkflowError`) | `decide` 메서드만 구현(AI 금지, 근거 20/8자, 출처·무결성 선행, 2인 교차 검토) |
| `ReviewQueue.check_holds(self)` | 없음(`self.items`, `self.clock()` 참조) | 상신된 비행 ID 목록(`list[str]`) | `check_holds` 메서드만 구현(`HOLD_LIMIT_S=1800` 초과 상신, 자동 채택 금지) |

## 3. JSON 데이터셋 활용 및 기준값 대조 방법
- **주요 참조 키**: `hold_limit_s`(1800), `actions`, `reason_min_len`(20/8), `required_reviews_for_attribution`(2), `queue`(5건), `compare_targets`
- **대조 절차**: 1) `ds = load_mission_dataset(7)`의 `queue` 5건(`FL0032`~`FL0180`) 기대 상태와 `hold_limit_s=1800`을 확인하고, 2) 자동 채택 0건·규칙 위반 `WorkflowError` 차단·`verify_log() == (True, -1)`·보류 초과 상신 결과를 대조합니다.

## 4. 필수 산출물
- `src/hitl/isr03_approval_workflow.py (필수)`
- `docs/isr03_hitl_guide.md (필수)`

## 5. 단계별 수행 및 검증 가이드
### Step 1. 미션7 코드를 실행해 검토 순서와 차단된 규칙 위반 사례를 확인한다.
- 점검 포인트: `isr03_m07_student.ipynb`에서 `ReviewQueue.check_integrity(self, fid, analyst, log_bytes)`, `ReviewQueue.decide(self, fid, action, analyst, reason)`, `ReviewQueue.check_holds(self)` `[TODO]`를 구현한 뒤 실행하여 `NotImplementedError` 없이 통과하는지 확인하고, 하단 `load_mission_dataset(7)` 대조 출력에서 기준값 일치 여부를 점검하세요.

### Step 2. 무결성 검증 실패(FL0112)가 채택이 아닌 보류로 처리된 흐름을 확인한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m07_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 3. 2인 교차 검토가 동작하는지, 보류 기한 초과 시 상신되는지 확인한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m07_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 4. 감사 로그 변조 후 검증 결과가 어떻게 바뀌는지 본다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m07_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 5. 도전 과제 및 파라미터 튜닝 최적화
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m07_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.
