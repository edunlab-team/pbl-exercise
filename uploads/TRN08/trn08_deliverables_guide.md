# TRN08 산출물 디렉토리 구조 및 저장 안내 가이드

## 1. 작업 디렉토리 구조
각 미션의 학습자 실습 노트북(`trn08_m01_student.ipynb` ~ `trn08_m10_student.ipynb`)에서 **Cell 1(공통 환경 설정)**을 실행하면 현재 작업 경로 아래에 다음 8개 산출물 디렉토리가 자동으로 생성됩니다.

```text
작업폴더/
├── docs/        # 미션 1(기초 평가·훈련 프로파일), 미션 5(교차검증 매트릭스)
├── sop/         # 미션 2(현장 관측 체크리스트·7단계 SOP·요약 카드)
├── scenarios/   # 미션 3(거리별 미디어셋 12장+·MSEL 상황 주입 시나리오)
├── logs/        # 미션 4(1차 Dry-run 실행 로그), 미션 7(스트레스 훈련 결과)
├── reports/     # 미션 6(SALUTE·SBAR 인계 프로토콜·브리핑 기록지)
├── aar/         # 미션 8(AAR 회의록·오류 분석 매트릭스)
├── eval/        # 미션 9(재평가 전후 성과 비교표·보수 교육 계획)
└── package/     # 미션 10(최종 표준 훈련 패키지·교관 지침서)
```

> **데이터셋 배치 안내:** 노트북과 같은 폴더(또는 `uploads/TRN08/` 하위)에 `trn08_mXX_dataset.json`을 배치한 뒤 실행하세요. Colab 등 단독 실행 환경에서 JSON 파일이 아직 업로드되지 않은 경우에도 `Cell 1` 실행 시 공식 교육용 가상 데이터셋이 자동으로 로드·생성됩니다.

> **참고:** 노트북을 사용하지 않고 수동으로 작성하는 경우, 터미널(PowerShell / bash)에서 아래 명령어로 디렉토리를 먼저 생성한 뒤 파일을 저장하세요.
> ```bash
> mkdir -p docs sop scenarios logs reports aar eval package
> ```

---

## 2. 미션별 필수 산출물 및 저장 경로 매핑

| 미션 | 필수 산출물 | 저장 경로 예시 | 비고 |
| --- | --- | --- | --- |
| 미션 1 | `docs/trn08_baseline_assessment.md`, 훈련 프로파일 | `docs/trn08_baseline_assessment.md` | 훈련 프로파일은 동일 문서 내 섹션 또는 `docs/` 하위 저장 |
| 미션 2 | `sop/trn08_field_checklist.md`, SOP 흐름도 | `sop/trn08_field_checklist.md` | 요약 카드(Pocket Guide)·흐름도 함께 보관 |
| 미션 3 | `scenarios/trn08_msel_scenario.json(md)`, 거리별 청취·실루엣 식별 카드(미디어셋 12장 이상) | `scenarios/trn08_msel_scenario.md` | 거리별 미디어셋 12장 이상 목록과 MSEL 10건(6:4)을 함께 수록 |
| 미션 4 | `logs/trn08_dryrun_execution_log.md`, 작성된 체크리스트 | `logs/trn08_dryrun_execution_log.md` | 초 단위 타임라인·지연시간 및 평가관 체크표 포함 |
| 미션 5 | `docs/trn08_cross_verification_sheet.md` | `docs/trn08_cross_verification_sheet.md` | `E1~E12` 판정·정답 대조·불일치 경로표 포함 |
| 미션 6 | `reports/trn08_handover_protocol.md`, 브리핑 기록지(수기·문서 기록, 부대 내 녹음 금지) | `reports/trn08_handover_protocol.md` | `SALUTE`·`SBAR` 10항목·퀴즈 5문항 기록 (음성 녹음 금지) |
| 미션 7 | `logs/trn08_stress_drill_results.md` | `logs/trn08_stress_drill_results.md` | `D1~D10` 성공률 및 1·2회차 전환시간(초) 비교 |
| 미션 8 | `aar/trn08_aar_session_minutes.md`, 오류 분석 매트릭스 | `aar/trn08_aar_session_minutes.md` | 팩트체크 기반 4요인 분류 및 SOP 1차 수정안 |
| 미션 9 | `eval/trn08_rerun_performance_comparison.md` | `eval/trn08_rerun_performance_comparison.md` | 미션 4 대비 단축률·감소율 검산 및 보수 교육 계획 포함 |
| 미션 10 | `package/trn08_standard_training_package.md`, 교관 지침서 | `package/trn08_standard_training_package.md` | 미션 1~9 검증 산출물 통합본 및 피드백 반영 내역서 |

---

## 3. 저장 및 제출 전 체크리스트
1. **경로 일치**: 파일명과 상위 디렉토리(`docs/`, `sop/` 등)가 오타 없이 일치하는가?
2. **인코딩**: Markdown(`.md`) 및 JSON(`.json`) 파일은 `UTF-8`로 저장했는가?
3. **보안·HITL 준수**: 실제 부대명·진지 위치·호출부호·실제 드론 제원/주파수가 포함되지 않았고, 부대 내 촬영·음성 녹음을 하지 않았는가?
