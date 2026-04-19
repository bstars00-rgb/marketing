# GitHub Pages 배포 가이드 (처음 한 번만)

이 레포를 GitHub Pages로 배포하는 방법입니다. **처음 한 번만** 설정하면 그 이후로는 매주 `git push`만 하면 자동으로 최신 대시보드가 공개됩니다.

---

## 🚀 1단계: 파일 업로드

### 방법 A — Git 명령어 (권장)

```bash
# 이 ZIP 파일의 모든 파일을 로컬에 풀어두고
git clone https://github.com/bstars00-rgb/marketing.git
cd marketing

# 받은 파일들을 이 폴더에 복사
# (index.html, README.md, DEPLOY.md, .nojekyll, data/ 폴더 전체)

git add .
git commit -m "Initial deployment"
git push origin main
```

### 방법 B — GitHub 웹에서 직접 업로드

1. [https://github.com/bstars00-rgb/marketing](https://github.com/bstars00-rgb/marketing) 접속
2. **Add file → Upload files**
3. 받은 ZIP을 풀어서 모든 파일을 끌어다 놓기 (폴더 구조 유지)
4. 하단에서 **"Commit changes"** 클릭

⚠ `.nojekyll` 파일도 반드시 업로드해야 합니다. (빈 파일이지만 필수 — GitHub Pages가 `/data` 폴더의 엑셀 파일을 서빙하게 해주는 플래그)

---

## 🌐 2단계: GitHub Pages 활성화

1. 레포 페이지에서 **Settings** 탭 클릭
2. 좌측 메뉴에서 **Pages** 클릭
3. **Build and deployment** 섹션:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `/ (root)`
   - **Save** 클릭
4. 1~2분 뒤 페이지 상단에 다음 메시지가 나타남:
   > ✅ Your site is live at `https://bstars00-rgb.github.io/marketing/`

---

## ✅ 3단계: 접속 확인

[https://bstars00-rgb.github.io/marketing/](https://bstars00-rgb.github.io/marketing/)

페이지 상단에 다음이 보이면 정상:
- 🟢 **"모든 데이터 로드 완료"** 녹색 배너
- 7개의 파일 배지 모두 `✓` 초록색
- KPI 카드 5개에 숫자가 들어있음

---

## 🔧 트러블슈팅

### 404 Not Found
- Pages 활성화 후 첫 배포는 **최대 10분**까지 걸릴 수 있습니다
- Settings → Pages에서 배포 상태 확인
- `index.html`이 레포 루트에 있어야 함 (하위 폴더 X)

### 대시보드는 뜨는데 데이터가 안 나옴 ("데이터를 불러올 수 없습니다")
- `/data` 폴더가 레포에 있는지 확인
- `.nojekyll` 파일이 레포 루트에 있는지 확인 (없으면 GitHub Pages가 `_data` 같은 폴더를 무시함)
- 브라우저 개발자 도구 (F12) → Network 탭에서 `meta.xlsx` 요청의 상태 코드 확인
  - 404: 파일이 없거나 경로 오류
  - 200: 파일은 있지만 파싱 오류 → Console 탭 확인

### 일부 파일만 로드되고 일부는 안 됨
- 상단 배지에서 ✗로 표시된 파일 확인
- 파일명 대소문자 확인 (`Meta.xlsx` X, `meta.xlsx` O)
- 파일이 `/data/` 바로 안에 있어야 함 (`/data/subfolder/meta.xlsx` X)

### KPI 카드가 비어있음
- `meta.xlsx`의 `kpi` 시트가 있는지 확인
- `key` 컬럼 값이 정확히 다음 중 하나여야 함:
  - `attributed_revenue`
  - `roas`
  - `attributed_bookings`
  - `cac`
  - `marketing_ratio`

---

## 🔐 보안 & 접근 제한

현재 레포가 **Public**이면 누구나 대시보드에 접근 가능합니다. 비공개가 필요하면:

### 옵션 1 — Private 레포 + GitHub Pro
- 레포를 Private으로 전환 → GitHub Pro 플랜 필요 (Pages 기능)
- 팀원에게 Collaborator 권한 부여

### 옵션 2 — 다른 정적 호스팅 서비스
- Cloudflare Pages, Vercel, Netlify 등 — Private 레포 무료 지원
- GitHub 레포에 연결 → push마다 자동 배포
- 패스워드 보호 가능

### 옵션 3 — 그대로 Public 유지
- 대시보드 URL을 모르면 접근 불가
- 민감한 수치는 집계된 형태로만 노출되므로 실무상 큰 리스크 없음
- CEO OKR 관련 수치 포함 시 주의

---

## 📞 문의

배포 관련 이슈는 내부 Slack #marketing 채널로 문의 바랍니다.
