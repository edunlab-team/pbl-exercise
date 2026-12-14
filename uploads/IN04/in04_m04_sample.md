# [IN04_M04] AI 번역안 직역·누락 교정 및 수정 전후 비교표 완성하기(HITL) 가이드

## 1. 미션 목적 및 활용 안내
- **참조 데이터셋**: `in04_m04_dataset.json` (M03 AI 번역 초안 8개 섹션, 에디터 교정 힌트, 브랜드 용어집 v2 추가 항목)
- **목표**: AI 번역안을 한국어 원문과 1:1 대조해 남아 있는 직역투·약한 동사·뉘앙스 오차를 **최소 5건 이상** 직접 교정하고, 수정 전후 비교표·한영 소개 페이지 최종본·업데이트된 브랜드 용어집(v2)을 확정합니다.

---

## 2. Step 1 작성 양식: 수정 전후 비교표 (최소 5건 이상)

| 섹션 | 한국어 원문 | AI 번역안 (수정 전) | 에디터 수정본 (수정 후) | 문제 유형 (`직역 / 약한동사 / 뉘앙스 / 용어통일`) | 수정 사유 (언어·마케팅적 근거) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SEC-02 | 실수할 걱정을 덜어줍니다 | so you have fewer worries about making mistakes | Ship every update error-free. | 직역 / 수동적 표현 | 한국어 우회 직역을 간결하고 자신감 있는 SaaS 톤으로 교정 |
| SEC-03 | 클릭 한 번으로 보고서 완성을 경험해 보세요 | Experience completing a report with one click. | Generate reports in a single click. | 직역 / 약한 동사 | 임팩트 있는 행동 동사(Generate)로 전환 |
| *(3건+ 추가)* | | | | | |

---

## 3. Step 2 작성 양식: 한영 소개 페이지 나란히(Parallel) 최종 확정본

> `SEC-01~08` 전체에 대해 한국어 원문과 에디터 최종 확정 영문을 나란히 배치하고, 태그·변수·수치 보존 여부를 체크하세요.

```markdown
## SEC-01. 히어로 배너 (Hero)
- KR: 일 잘하는 팀의 비밀, <strong>FlowSync AI 워크스페이스</strong>. ...
- EN: (최종 확정 영문 — <strong> 태그 및 CTA 25자(영문 공백·문장부호 포함) 이내 확인)

## SEC-02. 핵심 기능 1 (AI 비서)
- KR: ...
- EN: ...
(SEC-03 ~ SEC-08 동일 형식으로 완성)
```

---

## 4. Step 3 작성 양식: 브랜드 용어집 최종본(v2) 업데이트 기록

| 번호 | 한국어 원문 | 영문 지정 표기 (Do Use) | 사용 금지 표기 (Don't Use) | 반영 사유 |
| :---: | :--- | :--- | :--- | :--- |
| G21 | 실수 방지 / 실수 걱정 덜기 | error-free | fewer worries about making mistakes | SEC-02 에디터 교정 표현 표준화 |
| G22 | 보고서 완성 | Generate reports | Experience completing a report | SEC-03 SaaS 행동 동사 통일 |
