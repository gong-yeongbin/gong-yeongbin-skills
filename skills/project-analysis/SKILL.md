---
name: project-analysis
description: "프로젝트(지정 경로, 없으면 현재 폴더)를 project-analyzer 로 분석해 기술 스택·API·DB·프론트엔드 문서와 분석 보고서·계약 문서를 쓰고 project-analysis-reviewer 로 검증한다. '레거시 분석', '프로젝트 파악', '이 프로젝트 파악', '프로젝트 분석', '계약 추출', 'legacy analysis', 'analyze this project' 요청 시 사용. 요구사항별 작업 범위는 task-list."
---

# Project Analysis
메인 세션이 열 에이전트를 호출해 언어 제약 없이 프로젝트 하나를 분석한다. 네 writer 가 상세 문서를 병렬로 쓰고 각 전용 reviewer 가 바로 검증하며, project-analyzer 가 분석 보고서와 계약 문서를 쓴 뒤 project-analysis-reviewer 가 두 문서와 문서 간 대응을 검증한다.

## 준비
- 호출 형식은 `/project-analysis [경로]` 다. 이 스킬 자체를 병렬로 호출하지 않는다.
- 이 스킬의 base directory 를 `<SKILL_DIR>` 라 한다. 서브에이전트는 이 경로를 모른다.
- `<대상경로>` 는 사용자가 지정한 경로이고, 없으면 현재 폴더다. 절대경로로 바꾼다. 경로가 없으면 알리고 종료한다. `<저장소명>` 은 그 폴더 이름이다.
- 출력은 항상 현재 폴더의 `docs/` 와 `_workspace/` 에 쓴다. `<대상경로>` 의 코드는 읽기만 한다.
- 에이전트를 호출할 때마다 프롬프트에 `<대상경로>`, `<저장소명>`, `<SKILL_DIR>/references/exclusions.md` 절대경로를 넣는다(이하 "공통 값"). 이 값이 없으면 엉뚱한 폴더를 보거나 제외·비밀 파일 규칙을 놓치기 때문이다.
- 문서 형식은 `<SKILL_DIR>/references/formats/<이름>.md` 에 있고, 그 문서를 쓰는 에이전트와 검증하는 에이전트에 같은 파일의 절대경로를 넣는다. 형식이 어긋나지 않게 하기 위해서다.
- 상세 문서 4개는 `<X>` 로 가리킨다. 문서는 `docs/<X>/<저장소명>.md`, 형식 파일은 `formats/<X>.md`, 전용 리포트는 `_workspace/review-<X>-<저장소명>.md` 다.

  | `<X>` | 문서 | writer | 전용 reviewer |
  |---|---|---|---|
  | stack | 기술 스택·구성 | tech-stack-writer | tech-stack-reviewer |
  | api | API 명세서 | api-spec-writer | api-spec-reviewer |
  | db | DB 스키마 | db-schema-writer | db-schema-reviewer |
  | frontend | 프론트엔드 | frontend-writer | frontend-reviewer |

- 그 밖의 문서는 `docs/analysis/<저장소명>.md`(분석 보고서), `docs/contracts/<저장소명>.md`(계약 문서)다. 형식 파일은 `formats/analysis.md`, `formats/contracts.md`, 통합 리포트는 `_workspace/review-analysis-<저장소명>.md` 다. "문서 6개" 는 상세 문서 4개와 이 둘이다.
- **REDO 이거나 `[보완]` 을 반영하면** → `<SKILL_DIR>/references/revision.md` 를 읽고 그 절차를 따른다.

## Workflow
1. 기존 결과 확인.
   문서 6개 중 하나라도 있으면 덮어쓸지 사용자에게 묻는다. 거절하면 종료한다. 이전 분석을 말없이 덮어쓰지 않기 위해서다.
2. 상세 문서 작성·검증(4쌍 병렬).
   네 `<X>` 의 writer(`project-analysis:<writer>`)를 한 번에 병렬로 호출하고, 각 쌍은 다른 쌍을 기다리지 않고 결과가 돌아오는 대로 전용 reviewer(`project-analysis:<전용 reviewer>`)를 "전체 검증" 으로 호출한다. 한 문서가 막혀도 나머지가 기다리지 않게 하기 위해서다. writer 프롬프트에 "첫 작성이다. `_workspace/` 의 이전 검증 리포트는 읽지 않는다" 와, 1단계에서 허락받았으면 덮어쓰기 지시, 사용자가 말한 중점 사항을 적는다. writer 가 문서를 만들지 못하면 그 보고를 전하고 종료한다. 3단계가 네 문서를 읽기 때문이다. 이번 호출에서 전용 리포트를 쓰지 않았으면 PASS 로 보지 않고 종료한다.
   - 판정(쌍마다). PASS 면 그 쌍은 끝난다. 단 "참고 사항" 에 `[보완]` 이 있으면 revision.md 의 "상세 문서 수정과 재검증" 을 한 번 해 반영하고, 결과가 REDO 면 `_workspace/prev/<저장소명>/` 의 그 문서와 리포트를 되돌린다. REDO 면 "상세 문서 수정과 재검증" 을 한다. **쌍마다 최대 3회.** 3회 뒤에도 REDO 면 "자동 승인 한계 도달 – 수동 검토 권장" 경고와 남은 REDO 사유를 기록하고 그 쌍을 끝낸다. 문서는 이미 있어 3단계가 읽을 수 있고, 남은 사유는 6단계에서 알린다.
   - 네 쌍이 모두 끝나면 3단계로 간다.
   - 에이전트. writer: `skills/project-analysis/agents/<writer>.md` (준비의 표: tech-stack-writer, api-spec-writer, db-schema-writer, frontend-writer)
   - 역할. 코드에서 `<X>` 문서의 내용을 찾아 `formats/<X>.md` 형식으로 쓴다. 재호출이면 Edit 로 지적된 위치만 고친다.
   - 입력. 공통 값, `formats/<X>.md` 절대경로, 덮어쓰기 지시, 중점 사항. 재호출이면 전용 리포트의 지적, 또는 통합 리포트의 `[<X>]` 지적(stack 은 전용 리포트만)
   - 출력. `docs/<X>/<저장소명>.md`
   - 판정. 없음
   - 에이전트. 전용 reviewer: `skills/project-analysis/agents/<전용 reviewer>.md` (준비의 표: tech-stack-reviewer, api-spec-reviewer, db-schema-reviewer, frontend-reviewer)
   - 역할. `<X>` 문서를 코드와 `formats/<X>.md` 에 대조해 PASS/REDO 를 판정한다. 다른 문서와의 대응은 보지 않는다.
   - 입력. 공통 값, `formats/<X>.md` 절대경로, `docs/<X>/<저장소명>.md`, "전체 검증" 또는 "재검증" 과 `_workspace/prev/<저장소명>/` 절대경로
   - 출력. `_workspace/review-<X>-<저장소명>.md`(판정 / REDO 사유와 수정 지시 / 참고 사항 / 확인하지 못한 것)
   - 판정. PASS/REDO. 처리는 위 "판정(쌍마다)" 를 따른다.
