# [ISR03 - 미션 06] 드론 비행 궤적 시각화 및 이상 패턴 하이라이트 분석 대시보드 구현

> **보안 및 활용 주의**: 본 자료는 교육용 가상 데이터(`isr03_m06_dataset.json`)만을 다룹니다. 실제 부대명, 좌표, 장비 제원 등 군사 비밀은 절대 입력하지 마세요.

## 1. 실습 준비물
- **[학습자용] 실습 노트북**: `isr03_m06_student.ipynb` (핵심 함수 `[TODO]` 직접 구현 및 실행)
- **[학습자용] 가상 데이터셋**: `isr03_m06_dataset.json` (`load_mission_dataset(6)`로 로드)
- *(안내) 교관·평가관 전용 해설 노트북(`isr03_m06_solution.ipynb`)은 별도 비공개로 관리됩니다.*

## 2. 직접 구현 대상 함수 및 수정 범위
| 구현 함수 | 입력 형식 | 출력 형식 | 수정 범위 |
| --- | --- | --- | --- |
| `highlight(d, plan)` | 전처리 DataFrame, 계획 경로(`np.ndarray`) | 규칙 + `저고도`/`조종신호약화`/`고속` bool 배열 dict | `highlight` 본문만 구현(`alt<60`, `rc<25`, `speed>20`) |
| `dwell_seconds(d, radius=300, span=60)` | 전처리 DataFrame, 반경(300m), 관측 창(60초) | 체류 시간(`int`, 초) | `dwell_seconds` 본문만 구현 |

## 3. JSON 데이터셋 활용 및 기준값 대조 방법
- **주요 참조 키**: `refresh_sec`(1), `window_sec`(10), `dwell_radius_m`(300), `dwell_span_sec`(60), `highlight_thresholds`, `zones`(`NFZ`, `WATCH`), `compare_targets`
- **대조 절차**: 1) `ds = load_mission_dataset(6)`의 `zones`(NFZ·WATCH 좌표)·`dwell_radius_m=300`·`highlight_thresholds`를 코드와 대조하고, 2) 1초 스트림 갱신 평균/최대 처리시간(100ms 이내) 및 렌더링 1초 이내 달성 여부를 확인합니다.

## 4. 필수 산출물
- `src/ui/isr03_dashboard.py (또는 웹 UI 컴포넌트) (필수)`

## 5. 단계별 수행 및 검증 가이드
### Step 1. 미션6 코드를 실행해 데이터 갱신 처리시간과 이상 현황표를 확인한다.
- 점검 포인트: `isr03_m06_student.ipynb`에서 `highlight(d, plan)`, `dwell_seconds(d, radius=300, span=60)` `[TODO]`를 구현한 뒤 실행하여 `NotImplementedError` 없이 통과하는지 확인하고, 하단 `load_mission_dataset(6)` 대조 출력에서 기준값 일치 여부를 점검하세요.

### Step 2. 대시보드 4개 구성요소(3D 궤적, 지도, 조종신호 시계열, 체류 시간)를 확인한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m06_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 3. 야간 운용용 어두운 화면 대시보드 4종 구성요소(3D 궤적·지도·조종신호·체류 시간)와 1초 주기 갱신 성능을 점검한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m06_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 4. 도전 과제 및 파라미터 튜닝 최적화
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m06_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.
