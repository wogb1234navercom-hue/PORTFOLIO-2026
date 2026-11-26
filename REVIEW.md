# REVIEW.md — 조재휴 웹 포트폴리오 검수

- 검수 대상: `portfolio/index.html`, `PORTFOLIO_01~04`, `DESIGN.md`, `PROFILE.md`
- 검수 방법: 로컬 서버(http://localhost:5317)에서 내장 브라우저로 실제 클릭 + 스크립트 검사 (1440×900, 390×844)
- 표기: ✓ 통과 · ✗ 실패 → 고침(아래 '고친 내용') · △ 사용자 확인 필요 ([확인 필요])

## 1. PRD 기능이 나머지 문서 3종과 index.html에 빠짐없는지

| 기능 | 02 기능명세서 | 03 유저플로우 | 04 와이어프레임 | index.html 구현 (확인 방법) | 결과 |
|---|---|---|---|---|---|
| F-1 보기 선택 | ✓ | ✓ | ✓ S-01 | `#choose-simple` → simple, `#choose-creative` → creative (클릭) | ✓ |
| F-2 Simple · 내비 | ✓ | ✓ (고침) | ✓ S-02 | 내비 4개 링크 → 각 섹션 top 82 / 110 / 110 / 110, Esc로 닫힘 | ✓ |
| F-3 Creative 3D | ✓ | ✓ | ✓ S-03 · S-03-R | QUALITY / ENGINEER, 이정표 ACTIVITIES · PROJECTS · CONTACT, 힌트 문구, 세로 화면 360° | ✓ |
| F-4 대표 AI 타로카드 | ✓ | ✓ | ✓ S-02 · S-05 · S-07 | 링크 5곳 모두 `rival-pouch-57895175.figma.site` (HTTP 200), TV 화면 캡처 표시 | ✓ |
| F-5 Projects 패널 | ✓ | ✓ | ✓ S-05 | 메뉴 Projects로 열기 → 이미지 3장(243 / 1000 / 1000px) → × 닫기 | ✓ |
| F-6 활동 북 | ✓ | ✓ | ✓ S-06 | 이정표·메뉴로 열기 → Activity 01 → 02–03 → 04 → Back cover → 닫기 | ✓ |
| F-7 메뉴 · 연락 · 전환 | ✓ | ✓ | ✓ S-04 · S-04-C | 메뉴 열기 / Contact / Back / 닫기, Contact page → simple #simple-contact(top 110), CV → simple, Choose your view → choice | ✓ |
| F-8 SEO · 공유 | ✓ | ✓ (고침) | ✓ (고침) | title · description · keywords · og · twitter · JSON-LD 있음 | ✓ |
| F-9 접근성 · 반응형 | ✓ | ✓ | ✓ (고침) | 390에서 가로 넘침 0, reduced-motion 분기 유지, dialog Esc | ✓ |

## 2. 메뉴 · 링크가 모두 작동하는지

| 위치 | 항목 | 결과 |
|---|---|---|
| 진입 화면 | Simple Portfolio ↗ / Creative Portfolio ↗ | ✓ |
| Simple 내비 | About me · What I do · Projects · Contact · Creative portfolio ↗ | ✓ |
| Simple 본문 | View my work ↓ · AI 타로카드 ↗(×3) · Explore the creative portfolio ↗ · Choose your view ↗ | ✓ |
| Creative | 햄버거 · CV · 이정표 3개 · WELCOME 표지판(정면 복귀) · TV 클릭 → Back to the scene | ✓ |
| 글래스 메뉴 | Activities · Projects · Contact Me → Contact page · AI Tarot ↗ · ← Back · × | ✓ |
| Projects 패널 | AI 타로카드 열기 ↗ · × | ✓ |
| 활동 북 | ← Back to portfolio · 방향키 · 페이지 클릭 | ✓ |
| 깨진 링크 / 이미지 | 외부 링크 1종(200), 로컬 이미지 3개 모두 존재, naturalWidth > 0 | ✓ |
| 콘솔 에러 | 0 | ✓ |
| 가로 넘침 · 글자 잘림 | 1440 · 390 모두 0 (텍스트 노드 범위 vs 클리핑 조상 검사) | ✓ |

## 3. 비밀번호 · API 키 · 개인정보

| 검사 | 결과 | 비고 |
|---|---|---|
| 비밀번호 · API 키 · 토큰 (`api_key`, `secret`, `password`, `sk-` …) | ✓ 없음 | `token`은 코드 변수명뿐 |
| 전화번호 · 주소 | ✓ 없음 | docx에도 없음 |
| 학번 (docx 파일명의 숫자) | ✗ → ✓ | PROFILE.md 출처 줄에 있던 것을 지움. index.html · 문서 4종에는 없음 |
| 이메일 | ✓ 노출 없음 | "이메일 [확인 필요]" 자리표시 |
| 사진 EXIF(위치 등) | ✓ 없음 | 3장 모두 EXIF 블록 없음 |
| 이력 docx 원본 | △ | `reference/`와 루트에 있음. **GitHub에 올리지 않음** (학번이 파일명에 있음) |
| 단체 사진 속 다른 사람 | △ [확인 필요] | 장려상 6명 · CDC 5명. 공개 전 동의 확인 |

## 4. 사이트 제목 · 한 줄 설명 · 키워드 · 공유 미리보기 (SEO · GEO)

| 항목 | 값 | 결과 |
|---|---|---|
| `<html lang>` | ko | ✓ |
| `<title>` | 조재휴 \| 나의 아이디어로 AI를 활용해 제작,활용하기 | ✓ |
| description | 조재휴의 웹 포트폴리오. 명지대학교 산업경영공학과. … 대표 프로젝트 AI 타로카드, 품질관리 · 품질보증(QA/QC) 지원. | ✓ |
| keywords | 조재휴, 포트폴리오, 산업경영공학, 명지대학교, 품질관리, 품질보증, QA, QC, AI 활용, AI 타로카드, 데이터, 통계 | ✓ |
| og:title · og:description · og:type · og:locale | 있음 | ✓ |
| twitter:card · title · description | 있음 | ✓ |
| GEO (AI 검색용 구조화 데이터) | JSON-LD Person: name · description · alumniOf · knowsAbout · workExample(AI 타로카드 URL) | ✓ |
| og:image · og:url · canonical | 없음 | △ 배포 주소 확정 후 추가 [확인 필요] |

## 고친 내용 (✗ → ✓)
1. 유저플로우에 F-2 · F-8 표기 추가, 와이어프레임에 F-8 · F-9 화면(모바일 · 움직임 줄이기, 공유 미리보기) 추가
2. 사이트 활동 북 회전 안내 "Your design book opens in landscape." → "Your activity book opens in landscape."
3. 활동 북 마지막 쪽 표시 "Activities 04–04" → "Activity 04"
4. PROFILE.md에서 학번이 든 파일명 제거
5. (2단계 중) 한국어 줄바꿈이 음절 단위로 끊기던 것 → `word-break: keep-all` (DESIGN.md §8-1)
6. (2단계 중) 연락처 자리표시 밑줄이 전체 폭으로 그어지던 것 → `width: fit-content`

## 남은 확인 필요 (△)
- 이메일 · 영문 이름 · 본인 단독 사진 · AI 타로카드 세부 정보(사용 AI 도구 · 기간 · 역할) · 목표 자격증 · 관심 산업
- 단체 사진 공개 동의
- 레퍼런스(PIXIDIMWORLD) 3D 모델 · 음악 · 글꼴을 원 서버에서 불러오는 것: 공개 사이트로 배포할 때 출처 표기와 사용 허락
- 검수 환경 메모: 앱 창이 비활성이라 문서가 hidden 상태였습니다. 그래서 스크롤 reveal(IntersectionObserver)과 부드러운 스크롤은 콘솔에서 강제로 실행해 확인했습니다. 같은 코드가 화면이 보이는 상태에서 정상 동작하는 것은 레퍼런스 재현 때 확인했습니다.
