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
│   ├── index.md                   # 첫 화면: 12주 한눈에 보기
│   │
│   ├── [주차별 매뉴얼]            # 수업 전에 읽기 → 함께 실습 → 조심할 점 → 과제
│   ├── week01-demo.md             # 1주차 시연과 앱 준비
│   ├── week02-practice.md         # 2주차 시키는 법과 조심할 것 (Copilot + 스킬, 첫 앱)
│   ├── week03-gui.md              # 3주차 그래프가 맞는지 확인하기
│   ├── week04-pandas.md           # 4주차 엑셀 파일 합치고 바꾸기
│   ├── week05-llm-pipeline.md     # 5주차 PDF와 논문 읽고 정리하기 (스킬)
│   ├── week06-structured-output.md # 6주차 문서에서 표 뽑기
│   ├── week07_web_scraping.md     # 7주차 웹에서 자료 모으기
│   ├── week08-share.md            # 8주차 계속 쓰고 나누기
│   ├── week09-project-spec.md     # 9주차 무엇을 만들지 정하기 (기획서 양식)
│   ├── week10-project-start.md    # 10주차 한 건이 끝까지 되게
│   ├── week11-improve.md          # 11주차 여러 건으로 맞춰보기
│   ├── week12-present.md          # 12주차 만든 것 보여주기
│   │
│   ├── [필요할 때 찾아보기]
│   ├── prompt-snippets.md, ai-tools.md, skill-or-program.md
│   ├── data-routes.md, safety-cases.md, frontend-backend.md, glossary.md
│   │
│   └── [더 깊이 보기]             # git-guide, markdown-guide, streamlit, weekNN-detail (코드 설명)
│
├── tutorials/                     # 주차별 실습 파일 (모두 연습용 합성 자료)
│   ├── week02-cli/practice/       # 2주차는 05_image_processing의 이미지만 사용
│   ├── week03-gui/data/           # 3주차 안정도 CSV 4개
│   ├── week03.5/                  # 예전 터미널 보충 수업 파일 (지금은 쓰지 않음)
│   └── week04-pandas/ ...         # 4주차부터 주차별 폴더
│
└── antigravity-config/            # 예전 Antigravity용 Rules & Skills 설정 (지금 교재에서는 쓰지 않음)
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
| 1주차 | 시연 보고 앱 준비하기 |
| 2주차 | AI에게 일을 시키는 법과 조심할 것 (스니펫, Copilot + 스킬, 첫 앱) |
| 3주차 | 그래프가 맞는지 확인하기 |
| 4주차 | 엑셀 파일 합치고 바꾸기 |
| 5주차 | PDF와 논문 읽고 정리하기 |
| 6주차 | 문서에서 표 뽑기 |
| 7주차 | 웹에서 자료 모으기 |
| 8주차 | 만든 것을 계속 쓰고 나누기 |
| 9주차 | 무엇을 만들지 정하기 |
| 10-12주차 | 직접 만들고, 맞춰보고, 발표하기 |
