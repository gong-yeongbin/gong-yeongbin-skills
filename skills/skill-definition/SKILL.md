---
name: skill-definition
description: "인터뷰로 명세를 굳히고 spec-reviewer·author·reviewer 3인 팀으로 SKILL.md 를 작성·수정·검증·등록한다. '스킬 만들어줘', '스킬 수정', '스킬 정의', 'create a skill', 'edit a skill', 'skill definition' 요청 시 사용. 에이전트 정의는 agent-definition, 기존 스킬 평가·벤치마크는 skill-creator 를 쓴다."
allowed-tools: Bash Read Write
---

# Skill Definition Skill
메인 세션이 인터뷰로 명세를 만들고, 3인 팀을 순차로 호출해 `references/template.md` 규격의 `SKILL.md` 1개를 만든다. 스킬이 참조할 부속 파일은 만들지 않고, 에이전트는 6단계에서 `agent-definition` 으로 넘긴다.

## 준비
- 이 스킬의 base directory 를 `<SKILL_DIR>` 라 한다. 서브에이전트는 이 경로를 모르므로 매 호출 프롬프트에 `<SKILL_DIR>/references/template.md` 절대경로를 넣는다.
- 작업 파일은 현재 프로젝트의 `_workspace/` 에 둔다. 파일 이름에 `skill-` 을 붙여 `agent-definition` 의 작업 파일과 겹치지 않게 한다.

## Workflow
1. 인터뷰.
   `<SKILL_DIR>/references/interview.md` 를 읽고 그 순서대로 사용자와 1문1답 인터뷰를 한다.
   결정 표와 조합한 description 을 보여 주고, 사용자가 확인하면 같은 문서의 명세 형식으로 `_workspace/skill-spec.md` 를 쓴다.
   쓰기 전에 지난 실행의 `_workspace/skill-*.md` 를 지운다. 남은 리포트가 있으면 이번 호출이 리포트를 쓰지 못해도 지난 PASS 로 읽히기 때문이다.
2. 명세 검증.
   `skill-definition:skill-spec-reviewer` 를 Agent 도구로 호출한다. 출력은 `_workspace/skill-spec-review.md`.
   - 에이전트. skill-spec-reviewer (`<SKILL_DIR>/agents/skill-spec-reviewer.md`)
   - 역할. 명세의 필수 항목 누락, 모순, template.md 규칙 위반, 기존 스킬과의 이름 중복·경계 누락, 에이전트 정의와의 입출력 일치를 검증한다.
   - 입력. 프롬프트의 template.md·`<SKILL_DIR>/references/interview.md` 절대경로, `_workspace/skill-spec.md`, 기존 스킬 파일과 marketplace.json
   - PASS. 3단계로 간다.
   - REDO. 수정 지시에 해당하는 항목만 사용자에게 다시 묻고 명세를 고친 뒤 재호출한다. 명세는 사용자 결정이므로 메인 세션이 임의로 채우지 않는다.
3. 작성.
   `skill-definition:skill-def-author` 를 Agent 도구로 호출한다. 출력은 `_workspace/skill-draft.md`.
   - 에이전트. skill-def-author (`<SKILL_DIR>/agents/skill-def-author.md`)
   - 역할. 검증된 명세를 template.md 규격에 맞춰 SKILL.md 초안으로 작성한다. 재호출 시 수정 지시만 반영한다.
   - 입력. 프롬프트의 template.md 절대경로, `_workspace/skill-spec.md`, 재호출 시 reviewer 수정 지시
   - 판정. 없음
4. 검증.
   `skill-definition:skill-def-reviewer` 를 Agent 도구로 호출한다. 출력은 `_workspace/skill-def-review.md`.
   - 에이전트. skill-def-reviewer (`<SKILL_DIR>/agents/skill-def-reviewer.md`)
   - 역할. 초안을 template.md 규칙과 명세 일치로만 검증한다.
   - 입력. 프롬프트의 template.md 절대경로, `_workspace/skill-spec.md`, `_workspace/skill-draft.md`
   - PASS. 5단계로 간다.
   - REDO. 리포트의 수정 지시를 프롬프트에 넣어 author 를 재호출하고 4단계를 반복한다.
   2·4단계에서 리포트 파일이 없으면 PASS 로 보지 않고 종료한다. 리포트 없는 PASS 는 검증을 건너뛴 것과 같다.
5. 반영.
   `_workspace/skill-draft.md` 를 사용자에게 보여 주고 명세의 `등록` 위치로 복사한다.
   - 플러그인. `skills/<name>/SKILL.md`, `skills/<name>/.claude-plugin/plugin.json`(`name` 과 description 원문), `.claude-plugin/marketplace.json` 의 `plugins` 엔트리(명세의 마켓플레이스 설명). plugin.json 에 `version` 을 넣지 않는다. 넣으면 매번 직접 올려야 업데이트로 인식된다.
   - 프로젝트 스킬. `.claude/skills/<name>/SKILL.md`.
   같은 경로에 파일이나 엔트리가 이미 있으면 덮어쓰기 전에 확인받는다.
   plugin.json 이나 marketplace.json 엔트리가 이미 있으면 description 만 바꾸고 다른 필드는 유지한다. `optionalDependencies`, `license`, `homepage`, `strict` 같은 필드는 명세에 없어 다시 쓰면 사라지기 때문이다.
   marketplace.json 을 고쳤으면 `python3 -m json.tool` 로 문법을 확인한다. 플러그인이면 `claude plugin validate .` 도 실행한다. "No version specified" 경고는 의도된 것이므로 고치지 않는다.
6. 보고.
   만든 파일, 신규 작성인지 수정인지, 2·4단계 판정, 재작업 횟수를 알린다.
   명세의 `부속 파일` 은 만들지 않았다고 알린다.
   `신규`·`수정` 으로 표시된 에이전트가 있으면 목록을 보여 주고 이어서 만들지 확인받는다. 거절하면 `agent-definition` 으로 만들거나 고치도록 안내만 한다.
   - 승인하면 에이전트 하나씩 `agent-definition:agent-definition` 스킬을 Skill 도구로 호출한다. 프롬프트에 에이전트 이름, 신규·수정 여부, 소속(이 스킬의 name)을 넣는다. `agent-definition` 이 반영된 SKILL.md 의 호출 단계에서 입출력을 읽으므로 5단계 뒤에 한다.
   - 세션 스킬 목록에 `agent-definition` 이 없으면 설치를 안내만 한다. 다른 플러그인이라 설치돼 있다는 보장이 없다.
   - 에이전트가 저장되면 SKILL.md 의 그 에이전트 줄에 있는 `신규`·`수정` 표시를 저장된 정의 파일 경로로 바꾼다. 표시는 명세용이라 남겨 두면 다음 수정 때 없는 에이전트로 읽힌다.
   - 한 에이전트가 중단되면 남은 목록을 보여 주고 계속할지 묻는다.
   만든 SKILL.md 의 Workflow 가 그 에이전트들의 구성 플랜이다. 입출력을 바꾸려면 이 스킬로 SKILL.md 를 먼저 고친다.

재호출은 2·4단계 각각 최대 3회다. 같은 지적이 반복되면 자동 루프로는 풀리지 않는 문제이기 때문이다. 넘으면 "자동 승인 한계 도달 – 수동 검토 권장" 경고와 남은 사유, 마지막 명세나 draft 를 보여 주고 복사하지 않는다.
