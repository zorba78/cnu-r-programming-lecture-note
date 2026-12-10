# CLAUDE.md — 충남대 정보통계학과 R 프로그래밍 강의노트

## 프로젝트 개요

- 충남대학교 정보통계학과 **"통계프로그래밍언어"** (Part 1) 및 **"통계패키지활용"** (Part 2) 강의노트. 2020년부터 매년 강의에 사용.
- 저자: 구본초 (한국한의학연구원, GitHub `zorba78`). 배포: https://zorba78.github.io/cnu-r-programming-lecture-note/
- **bookdown (gitbook)** 기반, 본문은 한국어. 렌더 결과는 `docs/`에 생성되어 GitHub Pages로 배포됨.
- **2026-09 현재 목표: 대규모 업그레이드.** agent AI / LLM 시대에 맞게 내용·교수법·평가를 전면 개편한다. 원칙은 아래 "업그레이드 프로젝트" 참고.

## 핵심 규칙: 추상적 표현 금지, 있으면 제거 (remove all mannered prose)

강의노트, 슬라이드, 발표자 대본, 허브 소개문, 과제문 등 **학생이 읽는 모든 텍스트**에 적용하는 최우선 규칙이다 (강사 지시 2026-09-18, 2026-10-01 모든 작업의 주요 규칙으로 격상).

1. **새로 쓰지 않는다.** 추상적 수사, 멋 부린 표현, 과장된 비유, 감정 표현, 빈 강조어, 훈계조 구호 없이 사실과 절차만 쓴다.
2. **있으면 제거한다.** 어떤 이유로든 파일을 건드릴 때 그 파일에 이미 있는 해당 표현을 찾아 함께 고친다. "이번 작업 범위가 아니다" 는 예외 사유가 아니다. 제거한 수를 보고에 적는다.
3. **검수 항목이다.** 장 생성 파이프라인의 검수(`lecture-reviewer`)와 모든 원고 수정 작업에서 이 규칙 위반은 반려 사유다.

무엇이 해당하고 무엇이 아닌지의 세부 목록은 작업 규칙 11 에 있다.

## 저장소 구조

| 파일 | 내용 | 줄 수 |
|---|---|---|
| `index.Rmd` | 책 메타데이터, 강의 소개(Part 1 overview) | 126 |
| `01-introduction.Rmd` | R/RStudio 설치, 패키지, 기초 문법, R Markdown 맛보기 | 1100 |
| `02-data-type.Rmd` | 스칼라·벡터·리스트·행렬·배열·요인·데이터프레임 | 4162 |
| `03-string-regexp.Rmd` | 문자열 함수, 정규표현식 | 1301 |
| `04-math-distribution-functions.Rmd` | 수학 함수, 분포 함수, formula | 607 |
| `05-control-flow.Rmd` | 조건문, 반복문, 함수 | 1232 |
| `06-algorithms.Rmd` | 재귀, 탐색, 정렬, Newton-Raphson | 1575 |
| `07-simulation.Rmd` | 몬테칼로, CLT, 검정 시뮬레이션 | 1934 |
| `08-introduction-2nd.Rmd` | Part 2 (통계패키지활용) overview | 64 |
| `09-file-import-export.Rmd` | 텍스트·바이너리·Excel 입출력 | 332 |
| `10-data-manupulation.Rmd` | readr, tibble, dplyr, tidyr | 2530 |
| `11-data-visualization.Rmd` | base graphics, ggplot2 | 3903 |
| `12-basic-stat-analysis.Rmd` | Q-Q plot, t-검정, ANOVA, tidymodels 정리 | 1586 |
| `13-rmarkdown-more.Rmd` | R Markdown 문법, 청크, YAML, 인용 | 957 |
| `15-references.Rmd` | 참고문헌 | 2 |
| `08-algorithms.qmd` | **개편 새 8장 (Quarto 시범 전환).** 현행 `06-algorithms.Rmd` 를 재구성 (정렬 4종, 뉴턴-랩슨의 통계 최적화) | 2235 |
| `09-simulation.qmd` | **개편 새 9장 (Quarto).** 현행 `07-simulation.Rmd` 를 검증의 도구로 재구성하고, 2026-12-08 에 옛 7장의 흐름(확률변수 복습 → 시뮬레이션의 쓰임 → 동전·주사위·카드 → 몬테카를로 적분·뷔퐁 → 중심극한정리·신뢰구간·독립 이표본 t-검정과 p-값)을 되살렸다. 슬라이드 `09-simulation-slides.qmd` | 3131 |
| `11-data-import-export.qmd` | **개편 새 11장 (Quarto).** 현행 `09-file-import-export.Rmd` 를 현행화하고 원문 대조 검증을 중심으로 강화. 슬라이드 `11-data-import-export-slides.qmd`, 연습 파일 `dataset/ch11/` | 1689 |
| `12-data-handling.qmd` | **개편 새 12장 (Quarto).** 현행 `10-data-manupulation.Rmd` 를 dplyr 1.2 기준으로 현행화하고, 변환마다 보존되어야 할 것(행 수, 합계, 키)을 대조하는 검증 중심으로 재구성. 함수는 현행 10장의 예제와 그림(mpg, 타이타닉, nycflights13, tidyr 내장 자료)으로 익히고, 도서관 가상 자료와 Gapminder 공개 자료로 검증한다. 슬라이드 `12-data-handling-slides.qmd`, 연습 파일 `dataset/ch12/` | 3071 |
| `13-data-visualization.qmd` | **개편 새 13장 (Quarto).** 현행 `11-data-visualization.Rmd` 를 ggplot2 4.x 기준으로 현행화하고, 그림이 계산한 값(`layer_data()`)과 그려진 행 수·범례·축 글자를 코드와 대조하는 검증 중심으로 재구성. 슬라이드 `13-data-visualization-slides.qmd` | 2687 |
| `14-basic-stat-analysis.qmd` | **개편 새 14장 (Quarto).** 현행 `12-basic-stat-analysis.Rmd` 를 자료 구조로 검정 고르기, 직접 계산·내장 함수·`lm()` 세 경로 대조, 다중비교, 범주형 검정과 상관, broom 정리로 재구성. 슬라이드 `14-basic-stat-analysis-slides.qmd`, 연습 파일 `dataset/ch14/` | 2442 |

지원 폴더:

- `dataset/`, `data/` : 예제 데이터 (본문에서 `dataset/xxx` 상대경로로 참조). `dataset.zip`은 배포용 사본.
- `assignment/` : 과제 템플릿. `*solution.Rmd`, `assignment-solution/` 은 gitignore 대상 (정답 비공개).
- `figures/`, `images/`, `video/` : 정적 자원. `css/style.css` 에 콜아웃 스타일.
- `book.bib`, `packages.bib` : 인용 DB. `_bookdown.yml`, `_output.yml`, `_render.R` : 빌드 설정.
- `init-funs/`, `code/`, `demo/`, `examples/`, `test/`, `misc/` : 보조 스크립트·실험용. 책에 포함되지 않음.
- `2020/` : 초기 버전 아카이브 (gitignore). **수정 금지.**
- `docs/`, `_bookdown_files/` : **생성물. 직접 편집 금지.**
- `docs/preview/` : 개편 원고를 단독 렌더해 올려 두는 자리. `bash upgrade/render-preview.sh <장.qmd>` 가 만든다. bookdown 이 건드리지 않으므로 현행 사이트와 공존한다. 렌더본은 그림을 `../figures/` 로 가리키므로, 스크립트가 렌더본이 쓰는 `figures/`·`images/`·`video/` 파일을 `docs/` 사본과 비교해 없거나 다르면 복사한다(2026-09-17). 새로 넣었거나 고친 그림이 `docs/figures` 의 옛 사본으로 보이던 문제 때문이다.
- `upgrade/` : 업그레이드 작업 산출물. **`upgrade/curriculum-plan.md` (교과 재구성안)**, 감사 보고서 `upgrade/audit/`, 렌더 로그 `upgrade/logs/`.
- `hub/` : 슬라이드 허브 페이지의 **원본**. `index.html` 은 손으로 편집하고, 주제 상세 `<장>.html` 은 `hub/topic-page.R` 이 생성한다. `bash hub/sync.sh` 로 `docs/hub/` 에 복사해 배포한다. `docs/` 는 렌더 산출물 폴더라 Quarto 전환 때 비워질 수 있으므로 원본을 밖에 둔다 (`docs/legacy/` 와 같은 이유).

## 툴체인

- R 4.6.1, bookdown 0.47, rmarkdown 2.31, knitr 1.51.
- Quarto CLI: 리눅스 RStudio Server 는 1.9.38 (`/usr/lib/rstudio-server/bin/quarto/bin/quarto`), **Windows 작업 머신은 Positron 번들 1.10.18** (`C:/Program Files/Positron/resources/app/quarto/bin/quarto.cmd`, PATH 에 있음).
- tidyverse 2.0.0, ggplot2(4.x), kableExtra 1.4.1, gt 1.3.0, DT, svglite, plotly, shiny, tidymodels 1.5.0
- LLM/AI: ellmer 0.4.2 (설치됨). 편집기는 Positron (`.vscode/settings.json`에 native pipe 설정).
- 검증 도구: styler, lintr, spelling, testthat 설치됨.

