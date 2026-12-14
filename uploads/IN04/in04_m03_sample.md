# [IN04_M03] 목표 독자·브랜드 용어집 반영 현지화 프롬프트 고도화하기 가이드

## 1. 미션 목적 및 활용 안내
- **참조 데이터셋**: `in04_m03_dataset.json` (프롬프트 청사진, Few-shot 예시 2쌍, Baseline 정량 지표, 엔터프라이즈 톤 전환 테스트 섹션) 및 `in04_m01_dataset.json`(8개 섹션 원문·용어집 20개)
- **목표**: Role, Audience & Tone, 용어집 20개, 태그·수치 보존 규칙, Few-shot 예시, 자가점검 출력 포맷을 갖춘 현지화 프롬프트 v1을 실행하고 M02 Baseline 대비 개선 효과를 정량 입증합니다.

---

## 2. Step 1 작성 양식: 한영 현지화 프롬프트 템플릿 v1

```markdown
# Role
너는 글로벌 SaaS 브랜드의 영문 로컬라이제이션 카피라이터야.

# Audience & Tone
- 타겟 독자: 미국·유럽 글로벌 스타트업 프로덕트 매니저 및 팀 리더
- 브랜드 톤: 명확한(Clear), 실용적인(Actionable), 신뢰감 있는(Confident) 능동태

# Brand Glossary (20개 지정 표기 100% 준수)
(in04_m01_dataset.json의 G01~G20 표 붙여넣기)

# Rules
1. 용어집 지정 영문 표기(Do Use)를 100% 사용하고 금지어(Don't Use)는 절대 쓰지 마.
2. 숫자, 할인율, '단/프로모션 중복 불가/해지 전 자동 결제' 등 요금·약관 단서는 절대 생략하지 마(정확성 최우선).
3. '~에 도움을 줄 수 있습니다' 같은 한국어식 우회·직역을 피하고 독자 효익 중심의 짧은 능동태로 의역해.
4. HTML 태그(<strong>, <a href="...">)와 {user_name}, {plan}, {{price}} 변수는 글자 하나 바꾸지 말고 원형 유지해.
5. CTA 버튼은 동사 원형으로 시작하고 영문 공백·문장부호 포함 25자 이내로 작성해.

# Few-shot Examples
- 원문: "AI 비서가 반복 업무 시간을 아껴주는 데 도움을 줄 수 있습니다."
  - X(직역): "An AI Helper can help you to save your repetitive work time."
  - O(현지화): "Cut repetitive work in half with your AI Assistant."
- 원문: "체험 종료 전 해지하지 않으면 자동 결제됩니다."
  - X(누락): "Enjoy your free trial seamlessly."
  - O(현지화): "Automatically billed after your 14-day free trial unless canceled beforehand."

# Output Format
| 섹션ID | 최종 영문 현지화 | 사용한 용어집 단어 | 누락/태그/길이 자가점검 |
```

---

## 3. Step 2 작성 양식: Baseline vs 현지화 비교표

| 평가 항목 | M02 Baseline | M03 현지화 프롬프트 v1 | 개선 폭 / 비고 |
| :--- | :---: | :---: | :--- |
| 브랜드 용어집 준수율 | 9 / 20 (45%) | / 20 ( %) | 목표: 100% |
| 의미·수치·단서 누락 건수 | 4건 | 건 | 목표: 0건 |
| HTML 태그·변수 손상 건수 | 5건 (4개 섹션) | 건 | 목표: 0건 |
| 어색한 직역투 잔존 건수 | 5건 | 건 | M04에서 최종 교정 |
| CTA 25자(영문 공백·문장부호 포함) 이내 | 미준수 (31자·29자) | 준수 / 미준수 | Start Free Trial(16자) |

---

## 4. Step 3 작성 양식: 타겟 독자 톤 전환 테스트 (지정 2개 섹션: SEC-01 히어로 배너, SEC-04 핵심 기능 3 보안 및 권한)

| 섹션ID | 스타트업 팀장용 (속도·실용성 강조) | 엔터프라이즈 보안 담당자용 (통제·컴플라이언스 강조) | 어휘·어조 변화 포인트 |
| :--- | :--- | :--- | :--- |
| SEC-01 | *(예: Cut repetitive work in half...)* | *(예: Streamline enterprise workflows with verifiable governance...)* | |
| SEC-04 | | | |
