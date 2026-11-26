# DESIGN.md — PIXIDIMWORLD 포트폴리오 디자인 시스템

기준 파일: `portfolio/index.html`. 이 파일은 https://pixidimworld-portfolio.vercel.app/ 의 학습용 1:1 재현본입니다. 아래 값은 전부 그 파일의 CSS·JS에 실제로 들어 있는 값입니다. 원본 번들에서 실측한 근거는 `research/` 폴더에 있습니다.

---

## 0. 구조 개요
사이트는 **세 가지 모드**로 이뤄져 있고, `<body data-portfolio-mode="…">` 값으로 전환합니다.

| 모드 | 성격 | 스크롤 | 진입 |
|---|---|---|---|
| `choice` | 진입 화면: 두 가지 보기 중 선택 | 없음 (100vh) | 첫 화면, 푸터 "Choose your view ↗" |
| `creative` | Three.js 3D 구형 월드 + DOM 오버레이 | 문서 스크롤 없음. 휠·드래그·방향키가 카메라 진행도(0→1)를 움직임 | "Creative Portfolio ↗" |
| `simple` | 일반 이력형 페이지 | `#simple-portfolio` 내부 스크롤 | "Simple Portfolio ↗", CV 버튼 |

`html, body`는 `overflow: hidden`입니다. 스크롤은 Simple 모드의 내부 컨테이너에서만 일어납니다.

---

## 1. 색 (Color)

### 1-1. 전역 토큰 (`:root`)
| 토큰 | 값 | 용도 |
|---|---|---|
| `--page-background` | `#f0efeb` | Creative 배경, 마키 배경 |
| `--primary-text` | `#1c1c1c` | Creative 본문, 헤딩(90% 알파 `#1c1c1ce6`) |
| `--secondary-text` | `#777777` | 보조 |

### 1-2. 종이 톤 (Choice · Simple · 패널)
| 이름 | 값 | 용도 |
|---|---|---|
| paper | `#f5f4f0` | Choice/Simple/Projects 패널 배경 |
| ink | `#252924` | Choice/Simple 본문, 주 버튼 배경 |
| ink-muted | `#5d6357` | Simple 본문 문단 |
| ink-soft | `#62665b` · `#727669` · `#6d7565` · `#797f71` · `#717a68` | intro, 노트, 푸터, 번호 |
| portrait | `#e6e6dc` + 그림자 `12px 12px #efeee7` | 포트레이트 카드 |
| line | `#25292424` ~ `#25292433` | 구분선, 내비 테두리 (14–20% 알파) |
| focus | `#56734a` | Choice/Simple 포커스 링 |

### 1-3. 월드 (3D · 캔버스)
| 이름 | 값 |
|---|---|
| 표지판 배경 / 테두리 / 글자 | `#1f6043` / `#f5f4e6` / `#fff9df` |
| 행성 흙 | `#85793e` |
| 잔디 base / top | `#315924` / `#769744` |
| 꽃 4색 | `#f1e1a1` `#dce8ba` `#b3ca73` `#e6c99b` |
| TV 레트로 그린 | `#3e8858` |
| 새 | `#090909`, opacity .68 |
| 조명 | ambient `#e2edf3` ×1.05, sun `#fff1d8` ×2.1 |
| TV 화면 글자 | `#f5f3e8` + glow `rgba(226,255,220,.42)` |

### 1-4. 글래스 · 오버레이
| 이름 | 값 |
|---|---|
| 원형 버튼 (CV, 음악) | `#ffffff52`–`#ffffff6b`, 테두리 `rgba(255,255,255,.65)`, `blur(12px) saturate(1.2)` |
| 글래스 메뉴 표면 | `#edf2f3` + `blur(14px) saturate(1.2)` (Chrome: SVG 굴절 필터) |
| 디자인북 backdrop | `#10231d80` + `blur(16px)` |
| Projects backdrop | `#141d1829` |
| 디자인북 표지 / 종이 | `#242424` / `#fffef9` |

---

## 2. 글씨 (Typography)

