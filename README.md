# OhMyHotel Global Marketing — Weekly Report

> **Live dashboard**: [bstars00-rgb.github.io/marketing](https://bstars00-rgb.github.io/marketing/)

OhMyHotel Global 마케팅팀(Allen · Noelle)의 주간 보고서 대시보드입니다. 세일즈 보고서와 역할을 명확히 구분하여 **마케팅 활동이 만든 귀속 매출·ROAS·CAC**를 중심으로 트래킹합니다.

---

## 📂 레포 구조

```
marketing/
├── index.html          ← 대시보드 페이지 (절대 수정하지 말 것)
├── .nojekyll           ← GitHub Pages가 엑셀 파일을 서빙하게 하는 플래그
├── README.md
├── DEPLOY.md           ← GitHub Pages 배포 방법 (처음 한 번만)
└── data/               ← 이 폴더의 엑셀만 매주 업데이트
    ├── meta.xlsx       ← 기간·KPI·매출 추이·매출 소스
    ├── channels.xlsx   ← 채널별 광고 성과
    ├── campaigns.xlsx  ← 진행 캠페인 + AI 분석
    ├── content.xlsx    ← 플랫폼·포스트 + AI 인사이트
    ├── osp.xlsx        ← OSP 호텔별 성과
    ├── issues.xlsx     ← 이슈·의사결정 요청
    └── brief.xlsx      ← AI가 작성한 Weekly Brief + Next Week Focus
```

---

## 🔄 매주 업데이트 워크플로 (5단계 · 약 30분)

### 1단계 · 레포 클론 (처음 한 번만)

```bash
git clone https://github.com/bstars00-rgb/marketing.git
cd marketing
```

또는 GitHub 웹에서 직접 파일 편집 가능 (클론 없이).

### 2단계 · 엑셀 파일 수치 업데이트

`/data` 폴더 안의 엑셀 7개를 매주 금요일까지 갱신합니다. **파일명과 시트명은 절대 바꾸지 마세요.**

각 파일의 첫 행(헤더)과 마지막 행(💡 설명 박스)은 그대로 두고, 데이터 행만 교체합니다.

### 3단계 · Claude에게 AI 섹션 작성 요청

수치 업데이트가 끝나면 Claude 대화창에 이번 주 엑셀 파일들을 첨부하고 다음을 차례로 요청합니다:

| 요청 | 결과 저장 위치 |
|------|---------------|
| "Weekly Brief 작성해줘" | `brief.xlsx` → `weekly_brief` 시트 → A2 셀 |
| "캠페인 성과 분석해줘" | `campaigns.xlsx` → `ai_analysis` 시트 → A2 셀 |
| "콘텐츠 패턴 분석해줘" | `content.xlsx` → `ai_insights` 시트 → A2 셀 |
| "Next Week Focus 만들어줘" | `brief.xlsx` → `next_week` 시트 → A2 셀 |

Claude가 준 markdown 텍스트를 해당 셀에 **그대로 붙여넣기**만 하면 됩니다. (표·굵은 글씨·줄바꿈 모두 자동 렌더링)

### 4단계 · GitHub에 커밋 & 푸시

```bash
git add data/
git commit -m "Weekly update: 2026-04-18"
git push
```

GitHub 웹 UI에서 파일 단위로 업로드하는 것도 가능합니다. (아래 섹션 참조)

### 5단계 · 자동 반영 확인

푸시 후 1~2분 뒤 [https://bstars00-rgb.github.io/marketing/](https://bstars00-rgb.github.io/marketing/) 접속 → 상단 [🔄 새로고침] 버튼으로 캐시 무시하고 최신 데이터 로드.

---

## 💡 중복 방지 원칙 (세일즈 보고서와의 구분)

| | 세일즈 보고서 | 마케팅 보고서 (이것) |
|---|---|---|
| 매출 관점 | 채널(OTA)이 가져온 **전체 매출** | 마케팅 활동이 만든 **귀속 매출** |
| 핵심 KPI | 예약·TTV·Revenue, Ctrip 의존도 | ROAS·CAC·마케팅 기여율·귀속 예약 |
| 데이터 소스 | ELLIS · OTA 세틀먼트 | Meta/Google Ads, SNS Insights, 인플루언서 리포트 |

같은 매출을 두 번 집계하지 않습니다. 마케팅은 **선행지표(Reach/Engagement) → 결과지표(귀속 매출)** 의 풀 퍼널을 담당합니다.

---

## 🛠 GitHub 웹에서 직접 업데이트하는 방법 (클론 없이)

1. [레포의 data 폴더](https://github.com/bstars00-rgb/marketing/tree/main/data) 접속
2. 수정할 엑셀 파일 클릭 → 우측 상단 `⋯` → **Delete file** → Commit
3. 다시 data 폴더로 돌아와 **Add file → Upload files**
4. 로컬에서 수정한 엑셀 파일을 끌어다 놓기
5. 하단에서 커밋 메시지 적고 **Commit changes**

⚠ 파일명이 원본과 **정확히 일치**해야 합니다 (`meta.xlsx`, `channels.xlsx` 등).

---

## 📊 AI 섹션 포맷 가이드

AI 섹션 셀(`ai_analysis`, `ai_insights`, `weekly_brief`, `next_week` 시트의 A2)에 붙여넣는 텍스트는 **markdown 문법**을 지원합니다:

- `**굵은 글씨**` → **굵은 글씨**
- `- 리스트 항목` → 불릿 리스트
- `| 헤더1 | 헤더2 |` + `|---|---|` → 표
- 빈 줄로 문단 구분

HTML 대시보드가 이를 자동으로 예쁘게 렌더링합니다.

---

## 🚨 자주 겪는 문제

**Q. 새로고침해도 데이터가 바뀌지 않음**
A. 상단 [🔄 새로고침] 버튼을 누르세요 (cache buster 포함). 그래도 안 되면 Ctrl+Shift+R (강력 새로고침). GitHub Pages 반영에 최대 2분 걸릴 수 있습니다.

**Q. 파일 배지가 빨간 ✗ 로 표시됨**
A. 해당 엑셀 파일이 `/data` 폴더에 없거나 파일명이 틀렸습니다. 대소문자와 `.xlsx` 확장자 확인.

**Q. KPI 카드가 비어있음**
A. `meta.xlsx`의 `kpi` 시트에서 `key` 컬럼 값이 `attributed_revenue`, `roas`, `attributed_bookings`, `cac`, `marketing_ratio` 중 하나여야 합니다. (고정값)

**Q. 로컬에서 index.html을 열었는데 데이터가 안 나옴**
A. 브라우저가 `file://` 경로에서 fetch를 차단하기 때문입니다. **반드시 GitHub Pages URL로 접속**하거나, 로컬에서 `python3 -m http.server`로 테스트하세요.

---

## 📝 라이선스 & 문의

OhMyHotel Global 내부용. 문의: Allen (Marketing Lead)
