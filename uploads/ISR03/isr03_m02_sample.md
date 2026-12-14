# [ISR03 - 미션 02] 비행로그 내 GPS 스푸핑 왜곡값 보정 및 시계열 텔레메트리 전처리 모듈 구현

> **보안 및 활용 주의**: 본 자료는 교육용 가상 데이터(`isr03_m02_dataset.json`)만을 다룹니다. 실제 부대명, 좌표, 장비 제원 등 군사 비밀은 절대 입력하지 마세요.

## 1. 실습 준비물
- **[학습자용] 실습 노트북**: `isr03_m02_student.ipynb` (핵심 함수 `[TODO]` 직접 구현 및 실행)
- **[학습자용] 가상 데이터셋**: `isr03_m02_dataset.json` (`load_mission_dataset(2)`로 로드)
- *(안내) 교관·평가관 전용 해설 노트북(`isr03_m02_solution.ipynb`)은 별도 비공개로 관리됩니다.*

## 2. 직접 구현 대상 함수 및 수정 범위
| 구현 함수 | 입력 형식 | 출력 형식 | 수정 범위 |
| --- | --- | --- | --- |
| `clean(df, weather='clear')` | 원본 DataFrame(`t,x,y,alt,speed,heading,rc`), 기상(`str`) | 보정 DataFrame(`attrs['spoof_pts']`, `attrs['missing']` 포함) | `clean` 본문만 구현(`SPOOF_THR[weather]` 사용, 데이터 생성 함수 수정 금지) |
| `pos_err(clean_df, raw_df)` | 보정 DataFrame(`t,x,y`), 원본 DataFrame(`t,x_true,y_true`) | 평균 위치 오차(`float`, m) | `pos_err` 본문만 구현 |

## 3. JSON 데이터셋 활용 및 기준값 대조 방법
- **주요 참조 키**: `spoof_thr`(`clear:12.0, night:12.0, windy:15.0, rain:19.0`), `code_column_mapping`, `flights`, `compare_targets`
- **대조 절차**: 1) `ds = load_mission_dataset(2)`의 `ds['spoof_thr']`가 코드 `SPOOF_THR`과 일치하는지 확인하고, 2) `code_column_mapping`으로 JSON 필드(`x_m` 등)↔DataFrame 컬럼(`x` 등) 대응을 파악한 뒤, 3) 처리 속도(>=1,000건/초), 오류율(0%), 보정 전후 위치 오차 및 단위 테스트 5/5 통과 여부를 대조합니다.

## 4. 필수 산출물
- `src/preprocess/isr03_preprocessor.py (필수)`
- `전처리 전후 데이터셋 (필수)`

## 5. 단계별 수행 및 검증 가이드
### Step 1. 미션2 코드를 실행해 처리 속도, 전처리 오류율, 보정 전후 위치 오차를 확인한다.
- 점검 포인트: `isr03_m02_student.ipynb`에서 `clean(df, weather='clear')`, `pos_err(clean_df, raw_df)` `[TODO]`를 구현한 뒤 실행하여 `NotImplementedError` 없이 통과하는지 확인하고, 하단 `load_mission_dataset(2)` 대조 출력에서 기준값 일치 여부를 점검하세요.

### Step 2. 스푸핑 구간을 추측항법으로 대체하는 원리를 그림(빨간 점 대 파란 선)으로 설명한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m02_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 3. 기상별 임계값 표에서 강우·강풍 조건의 오표시율이 줄어든 이유를 정리한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m02_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 4. 단위 테스트 5종의 통과 여부를 기록한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m02_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 5. 도전 과제 및 파라미터 튜닝 최적화
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m02_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.
