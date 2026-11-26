# 조재휴 웹 포트폴리오 기능명세서

> PRD 7 기능 인계 표의 F-1 ~ F-9를 그대로 잇습니다. 화면 번호는 `PORTFOLIO_04_와이어프레임.md`의 S-01 ~ S-08입니다.

## 기능 목록

| ID | 기능 | 동작 | 완료 조건 | 근거 |
|---|---|---|---|---|
| F-1 | 보기 선택 | 진입 화면(S-01)에서 [Simple Portfolio ↗] → S-02, [Creative Portfolio ↗] → S-03 (로더 후 표시) | 설치 · 가입 없이 바로 이동. 진입 화면에 이름 · 소속 · 한 줄 소개 표시 | PRD 2 · 시나리오 1 · 3 |
| F-2 | Simple 포트폴리오 | Hero → About → What I do → Projects → Contact → Other side → Footer 순서. 내비 햄버거 → About me / What I do / Projects / Contact / Creative portfolio ↗. 섹션은 화면 12% 진입 시 나타남(0.65초) | 앵커 이동 시 섹션 상단이 내비 아래(110px)에 맞음. Esc로 내비 닫힘. 가로 넘침 0 | PRD 원칙 1 · DESIGN.md §6 · §8-4 |
| F-3 | Creative 3D 월드 | 휠 · 드래그 · 방향키 · Home/End로 카메라 진행도 0→1 (감쇠 λ=5). 진행도 >0.42 이정표 버튼 숨김, >0.65 힌트 "SCROLL BACK TO RETURN ↑", >0.72 Sprout 말풍선 + 손 흔들기. 세로 화면은 360° 궤도 | 진행도 0에서 이정표 3개(ACTIVITIES · PROJECTS · CONTACT) 클릭 가능. 후면에서 Sprout 말풍선이 화면 안에 보임. 헤딩 QUALITY / ENGINEER ↔ AI MAKER가 10초마다 바뀜 | PRD 시나리오 3 · DESIGN.md §5-3 |
| F-4 | 대표 프로젝트 AI 타로카드 | Simple Projects 01(휴대폰 캡처 프레임) · Hero 링크 · Contact 링크 · Projects 패널 01 · 3D TV 화면 · 활동 북 1쪽 · 메뉴 Contact의 [AI Tarot ↗] | 모든 링크가 `https://rival-pouch-57895175.figma.site`를 새 창으로 엶 (`noopener`). 각 보기에서 첫 번째 프로젝트 | PRD 원칙 4 |
| F-5 | Projects 패널 | 메뉴 Projects 또는 이정표 [PROJECTS] → 왼쪽에서 밀려 나옴(0.55초) → 01 AI 타로카드 / 02 알고사 / 03 MAJESTY FESTIVAL → × · Esc · 바깥 클릭으로 닫힘(0.35초) | 이미지 3장 모두 표시. 닫으면 이전 포커스로 돌아감 | PRD 시나리오 3 |
| F-6 | 활동 북 | 메뉴 Activities 또는 이정표 [ACTIVITIES] → 3D 책이 열림 → 2.6초 뒤 자동으로 한 장 넘김 → 오른쪽 페이지 클릭 · → 키 · 드래그로 넘김(1.25초) → [← Back to portfolio] · Esc로 닫힘 | 표지 → AI 타로카드 → 창업스토리 PT 장려상 → CDC · MAJESTY FESTIVAL 3위 → 봉사활동(글만) → 뒤표지. 아래에 쪽 상태 표시 | PRD 해결 방안 |
| F-7 | 메뉴 · 연락 · 보기 전환 | 햄버거 → 글래스 메뉴(Activities / Projects / Contact Me). Contact Me → [Contact page]·[AI Tarot ↗] · [← Back]. [Contact page] → Simple의 연락처 섹션. CV 버튼 → Simple. Simple의 [Explore the creative portfolio ↗] → Creative, [Choose your view ↗] → 진입 화면 | 메뉴의 모든 항목이 동작. 메뉴를 닫으면 햄버거로 포커스 복귀 | PRD 시나리오 4 · 원칙 5 |
| F-8 | 검색 · 공유 미리보기 | `<title>` · description · keywords · Open Graph · Twitter 카드 · JSON-LD(Person) | 제목 "조재휴 \| 나의 아이디어로 AI를 활용해 제작,활용하기". 개인정보(학번 · 전화 · 주소) 없음 | PRD MVP 범위 |
| F-9 | 접근성 · 움직임 줄이기 · 반응형 | `prefers-reduced-motion`이면 모든 애니메이션을 즉시 끝냄. 다이얼로그는 `showModal`, Esc로 닫힘. 390px 이하 모바일 레이아웃 | 1440 · 390에서 가로 넘침 0, 글자 잘림 0, 콘솔 에러 0 | DESIGN.md §3-5 · §5-4 |