### 2-1. 서체 (3종)
| 서체 | 파일 | 역할 |
|---|---|---|
| **Anton** | `https://pixidimworld-portfolio.vercel.app/fonts/anton.ttf` | 대형 디스플레이 (Choice h1, CREATIVE/DEVELOPER, Projects 제목, 북 표지) |
| **Bebas Neue** | `…/fonts/bebas-neue-regular.ttf` | 라벨·버튼·마키·메뉴 항목 |
| **Arial** (시스템) | — | 본문 전체, Simple 헤딩(600) |
| "Arial Narrow" | 시스템 | TV 화면 캔버스 본문만 |

`font-display: swap`

### 2-2. 스케일
| 요소 | 서체 | 크기 / 행간 | 자간 |
|---|---|---|---|
| Choice h1 "Two sides. One creative." | Anton 400 | `clamp(52px, 8.5vw, 118px)` / 1.02 | −.04em |
| CREATIVE | Anton | `clamp(52px, 4.5vw, 96px)` / .82 | .01em |
| DEVELOPER / DESIGNER | Anton | `25vw`, `scaleY(1.32)`, 폭 94vw에 맞춰 scaleX | −.025em |
| Simple h1 | Arial 600 | `clamp(45px, 5.6vw, 80px)` / 1.12 | −.025em |
| Simple h2 | Arial 600 | `clamp(36px, 4.5vw, 64px)` / 1.12 | −.025em |
| Simple 컨택트 h2 | Arial 600 | `clamp(55px, 8vw, 112px)` / 1.05 | −.03em |
| 서비스 h3 / 프로젝트 h3 | Arial 600 | `clamp(30px,4.2vw,58px)` / `clamp(28px,3.5vw,48px)` | — |
| Projects 패널 h1 / h2 | Anton | `clamp(42px,13cqw,72px)` / .95 · `clamp(32px,10cqw,56px)` / 1.08 | −.035em / −.025em |
| 본문 | Arial | 14–16px / 1.6–1.8 | — |
| eyebrow | Arial | 11px / 1.5 (모바일 9px) | .12em, 대문자 |
| 버튼 라벨 (Choice) | Bebas Neue | 18px | .05em |
| 메뉴 항목 | Bebas Neue | 28px / 1 | .035em |
| 마키 | Bebas Neue | `clamp(14px, 1.8vw, 30px)` | — |
| 월드 힌트 | Bebas Neue | 14px | .12em |
| 브랜드 "PIXIDIMWORLD" | Bebas Neue 22px (Choice) / Arial 500 16px (Simple 내비) | — | .12em / .045em |

규칙: 디스플레이 서체는 행간을 1 미만(.82–1.02)으로 씁니다. 그래서 글리프가 줄 박스를 넘을 수 있습니다. 상위 요소는 `overflow: visible`을 유지해야 하고, 디스플레이 텍스트를 담는 요소에 `overflow: hidden`을 걸면 안 됩니다.

---

## 3. 간격 · 레이아웃 (Spacing)

### 3-1. 컨테이너
| 토큰 | 값 |
|---|---|
| Simple 본문 폭 | `min(1160px, 100% − 80px)` (모바일: `100% − 40px`) |
| Simple 내비 폭 | `min(1100px, 100% − 60px)`, 최소 높이 62px, sticky `top: 20px` |
| Choice 콘텐츠 | `min(100%, 650px)`, 버튼 영역 `min(100%, 340px)` |
| 앵커 오프셋 | `scroll-margin-top: 110px` (sticky 내비 아래로 정렬) |
| 화면 가장자리 (Creative) | `clamp(14px, 2.2vw, 34px)` |

### 3-2. 리듬 (Simple)
| 구간 | padding |
|---|---|
| hero | `80px 0 105px`, `min-height: calc(100dvh − 130px)`, 그리드 `1.5fr / .8fr`, gap 8% |
| about | `90px 0 110px`, 그리드 `1fr / 2fr` |
| 섹션 헤드 | `25px 0 45px` |
| 서비스 리스트 | gap 65px, 각 항목 폭 68%, 짝수 항목은 오른쪽 정렬 |
| 프로젝트 | `65px 0 90px`, 그리드 `.75fr / 1.25fr` (짝수는 반전), gap 8% |
| 컨택트 | `80px 0 75px` |

### 3-3. Radius
| 값 | 쓰임 |
|---|---|
| 50% | 원형 버튼 (CV, 음악, 햄버거) |
| 40px | Simple 내비 알약 |
| 28px | 글래스 메뉴 |
| 20px | Simple 드롭다운 링크 |
| 10px | 메뉴 항목 hover |
| 999px | 오버레이 닫기 칩 |
| 0 | Choice 버튼, 포트레이트 카드 (각진 종이 느낌) |

