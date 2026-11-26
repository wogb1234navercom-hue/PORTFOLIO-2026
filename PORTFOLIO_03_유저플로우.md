# 조재휴 웹 포트폴리오 유저플로우

## 빠르게 훑고 대표작 써 보기 (시나리오 1 · 2)

```mermaid
flowchart LR
    IN(["링크로 들어옴"]) --> S1["S-01 진입 화면<br/>두 가지 보기"]
    S1 -->|Simple Portfolio| S2["S-02 Simple<br/>Hero · About · What I do"]
    S2 -->|내비 Projects / View my work| S2P["S-02 Projects 섹션<br/>01 AI 타로카드"]
    S2P -->|AI 타로카드 열기| EXT(["새 창: AI 타로카드<br/>rival-pouch-57895175.figma.site"])
    S2P -->|내비 Contact| S2C["S-02 Contact 섹션"]
    S2 -->|Explore the creative portfolio| L["로더 0→100"]
    S2 -->|Choose your view| S1
```

## 3D로 둘러보기 (시나리오 3)

```mermaid
flowchart LR
    S1["S-01 진입 화면"] -->|Creative Portfolio| L["로더<br/>최소 1.6초"]
    L --> S3["S-03 Creative 정면<br/>QUALITY / ENGINEER"]
    S3 -->|휠 · 드래그 ↓<br/>진행도 > 0.72| S3R["S-03-R 후면<br/>Sprout 말풍선"]
    S3R -->|휠 ↑ · WELCOME 표지판| S3
    S3 -->|이정표 ACTIVITIES| S6["S-06 활동 북"]
    S3 -->|이정표 PROJECTS| S5["S-05 Projects 패널"]
    S3 -->|이정표 CONTACT| S4C["S-04-C 메뉴 Contact"]
    S3 -->|TV 클릭| S7["S-07 TV 포커스<br/>AI 타로카드 화면"]
    S7 -->|Back to the scene · Esc| S3
    S6 -->|Back to portfolio · Esc| S3
    S5 -->|× · Esc · 바깥 클릭| S3
    S3 -->|CV| S2["S-02 Simple"]
```

## 메뉴 · 연락 (시나리오 4)

```mermaid
flowchart LR
    S3["S-03 Creative"] -->|햄버거| S4["S-04 글래스 메뉴"]
    S4 -->|Activities| S6["S-06 활동 북"]
    S4 -->|Projects| S5["S-05 Projects 패널"]
    S4 -->|Contact Me| S4C["S-04-C Contact"]
    S4C -->|Contact page| S2C["S-02 Contact 섹션"]
    S4C -->|AI Tarot| EXT(["새 창: AI 타로카드"])
    S4C -->|Back| S4
    S4 -->|× · Esc · 바깥 클릭| S3
```

- 검색 결과 · 공유 미리보기를 눌러 들어와도 항상 S-01 진입 화면에서 시작한다. 링크에 개인정보가 없다. (F-8)
- 진입 화면에서 어느 보기를 골라도 다른 보기로 바로 갈 수 있다. (F-1 · F-7 · PRD 원칙 5)
- Simple은 내비 링크로 섹션을 오가며, 섹션 상단이 내비 아래에 맞춰 멈춘다. (F-2)
- AI 타로카드는 항상 새 창으로 열려 포트폴리오가 그대로 남는다. (F-4)
- 3D 월드는 스크롤 대신 카메라 진행도를 움직인다. 정면(0)에서만 이정표를 누를 수 있고, 후면(>0.72)에서 Sprout를 만난다. (F-3)
- 패널 · 책 · 메뉴는 모두 Esc로 닫히고, 닫으면 이전 포커스로 돌아간다. 움직임 줄이기 설정이면 모든 전환이 즉시 끝난다. (F-5 · F-6 · F-7 · F-9)
- 이메일은 [확인 필요]라서 연락 경로는 Contact 섹션과 AI 타로카드 링크뿐이다. (PRD 8)