## 내용 출처 (F-2 ~ F-6)

| 화면 위치 | 쓰는 내용 | PROFILE.md |
|---|---|---|
| Hero h1 | 나의 아이디어로 / AI를 활용해 / 제작,활용하기 | §1 한 줄 소개 |
| Hero 소개 · 포트레이트 | 자기 소개 문장 · 조재휴 · 품질관리 · 품질보증(QA/QC) 지원 | §1 |
| Hero 노트 | GPA 4.5 / 4.5 · 직전 학기 만점 | §2 |
| About | 소개 문단 원문 + 봉사활동 | §9 · §4 A-3 |
| What I do 01 · 02 · 03 | 관심 직무 · AI 활용 제작 · PRD/피칭 | §7 · §6 · §4 A-1 |
| Projects 01 · 02 · 03 | AI 타로카드 · 알고사 · MAJESTY FESTIVAL | §5 P-1 · P-2 · §4 A-2 |
| 활동 북 4쪽 | P-1 · A-1 · A-2 · A-3 | §4 · §5 |
| 사진 | images/ai-tarot.jpg · award-startup-pt.jpg · cdc-majesty-festival.jpg | §10 |

- 사실이 아닌 UI 문구(영문 라벨 "View my work", "Let’s make it happen." 등)는 레퍼런스 디자인 문구를 그대로 씁니다.
- 없는 정보(이메일 등)는 사이트에 "[확인 필요]" 자리표시로만 둡니다.

## 상태와 예외

| 상황 | 처리 |
|---|---|
| 3D 자산 일부 로드 실패 | 로더 문구 "Some scene assets could not load. The navigation menu and CV remain available." → 메뉴 · CV로 계속 이용 |
| Sprout 모델 로드 실패 | 힌트를 "EXPLORE THE SIGNS · DRAG OR SCROLL TO TURN"으로 바꿈 |
| 보기 로드 실패 | 진입 화면으로 돌아가 "That view could not load. Please try again." |
| 페이지가 숨겨졌다 돌아옴 | 새로 고침 (레퍼런스 동작 유지) |
| `file://`로 연 경우 | TV · 활동 북 캔버스가 막힘 → http(s)로 열어야 함 (AGENTS.md) |
| 터치 세로 화면에서 활동 북 | "Rotate your screen." 안내 + [Continue in portrait] |

## 데이터와 개인정보

| 항목 | 사이트 노출 | 비고 |
|---|---|---|
| 이름 · 학교 · 전공 | 예 | PROFILE §1 |
| GPA · 수상 · 동아리 · 봉사 | 예 | docx에 있는 내용만 |
| 학번 (docx 파일명) | 아니오 | 개인정보 |
| 전화번호 · 주소 | 아니오 | docx에도 없음 |
| 이메일 | 아니오 ("[확인 필요]" 자리표시) | 확인 후 추가 |
| 단체 사진 속 다른 사람 | 예 (사진) | 공개 동의 [확인 필요] |

- 방문자 정보 수집 · 쿠키 · 분석 도구 없음. 음악 재생은 첫 클릭 이후에만 시작됩니다.

## 지표 측정

사용성 테스트에서 [AI 타로카드 ↗] 클릭 수와 Projects 도달 수를 직접 셉니다. (PRD 6)
