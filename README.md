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
│   │       └── style.css          # HTML 문서 디자인 가이드 기반 (라이트/다크)
│   │
│   ├── index.md                   # 메인 (12주 커리큘럼 개요)
│   │
│   ├── [환경 설정]
│   ├── antigravity-setup.md       # Antigravity 설치 및 Rules/Skills 세팅
│   ├── antigravity-guide.md       # Antigravity 사용 가이드
│   ├── antigravity-advanced.md    # Antigravity 심화
│   │
│   ├── [자주 보는 문서]
│   ├── prompt-snippets.md         # 복사해서 쓰는 프롬프트 스니펫
│   ├── data-routes.md             # 회사 자료를 AI에 넣어도 될까?
│   ├── safety-cases.md            # AI에게 맡겼다가 사고 난 사례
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
- **테마**: 커스텀 레이아웃 (HTML 문서 디자인 가이드 기반) — `docs/_layouts/default.html`

push 후 1-2분이면 자동 빌드됩니다.

---

## 커리큘럼 요약

| 주차 | 주제 |
|------|------|
| Week 1 | 시연: AI로 무엇이 가능한가 |
| Week 2 | 첫 웹앱 만들고 안전하게 쓰기 |
| Week 3 | 그래프가 맞는지 확인하기 |
| Week 4 | 데이터 변환·분석 (Excel) |
| Week 5 | PDF 문서 처리 + LLM API 입문 |
| Week 6 | 문서에서 표로 뽑기 (Structured Output) |
| Week 7 | 웹에서 자료 모으기 |
| Week 8 | 만든 앱을 계속 쓰고 나누기 (교재 준비 중) |
| Week 9 | 개인 프로젝트 기획 |
| Week 10-12 | 직접 실습: 만들기, 맞추기, 발표 |
