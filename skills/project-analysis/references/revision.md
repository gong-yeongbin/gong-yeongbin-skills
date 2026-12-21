# 수정과 재검증 절차

project-analysis 의 메인 세션이 검증 결과가 REDO 이거나 `[보완]` 을 반영할 때 따르는 절차다. `<X>`, 상세 문서, 문서 6개 같은 이름은 SKILL.md "준비" 의 정의를 따른다.

## 상세 문서 수정과 재검증
쌍 `<X>` 하나에 대한 절차다.
1. `docs/<X>/<저장소명>.md` 와 그 쌍의 전용 리포트를 `_workspace/prev/<저장소명>/` 에 `<X>.md`, `review-<X>.md` 로 복사한다. 이전 회차 사본은 덮어쓴다.
2. 그 쌍의 writer 를 호출해 "검증 리포트의 지적을 해당 위치만 Edit 로 고친다. 문서를 다시 쓰지 않는다" 와 지적 출처(전용 리포트, 또는 통합 단계에서 불렸으면 통합 리포트의 `[<X>]` 항목)를 적는다.
3. 이전 사본과 새 문서를 `diff -u` 로 비교해 `_workspace/prev/<저장소명>/changes-<X>.diff` 에 쓰고 표 행 수(`grep -c '^|'`)를 적어 둔다.
4. 그 쌍의 전용 reviewer 를 호출해 "재검증" 과 `_workspace/prev/<저장소명>/` 의 절대경로를 적는다. 재검증 범위를 지적·변경분으로 좁혀 비용을 줄이고, 사라진 내용을 잡기 위해서다.

## 통합 수정과 재검증
1. `docs/analysis/<저장소명>.md`, `docs/contracts/<저장소명>.md`, 통합 리포트를 `_workspace/prev/<저장소명>/` 에 `analysis.md`, `contracts.md`, `review.md` 로 복사한다.
2. 리포트 태그를 보고 지적이 있는 문서의 에이전트만 다시 부른다. `[analysis]`·`[contracts]` 는 project-analyzer 를 호출해 "통합 리포트의 `[analysis]`·`[contracts]` 지적을 해당 위치만 Edit 로 고친다" 를 적는다. `[api]`·`[db]`·`[frontend]` 는 해당 쌍에 "상세 문서 수정과 재검증" 을 한다(여럿이면 병렬). 전용 reviewer 재검증이 REDO 면 그 쌍의 "상세 문서 수정과 재검증" 을 반복하되 쌍별 상한 3회를 따른다. 상세 문서의 품질 기준을 전용 reviewer 한 곳에 두기 위해서다. api·db 문서에서 항목이 추가·삭제됐으면 project-analyzer 도 호출해 계약 문서의 API·데이터 저장소 표를 상세 문서에 맞추라고 적는다. 1:1 대응이 깨지지 않게 하기 위해서다.
3. 이전 사본과 새 분석 보고서·계약 문서를 `diff -u` 로 비교해 `_workspace/prev/<저장소명>/changes.diff` 에 쓰고 표 행 수를 적어 둔다.
4. project-analysis-reviewer 를 호출해 "재검증" 과 `_workspace/prev/<저장소명>/` 의 절대경로를 적는다.