## 빌드 & 검증 명령

```bash
# 한 장의 코드 청크를 순차 실행해 오류·deprecation 경고 보고 (렌더보다 빠름)
Rscript .claude/skills/check-chapter/scripts/run_chunks.R 02-data-type.Rmd

# 한 장만 렌더 (docs/ 에 해당 장 HTML 갱신)
bash .claude/skills/build-book/scripts/render.sh 02-data-type.Rmd

# 전체 책 렌더 (수 분 소요, 로그는 upgrade/logs/)
bash .claude/skills/build-book/scripts/render.sh

# 개편 원고(.qmd) 한 장을 렌더해 docs/preview/ 에 올린다 (현행 사이트는 안 건드림)
bash upgrade/render-preview.sh 08-algorithms.qmd

# 허브의 주제 상세 화면을 다시 만들어 배포 위치로 복사 (render-preview.sh 가 자동으로 부른다)
Rscript hub/topic-page.R 08-algorithms && bash hub/sync.sh
```

- `_bookdown.yml` 의 `new_session: true` → 각 장은 **독립 R 세션**에서 렌더된다. 장마다 setup 청크에서 필요한 패키지를 직접 로드해야 한다.
- 코드 청크를 고쳤으면 **반드시 실행 검증** 후 보고한다. 렌더나 실행 없이 "수정 완료"라고 하지 않는다.

## 작업 규칙

1. **언어**: 본문은 한국어 평서체("~이다", 개조식은 "~임/~함"). 기술 용어는 첫 등장 시 영문 병기: 벡터(vector).
2. **코드 스타일**: 새로 쓰는 코드는 native pipe `|>`, tidyverse 현행 API (`across()`, `pivot_longer/wider()`, `slice_*()`, `linewidth`). **`%>%` 는 구식이 아니라 선택의 문제다** (강사 판단). 한 절 안에서 표기를 섞지 않는 선에서 기존 `%>%` 는 그대로 두어도 된다. 두 연산자의 차이(placeholder, 함수 호출이 아닌 우변)를 다루는 절은 오히려 교육적으로 유용하다.
3. **기존 장 수정 시**: 예제 데이터와 설명 흐름을 유지한다. 구식 API는 현행 API로 바꾸되 결과가 달라지면 본문 설명도 함께 고친다.
4. **헤딩 ID (`{#id}`) 는 공개 URL 앵커**다. 기존 ID를 바꾸지 않는다. 새 절에는 영문 kebab-case ID를 붙인다.
5. **콜아웃**: `block2` 청크의 `rmdnote / rmdtip / rmdimportant / rmdcaution / rmdwarning` 다섯 종류만 사용 (css/style.css 정의).
6. **외부 링크**를 새로 넣을 때는 접근 가능한지 확인한다. 죽은 링크는 교체하거나 삭제한다.
7. **AI 예시 출력을 지어내지 않는다.** 강의노트에 LLM 응답을 실을 때는 실제로 얻은 응답을 모델명·날짜와 함께 기록한다. 렌더 중 실시간 API 호출은 금지 (`eval=FALSE` 또는 저장된 결과 사용).
8. **커밋은 사용자가 요청할 때만.** `docs/` 재생성물은 본문 변경과 분리해 커밋한다. 정답 파일은 절대 커밋하지 않는다.
9. 큰 바이너리(mp4, zip, Rdata)를 새로 추가하지 않는다.
10. 스타일·문체 세부 규칙은 `lecture-style` 스킬을 따른다. `.Rmd`를 편집하기 전에 로드한다.
11. **멋 부린 표현과 추상적 수사를 쓰지 않고, 이미 있으면 제거한다** (강사 지시 2026-09-18, 2026-10-01 핵심 규칙으로 격상. 위 "핵심 규칙" 참고). 노트 본문, 슬라이드, 발표자 대본, 허브 소개문, 과제문 모두 해당한다. 제거 대상: 과장된 비유(`Cg 가 천장`, `반복이라는 무기`, `R이 뻗는다`), 감정 표현(`수식이 무섭게 생겼는데`, `저도 놀랐습니다`), 빈 강조어(`정말`, `진짜`, `절대`, `압도적`), 주제를 뜻하는 `이야기`(`비용 이야기`), 훈계조 구호(`이 과목이 존재하는 이유`), 뜻 없이 분위기만 만드는 추상어(`여정`, `세계`, `마법`, `힘`, `본질적으로`, `놀라운`). 빼고 사실로 쓴다. 유지 대상: 강사가 정한 일상 비유(전화번호부, 청소 로봇, 카드 끼워 넣기 등), `조용히 틀린다` 같은 개념어, 뜻이 있는 낱말(`모평균이 정말 같을 때` = 귀무가설이 실제로 참, `진짜 난수` = true random), 대본의 `~습니다` 구어체. 파일을 수정할 때는 먼저 `grep -n "정말\|진짜\|절대\|압도적\|이야기\|무기\|천장\|놀랐\|무섭\|여정\|마법" <파일>` 로 훑고 문맥을 보아 판단한다. 8, 9, 11, 12장에 적용한 결과 과장 표현은 대부분 대본에 있었다.

## 업그레이드 프로젝트 (2026-09 시작)

### 배경

6년간 누적된 노트는 R 4.0 / RStudio / `%>%` 시대 기준으로 작성됐다. LLM과 코딩 에이전트가 코드 작성을 대신하는 환경에서 학생에게 필요한 역량은 **문제를 명세하고, 생성된 코드를 읽고 검증하며, 통계적으로 해석하는 능력**이다.

### 원칙

1. **문법 사전은 줄이고 프로그래밍 개념은 늘린다.** 이 둘은 대립하지 않는다. 지금 "기초"로 분류된 분량의 대부분이 개념이 아니라 문법 레퍼런스이기 때문이다. 대상이 학부 2학년이고 대부분 이 강의로 프로그래밍에 입문한다는 점이 이 원칙의 근거다.
2. **PRIMM 을 각 절의 축으로 삼는다.** 예측 → 실행 → 조사 → 수정 → 제작. 입문자 교수법이면서 동시에 AI 코드 검증 동작과 같다. 기존의 "코드 → 출력 → 설명" 순서를 "질문 → 예측 → 코드 → 대조 → 설명"으로 바꾸는 것이 개정의 기본 동작이다.
3. **모든 장에 "AI와 함께" 절을 둔다.** 과제 명세 → 프롬프트 → 생성 코드 → 검증 → 흔한 오류 순서. 템플릿은 `ai-curriculum` 스킬.
4. **검증이 새 중심축이다.** 디버깅, 최소 재현 예제, 경계 사례, testthat, 시뮬레이션. 현재 노트에 거의 없는 영역이다.
5. **도구 현행화**: Positron/RStudio, Quarto, tidyverse 2.x, ggplot2 4.x, ellmer 기반 LLM 활용.
6. **평가 개편**: AI 사용을 허용한다는 전제에서 과정 기록, 검증 과제, 구두 설명, "AI 코드의 버그 찾기" 유형을 도입한다. 세부는 `assignment` 스킬.

전체 재구성안은 **`upgrade/curriculum-plan.md`** 에 있다. 장 구성을 건드리는 작업 전에 반드시 읽는다.

### 진행 상태

