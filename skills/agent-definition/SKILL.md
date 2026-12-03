---
name: agent-definition
description: "인터뷰로 명세를 굳히고 3인 팀으로 에이전트 정의 파일을 작성·수정·검증·저장한다. '에이전트 만들어줘', '서브에이전트 만들어줘', '에이전트 수정', '에이전트 정의', 'create an agent', 'edit an agent', 'agent definition' 요청 시 사용. 스킬(SKILL.md)은 skill-definition 을 쓴다."
allowed-tools: Bash Read Write
---

# Agent Definition Skill
메인 세션이 인터뷰로 명세를 만들고, 3인 팀을 순차로 호출해 `references/template.md` 규격의 에이전트 정의 파일 1개를 작성·수정한다.

## 준비
- 이 스킬의 base directory 를 `<SKILL_DIR>` 라 한다. 서브에이전트는 이 경로를 모르므로 매 호출 프롬프트에 `<SKILL_DIR>/references/template.md` 절대경로를 넣는다.
- 작업 파일은 현재 프로젝트의 `_workspace/` 에 둔다.

## Workflow
1. 인터뷰.
   `<SKILL_DIR>/references/interview.md` 규칙대로 사용자와 1문1답 인터뷰를 한다.
   결정 표를 보여 주고 사용자가 확인하면 같은 문서의 명세 형식으로 `_workspace/agent-spec.md` 를 쓴다.
   쓰기 전에 지난 실행의 `_workspace/agent-spec.md`, `spec-review.md`, `agent-draft.md`, `def-review.md` 를 지운다. 남은 리포트가 있으면 이번 호출이 리포트를 쓰지 못해도 지난 PASS 로 읽히기 때문이다.
2. 명세 검증.
   `agent-definition:agent-spec-reviewer` 를 호출한다.
   출력은 `_workspace/spec-review.md` 다.
   - 에이전트. agent-spec-reviewer (`<SKILL_DIR>/agents/agent-spec-reviewer.md`)
   - 역할. 명세의 필수 항목 누락, 모순, template.md 필드값 규칙 위반, 기존 에이전트 이름 중복, 소속 SKILL.md 호출 단계와의 입출력 일치를 검증한다.
   - 입력. 프롬프트의 template.md 절대경로, `_workspace/agent-spec.md`, 저장 위치 디렉터리의 `*.md`, 소속 스킬의 SKILL.md
   - PASS. 3단계로 간다.
   - REDO. 수정 지시에 해당하는 항목만 사용자에게 다시 물어 명세를 고친 뒤 재호출한다. 명세는 사용자 결정이므로 메인 세션이 임의로 채우지 않는다.
   - REDO 사유가 "소속 스킬 없음" 이거나 소속 SKILL.md 와 입출력이 다르다는 것이면 재호출하지 않고 중단한다. `skill-definition` 으로 SKILL.md 를 먼저 만들거나 고치도록 안내한다. 입출력은 소속 스킬 값을 따르므로 재질문으로는 풀리지 않아 같은 지적만 반복되기 때문이다.
   - 리포트 파일이 없으면 PASS 로 보지 않고 종료한다. 리포트 없는 PASS 는 검증을 건너뛴 것과 같기 때문이다.
   - 재호출 상한은 3회다.
3. 작성.
   `agent-definition:agent-def-author` 를 호출한다.
   출력은 `_workspace/agent-draft.md` 다.
   - 에이전트. agent-def-author (`<SKILL_DIR>/agents/agent-def-author.md`)
   - 역할. 검증된 명세를 template.md 골격에 맞춰 정의 파일 초안으로 작성한다. 재호출 시 수정 지시만 반영한다.
   - 입력. 프롬프트의 template.md 절대경로, `_workspace/agent-spec.md`, 재호출 시 reviewer 수정 지시
4. 검증.
   `agent-definition:agent-def-reviewer` 를 호출한다.
   출력은 `_workspace/def-review.md` 다.
   - 에이전트. agent-def-reviewer (`<SKILL_DIR>/agents/agent-def-reviewer.md`)
   - 역할. 초안을 template.md 규칙과 명세 일치로만 검증한다.
   - 입력. 프롬프트의 template.md 절대경로, `_workspace/agent-spec.md`, `_workspace/agent-draft.md`
   - PASS. 5단계로 간다.
   - REDO. 수정 지시를 프롬프트에 넣어 author 를 재호출하고 4단계를 반복한다.
   - 리포트 파일이 없으면 PASS 로 보지 않고 종료한다. 리포트 없는 PASS 는 검증을 건너뛴 것과 같기 때문이다.
   - 재호출 상한은 3회다.
5. 반영.
   `_workspace/agent-draft.md` 를 사용자에게 보여 주고 template.md `파일` 의 저장 위치로 복사한다.
   같은 경로에 파일이 이미 있으면 덮어쓰기 전에 사용자 확인을 받는다.
   `skills/<소속>/agents/` 에 저장했으면 `claude plugin validate .` 를 실행한다. "No version specified" 경고는 의도된 것이므로 고치지 않는다.
6. 보고.
   저장 경로, 신규 작성인지 수정인지, 2·4단계 판정, 재작업 횟수를 알린다.

2·4단계의 재호출은 각각 최대 3회다. 같은 지적이 반복되면 자동 루프로는 풀리지 않는 문제이기 때문이다. 초과하면 "자동 승인 한계 도달 – 수동 검토 권장" 경고와 함께 남은 사유와 마지막 명세 또는 draft 를 보여 주고 복사하지 않는다.
