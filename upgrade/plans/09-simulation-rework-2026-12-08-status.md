# 9장 시뮬레이션 수정 (강사 지시 2026-12-08) 진행 상태

명세: `upgrade/plans/09-simulation-rework-2026-12-08.md`. 워커는 동시에 2개까지.

재개할 때: `git status` 와 `git diff --stat` 으로 두 원고가 어디까지 고쳐졌는지 보고, 아래에서 체크되지 않은 첫 단계부터 이어간다.

- [x] 1. 노트 `09-simulation.qmd` 수정 (워커 `lecture-note-writer`, 명세 A~G, I). 완료 표시: 기록 `09-simulation-note-rework-2026-12-08.md` 가 있고 렌더 오류 0.
- [x] 2. 슬라이드 1차 (워커 `lecture-slides-writer`, 3·4·6·7절과 정리, 대본 틀, 절 참조, r-stretch). 1 과 동시 진행.
- [x] 3. 슬라이드 2차 (1·2·5절 새 슬라이드와 번호 변경, 노트 렌더본의 수치로). 완료 표시: 기록 `09-simulation-slides-rework-2026-12-08.md`, slides-check 문제 0.
- [x] 3b. 검증 워커 `lecture-reviewer`: 노트와 슬라이드를 명세와 대조해 `09-simulation-rework-2026-12-08-review-note.md`, `-review-slides.md` 작성(고치지 않음). 치명·중요 발견은 작성 워커에 돌려 고치게 한다(최대 2회). 강사 지시(2026-12-08): 작성 워커 → 검증 워커 → 오케스트레이터 최종 검정의 세 층.
- [x] 4. 오케스트레이터 최종 검정: 소절 번호·ID, 공통 수치(동전 게임 250원, DBP −10.4, 0.851, t −12.15), 낱말(평행우주 뜻, 절 참조 형식), 금지어 grep.
- [x] 5. humanize-kr(노트 산문 191문단 heavy 경로, 45문단 변경, 터치율 4.9%; 대본은 작성 워커가 전부 다시 썼으므로 생략): 노트 본문(절별)과 슬라이드 대본에 light/standard 경로. 코드·수식·수치·헤딩 ID 보존 확인(`git diff` 로 청크 변경 0).
- [x] 6. 두 원고 다시 렌더, slides-check 재측정, 허브 주제 상세 재생성 확인, 루트의 렌더 부산물 삭제.
- [x] 7. CLAUDE.md 정정: 저장소 구조 표의 9장 줄 수와 설명, 진행 상태 표 9장 행, 슬라이드 항목 (14) 의 "아직 고치지 않음" 문구.
- [ ] 8. 커밋 두 개(본문·기록·CLAUDE.md / `docs/` 와 `hub/` 렌더본)와 `git push origin master`. 커밋 메시지는 한국어.
