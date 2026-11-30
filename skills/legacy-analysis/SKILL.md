---
name: legacy-analysis
description: "레거시 프로젝트(지정 경로, 없으면 현재 폴더)를 legacy-analyzer 로 분석하고 legacy-analysis-reviewer 로 검증한다. '레거시 분석', '프로젝트 파악', '계약 추출', '분석 검증까지' 요청 시 사용한다."
---

# Legacy Analysis

메인 세션이 두 에이전트를 순차로 호출해 레거시 프로젝트 하나를 분석한다. `/legacy-analysis [경로]` 병렬로 호출하지 않는다.

## Workflow
이 스킬의 base directory 를 `<SKILL_DIR>` 라 한다. 서브에이전트는 이 경로를 모른다.
`<대상경로>` 는 사용자가 지정한 경로이고, 없으면 현재 폴더다. 절대경로로 바꾼다. 경로가 없으면 알리고 종료한다.
`<저장소명>` 은 `<대상경로>` 의 폴더 이름이다.
출력은 항상 현재 폴더의 `docs/` 와 `_workspace/` 에 쓴다. `<대상경로>` 의 코드는 읽기만 한다.
두 에이전트를 호출할 때마다 프롬프트에 `<대상경로>`, `<저장소명>`, `<SKILL_DIR>/references/exclusions.md` 절대경로를 넣는다.

1. 기존 결과 확인.
   `docs/analysis/<저장소명>.md` 나 `docs/contracts/<저장소명>.md` 가 있으면 덮어쓸지 사용자에게 묻는다. 거절하면 종료한다.
2. 분석.
   `legacy-analysis:legacy-analyzer` 를 Agent 도구로 호출한다. 프롬프트에
   "첫 분석이다. `_workspace/` 의 이전 검증 리포트는 읽지 않는다" 를 적는다.
   1단계에서 허락받았으면 덮어쓰기 지시도 적는다.
   사용자가 중점 사항을 말했으면 함께 넘긴다.
   출력 문서 2개가 생기지 않으면 에이전트의 보고를 전하고 종료한다.
3. 검증.
   `legacy-analysis:legacy-analysis-reviewer` 를 Agent 도구로 호출한다. 첫 호출에는 "전체 검증" 을 적는다.
   출력은 `_workspace/review-analysis-<저장소명>.md`.
   이번 호출에서 리포트를 쓰지 않았으면 PASS 로 보지 않고 종료한다. 이전 실행의 리포트가 남아 있을 수 있다.
   - PASS. 4단계로.
   - REDO. 아래 "수정과 재검증"을 하고 판정에 따라 다시 나눈다.
     **재분석은 최대 3회.** 3회 뒤에도 REDO 면 "자동 승인 한계 도달 – 수동 검토 권장" 경고와 남은 REDO 사유를 알리고 5단계로.
4. 보완 반영(한 번만).
   PASS 리포트의 "참고 사항"에 `[보완]` 항목이 있으면 "수정과 재검증"을 한 번 한다. analyzer 에게는 `[보완]` 항목을 반영하라고 적는다. 재분석 횟수에 넣지 않는다.
   결과가 REDO 면 `_workspace/prev/<저장소명>/` 의 문서 2개와 리포트를 되돌려 놓고, 보완을 반영하지 못했다고 알린다.
5. 보고.
   문서 2개와 검증 리포트의 경로, 판정, 재분석 횟수, 회차별 표 행 수, 보완 반영 여부, "참고 사항", "확인하지 못한 것", 분석 보고서의 "미확인 사항" 을 알린다.

## 수정과 재검증
1. 문서 2개와 검증 리포트를 `_workspace/prev/<저장소명>/` 에 복사한다. 파일 이름은 `analysis.md`, `contracts.md`, `review.md` 다. 이전 회차 사본은 덮어쓴다.
2. `legacy-analysis:legacy-analyzer` 를 호출해 "검증 리포트의 지적을 해당 위치만 Edit 로 고친다. 문서를 다시 쓰지 않는다" 를 적는다.
3. 이전 사본과 새 문서를 `diff -u` 로 비교해 `_workspace/prev/<저장소명>/changes.diff` 에 쓴다. 문서별 표 행 수(`grep -c '^|'`)를 적어 둔다.
4. reviewer 를 호출해 "재검증" 과 `_workspace/prev/<저장소명>/` 의 절대경로를 적는다.