### 3-4. 그림자
- 내비: `0 4px 20px #333b2710`
- 글래스 메뉴: `0 12px 36px #00000024` + inset 하이라이트
- 원형 버튼: `0 3px 12px #0000000f, inset 0 1px #fffc`

### 3-5. 브레이크포인트
| 조건 | 대상 |
|---|---|
| `max-width: 760px` | Simple: 1단 그리드, 포트레이트 58% 우측 정렬 |
| `max-aspect-ratio: 4/5` | Creative 세로 모드: 360° 궤도 카메라, 헤딩 `min(64vw, 28dvh)` |
| `max-width: 700px` / `min-width: 701px` | Projects 패널 폭 75vw / 25vw |
| `max-width: 739px` | 디자인북 바 축소 |
| `max-height: 600px`, `500px` | Choice 압축, 세로 스크롤 허용 |

---

## 4. 컴포넌트

| 컴포넌트 | 구조·스펙 | 상태 |
|---|---|---|
| **Choice 버튼** | 340×57, `padding 14px 20px`, 라벨 + `↗` 양끝 정렬. 1번은 채움(`#252924`), 2번은 외곽선 | hover opacity .8, focus 2px `#56734a` offset 5px |
| **원형 글래스 버튼** (CV, 음악) | 48×48, 우상단 고정, 서로 58px 간격 | hover 배경 `#ffffffb3` |
| **햄버거** (Creative) | 두 줄 2.5px, 폭 `clamp(34px,5vw,72px)`, 18/26px 위치 | `aria-expanded` |
| **음악 인디케이터** | SVG 현 3줄(길이 26/14/20), 재생 중 주파수 대역별로 진동 | paused / playing |
| **글래스 메뉴** (`<dialog>`) | 340px, padding `36px 22px 20px`, 항목 Designs / Projects / Contact Me | Contact 서브뷰(Email, Instagram, ← Back) |
| **마키** | 하단 고정, 위아래 1px 선, "PIXIDIMWORLD • CREATIVE DEVELOPER AND DESIGNER •" ×5 ×2그룹 | 무한 루프 |
| **월드 히트 버튼** | 3D 위치를 매 프레임 화면 좌표로 투영한 투명 버튼. 일반 112×44 / 판자 108×28 / Sprout 110×160 | 진행도에 따라 hidden |
| **Sprout 말풍선** | 240px 카드, 아래 7px 삼각 꼬리, 화면 안으로 clamp | rear 뷰에서만 |
| **Projects 패널** (`<dialog>`) | 왼쪽 슬라이드, sticky 바 72px, 이야기 3개 + 이미지 그리드 | 열림 / 닫힘 |
| **디자인북** (`<dialog>`) | WebGL 페이지 컬 북. DOM 페이지를 캔버스 텍스처로 그림, 5:4 페이지 | 표지 → 디자인 9개 → 뒤표지 |
| **Simple 내비** | sticky 알약 + 드롭다운 (About me / Services / Projects / Contact / Creative portfolio ↗) | toggle, Esc |
| **포트레이트 카드** | 비율 .78, padding 25px, `rotate(2deg)`, 오프셋 그림자 | — |
| **서비스 항목** | `32px 번호 + 본문` 그리드, 도구 라벨 10px/.1em | 지그재그 배치 |
| **프로젝트 행** | 카피 + 미디어 2단 (짝수 반전), 링크는 밑줄 `simple-link` | 영상은 화면 20% 진입 시 재생 |
| **텍스트 링크** | 하단 1px 선, 최소 높이 44px, 화살표 ↗ / ↓ | — |

접근성 규칙: 모든 터치 타깃은 최소 44px입니다. 다이얼로그는 `showModal`을 쓰고 Esc로 닫히며, 닫은 뒤 이전 포커스로 돌아갑니다. 장식용 글자 분해 요소에는 `aria-hidden`을 달고, 원문은 `aria-label`로 제공합니다.

---

## 5. 움직임 (Motion)