| 장 | 상태 | 비고 |
|---|---|---|
| 새 8장 알고리즘 | **원고 초안 + 슬라이드 (Quarto)** | 노트 `08-algorithms.qmd`, 슬라이드 `08-algorithms-slides.qmd`. 렌더본은 `docs/preview/` 아래 두 개. 감사 `upgrade/audit/06-algorithms.md` (발견 100건, 치명 20). 2026-09-12 정렬 4종과 뉴턴-랩슨의 통계 최적화(회귀·로지스틱 회귀·경사하강법) 추가. 2026-09-17 경사하강법 소절에 뉴턴-랩슨과의 차이를 보이는 그림 두 개(갱신량을 계산하는 방법, 평균제곱오차 등고선 위의 경로)를 넣었다. 노트는 경로를 렌더할 때 만든 GIF 로, 슬라이드는 클릭할 때마다 한 장면씩 넘기는 2장으로 보인다. **2026-10-22 슬라이드 2~5절을 구현 중심으로 재구성**(강사 지시: 비용 평가에 치우쳤다): 알고리즘마다 구현 아이디어와 손으로 풀어 보기 → 함수 설계(입력·출력·상태 변수·종료·경계) → 뼈대부터 쌓는 코드 → 실행 대조 순서로 바꾸고 비용은 절 끝 한두 장으로 압축. 같은 날 강사 지시로 **자연어 → 의사코드 → R** 순서를 넣어 73장(아래 결정 사항 참고). 노트는 아직 코드 → 비용 순서라 슬라이드와 어긋남(기록 `upgrade/plans/08-algorithms-slides-rework-2026-10-22.md`). 같은 날 대본 185건 재정리(`08-algorithms-slides-script-wording-2026-10-22.md`). **2026-11-19 강사 지적에 따라 노트와 슬라이드에 동기와 용어를 보강**해 79장: 네 정렬과 뉴턴-랩슨, 경사하강법의 동기를 각 첫머리에 두고, 병합 정렬에 재귀가 쓰이는 방식(호출 나무, 재귀 함수 네 개 비교 표), 5.4 끝에 기울기 벡터와 헤시안 행렬의 정의와 2 × 2 예, 5.6 에 W 행렬을 펼친 형태를 넣었다. 4절과 5.1, 5.2 대본은 핵심 생각 → 손으로 푼 표의 한두 줄 → 틀리기 쉬운 줄 순서로 다시 썼다. 명세 `upgrade/plans/08-algorithms-motivation-rework-2026-11-19.md`, 기록 `08-algorithms-slides-motivation-2026-11-19.md`, `08-algorithms-note-motivation-2026-11-19.md`. 같은 날 둘째 지적으로 5.4 에 f′ ÷ f″ 을 쓰는 이유(기울기를 0 으로 만드는 갱신량, 직선 대신 포물선)와 헤시안 행렬이 필요한 이유(기울기의 변화율 표, 연립방정식, 모수마다 따로 나누면 틀리는 대조)를 넣어 81장. 2 × 2 예의 출발점은 (3, 4). 명세 `08-algorithms-hessian-why-2026-11-19.md`. 노트 2.1 은 재귀를 아직 두 부분으로 나눔(강사 확인 필요) |
| 새 9장 시뮬레이션 | **원고 초안 + 슬라이드 (Quarto)** | 노트 `09-simulation.qmd`, 슬라이드 `09-simulation-slides.qmd` (2026-09-12). 렌더본은 `docs/preview/`. 감사 `upgrade/audit/07-simulation.md` (치명 4, 중요 18, 경미 34). "AI와 함께" 절의 응답 원문은 `ai-transcripts/09-simulation/`. **2026-12-08 강사 지시로 옛 7장 흐름 복원과 문구 정리**(세 층 구조: 작성 워커 → `lecture-reviewer` → 오케스트레이터 최종 검정): 새 소절 1.1 확률·확률변수·기댓값 복습(Freedman 등의 상자 모형), 1.2 시뮬레이션은 언제 쓰는가, 2.1 동전 던지기, 5.2 독립 이표본 t-검정과 p-값(혈압강하제 자료 `dataset/DBP.txt`, Tintle 등의 3S 전략, 감사 A-1 의 틀린 영분포를 교재로), 5.4 에 대립가설 아래 p-값 히스토그램. 슬라이드 53 → 65장. 같은 날 강사 지적으로 1.3절 생일 문제의 상자를 번호 `1:365` 에서 날짜 표 365장(`days`, `"%m월 %d일"`, Windows 에서도 같은 결과)으로 바꿨다. 같은 난수열이라 수치는 그대로다. **2026-12-09**: 3.3절 뷔퐁의 바늘에서 "이 코드의 허점" 틀을 빼고 `pi` 는 각의 범위(0°~180° 를 라디안으로 적음)라는 설명으로 바꿨다(강사 지적: 0~pi 는 합리적인 설정이고 다른 값을 넣어 볼 이유가 없다). 같은 날 강사 지시로 Homer White, *Beginning Computer Science With R* 6장의 예제 셋을 2절 끝에 넣었다: 2.4 막대와 삼각형, 2.5 약속 시간을 잊은 두 사람, 2.6 도박꾼의 파산(항소법원의 역설 대신 강사가 고름), 연습문제 13. 원문의 글은 CC BY-SA 4.0, 코드는 MIT 라 문제 상황만 가져오고 소절 끝 출처 상자에 원문을 따른 부분과 더한 부분을 나눠 적는다. 슬라이드 65 → 72장. 명세 `upgrade/plans/09-simulation-white-examples-2026-12-09.md`. **2026-12-10 강사 지시 두 가지**: (1) 시뮬레이션의 정의를 넓혔다. 부제를 "확률 모형에서 가상의 자료를 만들어 반복하기"로, 정의를 "확률 모형에서 난수로 가상의 자료를 만들어 같은 실험을 많이 반복하고, 그 결과로 확률, 기댓값, 분포를 근사하는 방법"으로 통일하고, 참값 대조는 쓰임의 하나로 내렸다. 1.2절 쓰는 경우 표는 네 줄(답을 알지만 확인 / 식으로 바로 구하기 어려운 값 / 자료가 하나뿐일 때 영분포 / 방법과 코드의 성질). 기록 `upgrade/plans/09-simulation-definition-2026-12-10.md`. (2) 슬라이드가 R 스크립트에 치우쳤다는 지적에 따라 문제마다 **정의 → 예측 → 이론 → 해결(기존 코드 유지)** 순서로 재구성해 72 → 97장, 노트에 이론을 보강해 2,314 → 3,131줄(1.1절 "이 장에서 문제를 푸는 순서" 콜아웃, 대수의 법칙과 표준오차 유도, 포함배제, 왈드 항등식, 두 적분 추정량의 분산, 뷔퐁 확률 유도, σ²/n, p-값의 균일분포, 검정력 근사식, 편차 제곱합의 기댓값). 강사 결정: 코드는 전체 유지, 이론은 학부 수준, 난수 생성 이론은 안내 문장만, 도박꾼의 파산의 판 수 분포는 식 없이 분위수 대조만. 새 그림 `fig-stick-region`, `fig-buffon-space`(R 청크). 노트 3~7절과 슬라이드 표지~5절은 세션 한도 때문에 Copilot(Opus 5.5 high)이 수행했고 오케스트레이터가 재렌더와 측정으로 점검했다. 명세 `upgrade/plans/09-simulation-theory-rework-2026-12-10.md`, 기록 `-theory-note-`, `-theory-slides-`, 검수 `-review-note.md`, `-review-slides.md`. 강사 확인: 낱말 중간 줄바꿈을 테마의 `word-break: keep-all` 로 막을지(여섯 덱 재측정 필요), 표 아래 여백을 테마에 넣을지, 2.6절을 "식으로 바로 구하기 어려운 값" 줄에 두는 기준, 슬라이드 37번의 "두 점 0.6 과 0.3" 예(노트에 없음), 연속분포 정의 표의 "상자" 칸 이름, AI 요청 원문이 92번과 93번에 두 번 나오는 점. 노트 산문은 humanize-kr(heavy, 보수)로 45문단 윤문. 절 참조는 노트에서 `[-@sec-id]절 주제` 꼴(번호를 Quarto 가 매김). 명세 `upgrade/plans/09-simulation-rework-2026-12-08.md`, 기록 `09-simulation-note-rework-2026-12-08.md`, `09-simulation-slides-rework-2026-12-08.md`, 검수 `-review-note.md`, `-review-slides.md`. 강사 확인: 1.1·2.1절 동전 두 개 게임(White 6.3.1 과 같은 예제)의 출처 표기, 2절 제목 "동전, 주사위, 카드" 유지 여부, 새 그림 두 장의 ggplot2 사용, 5.2 에 순열 영분포 연습문제 추가 여부, "10,000번 중 0번"을 읽히는 방식, 테마의 콜아웃 글머리표 점 위치, 동전 동영상 `flip-coin-normal.mp4` 의 비율 표기 오류(계획 횟수 500 으로 나눔)로 노트에서 뺌 |
| 새 11장 데이터 입출력 | **원고 초안 + 슬라이드 (Quarto)** | 노트 `11-data-import-export.qmd`, 슬라이드 `11-data-import-export-slides.qmd` (2026-09-14). 연습 파일은 `dataset/ch11/` (교육용 가상 자료, `make-ch11-data.R` 로 재생성). 감사 `upgrade/audit/09-file-import-export.md` (치명 1, 중요 10, 경미 28). "AI와 함께" 응답 원문은 `ai-transcripts/11-data-import-export/` |
| 새 12장 데이터 핸들링 | **원고 초안 + 슬라이드 (Quarto)** | 노트 `12-data-handling.qmd`, 슬라이드 `12-data-handling-slides.qmd` (2026-09-17, 69장). 첫 초안이 새 예제만 써서, 같은 날 강사 지적에 따라 1~4절, 5.1~5.2절, 6절을 현행 10장의 예제와 그림 13개로 바꾸고 7절에 Gapminder 통합 사례(단순 평균 대 인구 가중 평균, 발표된 세계 값과 대조)를 더했다. 도서관 자료는 5.3절 이후 결합 검증, 7절, AI 절에만 쓴다. 연습 파일은 `dataset/ch12/` (도서관 가상 자료 `make-ch12-data.R`, Gapminder 추출 `make-gapminder-data.R`). 감사 `upgrade/audit/10-data-manupulation.md` (치명 3, 중요 15, 경미 42). "AI와 함께" 응답 원문은 `ai-transcripts/12-data-handling/`. dplyr 1.2.0 의 `filter_out()`, `recode_values()`, `replace_values()`, `.unmatched` 를 쓰므로 학생 환경의 dplyr 버전 확인 필요 |
| 새 13장 데이터 시각화 | **원고 초안 + 슬라이드 (Quarto)** | 노트 `13-data-visualization.qmd`, 슬라이드 `13-data-visualization-slides.qmd` (2026-10-17, 68장). `chapter-orchestrator` 파이프라인으로 만든 첫 장. 감사 `upgrade/audit/11-data-visualization.md` (치명 3, 중요 20, 경미 41), 설계 `upgrade/plans/data-visualization.md`, 노트 검수 중요 11·경미 18 반영. 새 연습 자료 없음(mpg, diamonds, iris, Gapminder 등 이전 판 자료). "AI와 함께" 응답 원문은 `ai-transcripts/13-data-visualization/`. 100줄 넘는 소절 2.1, 3.2, 4.4, 9.4 는 슬라이드 번호 때문에 나누지 않음 |
| 새 14장 기초통계 분석 | **원고 초안 + 슬라이드 (Quarto)** | 노트 `14-basic-stat-analysis.qmd`, 슬라이드 `14-basic-stat-analysis-slides.qmd` (2026-10-17, 69장). 감사 `upgrade/audit/12-basic-stat-analysis.md` (치명 2, 중요 21, 경미 22), 노트 검수 치명 1·중요 7·경미 20 반영. 연습 파일 `dataset/ch14/sleep-drug.csv` (`make-ch14-data.R`, 같은 환자의 반복 측정을 숨긴 가상 자료). "AI와 함께" 응답 원문은 `ai-transcripts/14-basic-stat-analysis/`. **R 4.4.0 이상 필요**(formula 와 `paired = TRUE` 를 함께 쓰면 오류, 노트가 이를 다룸). 강사 확인: DBP B 군 = 위약군의 근거, 월경통 자료의 1차 변수 |
| 현 10장 (구 데이터 핸들링) | **치명 3건 배포 중** | 새 12장으로 대체되기 전까지 공개 사이트에 남아 있음. "자동/수동 변속기" 표가 `am = factor(vs, …)` 라 실제로는 엔진 형태별 수치(398–405), `mean_hwy = mean(cty)` 로 고속 연비 열에 시내 연비(1036), "group_by() 뒤 동사는 모두 그룹별" 설명이 arrange() 에는 틀림(867–877). 감사 A-1~A-3 |
| 현 7장 (구 시뮬레이션) | **치명 4건 배포 중** | 새 9장으로 대체되기 전까지 공개 사이트에 남아 있음. DBP 영분포 시뮬레이션이 두 군 평균차가 아닌 전체 평균을 씀, '귀무가설이 참일 때'라는 신뢰구간 시뮬레이션이 평균 0.75/2.33 으로 생성(실은 검정력), 쌍체 자료 `sleep` 을 독립 이표본으로 분석, `icons` 청크 오류. 감사 A-1~A-4 |
| 현 6장 (구 알고리즘) | **치명 버그 3건 배포 중** | 새 8장으로 대체되기 전까지 공개 사이트에 그대로 남아 있음. `1:5*n` 연산자 우선순위, `rbinary_search` 탈출 조건, `newton_raphson` 미정의 객체. 감사 보고서 A-1~A-3 |
| 나머지 전체 | 감사 전 | `/audit-chapter` 로 장별 감사 보고서 생성 후 갱신 |