3. 분석.
   `project-analysis:project-analyzer` 를 호출한다. 프롬프트에 "첫 분석이다. `_workspace/` 의 이전 검증 리포트는 읽지 않는다" 와 상세 문서 4개 경로, 덮어쓰기 지시, 중점 사항을 적는다. 분석 보고서와 계약 문서가 생기지 않으면 에이전트의 보고를 전하고 종료한다.
   - 에이전트. `skills/project-analysis/agents/project-analyzer.md`
   - 역할. 상세 문서 4개를 읽고 코드를 분석해 분석 보고서와 계약 문서를 쓴다.
   - 입력. 공통 값, `formats/analysis.md`·`formats/contracts.md` 절대경로, 상세 문서 4개, 덮어쓰기 지시, 중점 사항. 재호출이면 통합 리포트의 `[analysis]`·`[contracts]` 지적과 계약 문서 동기화 지시
   - 출력. `docs/analysis/<저장소명>.md`, `docs/contracts/<저장소명>.md`
   - 판정. 없음
4. 통합 검증.
   `project-analysis:project-analysis-reviewer` 를 호출한다. 첫 호출에는 "전체 검증" 을 적는다. 이번 호출에서 리포트를 쓰지 않았으면 PASS 로 보지 않고 종료한다. 이전 실행의 리포트가 남아 있을 수 있기 때문이다.
   - 에이전트. `skills/project-analysis/agents/project-analysis-reviewer.md`
   - 역할. 분석 보고서·계약 문서와 문서 간 대응(계약 문서↔api·db 문서, 프론트엔드 API 호출↔API 명세서)을 검증해 PASS/REDO 를 판정한다. 지적마다 고칠 문서 태그 `[analysis]`, `[contracts]`, `[api]`, `[db]`, `[frontend]` 를 붙인다.
   - 입력. 공통 값, `formats/analysis.md`·`formats/contracts.md` 절대경로, 분석 보고서, 계약 문서, 대조용 api·db·frontend 문서, "전체 검증" 또는 "재검증" 과 `_workspace/prev/<저장소명>/` 절대경로
   - 출력. `_workspace/review-analysis-<저장소명>.md`
   - 판정. PASS 면 5단계로 간다. REDO 면 revision.md 의 "통합 수정과 재검증" 을 하고 판정에 따라 다시 나눈다. **재분석은 최대 3회.** 한 회차에 에이전트 여러 개를 다시 불러도 1회로 센다. 3회 뒤에도 REDO 면 "자동 승인 한계 도달 – 수동 검토 권장" 경고와 남은 REDO 사유를 알리고 6단계로 간다. 같은 지적이 반복되면 자동 루프로는 풀리지 않기 때문이다.
5. 보완 반영(한 번만).
   통합 PASS 리포트의 "참고 사항" 에 `[보완]` 이 있으면 revision.md 의 "통합 수정과 재검증" 을 한 번 하고, 해당 에이전트에게 `[보완]` 을 반영하라고 적는다. 재분석 횟수에 넣지 않는다. 결과가 REDO 면 `_workspace/prev/<저장소명>/` 의 사본과 리포트를 되돌리고 반영하지 못했다고 알린다. 보완 때문에 PASS 문서가 나빠지지 않게 하기 위해서다.
6. 보고.
   다음을 알린다. 문서를 열지 않고도 결과와 규모를 알 수 있게 하기 위해서다.
   - 문서 6개와 전용·통합 리포트 경로
   - 쌍별 판정과 재작업 횟수, 통합 판정과 재분석 횟수, 보완 반영 여부, 상한에 걸린 쌍의 남은 REDO 사유
   - 회차별 표 행 수
   - 기술 스택 요약(언어·런타임·프레임워크와 버전)과 구성 요약(배포 단위, 코드 구조, 테스트 유무)
   - API 개수, 테이블·컬렉션 개수, 화면 수, 프론트엔드 API 호출 수
   - "참고 사항", "확인하지 못한 것", 각 문서의 "미확인 사항"

## 경계
- 요구사항별 작업 범위나 수정할 파일을 알고 싶으면 task-list 를 쓴다.
- 새 프로젝트 셋업은 node-project-setup 을 쓴다.
- 문서 없이 세션 안에서 코드만 익히려면 claude-mem:learn-codebase 를 쓴다(설치돼 있을 때). 트리거 '프로젝트 파악' 이 겹치기 때문이다.
