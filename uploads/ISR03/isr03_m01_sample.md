# [ISR03 - 미션 01] 상용 및 군용 드론 비행로그(GPS, 속도, 고도, RC제어) 데이터 스키마 및 수집 환경 분석

> **보안 및 활용 주의**: 본 자료는 교육용 가상 데이터(`isr03_m01_dataset.json`)만을 다룹니다. 실제 부대명, 좌표, 장비 제원 등 군사 비밀은 절대 입력하지 마세요.

## 1. 실습 준비물
- **[학습자용] 실습 노트북**: `isr03_m01_student.ipynb` (핵심 함수 `[TODO]` 직접 구현 및 실행)
- **[학습자용] 가상 데이터셋**: `isr03_m01_dataset.json` (`load_mission_dataset(1)`로 로드)
- *(안내) 교관·평가관 전용 해설 노트북(`isr03_m01_solution.ipynb`)은 별도 비공개로 관리됩니다.*

## 2. 직접 구현 대상 함수 및 수정 범위
| 구현 함수 | 입력 형식 | 출력 형식 | 수정 범위 |
| --- | --- | --- | --- |
| `check(name, value, rule)` | 필드명(`str`), 값(`Any`), 규칙(`dict`: type/enum/min/max/pattern) | 오류 메시지 목록(`list[str]`) | `check` 본문만 구현(`bool` 타입 예외 처리 필수) |
| `digest(records)` | 비행 기록 리스트(`list[dict]`) | SHA-256 16진수 해시(`str`) | `digest` 본문만 구현(`sort_keys=True` 직렬화) |

## 3. JSON 데이터셋 활용 및 기준값 대조 방법
- **주요 참조 키**: `schema_summary`(19개 필드·`unassessed` 원칙), `valid_samples`(5건), `fault_injected`(3건), `compare_targets`
- **대조 절차**: 1) `ds = load_mission_dataset(1)`로 `valid_samples`와 `fault_injected`를 확인하고, 2) `validate()` 실행 결과 정상 샘플 오류 `0건`·주입 오류 5종+해시 불일치 검출 여부·`attribution.status == 'unassessed'` 강제 여부를 `ds['compare_targets']`와 대조합니다.

## 4. 필수 산출물
- `data/schema/isr03_input_schema.json (필수)`
- `docs/isr03_data_spec.md (필수)`

## 5. 단계별 수행 및 검증 가이드
### Step 1. 미션1 코드를 실행해 정상 샘플 20건의 검증 결과를 확인한다.
- 점검 포인트: `isr03_m01_student.ipynb`에서 `check(name, value, rule)`, `digest(records)` `[TODO]`를 구현한 뒤 실행하여 `NotImplementedError` 없이 통과하는지 확인하고, 하단 `load_mission_dataset(1)` 대조 출력에서 기준값 일치 여부를 점검하세요.

### Step 2. 오류 주입 결과 5종과 추가로 잡힌 해시 불일치가 어떤 규칙에 걸렸는지 표로 정리한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m01_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 3. attribution.status가 'unassessed'만 허용되는 이유(수집 단계 단정 방지)를 명세서에 정리한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m01_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 4. 도전 과제 및 파라미터 튜닝 최적화
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m01_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.