(장을 감사·개정할 때마다 이 표를 갱신한다: `감사 전 → 감사 완료 → 개정 중 → 개정 완료 → 검증 완료`)

### Quarto 전환 진행 상황 (2026-09-11)

책 전체 전환은 아직 하지 않았다. **8장을 시범 전환**해 절차를 검증했고, 같은 방식으로 **9장 시뮬레이션**(2026-09-12)과 **11장 데이터 입출력**(2026-09-14), **12장 데이터 핸들링**(2026-09-17)을 단독 렌더했다(`bash upgrade/render-preview.sh <장>.qmd` 와 `<장>-slides.qmd`).

- `08-algorithms.qmd` 가 새 8장의 **원본**이다 (`.Rmd` 초안은 폐기). 현행 `06-algorithms.Rmd` 는 그대로 두었다.
- **발표 슬라이드**: `08-algorithms-slides.qmd` (Quarto revealjs, 1280×720). 테마는 `upgrade/slides-theme.scss`.
  허브 A안의 색·서체를 투영용으로 옮긴 것으로, 디자인 시안은 https://claude.ai/code/artifact/eae110f1-c163-48b5-938a-c5249f81c49e
  - **코드 블록은 흰 바탕에 왼쪽 색 띠**로 둔다. 어두운 바탕은 투영 환경에 따라 코드가 뭉개져 읽기 어렵다(강사 지적).
  - **바탕은 흰색**이다 (강사 결정, 2026-09-11). 허브의 미색 바탕은 쓰지 않고, 색은 강조에만 쓴다.
  - **원안의 틀을 따른다** (작업 파일 `upgrade/slides-design/*.dc.html`): 표지(CHAPTER 표시 · 청록 막대 · 큰 제목),
    절 표지(큰 절 번호 + SECTION, 오른쪽 "이 절에서" 목록), 본문 머리(절 번호 · 제목 · 오른쪽 장 표시),
    슬라이드 안 꼬리말(선 + 과목·장 + 쪽번호).
    - 본문 제목: `## [1.2]{.secno} 제목` — 번호는 **강의노트(`08-algorithms.qmd`)의 절 번호**다. 허브의 노트 절 ↔ 슬라이드 대응과 맞춘다.
    - 절 표지: `# [1]{.secno} 제목 {.section-title}` — 배경색 속성을 붙이지 않는다.
    - 꼬리말·쪽번호는 테마가 그린다. YAML `include-in-header` 의 `--deck-kicker / course / chapter / footer / watermark`
      변수와 `include-after-body: upgrade/slides-number.html` 로 준다. `footer:` 는 쓰지 않고 `slide-number: false`.
  - **예측(PRIMM) 슬라이드는 `## 예측해 보자 {.predict}`** — 배경을 칠하지 않는다. 원안의 청록 전면 반전은 투영 시 너무 튀고
    일부 글자가 배경에 묻혔다(강사 지적, 2026-09-11). 테마가 제목 줄만 청록 띠("PREDICT, 예측해 보자")로 칠하고,
    제목 바로 다음 문단을 큰 질문으로 키운다. 선택지는 `::: {.options}`, 이유 문장은 `::: {.why}`.
  - **글자 크기는 테마가 px 로 고정**한다: 본문 22 · 콜아웃·강조 상자 20 · 코드 17 · 출력 16 · 라벨 15 · 꼬리말 14.
    **`{.smaller}` 를 쓰지 않는다** — Quarto 가 `.smaller` 0.7배와 콜아웃 0.7배를 겹쳐 콜아웃 본문이 15px, 라벨이 11px 까지 줄었다.
    코드가 길어 넘치면 제목에 `{.dense}`(코드 15px). 15px 가 하한이며, 그래도 넘치면 코드를 줄이거나 슬라이드를 나눈다.
  - 콜아웃은 원안의 카드(흰 바탕 + 왼쪽 색 띠)로 그리고 Quarto 기본 머리("ⓘ 노트", "주의")는 숨긴다. 첫 굵은 글씨가 카드 제목 역할을 한다.
  - **표지의 발표자 노트는 `title-slide-attributes: data-notes: |`** 로 단다. 첫 `##` 앞에 `::: {.notes}` 를 두면
    표지가 아니라 **빈 슬라이드**가 하나 생긴다(8장 2번 슬라이드가 그렇게 비어 있었다).
  - 코드와 출력을 나란히 두려면 청크에 `#| output-location: column` (테마가 64 : 36 으로 나눈다).
  - **슬라이드 본문은 개조식**(명사형 종결)으로 쓴다. `~한다 / ~이다` 로 끝내지 않는다 (강사 지시, 2026-09-11).
    본문의 평서체와 다른 규칙이므로 노트 문장을 슬라이드로 그대로 옮기지 않는다.
  - **슬라이드에는 줄표(—)와 가운뎃점(·)을 쓰지 않는다** (강사 지시, 2026-09-12). 설명을 붙일 때는 콜론(`라벨: 설명`),
    나열할 때는 쉼표(`시간 O(n²), 공간 O(1)`)를 쓴다. 쉼표 목록 안에서 두 항목을 한 묶음으로 보여야 하면 '와/과'로 잇는다
    (`버블과 삽입 약 네 배, 병합과 퀵 두 배 남짓`). 제목·라벨·꼬리말·발표자 노트·코드 주석 모두 해당하며, 수 범위의 반각 줄표(–, `S03–S18`)는 그대로 둔다.
    표에서 '값 없음'을 줄표로 표시하던 칸은 뜻을 적는다(`발산`, 실제 크기 `9.9e+301029`).
  - **다른 절을 가리킬 때는 번호만 쓰지 않고 `N.M절 주제` 로 쓴다** (강사 지시, 2026-11-26). `→ 5.7` 처럼 번호만 두면 값으로 읽힌다. 본문은 `기울기만으로는 거리를 못 정함, 5.7절 경사하강법에서 다룸`, 표 칸은 `5.5절 회귀`, 대본은 `5.2절의 newton()` 처럼 쓴다. 8장 본문 20곳과 5.4 대본에 적용했고, 8장의 다른 절 대본에는 아직 `2.2 에서` 같은 번호만 쓴 참조가 남아 있다(`upgrade/plans/08-algorithms-open-items-2026-12-08.md`). **노트에서는 `[-@sec-id]절 주제` 로 쓴다**(2026-12-08, 9장): 번호를 Quarto 가 매겨 소절이 밀려도 어긋나지 않고 링크가 걸린다. 9장 노트 41곳에 적용했다.
  - **강의 대본은 `::: {.notes}` 블록**에 슬라이드마다 넣는다. 발표 화면에서 `S` 키로 열린다.
    대본은 학생에게 말하는 글이므로 `~습니다` 체를 쓴다 (본문의 평서체 규칙은 노트 본문에만 적용).
  - **강의노트의 그림·도식을 슬라이드에도 싣는다.** 8장 기준: `figures/big-o-explain.png`(슬라이드는 곡선 부분만 잘라 낸 `big-o-explain-plot.png`),
    `function-call.png`, `recursive-function-call.png`, `recursive-sum-flows.png`,
    `hanoi-problem.gif`, `hanoi-solution.gif`, `video/newton-raphson-ex.mp4`, 복잡도 증가 그래프(R 청크),
    경사하강법과 뉴턴-랩슨의 갱신량 비교 그림과 등고선 위 경로(R 청크, 2026-09-17).
  - **슬라이드 채움 목표는 720px 대비 70~85%.** 60% 아래면 내용을 더하거나 옆 슬라이드와 합친다.
    측정은 `Rscript upgrade/slides-check.R docs/preview/<덱>.html <출력폴더>` 로 한다. 슬라이드마다 화면 PNG 와
    `metrics.tsv`(내용 하단 · 오른쪽 끝 · 가로 스크롤 · 코드 상자 세로 스크롤 · 최소 글자)를 남긴다. 본문 슬라이드는 **하단 680px 이내**(꼬리말 선이 약 695px).
    절 표지는 제목만 두지 않는다 — 번호·제목·의도·소절 목록·"이 절이 답하는 질문" 띠를 넣는다.
    예측(PRIMM) 슬라이드에는 **묻는 대상 코드나 수식을 함께** 실어 슬라이드 하나로 완결시킨다.
  - **투영 대비**: 본문·꼬리말·쪽번호·코드 주석 모두 배경 대비 4.5 이상을 지킨다. `$faint`(#8C8479)는
    흰 바탕에서도 3.6 이라 부족하므로 글자에는 `$muted`(#6E665C, 5.6) 이상을 쓴다. reveal 기본값이 인용문 글자색을
    테두리색으로 잡아 읽히지 않았던 사례가 있으므로 테마에서 명시적으로 덮는다.
  - 슬라이드에서 걸린 것:
    (1) Quarto revealjs 의 `div.column` 은 `inline-block; width:50%` 이라 칸 사이 공백 때문에 2단이 아래로 흘러내린다. 테마에서 flex 로 덮었다.
    (2) `output-location` 은 **Quarto 셀 옵션**이다. `{r name, output-location: fragment}` 처럼 knitr 헤더에 쓰면 조용히 무시된다. 청크 안에 `#| output-location: fragment` 로 쓴다.
    (3) 출력 블록처럼 테마가 여백·테두리를 주는 요소에 `box-sizing: border-box` 가 없으면 칸 오른쪽으로 넘친다.
    (4) `upgrade/render-preview.sh` 가 `python` 을 부르면 `python3` 만 있는 기기에서 그림·동영상 경로 보정이 빠진 채 끝난다(오류 한 줄만 남음). `${PYTHON:-python3}` 로 고쳤다.
    (5) 디자인 시안(`upgrade/slides-design/*.dc.html`)의 아트보드 루트 `<div>` 에 `box-sizing:border-box` 가 없으면 `width:1280px; height:720px` 에 안쪽 여백이 더해져 1440×812 로 그려지고, 캔버스의 1280×720 틀이 오른쪽 160px 와 아래를 잘라 낸다. 오른쪽 칸 내용이 통째로 안 보였다(강사 지적, 2026-09-11). 새 아트보드도 루트에 이 속성을 넣는다.
    (6) 라벨(`[...]{.label}`) 안에 인라인 코드나 수식을 넣으면 15px 라벨 글자에서 한 번 더 줄어 코드 12.9px, 수식 위첨자 10.5px 까지 작아진다. 라벨은 일반 텍스트로 쓴다(`O(n²)` 처럼 유니코드 위첨자). 로지스틱 모형의 `e^{-(\beta_0+\beta_1 x_i)}` 처럼 위첨자 안에 아래첨자가 겹쳐도 11px 까지 줄어드므로 슬라이드에서는 `\exp\{\cdot\}` 로 쓴다(2026-09-12).
    (7) 칸(`.column`)의 **직계 자식**으로 둔 코드 블록(실행하지 않는 ```` ```text ```` 등)이 오른쪽 칸에서 8px 샜다. Quarto 가 오른쪽 칸 직계 자식에 `margin-left: .5rem` 을 주는데, 테마가 출력 블록에 `width: 100%` 를 줘서 여백만큼 밀려났다. 테마를 `width: auto` 로 고쳤다(2026-09-14). 넘침 원인을 추측으로 고치지 말고 `getBoundingClientRect()` 로 **넘친 요소와 여백을 직접 재어** 찾는다.
    (8) 코드와 출력 상자가 여러 개 쌓여 하단 680px 을 넘으면 청크에 `#| collapse: true` 를 주어 코드와 출력을 한 상자로 합친다. 글자를 줄이는 것보다 먼저 쓴다.
    (9) 청크의 `#| code-overflow: wrap` 이 슬라이드에서 효과가 없었다. reveal 기본값이 `code` 에 `white-space: pre` 를 주기 때문이다. 테마에 `.reveal pre.code-overflow-wrap code { white-space: pre-wrap }` 를 넣어 이 옵션을 준 청크만 접히게 했다(2026-09-17). AI 생성 코드처럼 줄을 바꾸면 안 되는 코드에 쓴다.
    (10) 경고와 메시지 출력은 `linewidth` 로 접히지 않아 한 줄이 길면 가로 스크롤이 생긴다. 슬라이드에서는 `#| warning: false` 로 숨기고 경고의 요지를 본문에 적는다.
    (11) 번호 목록 바로 뒤에 글머리표 목록을 두면 reveal.js 기본값(`ol`, `ul` 이 `inline-block`)이라 항목이 짧을 때 두 목록이 **옆으로 나란히** 붙는다. 각 목록을 `::: {}` 로 감싼다(2026-09-17, 12장 1.2).
    (12) 문단이나 목록 항목이 `(a) 는` 처럼 괄호 친 글자로 시작하면 Pandoc 이 **알파벳 번호 목록**(`<ol type="a">`)으로 바꾼다. 노트와 슬라이드 모두 해당한다. 앞에 낱말을 두어 문장을 시작한다(`나라별 평균 (a) 는`).
    (13) 코드 상자는 테마가 `max-height: 520px` 를 주어 출력이 길면 상자 **안에서 세로로 스크롤**되고 뒷부분이 잘린다. 하단 680px 검사에는 걸리지 않으므로 `slides-check.R` 이 `vscroll`(세로 스크롤이 생긴 코드 상자 수)도 센다(2026-09-17). 출력은 `pull()`, `table()`, `nrow()` 처럼 짧은 형태로 줄인다.
    (14) R 청크 그림이 슬라이드의 **직계 자식**이면 Quarto 가 `class="r-stretch"` 를 붙인다. reveal 은 그림을 슬라이드에 들어올 때 불러오는데(`data-src`), 먼 슬라이드로 **바로 이동하면**(허브의 슬라이드 카드, 개요 화면) 그림을 불러오기 전에 높이를 계산해 **높이 0 으로 사라진다**. 헤드리스 크롬에서 1번에서 51번으로 이동해 확인했다(2026-09-17). 청크를 `::: {}` 로 감싸 자동 늘이기를 끈다. 9장 덱의 그림 5개(`running-plot`, `clt-plot`, `clt-skew-plot`, `ci-plot`, `skew-ci-plot`)가 이 상태이며, `clt-plot` 과 `ci-plot` 은 바로 이동했을 때 높이 0 을 재현했다. **2026-12-08 에 다섯 청크를 모두 `::: {}` 로 감싸 고쳤다.** `slides-check.R` 은 그림을 다 불러올 때까지 기다린 뒤 잰다.
    (15) **움직이는 그림**: `video/` 에 mp4 를 새로 넣지 않는다(작업 규칙 9). 노트는 청크에 `#| fig-show: animate`, `#| animation-hook: gifski` 를 주어 렌더할 때 GIF 를 만든다(8장 경로 그림 267 KB). 슬라이드는 발표자가 속도를 조절하도록 장면마다 PNG 를 `knitr::fig_path()` 에 저장하고 `results: asis` 로 `::: {.r-stack}` 안에 `{.fragment fragment-index="k"}` 그림을 내보낸다. 오른쪽 칸의 설명 문단에 같은 `fragment-index` 를 주면 장면과 함께 나타난다(8장 5.7).
    (16) 교재나 웹에서 가져온 그림은 영어 설명과 "FIGURE 2" 같은 캡션까지 한 파일에 들어 있어, 칸 폭에 맞추면 **정작 곡선이 작아진다**. 8장 빅오 그림(842×536)은 절반이 설명 글이라 46% 칸에서 곡선이 250px 남짓으로 보였다(강사 지적, 2026-09-17). 슬라이드에는 내용 부분만 잘라 낸 사본(`figures/<이름>-plot.png`)을 높이 기준(`{height="510px"}`)으로 싣고, 잘라 낸 설명은 한국어 목록으로 옮긴다. `slides-check.R` 화면 PNG 는 reveal 축소 비율(약 0.9배)이 적용된 크기라 `metrics.tsv` 의 슬라이드 좌표보다 작게 보인다.
    (17) `slides-check.R` 의 글자 발췌에 코드 줄바꿈이 그대로 들어가 `metrics.tsv` 한 행이 두 줄로 갈라지고, awk 검사에 `"` 한 줄이 남았다(14장 63번, 2026-10-17). 발췌의 공백을 하나로 바꾸도록 고쳤다. 측정값은 바뀌지 않는다.
- 단일 장 렌더·배치: `bash upgrade/render-preview.sh 08-algorithms.qmd` → `docs/preview/`. 살아 있는 bookdown 사이트(`docs/` 루트)는 건드리지 않는다.
- `_quarto.yml` 은 아직 만들지 않았다. 만드는 순간 `output-dir: docs` 가 현행 사이트를 덮으므로, **`migrate-to-quarto` 스킬 0단계(legacy 보존)를 먼저** 해야 한다.
- **`bookdown-archive-2026-09-10` 태그는 처음 만든 기기에만 있다** (커밋 `a27a058`, 원격에 푸시하지 않음). 다른 기기의 `git tag -l` 에는 보이지 않는다.
  전환 착수 전에 `git push origin bookdown-archive-2026-09-10` 로 올리거나 전환 직전 커밋에 다시 건다.

**시범 전환에서 걸린 것 (다른 장 전환 시 반복될 항목)**

1. `comment: NA` 를 YAML 에 그대로 옮기면 R 의 `NA` 가 아니라 **문자열 "NA"** 가 되어 모든 출력에 `NA` 접두어가 붙는다. `comment: ""` 로 쓴다.
2. Quarto 는 `execute: error` 기본값이 `false` 라 청크의 `error=TRUE` 보다 우선해 **첫 오류에서 렌더가 멈춘다.** 문서 YAML 에 `error: true` 를 준다.
3. 재귀 한계 오류(`evaluation nested too deeply`)는 표현식 스택이 고갈된 상태라 `error=TRUE` 로도 잡히지 않는다. `tryCatch()` 로 감싸 메시지를 출력한다.
4. 목록 항목 안에 **들여쓴 실행 청크**를 두면 `::: {.cell}` 래퍼가 본문에 그대로 새어 나온다. 실행이 필요 없으면 일반 ```` ```r ```` 블록으로 쓴다.
5. `.mp4` 는 `knitr::include_graphics()` 로 넣을 수 없다. `<video>` 태그를 쓴 `::: {#fig-...}` 블록으로 바꾼다.
6. PDF 전용 `size` 청크 훅은 HTML 전환 시 뺀다. 출력을 LaTeX 글꼴 크기 명령으로 감싸던 훅이라 HTML 에서는 의미가 없다. `linewidth` 훅은 그대로 쓴다.
7. **`linewidth` 훅은 지금 아무 일도 하지 않는다** (감사 `upgrade/audit/09-file-import-export.md`, 2026-09-14 재현). 훅은 **청크 옵션** `options$linewidth` 를 읽는데, 8·9·11장과 bookdown 판 모두 `options(linewidth = 60)` 으로 **R 전역 옵션**을 주었다. 124자 출력이 접히지 않고 그대로 나온다. 실제로 접으려면 `opts_chunk$set(linewidth = 60)` 이지만, 그러면 `strwrap()` 이 표 출력의 공백을 뭉개므로 켜기 전에 렌더 결과를 확인한다. 한꺼번에 정할 문제라 장마다 따로 고치지 않았다(강사 확인 필요).
8. **readr 2.2.0(vroom 1.7.1)의 정수 해석기는 `-` 한 글자를 경고도 문제 기록도 없이 `0` 으로 읽는다.** `col_integer()` 에서만 그렇고 `col_double()`, `col_number()` 는 `NA` 와 문제 기록으로 처리한다(11장 @sec-total-row 에 교재로 씀). 결측 표기는 `na =` 로 먼저 알려 주고, 결측 수를 원문과 대조한다. readr 을 올리면 11장을 다시 렌더해 이 동작이 바뀌었는지 확인한다.
9. `read_csv(...) |> mutate(...)` 처럼 읽자마자 가공하면 `problems()` 기록이 사라진다. 문제 기록은 가공 전 결과에서 본다.

### 결정된 사항 (2026-09-10, 강사)

- **Quarto book 으로 전환한다.** `migrate-to-quarto` 스킬 절차를 따른다. 전환이 실행되기 전까지는 bookdown 기준으로 작업한다.
- **Part 1 과 Part 2 는 한 책으로 유지한다.** 별도 분리하지 않는다.
- **`%>%` 는 구식이 아니다.** 일괄 치환 대상에서 제외.
- **Quarto·git·renv 워크플로 장은 만들지 않는다.** 강의 범위 밖. 단 Quarto 문서 작성 자체(현 13장)는 유지·전환한다.
- **신규 장**: 프로그래밍과 계산, 정확성·디버깅·검증, AI와 함께 프로그래밍하기. 세부는 `upgrade/curriculum-plan.md`.
- 발표 슬라이드 허브 페이지는 **A안(주제 목록형)** 으로 확정. 시안 https://claude.ai/code/artifact/3fadbdb9-8241-473c-8cad-13ca6285e9d8
  - **구현 완료 (2026-09-10)**: `hub/index.html` → `docs/hub/` 배포 → https://zorba78.github.io/cnu-r-programming-lecture-note/hub/
  - 허브 시안의 작업 파일은 `upgrade/hub-design/` (`*.dc.html` + `canvas.json`, 2026-09-11 게시본에서 추출). 고친 뒤 캔버스에 다시 게시한다. 슬라이드 시안의 `upgrade/slides-design/` 와 같은 역할.
  - **주제 상세 화면** (시안 `Topic.dc.html`, 2026-09-11 구현, 강사 요청): 슬라이드와 새 노트가 모두 있는 장만 둔다. 지금은 8장 `hub/08-algorithms.html`, 9장 `hub/09-simulation.html`, 11장 `hub/11-data-import-export.html`, 12장 `hub/12-data-handling.html`, 13장 `hub/13-data-visualization.html`, 14장 `hub/14-basic-stat-analysis.html` 이고,
    허브 8장 행을 펼치면 들어가는 링크가 있다. 제목 줄(슬라이드 열기 · PDF로 저장 · 강의노트에서 보기), 왼쪽 슬라이드 미리보기와 절별 슬라이드 카드,
    오른쪽 대응하는 강의노트 발췌 · 소절 목록 · 이 절의 슬라이드(절 표지의 의도와 질문) · 이 덱의 절 목록.
    - `Rscript hub/topic-page.R 08-algorithms` 가 `docs/preview/` 의 덱·노트 **렌더본**에서 절별 슬라이드 번호 구간과 발췌를 뽑아 만든다.
      슬라이드를 넣고 빼면 번호 구간이 밀리므로 **결과 HTML 을 손으로 고치지 않는다.** `upgrade/render-preview.sh` 가 렌더 뒤 자동으로 다시 만들고
      `hub/sync.sh` 까지 돌린다. 새 장을 추가할 때는 스크립트의 `chapters` 목록에 한 줄 넣는다.
    - PDF 는 파일을 올리지 않고 덱의 `?print-pdf` 인쇄 화면으로 연결한다 (8장 기준 47쪽 · 16:9 확인).
    - 미리보기 iframe 은 1280×720 으로 그려 칸 폭에 맞춰 축소한다. 좁은 iframe 에 그대로 넣으면 reveal.js 가 폭 435px 아래에서
      스크롤 보기로 바뀌어 카드를 눌러도 슬라이드가 넘어가지 않았다(모바일에서 확인).
    - 미리보기 안에서 넘긴 슬라이드를 카드·절 목록이 따라가는 기능은 같은 출처(GitHub Pages, 로컬 http 서버)에서만 동작한다. `file://` 로 열면 빠진다.
  - **장 구성은 `upgrade/curriculum-plan.md` 5절 대응표를 따른다** — Part 1 9장 / Part 2 7장 + 부록 A~D. 현행 bookdown 12장 구성이 아니다. 알고리즘은 **새 8장**(현행 6장).
  - 새 원고가 아직 없으므로 `강의노트` 열은 그 장의 **출처가 되는 현행 bookdown 노트**로 연결된다. 행을 펼치면 장 요약과 출처 절 목록이 나온다. 확장은 `<details>` 라 JS 가 없다.
  - **펼친 칸의 요약(`panel-plan`)은 학생이 읽는 장 소개**다. "현행 N장을 재구성한다" 같은 개편 기록을 쓰지 않고, 그 장에서 무엇을 배우는지 두세 문장으로 쓴다 (강사, 2026-09-17). 행 부제(`row-sub`)도 주제 목록으로만 쓴다.
  - 제목 옆 태그는 재구성안의 `처리` 열(신설 / 재작성 / 재구성 / 강화 / 유지 / 슬림화 / 이동·압축 / 현행화 / 전환).
  - `02 전반`(새 2장) / `02 후반`(새 3장) 의 절 분배는 재구성안의 처리 설명을 근거로 **2.2·2.9 → 2장, 2.3~2.8 → 3장** 으로 읽었다. 강사 확인이 필요하다.
  - 슬라이드 상태는 `예정`(기본) / `준비 중` / `초안 · N장` / `공개` 네 가지. 지금은 새 8장 알고리즘, 새 9장 시뮬레이션, 새 11장 데이터 입출력, 새 12장 데이터 핸들링, 새 13장 데이터 시각화, 새 14장 기초통계 분석이 `공개`.
  - 허브 문구에서 **'발표 슬라이드'가 아니라 '슬라이드'** 로 적는다 (강사 지시, 2026-09-11).
  - **'비용'은 수행 시간과 메모리를 합쳐 부르는 말**로 8장 첫 절에서 정의하고 쓴다. 정의 없이
  "얼마나 비싼지" 같은 표현을 쓰면 시간인지 메모리인지 모호하다 (강사 지적, 2026-09-11).
  - 재구성안이 바뀌면 허브도 함께 고친다. 링크 검증은 `docs/hub/index.html` 의 상대 경로가 `docs/` 안 파일로 해석되는지 확인하면 된다.
- **페이지 분할은 장 단위로 한다 (2026-09-11, 강사).** Quarto book 의 기본 동작이며,
현행 bookdown 의 `split_by: section`(절마다 별도 페이지, 85개)을 재현하지 않는다.
  - 근거: 왼쪽 사이드바(장 목록)와 오른쪽 목차(절·소절)로 이동이 충분하고, 장 단위라
  Ctrl+F 검색과 인쇄가 편하다. 절 단위로 파일을 쪼개면 16장 기준 60~80개 파일이 되어
  관리가 어렵고 장 안의 서술 흐름이 파일 경계로 끊긴다.
  - 결과: 공개 URL 이 `vector.html` 같은 절 단위에서 `08-algorithms.html` 같은 장 단위로
  바뀐다. 기존 링크는 `docs/legacy/` 가 받는다.
  - **목차는 절(`##`)까지만 넣는다** (`toc-depth: 2`). 소절까지 넣으면 8장 기준 29줄이 되어
  오히려 찾기 어렵다. 소절은 본문 헤딩과 앵커로 남는다. `toc-expand` 로 "읽는 절만 펼치기"는
  스크롤을 내려도 2번 이후 절이 펼쳐지지 않아 쓰지 않는다.
  - **모든 절은 소절로 나눈다** — 소절 없이 100줄 넘게 흐르는 절을 만들지 않는다.
  - **장 제목은 YAML `title:` 이 맡고 본문은 `##` 부터 시작한다.** `title:` 과 본문 `#` H1 을
  둘 다 두면 제목이 두 번 나오고, 목차 최상위가 그 H1 하나로 묶여 절이 접혀 들어간다.
- **구 강의노트(bookdown) 는 삭제하지 않고 `docs/legacy/` 에서 계속 서빙한다.** Quarto 전환 직전에 `bookdown-archive-2026-09-10` 태그에서 렌더된 `docs/`를 꺼내 보존하고, Quarto 렌더 후 `docs/legacy/`로 합쳐 넣는다. 절차는 `migrate-to-quarto` 스킬 0·4단계. 허브 페이지와 새 책 서문 모두에 "이전 버전 강의노트" 링크를 건다.
- **정확성·디버깅·검증을 독립 장(6장)으로 둔다.** 근거(강사, 2026-09-10): "LLM을 통해 디버깅 작업을 예전에 비해 매우 효율적으로 수행할 수 있으나 결국 중요한 부분은 인간이 다시 한 번 확인하는 절차가 중요해짐." 즉 이 장의 핵심은 디버깅 기법 자체가 아니라 **AI가 내놓은 결과를 사람이 재확인하는 절차**다. 함수 장(5장)에 부속시키면 이 비중이 죽는다. 장 설계는 `ai-curriculum` 스킬 4b, 대응표는 `upgrade/curriculum-plan.md` 5절.

- **알고리즘 구현은 자연어 → 의사코드 → R 코드 순서로 가르친다** (강사, 2026-10-22). 알고리즘을 처음 접하는 학생에게 맞는 순서다. 8장 슬라이드 2~5절이 이 틀이다: 알고리즘마다 (1) 자연어 절차 목록과 길이 5~8 예를 손으로 풀어 보기, (2) 의사코드, (3) 뼈대부터 쌓는 R 코드(주석 번호 = 의사코드 번호), (4) 실행해 손으로 푼 결과·기준 함수와 대조. 비용(비교 횟수, 빅오)은 절 끝 한두 장으로 둔다. 2절 표지 뒤 틀 소개 슬라이드가 규약을 설명한다. 의사코드 규약: 구조어는 R 과 같은 영문 `function if else for while return`, 나머지는 한국어, 대입 `←`, 비교 `=`, 들여쓰기 4칸으로 블록(중괄호 없음), 첫 줄 `function 이름(입력)` 다음 `입력:`·`출력:`, 줄 앞 번호는 자연어 절차 번호. 발표자 대본은 학생이 의사코드를 먼저 종이에 쓰게 하는 진행(1~2분)을 넣는다. 다른 장(5장 함수, 6장 검증 등)의 구현 절도 같은 순서를 따른다. 노트 `08-algorithms.qmd` 는 아직 이 순서가 아니다(강사 확인 필요). 대응표는 `upgrade/plans/08-algorithms-slides-rework-2026-10-22.md`.

- **어려운 핵심 용어는 일상의 예로 먼저 들이고, 정의는 그 뒤에 둔다** (강사, 2026-09-11). 학생 대부분이 프로그래밍 입문자라
  "알고리즘" 같은 용어 자체를 어렵게 받아들인다. 8장은 전화번호부에서 이름 찾기(선형·이진 탐색의 예고)와 청소 로봇의 절차
  (다섯 조건의 대응 표)로 시작한다(노트 1.1 `#sec-everyday-algorithm`, 슬라이드 4~9번). 다른 장을 개편할 때도 같은 순서를 따른다.

- **8장 정렬은 버블·삽입·병합·퀵 네 가지를 모두 다룬다** (강사, 2026-09-12). 2026-09-10 의 "2종(삽입 + 병합)" 결정을 대체한다.
  두 쌍($O(n^2)$ / $O(n \log n)$)으로 묶어 차수의 차이와, 입력 상태(무작위·정렬됨·역순)에 따른 비교 횟수의 차이를 대조한다(노트 `#sec-sorting-cost`).
  네 알고리즘마다 일상의 비유(옆 사람과 자리 바꾸기, 카드 끼워 넣기, 답안지 두 묶음 합치기, 기준 학생 세우기)를 먼저 둔다.
  - 퀵 정렬은 **첫 원소를 기준값**으로 삼는 논리값 색인 구현이다. 정렬된 입력이 최악($n(n-1)/2$ 회 비교, 재귀 깊이 $n$ — 5,000개에서 R 중첩 한계)이고,
    추가 메모리는 평균 $O(n)$, 최악 $O(n^2)$ 로 서술한다. 옛 6장의 퀵 정렬이 감사에서 걸린 모순(B-2 메모리, B-3 최악 입력, B-4 의사코드, B-9 NA·시드)을
    되풀이하지 않도록 서술을 이 구현에 맞췄다. 네 정렬 모두 `NA` 없는 수치형 벡터를 전제로 명시한다.
- **8장 뉴턴-랩슨 절을 통계의 최적화로 확장한다** (강사, 2026-09-12). 극값은 도함수의 근(`D()`·`optimize()` 대조) →
  정규방정식은 뉴턴-랩슨의 한 번의 반복(`lm()` 대조) → 로지스틱 회귀 계수 추정(`glm()` 대조, IRLS) 순서다. 예제는 `mtcars` 의 `mpg ~ wt`, `am ~ wt`.
  **경사하강법은 소개 수준으로만** 둔다 — "너무 깊게 들어가지 말고 최적화 문제 해결에 이러한 방법이 있다 정도로"(강사).
  학습률과 "반복 횟수 대 반복 한 번의 비용"(1절의 비용 정의와 연결)만 다룬다.
  - **8장 용어 (강사, 2026-11-19)**: "손 추적"은 쓰지 않고 **손으로 풀어 보기**. 병합 정렬의 "바닥났다"는 **남은 값이 없다**. `wt` 는 "무게"가 아니라 **차량 중량**(단위 1,000 파운드). 5절에서 "걸음"과 "보폭"은 쓰지 않고 **반복**(횟수), **갱신량**(한 번의 반복에서 이동한 양, `step`), **학습률**(η) 로 나눠 쓴다. 사람이 정하는 것은 η 뿐이다. 예외는 안개 낀 산 비유 안의 "걸음"이며 바로 뒤에 대응을 적는다. Hessian matrix 는 "헤세 행렬"이 아니라 **헤시안 행렬**(좁은 칸은 "헤시안")로 쓴다.
  - **방법마다 동기를 먼저 둔다 (강사, 2026-11-19)**: 알고리즘의 절차보다 "왜 이 방법인가"(앞 방법의 한계, 풀려는 문제)를 먼저 쓴다. 학생이 배우지 않은 개념(편미분, 기울기 벡터, 헤시안 행렬, 대각행렬)은 정의와 작은 예를 든 뒤에 쓴다. 대본은 코드를 줄 단위로 읽지 않고 핵심 생각과 틀리기 쉬운 줄만 짚는다. 정의만 쓰지 않고 **왜 필요한지**를 함께 쓴다(헤시안 행렬: 정의 앞에 "수 두 개가 아니라 행렬이어야 하는 이유"를 숫자 예로).

### 백업

- **`bookdown-archive-2026-09-10`** 태그: 이번 업그레이드(오류 수정 4건 + CLAUDE.md·스킬 + 재구성안 커밋 직후, Quarto 전환·장 구성 변경 착수 직전)의 스냅샷. 로컬 전용, `origin` 에는 푸시하지 않음.
  - 파일 하나 복원: `git show bookdown-archive-2026-09-10:02-data-type.Rmd`
  - `docs/` 전체 복원(렌더된 옛 사이트): `git checkout bookdown-archive-2026-09-10 -- docs`
  - 저장소 전체를 그 시점으로 되돌리려면: `git checkout bookdown-archive-2026-09-10`

### 열린 결정 (아직 미정)

- 학기별 주차 배정과 장 개수 (제안: 1학기 9장 / 2학기 7장).
- 장 번호 변경에 따른 파일명 변경 여부. 공개 URL 이 바뀌므로 Quarto 전환과 함께 처리하는 편이 낫다.
- 강의 연도·학기 표기 갱신 (index.Rmd 의 subtitle/description 이 2022/2023 혼재).
- **Quarto 전환 착수 시점.** 절차·보존 방법은 확정됐으나 실행 여부는 아직 지시받지 않음.

## 알려진 문제 (감사 시 우선 확인)

- **개인정보로 보이는 명단 파일이 공개 저장소에 있다** (2026-09-14 발견, 강사 확인 필요). `dataset/students.txt`(이름·학번·이메일 39명), `dataset/room-allocation.txt`(이름·학번·학과 35명), `dataset/StudentList.xls`(이름·학번 35명), `data/stat-students.xlsx`(이름·학번·이메일 25명). 실제 학생 자료인지 확인해 가상 자료로 바꾸거나 지우고, 필요하면 git 이력에서도 제거한다. **새 원고와 AI 프롬프트에는 이 파일들을 쓰지 않는다.**
- `output/` 폴더의 `all_obj.Rdata`, `pulse.rds`, `sub_obj.Rdata` 가 git 으로 추적되고 있어, 현행 9장을 렌더할 때마다 바뀐 이진 파일이 커밋에 섞인다. 현행 10장이 `output/pulse.rds` 에 기대고 있다(감사 B-9).
- 현행 10장을 렌더하면 180줄이 git 추적 파일 `dataset/pulse.feather`(12.5 MB)를 다시 쓴다(감사 `upgrade/audit/10-data-manupulation.md`). 같은 장이 `output/pulse.rds`(9장 산출물)와 `dataset.zip` 에 없는 파일(gapminder xlsx, `tidyr-wide-ex01.csv`)에 기대고 있어 학생 환경에서 일부 줄이 실패한다.
- 현행 10장의 그림 두 장에 표기 오류가 있었다(2026-09-17 확인). `figures/tidyr-pivot_longer.png` 의 셋째 조각 머리글이 V3 이 아니라 V2 였다: 같은 그림의 V3 글자를 옮겨 붙여 고쳤다(bookdown 판도 다시 렌더하면 반영). `figures/tidyr-gap-ex-01.png` 은 한국 2002년 1인당 GDP 를 22887.09 로 적었으나 자료는 22997.09 다: 새 12장은 이 그림 대신 실제 출력을 싣는다.

- 모든 장에 동일한 knitr hook 보일러플레이트 약 30줄이 반복됨. 공통 파일(`_common.R`)로 추출 후보.
- `gather/spread` 15회, `mutate_at/_if/_all` 계열 29회, `qplot` 5회, `feather` 5회, `..density..` 3회 등 실제로 superseded 된 관용구. (`%>%` 는 여기 해당하지 않음)
- `stringsAsFactors` 34회. R 4.0.0 이후 기본값이 바뀌었으므로 설명이 뒤집혀 있는 곳이 있는지 확인.
- `01-introduction.Rmd` 의 설치·IDE 안내가 구 버전 RStudio/R 기준. Positron 언급 없음.
- 외부 링크 다수 (statkclee, blog.penjee, 10bun.tv, lib.stat.cmu.edu 등) 소실 가능성.
- `README.md` 가 2020년 1학기 기준으로 오래됨.
- 디버깅·검증 내용이 사실상 없음. 노트 전체에서 디버깅 2회, `traceback`/`tryCatch`/`testthat` 0회.

### 수정 완료 (2026-09-10)

- `index.Rmd` 의 `citr` 설치 시도 제거 (CRAN 에서 삭제된 패키지).
- `06-algorithms.Rmd` 뉴튼-랩슨 → 뉴턴-랩슨, Newton-Rhapson → Newton-Raphson.
- `03-string-regexp.Rmd` 정규 표현식/정규표현식 혼용을 붙여쓰기로 통일, `regular rexpression` 오타 수정.
- `09-file-import-export.Rmd` R 4.0.0 이후 `stringsAsFactors` 기본값 변경을 반영하고 무의미해진 `error=TRUE` 제거.

## 스킬 목록 (`.claude/skills/`)

| 스킬 | 용도 |
|---|---|
| `lecture-style` | 장 작성·수정 시 문체, 구조, 청크 옵션, 콜아웃 규칙 (Rmd 편집 전 로드) |
| `audit-chapter` | 한 장을 감사해 구식 코드·죽은 링크·교수법 개선점을 보고서로 작성 |
| `check-chapter` | 장의 코드 청크를 실행해 오류·deprecation 경고 확인 |
| `build-book` | 단일 장 또는 전체 책 렌더 및 로그 확인 |
| `ai-curriculum` | AI 시대 교과 설계: "AI와 함께" 절 템플릿, 신규 장 설계, LLM 예시 기록 규칙 |
| `assignment` | 과제·퀴즈·시험 문항과 정답 파일 작성 (AI 허용 전제 평가 유형 포함) |
| `migrate-to-quarto` | bookdown → Quarto book 전환 절차. **전환 결정됨 (2026-09-10)** |
| `chapter-orchestrator` | 개편 장 하나(노트 `.qmd` + 슬라이드 + 허브 등록)를 워커 에이전트에 나눠 맡기고 관문마다 검증하는 절차 (2026-10-01). `/chapter-orchestrator 13 data-visualization` 처럼 부른다 |

### 워커 에이전트 (`.claude/agents/`, 2026-10-01)

`chapter-orchestrator` 스킬이 부르는 하위 에이전트다. **오케스트레이터(메인 세션)는 Claude Fable 5.2 medium(2026-12-08 강사 지시로 5.1 에서 변경), 워커는 Claude Opus 5.5 xhigh 가 기본**이다(강사 지정). 메인 세션 기본값은 `.claude/settings.json` 의 `model`·`effortLevel` 이, 워커의 모델과 effort 는 각 정의 파일의 프런트매터가 고정한다. 에이전트 파일을 새로 넣거나 고치면 세션을 다시 시작해야 목록에 반영된다.

| 에이전트 | 모델 | 역할 |
|---|---|---|
| `lecture-auditor` | Opus 5.5 xhigh | 출처 현행 장 감사 보고서 (`audit-chapter`·`check-chapter` 스킬 선로드) |
| `lecture-planner` | Opus 5.5 xhigh | 설계서 `upgrade/plans/<장 키>.md`: 절 구조, 이전 판 예제·그림 재사용 대응표, 자료 명세, AI 절 과제, 슬라이드 계획 |
| `lecture-note-writer` | Opus 5.5 xhigh | 연습 자료 생성, 노트 집필(절 2~3개씩), AI 절 기록, `render-preview.sh` 자체 검증 |
| `lecture-slides-writer` | Opus 5.5 xhigh | 슬라이드 집필, `slides-check.R` 측정과 수정 루프 |
| `lecture-reviewer` | Opus 5.5 xhigh | 독립 검수. `Edit` 금지, 발견 목록 `upgrade/plans/<장 키>-review-*.md` 만 쓴다 |
| `student-ai` | Sonnet 5.5 (도구 없음, CLAUDE.md 미주입) | "AI와 함께" 절의 응답을 실제로 생성. 9·11·12장에서 쓴 지시문과 같다 |

파이프라인 산출물은 `upgrade/plans/` (설계서, 결정 사항 `-decisions.md`, 진행 상태 `-status.md`, 검수 보고서)에 둔다.

**수정 작업도 세 층으로 한다(강사 지시 2026-12-08)**: 작성 워커(노트·슬라이드) → 검증 워커(`lecture-reviewer`, 고치지 않고 발견만) → 오케스트레이터 최종 검정(렌더·측정·grep·수치 대조를 직접 실행). 절차는 `chapter-orchestrator` 스킬 7절.
