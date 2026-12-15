# STRUCTURE — onbeauty-sample (온뷰티 ONBEAUTY Aesthetic)

> 배포 주소(예정): https://onbeauty-sample.lgt3232.workers.dev/ · 레포 Daorl8/onbeauty-sample(**비공개**) · v0.1.0

## 파일
| 파일 | 역할 | 배포 |
|---|---|---|
| index.html | 단일 페이지(뼈대 sample_base + CSS · JS 인라인) · 「Cocoa Lily」 | ✅ |
| ob-room.webp · ob-room-m.webp | 히어로 사진 PC 960×1200 · 모바일 900×900(623253645 상담 데스크) | ✅ |
| ob-logo-c.png | 프로필 로고 글자 · 모노그램 크림 투명 PNG 520×264(헤더 · 푸터) | ✅ |
| ob-lily.webp | 프로필 로고의 칼라 백합 크림 실루엣 509×631(히어로 장식) | ✅ |
| ob-pretendard.woff2 | Pretendard 300–700 서브셋 | ✅ |
| ob-bodoni.woff2 · ob-bodoni-i.woff2 | Bodoni Moda opsz 96 · 400–500 / 이탤릭 400 ASCII 서브셋 | ✅ |
| ob-jost.woff2 | Jost 300–500 ASCII 서브셋(영문 라벨) | ✅ |
| og-ob.jpg | 공유 이미지 1200×630(코코아 + 로고 + 백합) | ✅ |
| favicon-ob.png | 아이콘 180×180(모노그램) | ✅ |
| wrangler.toml | name = onbeauty-sample | 설정 |
| .assetsignore | 뼈대 assetsignore.txt 그대로 | 설정 |
| CHANGELOG.md · STRUCTURE.md | 문서(배포 제외) | ❌ |
| img/ | 사장님 원본 이미지 · _원문.md (배포 제외) | ❌ |

## 페이지 구조
헤더(sticky 코코아 · 크림 로고 · 메뉴 5 · 카카오톡문의 / 900 미만 + 한글 섹션 링크 줄) → 히어로(PC 7:5 = 코코아 판 + 백합 실루엣 + 「ONBEAUTY Aesthetic 온뷰티」 · 안 좋아지는 피부는 없어요 · 카톡 · 전화 | 상담 데스크 사진 / 모바일 사진 위) → #about(종이 · 소개 두 문장) → #focus(여드름 · 여드름흉터 · 문제성피부 3칸 + 압출 두 문장) → #principle(코코아 · 원칙 2) → #program(크림 · 아치 카드 스킨젝션 1–5주 + 카톡 · 인스타 DM) → #career(경력 3) → #visit(코코아 · 주소 · 지하철 · 요일별 영업시간 · 전화 · 좌표 지도) → 푸터 → 모바일 하단 바(카카오톡문의 · 전화 · 오시는 길)

## 토큰
코코아 #2A201B · #221A16 · 선(어두운) #4A3D35 · 크림 #F3ECE2 · 종이 #FAF6F0 · 모래 #D9C6AE · 먹 #2A201B · 본문 #4A3F38 · 토프 #7E6450 · 선 #E2D7C9 · 모서리 2px(아치 카드만 위 반원) · --head PC 72 / 모바일 106
