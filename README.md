# 데저널뉴스 (dejournal-news)
26-1학기 데이터저널리즘 6조 기획기사 배포용 저장소

**화장장 없는 경기 북부, 장례도 원정 간다** — 박서진 · 이민성 · 최문경 기자
[2026 청암 송건호 언론문화제 기획취재 공모전]

## 들어 있는 것

| 경로 | 하는 일 |
|---|---|
| `index.html`, `index.css`, `index.js` | 기사 본문 페이지 |
| `components/finder/` | 우리 동네 화장시설 찾기 (CSV를 불러오는 인터랙티브) |
| `components/map/` | 화장시설 지도 (Leaflet, 데이터 내장) |
| `components/cremetion_rate/` | 차트를 만든 파이썬 코드와 원자료 (페이지에는 쓰이지 않음, 기록용) |
| `images/` | 기사 사진·그래픽 |
| `data/` | 원자료 CSV (기록용) |
| `og-image.jpg` | 카카오톡·SNS에 링크를 붙였을 때 뜨는 미리보기 이미지 (1200×630) |
| `.nojekyll` | GitHub Pages가 파일을 그대로 올리게 하는 빈 파일 |

## GitHub Pages로 올리기 (웹에서만)

1. GitHub에서 `+` → `New repository` → 이름 `dejournal-news` (저장소 이름엔 한글이 안 돼서 영문으로), **Public** → `Create repository`
2. `uploading an existing file` 클릭 → 압축을 푼 **안의 내용물 전체**(폴더 3개 + 파일들)를 한꺼번에 끌어다 놓기 → `Commit changes`
   - 바깥 폴더째로 올리면 안 돼요. 저장소 첫 화면에 `index.html`이 바로 보여야 해요.
   - 크롬·엣지에서는 폴더를 끌어다 놓으면 안의 구조가 그대로 올라가요.
3. `Settings` → `Pages` → Branch `main`, 폴더 `/ (root)` → `Save`
4. `Actions` 탭에 초록 체크가 뜨면 완료: `https://아이디.github.io/dejournal-news/`

## 미리보기 주소

`index.html`의 `og:image`, `og:url`은 `stbry0u0-wq` 계정 기준으로 넣어 두었어요.
다른 계정(예: `seozinssi`)이나 다른 저장소 이름으로 올린다면 그 두 줄의 주소만 바꿔 주세요.

## 고칠 때

- 바뀐 파일만 같은 위치에 다시 올리면 덮어써져요.
- 반영 후에도 예전 화면이 보이면 브라우저 캐시예요. 주소 끝에 `?v=2`를 붙이거나 시크릿 창으로 확인하세요.