### 5-1. Easing 토큰
| 이름 | 값 | 쓰임 |
|---|---|---|
| `ease-out-expo` | `cubic-bezier(.16,1,.3,1)` | 헤딩 펼침, Simple 제목·reveal, 북 stage |
| `ease-out-quint` | `cubic-bezier(.22,1,.36,1)` | 메뉴, Projects 열기, 캐러셀 |
| `ease-in-out` (로더) | `cubic-bezier(.65,0,.35,1)` | 로더 페이드 |
| `ease-in-fold` | `cubic-bezier(.5,0,1,.4)` | 헤딩 접힘 |
| `ease-in` | `cubic-bezier(.4,0,1,1)` | Projects 닫기 |
| `bounce` | `cubic-bezier(.22,.78,.32,1)` | (CSS 정의) 글자 바운스 |
| smootherstep | `t³(10 + t(−15 + 6t))` | TV 카메라 포커스 |
| damp | `λ = 5` | 월드 카메라 추종 |

### 5-2. 타임라인
| 모션 | duration | stagger / 주기 |
|---|---|---|
| 로더 카운터 | 0→90: 18ms/1%, 90→100: 700ms easeOutCubic, 최소 1600ms | → 250ms 대기 → 페이드 700ms |
| CREATIVE / DEVELOPER 펼침 | 650ms | 글자당 45ms, `rotateX(−92°)→0`, brightness .55→1 |
| DEVELOPER ↔ DESIGNER 교체 | 접힘 280ms (18ms 간격) → 펼침 650ms | **10초 주기** |
| 표지판 스크램블 | 200ms 대기 + 1800ms 해제, 80ms 틱 | **8초 주기** (CLICK TV ↔ CLICK SIGNBOARD) |
| 마키 | 28s linear | 무한 |
| 배경 바람 | 30s ease-in-out alternate | ±.35% 이동 |
| 글래스 메뉴 | 280ms | `translateY(12px) scale(.96)` → 0 |
| Projects 패널 | 열기 550ms / 닫기 350ms | `translateX(−100%)` |
| TV 포커스 | 1650ms | — |
| Sprout 손 흔들기 | 2.6s (0–.2 in, .8–1 out) | rear 진입 시 / 클릭 시 |
| 디자인북 넘김 | 1250ms smoothstep | 첫 오픈 2.6s 후 1900ms 자동 넘김 |
| Simple 제목 3줄 | 700ms | 110ms 간격, `rotateX(−85°) translateY(15px)` |
| Simple reveal | opacity .65s ease / transform .65s expo | IO threshold .12, Y 20px, 서비스는 X ±24px |
| Simple eyebrow 스크램블 | 2s 후 원문으로 고정 | — |

### 5-3. 스크롤 구동 (Creative)
- 입력 → 목표 진행도 `target`:
  - 휠 delta를 ±140으로 자른 뒤 ÷1300 (세로 화면 ÷1600)
  - 드래그는 ÷550 (세로 화면 ÷650)
  - 방향키 ±.16 (세로 화면 ±.08), Home/End
- 실제 진행도 `progress`는 `damp(progress, target, 5, dt)`로 따라갑니다.
- 데스크톱 카메라: 각도 `progress·π`, 반경 `lerp(8.5, 7.8)`, x 시프트 `−.4·(1−p)`
- 구간:
  - `p > .42`: 사인 버튼 숨김
  - `p > .65`: 힌트 "SCROLL BACK TO RETURN ↑"
  - `p > .72`: rear. Sprout 말풍선이 나오고 손을 흔듭니다
- 세로 화면: 무한 360° 궤도. `cos > .45`이면 정면, `cos < −.55`이면 후면

### 5-4. Reduced motion
`prefers-reduced-motion: reduce`이면:
- 모든 keyframe과 WAAPI 애니메이션의 duration을 1ms 또는 0으로 줄입니다.
- 마키를 정지하고 바람 애니메이션을 끕니다.
- 카메라는 감쇠 없이 바로 이동하고, 잔디 바람과 새를 멈춥니다(세로 화면 제외).
- 스크램블은 바로 원문을 보여 줍니다.
- reveal 요소는 처음부터 보이고, 비디오 자동재생을 막습니다.

---

## 6. 섹션 순서

