# 홈페이지 · CV 고치는 법

**`profile.json`을 고치고 `bin/update`를 실행한다.** 이게 전부다. (Zotero는 켜 둔다.)

`bin/update`가 홈페이지와 CV를 새로 만들고, 바뀐 파일을 보여 준 뒤 `y`를 누르면 올린다.

## 하고 싶은 일 → 할 일

| 하고 싶은 일 | 고칠 곳 | 실행 |
| --- | --- | --- |
| 새 논문 | ① Zotero `My Publications`에 추가 ② PDF·썸네일 넣기 ③ `profile.json` → `papers` (아래 예시) | `bin/update --news "소식 문구"` |
| 논문 제목·저자·학회·DOI 수정 | Zotero | `bin/update` |
| 새 발표 | `profile.json` → `talks` 맨 위 | `bin/update` |
| 수상 · 연구비 | `profile.json` → `awards` / `grants` | `bin/update --news "..."` |
| PC · 리뷰어 | `profile.json` → `service` | `bin/update --news "..."` |
| 소속 · 경력 | `profile.json` → `basics`, `positions` | `bin/update` |
| 소식만 추가 | 없음 | `bin/update --news "..."` |
| 첫 화면 소개글 · 주소 · 모집 문구 | `_pages/about.md` | `bin/update` |
| 색 · 글꼴 | `_sass/_custom.scss` 맨 위 | `bin/update` |

`profile.json`의 다른 항목은 기존 것을 복사해서 고치면 된다.

## 새 논문 예시

`papers.entries` 맨 위에 추가한다. 이름표(`lee...2028`)는 Zotero의 citation key.

```json
"leeNewPaper2028": {
  "cv": { "label": "ICSE'28" },
  "site": { "abbr": "ICSE", "selected": true, "pdf": "new-paper.pdf", "preview": "new-image.png", "bibtex_show": true }
}
```

같은 이름표를 `papers.cv_sections`의 알맞은 묶음에도 넣는다. 공동 1저자면 `cv`에 `"cofirst": true`를 넣는다.

## 파일 위치

| 무엇 | 어디 |
| --- | --- |
| 논문 PDF · 슬라이드 | `assets/pdf/` |
| 논문 썸네일 (16:9 PNG) | `assets/img/publication_preview/` |
| 소식 글 | `_news/` (`--news`가 만든다) |
| CV 원본 | `CV/` (Dropbox의 CV 폴더) |

## 직접 고치지 않는 파일

`bin/update`가 매번 덮어쓴다: `_bibliography/papers.bib`, `assets/json/resume.json`, `_data/talks.yml`, `CV/cv.tex`의 본문, `cv.pdf`.

## 막히면

`bin/update`가 `!`로 시작하는 줄을 보여 주고 멈추면, 그 줄에 적힌 대로 고치고 다시 실행한다.
