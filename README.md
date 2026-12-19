# SPACE 548 — 오리진팜아트 공식 홈페이지

갤러리카페 **SPACE 548**(경상남도 합천군 야로면 가야산로 548)의 공식 홈페이지입니다.
GitHub Pages로 서빙되며, 커스텀 도메인 `originfarmart.com`에 연결되어 있습니다.

- 사이트: https://originfarmart.com/
- 기본 주소: https://space548toto-bot.github.io/Space548/ (커스텀 도메인 연결 전 기본 주소 — 지금은 https://originfarmart.com/ 로 301 리다이렉트)

## 구성

| 파일 | 내용 |
| --- | --- |
| `index.html` | 홈페이지 전체 (HTML/CSS/JS·전시 포스터 이미지 내장, 단일 파일) |
| `poster.jpg` | 《Seven rooms》 전시 포스터 (SNS 공유 미리보기 `og:image`용) |
| `CNAME` | GitHub Pages 커스텀 도메인 (`originfarmart.com`) |
| `.nojekyll` | Jekyll 처리 없이 정적 파일 그대로 서빙 |

## 사용하는 웹폰트 (CDN)

- 제목 한글 `Hahmlet` · 제목 라틴 `Bodoni Moda` · 숫자·라벨 `JetBrains Mono` — Google Fonts
- 본문 `Pretendard` — jsDelivr (`pretendardvariable-dynamic-subset`)

## 배포 방식

GitHub Pages가 **`gh-pages` 브랜치 루트(`/`)** 를 빌드해 서빙합니다(`main`과 내용이 같은 사본).
`main` 브랜치에 커밋한 뒤 `gh-pages`에도 같은 커밋을 푸시하면 1~2분 안에 https://originfarmart.com/ 에 반영됩니다.

- DNS(도메인 관리: Squarespace Domains): `A` `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` / `CNAME` `www` → `space548toto-bot.github.io` (MX 등 다른 레코드는 유지)

## 내용 수정

`index.html`을 수정해 커밋·푸시하면 됩니다.

- **전시 추가** — `<!-- 새 전시를 추가할 때 ... -->` 주석 아래 `<details class="show">` 블록을 복사하고 날짜·제목·본문을 바꿉니다.
- **메뉴·가격** — `#cafe` 안의 `<li class="item">` 한 줄이 메뉴 하나입니다.
- **주소·전화** — `#visit`의 `.addr`(보이는 글자)와 `data-copy`(복사되는 글자)를 함께 고칩니다.
