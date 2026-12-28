# 바이브 코딩 — 연구원을 위한 실용 프로그래밍

👉 **강의 교재 사이트**: https://arimons.github.io/vibe-coding

---

## 프로젝트 구조

```
vibe-coding/
│
├── docs/                          # GitHub Pages 교재 사이트 (Jekyll)
│   ├── _config.yml                # Jekyll 설정 (커스텀 레이아웃 적용)
│   ├── _layouts/
│   │   └── default.html           # 사이드바 + 본문 레이아웃
│   ├── assets/
│   │   └── css/
│   │       └── style.css          # Light Theme Blue 디자인 시스템
│   │
│   ├── index.md                   # 메인 (12주 커리큘럼 개요)
│   │
│   ├── [환경 설정]
│   ├── antigravity-setup.md       # Antigravity 설치 및 Rules/Skills 세팅
│   ├── antigravity-guide.md       # Antigravity 사용 가이드
│   ├── antigravity-advanced.md    # Antigravity 심화
│   │
│   ├── [매주 곁에 두기]
│   ├── prompt-snippets.md         # 지시문 조각 모음
│   ├── data-routes.md             # 자료의 세 갈래 길
│   ├── safety-cases.md            # 편안함의 대가 (사고 사례, 안전한 실험)
│   │
│   ├── [기초 가이드]
│   ├── glossary.md                # 용어 사전
│   ├── git-guide.md               # Git 초보자 가이드
│   ├── markdown-guide.md          # Markdown 기초 가이드
│   ├── frontend-backend.md        # 앱은 어떻게 돌아가나 (식당 비유)
│   ├── streamlit.md               # Streamlit 레퍼런스
│   │
│   └── [주차별 실습]              # week02 - week10
│
├── tutorials/                     # 주차별 실습 파일 (모두 연습용 합성 자료)
│   ├── week02-cli/practice/       # 2주차는 05_image_processing의 이미지만 사용
│   ├── week03-gui/data/           # 3주차 안정도 CSV 4개
│   ├── week03.5/                  # 예전 터미널 보충 수업 파일 (지금은 쓰지 않음)
│   └── week04-pandas/ ...         # 4주차부터 주차별 폴더
│
└── antigravity-config/            # Antigravity IDE Rules & Skills 설정
```

---

## GitHub Pages

- **URL**: https://arimons.github.io/vibe-coding
- **소스**: `main` 브랜치 `/docs` 폴더
- **설정**: Settings → Pages → Branch: `main` / `/docs` → Save
- **테마**: 커스텀 레이아웃 (Light Theme Blue) — `docs/_layouts/default.html`

push 후 1-2분이면 자동 빌드됩니다.

---

## 커리큘럼 요약

| 주차 | 주제 |
|------|------|
| Week 1 | 시연: AI로 무엇이 가능한가 |
| Week 2 | 첫 웹앱과 안전 원칙 |
| Week 3 | 검산할 수 있는 화면 |
| Week 4 | 데이터 변환·분석 (Excel) |
| Week 5 | PDF 문서 처리 + LLM API 입문 |
| Week 6 | 문서에서 표로 뽑기 (Structured Output) |
| Week 7 | 웹에서 자료 모으기 |
| Week 8 | 오래 쓰는 도구로 (교재 준비 중) |
| Week 9 | 개인 프로젝트 기획 |
| Week 10-12 | 직접 실습: 만들기, 맞추기, 발표 |
