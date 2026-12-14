# [ISR03 - 미션 10] 드론 비행로그 이상 탐지 시스템 통합 검증 및 ISR 정보판단 브리핑 패키지 완성

> **보안 및 활용 주의**: 본 자료는 교육용 가상 데이터(`isr03_m10_dataset.json`)만을 다룹니다. 실제 부대명, 좌표, 장비 제원 등 군사 비밀은 절대 입력하지 마세요.

## 1. 실습 준비물
- **[학습자용] 실습 노트북**: `isr03_m10_student.ipynb` (핵심 함수 `[TODO]` 직접 구현 및 실행)
- **[학습자용] 가상 데이터셋**: `isr03_m10_dataset.json` (`load_mission_dataset(10)`로 로드)
- *(안내) 교관·평가관 전용 해설 노트북(`isr03_m10_solution.ipynb`)은 별도 비공개로 관리됩니다.*

## 2. 직접 구현 대상 함수 및 수정 범위
| 구현 함수 | 입력 형식 | 출력 형식 | 수정 범위 |
| --- | --- | --- | --- |
| `validate_log(df, m)` | 비행 로그 DataFrame, 메타 dict | 검증 오류 메시지 목록(`list[str]`) | `validate_log` 본문만 구현(`@cover` 유지) |
| `grade(p, h, q_ok)` | 적대 확률, 불확실성, 품질 충족 여부 | 신뢰도 등급(`'High'|'Medium'|'Low'`) | `grade` 본문만 구현(`CONFIG` 상수 사용, `@cover` 유지) |
| `statement(fid, g, p, h, kinds)` | 비행 ID, 등급, 확률, 불확실성, 이상 유형 | 비단정 보고 문구(`str`) | `statement` 본문만 구현(단정 표현 금지, `@cover` 유지) |

## 3. JSON 데이터셋 활용 및 기준값 대조 방법
- **주요 참조 키**: `tuned_config`(`turn_rate:60, dive_m:40, ml_threshold:1.2, ml_quantile:0.995, p_high:0.60, h_max:0.80, p_med:0.25`), `self_checks`(10항목), `compare_targets`
- **대조 절차**: 1) `ds = load_mission_dataset(10)`의 `tuned_config`가 코드 `CONFIG`와 일치하는지 확인하고, 2) 10대 자가검증(`self_checks`) 전원 통과·기능 커버리지 100%·단정 문구 0건·자동 채택 0건·감사 해시 체인 무결성을 대조합니다.

## 4. 필수 산출물
- `src/main_isr03.py, README.md, docs/isr03_final_report.pdf(md) (필수)`

## 5. 단계별 수행 및 검증 가이드
### Step 1. 미션10 코드를 실행해 자체 점검 10개 항목이 모두 PASS인지 확인한다.
- 점검 포인트: `isr03_m10_student.ipynb`에서 `validate_log(df, m)`, `grade(p, h, q_ok)`, `statement(fid, g, p, h, kinds)` `[TODO]`를 구현한 뒤 실행하여 `NotImplementedError` 없이 통과하는지 확인하고, 하단 `load_mission_dataset(10)` 대조 출력에서 기준값 일치 여부를 점검하세요.

### Step 2. 손상 로그 차단과 기능 커버리지 결과를 확인한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m10_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 3. 10대 통합 자가검증(단정 문구 0건·자동 채택 0건·감사 해시 체인·커버리지 100%) 결과를 최종 브리핑 패키지에 정리한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m10_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 4. 도전 과제 및 파라미터 튜닝 최적화
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m10_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.
