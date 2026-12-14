# [ISR03 - 미션 04] 비행 패턴 클러스터링 및 머신러닝 기반 은밀 침투 드론 이상 궤적 탐지 모델 고도화

> **보안 및 활용 주의**: 본 자료는 교육용 가상 데이터(`isr03_m04_dataset.json`)만을 다룹니다. 실제 부대명, 좌표, 장비 제원 등 군사 비밀은 절대 입력하지 마세요.

## 1. 실습 준비물
- **[학습자용] 실습 노트북**: `isr03_m04_student.ipynb` (핵심 함수 `[TODO]` 직접 구현 및 실행)
- **[학습자용] 가상 데이터셋**: `isr03_m04_dataset.json` (`load_mission_dataset(4)`로 로드)
- *(안내) 교관·평가관 전용 해설 노트북(`isr03_m04_solution.ipynb`)은 별도 비공개로 관리됩니다.*

## 2. 직접 구현 대상 함수 및 수정 범위
| 구현 함수 | 입력 형식 | 출력 형식 | 수정 범위 |
| --- | --- | --- | --- |
| `window_feats(d, plan, win=30, step=10)` | 전처리 DataFrame, 계획 경로, 창 길이(30초), 이동 간격(10초) | (특징 행렬 `X`, 창 시작 시각 `t0`) | `window_feats` 본문만 구현(고도·속도·선회·직진성·조종신호·NFZ·경로이탈 특징) |
| `FlightAnomalyModel.score(self, X)` | 창 특징 행렬 `X`(`np.ndarray`) | 정규화 이상 점수 배열(`np.ndarray`, >1.0 이상) | `FlightAnomalyModel.score` 메서드만 구현(`self._raw(X) / self.thr`) |

## 3. JSON 데이터셋 활용 및 기준값 대조 방법
- **주요 참조 키**: `window_sec`(30), `step_sec`(10), `quantile`(0.999), `k_clusters`(4), `flights`, `compare_targets`
- **대조 절차**: 1) `ds = load_mission_dataset(4)`의 `window_sec=30, step_sec=10, quantile=0.999, k_clusters=4`를 코드 파라미터와 대조하고, 2) 규칙 단독 대비 하이브리드 모델의 재현율·F1·ROC-AUC 및 은밀 침투 5종 개선 폭을 비교합니다.

## 4. 필수 산출물
- `src/models/isr03_advanced_detector.py (필수)`
- `예외 탐지 테스트 결과 (필수)`

## 5. 단계별 수행 및 검증 가이드
### Step 1. 미션4 코드를 실행해 규칙·ML·규칙+ML의 재현율과 오경보율을 비교한다.
- 점검 포인트: `isr03_m04_student.ipynb`에서 `window_feats(d, plan, win=30, step=10)`, `FlightAnomalyModel.score(self, X)` `[TODO]`를 구현한 뒤 실행하여 `NotImplementedError` 없이 통과하는지 확인하고, 하단 `load_mission_dataset(4)` 대조 출력에서 기준값 일치 여부를 점검하세요.

### Step 2. 시나리오 10종별 재현율 표에서 규칙이 놓친 유형을 ML이 잡았는지 확인한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m04_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 3. 정상 비행 오경보의 원인 특징(z값)을 보고 오경보 유발 패턴을 정리한다.
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m04_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.

### Step 4. 도전 과제 및 파라미터 튜닝 최적화
- 점검 포인트: 구현한 함수의 출력 지표와 `isr03_m04_dataset.json`의 `compare_targets` 기준을 대조해 근거와 해석을 산출물에 기록하세요.