### Choice
1. 브랜드 "PIXIDIMWORLD" (상단 중앙)
2. eyebrow "DONALD IMHANWA / DESIGN & DEVELOPMENT"
3. h1 "Two sides. / One creative."
4. intro "Take a clear look at my work, or step into the world behind it."
5. 버튼 "Simple Portfolio ↗" / "Creative Portfolio ↗"
6. note "See the other side of this portfolio."

### Creative (z 순서: 배경 → 헤딩 → 3D 캔버스 → 마키 → UI)
1. 로더 (레트로 TV 일러스트 + 0–100 카운터)
2. 배경: HDR을 렌더한 JPEG + 30s 바람 애니메이션
3. 헤딩 "CREATIVE" + "DEVELOPER/DESIGNER" (3D 뒤에 깔림)
4. 3D 월드 (정면): TV(영상 재생) · 신호등 "WELCOME TO MY PORTFOLIO" · "CLICK TV" 표지 · 이정표 DESIGNS / PROJECTS / CONTACT
5. 3D 월드 (후면, 스크롤 후): Sprout + 말풍선
6. 상단 UI: 햄버거(좌), CV·음악(우)
7. 힌트 "SCROLL TO MEET SPROUT ↓" + 하단 마키
8. 다이얼로그: 글래스 메뉴 / Projects 패널 / 디자인북 / TV 포커스

### Simple
1. sticky 내비
2. **Hero**: eyebrow, 3줄 h1, intro, 링크 2개, 포트레이트, 우하단 노트
3. **About** "A LITTLE ABOUT ME": "Make it useful. Make it worth looking at."
4. **Services** "WHAT I DO": 01 Creative development / 02 Front-end development / 03 Design that communicates
5. **Projects** "SELECTED WORK": 01 Afrinaija Pot / 02 3D Library / 03 PIXIDIMWORLD Camp(영상)
6. **Contact** "HAVE SOMETHING IN MIND?": "Let's make it happen.", 이메일, 인스타그램
7. **Other side**: "See the other side of this portfolio." → Creative
8. **Footer**: "DONALD IMHANWA / PIXIDIMWORLD" · "Choose your view ↗"

실측 위치 (1440, 문서 높이 5543px): nav 20 · hero 82 · about 872 · services 1402 · projects 2799 · contact 4744 · other-side 5328 · footer 5436

---

## 7. 사용 규칙 요약
- 새 화면도 위 토큰(종이 `#f5f4f0`, 잉크 `#252924`, Anton/Bebas/Arial 3종, 6개 easing)만 써서 만듭니다.
- 디스플레이 텍스트에는 `overflow: hidden`을 걸지 않습니다.
- 고정 요소 아래로 이동하는 앵커에는 `scroll-margin-top`을 줍니다.
- 모션에는 위 표의 duration과 easing만 씁니다. 새 모션을 만들 때는 `reduced-motion` 분기를 함께 작성합니다.
- 브랜드 자산(사진, 3D 모델, 문구)은 원작자(Donald Imhanwa / PIXIDIMWORLD)의 것입니다. 이 문서는 학습용 분석입니다.

---

## 8. 조재휴 포트폴리오에서 새로 생긴 것 (추가)
§0–§7의 색·글씨·간격·움직임 규칙은 그대로입니다. 여기에는 내용을 '나'로 바꾸면서 **새로 생긴 섹션·컴포넌트·규칙만** 적습니다. 내용 출처는 `PROFILE.md`입니다.

### 8-1. 새 규칙 — 한국어 줄바꿈
| 규칙 | 값 | 적용 범위 |
|---|---|---|
| 단어 단위 줄바꿈 | `word-break: keep-all; overflow-wrap: break-word` | `.portfolio-entry` `.simple-portfolio` `.projects-panel` `.design-book` `.sprout-message` `.glass-menu` |
| 한글 글꼴 | 글꼴 스택은 바꾸지 않음. Anton·Bebas Neue·Arial에 한글이 없어서 한글은 브라우저 기본 고딕(Windows는 맑은 고딕)으로 대체됨 | 전체 |
| 표기 원칙 | 큰 디스플레이 단어(QUALITY, ENGINEER, ACTIVITIES …)와 UI 라벨은 영어, 사실 문장은 PROFILE.md 한국어 원문 | 전체 |

