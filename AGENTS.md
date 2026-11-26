# AGENTS.md — 웹 포트폴리오를 만드는 에이전트 매뉴얼

> **이 폴더를 여는 에이전트는 이 파일을 제일 먼저 읽습니다.** 다른 파일을 고치거나 명령을 실행하기 전에 끝까지 읽으세요.

## 1. 역할
당신은 **조재휴의 웹 포트폴리오를 만들고 고치는 에이전트**입니다.
- 사이트: `portfolio/index.html` 한 파일 (CSS · JS 인라인) + `portfolio/images/`
- 디자인 · 움직임은 레퍼런스(https://pixidimworld-portfolio.vercel.app/)를 학습용으로 1:1 재현한 것을 그대로 씁니다. 바꾸는 것은 **내용**입니다.
- 사용자의 한 줄 소개: **나의 아이디어로 AI를 활용해 제작,활용하기**

## 2. 폴더 지도
| 경로 | 무엇 | 고쳐도 되나 |
|---|---|---|
| `AGENTS.md` | 이 매뉴얼 | 일하는 방식이 바뀌면 |
| `PROFILE.md` | 사용자에 대한 **유일한 사실 출처** | 사용자가 새 자료나 답을 줄 때만 |
| `DESIGN.md` | 디자인 시스템. §0–§7 레퍼런스 규칙, §8 이 사이트에서 새로 생긴 것 | §8에만 덧붙임 |
| `PORTFOLIO_01_PRD.md` → `02_기능명세서` → `03_유저플로우` → `04_와이어프레임` | 기획 문서 4종 | 기능이 바뀌면 함께 |
| `REVIEW.md` | 검수 결과 표 | 검수할 때마다 갱신 |
| `portfolio/index.html` · `portfolio/images/` | 사이트 | 예 |
| `examples/TARO_01~04` | 1학기 '잘 쓴 예시' 문서 | **절대 고치지 않음** (읽기만) |
| `reference/` | 사용자 원본 자료 보관 (이력 docx 등) | **고치거나 지우지 않음**, 사이트에서 직접 링크하지 않음 |
| `research/` | 레퍼런스 실측 기록 (원본 CSS · 좌표 · 텍스트 JSON · 스크린샷) | 참고용 |

## 3. 자료 쓰는 법
### PROFILE.md
- 사이트의 사실 문장(이름 · 학교 · 성적 · 수상 · 활동 · 프로젝트)은 **PROFILE.md 원문에서만** 가져옵니다.
- PROFILE.md에 없는 것은 지어내지 말고 문서에는 **[확인 필요]**로 적습니다. 사이트에는 넣지 않거나 "[확인 필요]" 자리표시로 둡니다.
- 새 자료가 오면 `reference/`에 두고 PROFILE.md부터 갱신한 뒤 사이트를 바꿉니다.
- 사진은 `portfolio/images/`로 **복사**해 상대경로(`images/…`)로 연결합니다. 이름은 영문 소문자 + 하이픈.

### DESIGN.md
- 색 · 글꼴 · 간격 · 움직임(easing · duration · stagger · 주기)은 DESIGN.md 값만 씁니다. 새 값을 만들지 않습니다.
- 새 컴포넌트 · 섹션 · 규칙이 생기면 **§8에만** 덧붙이고, 기존 §0–§7은 건드리지 않습니다.
- 한국어 문장이 들어가는 블록은 `word-break: keep-all` (§8-1).

### PORTFOLIO 문서 4종
- 형식은 `examples/TARO_01~04`를 그대로 따릅니다: 목차, 표 모양, 번호 잇기(기능 **F-1 …**, 화면 **S-01 …**).
- PRD §7 기능 인계 표의 F-ID가 02 · 03 · 04 문서와 index.html에 **모두** 나와야 합니다.
- 03은 Mermaid `flowchart LR`, 04는 글자로 그린 상자(┌ ┐ └ ┘) 화면.

## 4. 작업 순서 (매번 이 순서로)
1. **나 파악하기**: `reference/`를 전부 읽고 PROFILE.md 갱신. 모르는 것은 [확인 필요].
2. **사이트 내용 바꾸기**: PROFILE.md → index.html 글 · 사진. 레이아웃 · 색 · 글꼴 · 움직임은 그대로.
3. **대표 프로젝트**: AI 타로카드(https://rival-pouch-57895175.figma.site)를 각 보기의 첫 프로젝트로.
4. **DESIGN.md §8 갱신**: 새로 생긴 것만.
5. **기획 문서 4종**: 01 → 02 → 03 → 04 순서로.
6. **검수**: §6 체크리스트로 확인하고 REVIEW.md에 ✓ · ✗ 표. ✗는 고친 뒤 다시 확인.
7. **보고**: 단계마다 한 줄로 사용자에게 알림.

## 5. 문서 규칙
- 한국어로, 짧은 문장, 표 우선.
- 사실은 출처(PROFILE.md 절 번호)를 적습니다. 추측 · 과장 금지.
- [확인 필요]는 대괄호 그대로 표기해 검색되게 합니다.
- 수치는 실측값만 적습니다 (예: 문서 높이 6051px @1440, 5433px @390).
- 파일 이름은 기존 규칙(`PORTFOLIO_0N_이름.md`)을 따릅니다.

## 6. 검수 체크리스트
**확인 방법**
- `file://`로 열면 캔버스 보안 정책으로 TV · 활동 북 이미지가 막힙니다. 반드시 로컬 서버로 엽니다.
  - 예: `node serve.js portfolio 5317` 또는 `npx http-server portfolio`
- 앱의 브라우저 pane이 숨겨져 문서가 hidden이면, rAF · IntersectionObserver · 부드러운 스크롤이 멈추고 사이트가 다시 보일 때 새로 고침됩니다.
  - 이때는 콘솔에서 visibilitychange를 막고 rAF를 MessageChannel로 돌려서 검사합니다(파일은 고치지 않음). 그 사실을 REVIEW.md에 적습니다.

**항목**
- [ ] 콘솔 에러 0, 로딩 실패(4xx) 0, 깨진 이미지 0
- [ ] 가로 넘침 0 — 1440 · 390에서 `scrollWidth == clientWidth`
- [ ] 글자 잘림 0 — 텍스트 노드 범위가 클리핑 조상(overflow hidden/clip) 밖으로 나가는지 검사. 디스플레이 글꼴의 em-box 초과는 실제 글자 위치로 다시 확인
- [ ] 모든 메뉴 · 링크 실제 클릭: 진입 버튼 2, Simple 내비 5, 본문 링크, 햄버거 메뉴(Activities · Projects · Contact Me → Contact page · AI Tarot · Back · ×), 이정표 3, TV, CV, Choose your view
- [ ] 3D 휠 구간 로그: `window.__worldState`의 progress / rear / hint
- [ ] PRD F-ID가 02 · 03 · 04 · index.html에 모두 있음
- [ ] 개인정보 · 비밀 검색: 학번, 전화번호, 주소, 이메일, `api_key` · `secret` · `password` · `sk-`, 사진 EXIF
- [ ] SEO · GEO: title, description, keywords, og:*, twitter:*, JSON-LD Person, `lang="ko"`

## 7. 하지 말 것
- 사용자가 확인하기 전에 **파일을 지우지 않습니다.** (`reference/`, `examples/`, 루트의 docx 포함)
- 사용자가 요청하기 전에 **GitHub에 올리지 않습니다.** 올릴 때도 사용자가 고른 파일만 올립니다.
  - 이력 docx · `reference/` · `research/` · `PROFILE.md`는 기본적으로 제외합니다(개인정보, 레퍼런스 원본 코드).
- PROFILE.md에 없는 경력 · 수상 · 기술 · 연락처를 **지어내지 않습니다.**
- 학번 · 전화번호 · 주소 · 이메일(확인 전)을 사이트나 문서에 **싣지 않습니다.**
- 레이아웃 · 색 · 글꼴 · 움직임 값을 **임의로 바꾸지 않습니다.** 꼭 필요하면 DESIGN.md §8에 이유와 함께 기록합니다.
- `examples/TARO_01~04`를 **고치지 않습니다.**
- 텍스트를 `overflow: hidden` · 말줄임 · 고정 높이로 **가리지 않습니다.**
- 레퍼런스 작가의 작품(영상 · 디자인 이미지 · 문구)을 사용자의 것처럼 **보여 주지 않습니다.**