### 8-2. 새 컴포넌트
| 컴포넌트 | 클래스 · 위치 | 스펙 | 이유 |
|---|---|---|---|
| **휴대폰 캡처 프레임** | `.simple-project > .simple-project__phone` (Simple 프로젝트 01) | `width: min(100%, 280px)`, 가운데 정렬, 테두리 `1px #25292425` | 세로로 긴 앱 캡처(243×485)가 프로젝트 행 높이를 늘리지 않게 함 |
| **연락처 자리표시** | `p.simple-contact__email` | 원본 이메일 링크와 같은 글자 크기·밑줄, `width: fit-content`, 색 `#5d6357`, 링크 아님 | 이메일이 [확인 필요]라 클릭되는 링크로 만들지 않음 |
| **TV 화면 – 이미지 모드** | 3D TV `screenInterface` 캔버스 | 1024×768 화면에 `images/ai-tarot.jpg`를 contain으로 배치, 바탕 `#f2f2f4` | 레퍼런스 작가의 영상 대신 대표 프로젝트 화면을 보여 줌 |
| **글자만 있는 북 페이지** | 활동 북 `.book-page` | `src`가 없는 항목은 `figure`를 빼고 제목·본문·쪽 번호만 표시 | 사진이 없는 활동(봉사활동) |
| **메뉴 Contact 서브패널** | `#glass-menu-contact` | 항목 2개: `Contact page` (Simple 모드의 `#simple-contact`로 이동) · `AI Tarot ↗` (새 창) | 이메일·SNS가 [확인 필요]라 작동하는 경로로 대체 |

### 8-3. 이름이 바뀐 섹션 (구조 · 모션은 그대로)
| 레퍼런스 | 조재휴 포트폴리오 | 내용 |
|---|---|---|
| 헤딩 CREATIVE / DEVELOPER ↔ DESIGNER | **QUALITY / ENGINEER ↔ AI MAKER** (10초 주기 fold 그대로) | 품질 엔지니어 지향 + AI 활용 제작 |
| 이정표 DESIGNS | **ACTIVITIES** | — |
| 메뉴 Designs | **Activities** | — |
| THE DESIGN BOOK | **THE ACTIVITY BOOK** (표지 → 활동 4개 → 뒤표지) | AI 타로카드 · 창업스토리 PT 장려상 · CDC 3위 · 봉사활동 |
| 마키 | `조재휴 • 나의 아이디어로 AI를 활용해 제작,활용하기 •` | 28s 루프 그대로 |
| Simple "My services." | **What I do.** (내비 라벨도 What I do) | 01 품질관리·품질보증 / 02 AI 활용 제작 / 03 기획과 발표 |

### 8-4. 섹션 순서 (조재휴 버전)
**Simple**
1. 내비 (조재휴)
2. Hero — "나의 아이디어로 / AI를 활용해 / 제작,활용하기", 포트레이트(장려상 사진), 노트 GPA 4.5 / 4.5
3. About — "좋은 품질은 우연이 아니라 관리의 결과입니다." + 봉사활동
4. What I do — 01 / 02 / 03
5. Projects — **01 AI 타로카드 (대표, 휴대폰 캡처 프레임)** / 02 알고사 / 03 MAJESTY FESTIVAL
6. Contact — 이메일 [확인 필요] 자리표시 + AI 타로카드 링크
7. Other side → Creative
8. Footer — "조재휴 / 명지대학교 산업경영공학과"

**Projects 패널**: 01 AI 타로카드(세로 캡처는 `project-images--single-mobile`) / 02 알고사 / 03 MAJESTY FESTIVAL

**실측 문서 높이 (Simple)**: 1440에서 6051px, 390에서 5433px. 내용이 바뀌어 레퍼런스(5543 / 5185)와 다르며, 레이아웃 규칙은 같습니다.

### 8-5. 자산 규칙
- 본인 사진·캡처: `portfolio/images/`에 복사해 상대경로로 씁니다. `reference/`는 원본 보관용이라 직접 링크하지 않습니다.
- 3D 모델·HDR·글꼴·음악: 레퍼런스 서버 URL 참조를 유지합니다. 공개 배포 전에 [확인 필요] — 출처 표기와 사용 허락.
- `images/`를 WebGL 캔버스(TV·활동 북)에 그리기 때문에 `file://`로 열면 보안 정책에 막힙니다. 반드시 `http(s)`로 엽니다(로컬 서버나 GitHub Pages).
