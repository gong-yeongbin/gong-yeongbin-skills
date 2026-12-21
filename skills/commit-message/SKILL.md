---
name: commit-message
description: "스테이지된 변경을 바탕으로 Conventional Commits 형식의 커밋 메시지를 2인 팀(author·reviewer)으로 생성. '커밋 메시지', 'commit message', '커밋 메시지 만들어줘' 같은 자연어 요청 시 반드시 사용. 단, 이미 메시지가 작성된 `git commit -m` 대체는 아니다."
allowed-tools: Bash Read Write
---

# Commit Message Skill
2인 팀을 순차로 호출해 Conventional Commits 형식의 커밋 메시지를 생성한다.

## Workflow
1. 스테이지.
   `git diff --cached --quiet` 를 실행한다.
   - exit code 1(변경 있음)이면 이미 스테이지된 변경을 그대로 쓰고 2단계로 넘어간다.
   - exit code 0(변경 없음)이면 이번 대화에서 수정한 파일을 묻지 않고 `git add -- <경로>...` 로 스테이지한다. `git add -A`, `git add .` 는 쓰지 않는다. 관련 없는 변경이 섞이지 않게 하기 위해서다.
   - `.env`, 키·인증 정보 파일처럼 비밀값이 들어 있을 만한 파일은 add 하지 않고 사용자에게 경고한다. 해당 파일은 파일 하나당 한 줄의 마크다운 리스트(`- <경로>`)로 쓴다.
   - 이번 대화에서 수정한 파일이 없으면 "먼저 `git add`" 안내 후 종료.
2. author 호출.
   `commit-message:commit-msg-author` 에이전트를 Agent 도구로 호출해 커밋 메시지 초안을 작성한다. 출력은 `_workspace/commit-draft.md` (첫 줄 제목, 빈 줄, 리스트 본문).
   - 에이전트. `commit-message:commit-msg-author` (skills/commit-message/agents/commit-msg-author.md)
   - 역할. 스테이지된 변경과 최근 커밋 스타일을 읽고 Conventional Commits 초안을 쓴다. 본문은 서술형 문장이 아니라 리스트로 쓴다. 변경 내용을 한눈에 보기 위해서다.
     - 본문 각 줄은 `- ` 로 시작하는 마크다운 리스트 항목이다.
     - 항목은 명사형 종결로 쓴다(예: `- CLAUDE.md의 "절대 규칙" 섹션 삭제`). 제목과 문체를 맞추기 위해서다.
     - 항목 수는 제한하지 않는다. 변경 단위마다 한 항목을 쓰고, 같은 파일의 사소한 변경은 한 항목으로 묶는다.
     - 변경 이유는 필요할 때만 항목 안에 짧게 덧붙인다.
     - 기존의 "본문 3줄 이내, 변경 이유 중심", "존대말" 규칙은 이 규칙으로 대체한다.
   - 입력. `git diff --cached`, `git log -n 10 --oneline`, 재호출 시 reviewer 수정 지시
   - 판정. 없음
3. reviewer 호출.
   `commit-message:commit-msg-reviewer` 에이전트를 Agent 도구로 호출해 초안을 검증한다. 출력은 `_workspace/review-report.md`.
   - 에이전트. `commit-message:commit-msg-reviewer` (skills/commit-message/agents/commit-msg-reviewer.md)
   - 역할. 제목 형식, diff 와의 사실 일치를 검증하고, 본문 형식도 검사한다. 형식을 검사하지 않으면 author 가 서술형으로 되돌아가도 PASS 가 나기 때문이다.
     - 본문 줄이 모두 `- ` 로 시작하는지 확인한다.
     - 각 항목이 명사형 종결인지 확인한다.
     - 어긋나면 REDO 로 판정한다.
   - 입력. `_workspace/commit-draft.md`, `git diff --cached`
   - 판정. PASS | REDO, 사유, REDO 일 때 수정 지시
4. 판정 분기.
   - PASS. `_workspace/commit-draft.md` 내용을 사용자에게 제시하고 완료. 1단계에서 add 한 파일이 있으면 그 목록과 `git restore --staged <경로>` 로 뺄 수 있다는 안내를 함께 제시한다. 목록은 파일 하나당 한 줄의 마크다운 리스트(`- <경로>`)로 쓴다.
   - REDO. reviewer 수정 지시를 프롬프트에 포함해 author 재호출 (최대 2회).
   - 메시지 끝에 `Co-Authored-By` 같은 서명 줄을 붙이지 않는다. 이 스킬의 메시지를 커밋에 쓸 때도 같다.
5. 루프 종료.
   PASS 또는 재호출 2회 초과 시 종료.
   초과 시 "자동 승인 한계 도달 – 수동 검토 권장" 경고와 함께 마지막 draft 반환. 같은 지적이 반복되면 자동 루프로 풀리지 않기 때문이다.

## 서명 줄 설정
커밋·PR 서명 줄(`Co-Authored-By`)을 끄는 설정을 확인한다. Workflow 1단계 전에 한다.
설정 범위는 세 가지다.
| 범위 | 파일 | 적용 대상 |
|---|---|---|
| 유저(전역) | `<설정 디렉터리>/settings.json` | 사용자의 모든 프로젝트 |
| 프로젝트 | `<저장소 루트>/.claude/settings.json` | 이 저장소. git 에 커밋되어 팀원에게도 적용 |
| 로컬 | `<저장소 루트>/.claude/settings.local.json` | 이 저장소의 본인만. git 에 올라가지 않음 |

- 세 파일을 모두 Read 로 읽는다. 설정 디렉터리는 `CLAUDE_CONFIG_DIR` 환경변수 값이고, 비어 있으면 `~/.claude` 다. `echo "${CLAUDE_CONFIG_DIR:-$HOME/.claude}"` 로 구한다. 저장소 루트는 `git rev-parse --show-toplevel` 로 구한다.
- 어느 파일에든 `attribution` 키가 있으면 값과 상관없이 건너뛴다. 사용자가 이미 정한 값이다.
- 세 파일 모두에 `attribution` 키가 없으면 이 플러그인이 설치된 범위를 찾는다. `enabledPlugins` 에 `commit-message@gong-yeongbin-skills` 키가 있는 파일이 설치된 범위다.
  - 한 범위에서만 찾으면 "커밋·PR 서명 줄이 기본으로 붙습니다. 플러그인이 설치된 <범위> 설정에 끄는 설정을 추가할까요?" 라고 묻는다.
  - 여러 범위에서 찾으면 찾은 범위만 선택지로 두고 "커밋·PR 서명 줄이 기본으로 붙습니다. 끄는 설정을 어느 범위에 추가할까요? (<찾은 범위들> / 추가 안 함)" 라고 묻는다.
  - 한 곳에서도 찾지 못하면 `--plugin-dir` 등으로 불러온 경우다. 세 범위를 모두 선택지로 두고 같은 질문을 한다.
- 승인하거나 범위를 고르면 그 파일에 `"attribution": { "commit": "", "pr": "" }` 를 추가한다. 기존 내용은 그대로 보존하고, 파일이 없으면 새로 만든다.
- 거절하거나 "추가 안 함"을 고르면 추가하지 않고 Workflow 로 넘어간다.
- 올바른 JSON 이 아닌 파일은 건드리지 않고 사용자에게 알린다. 그 파일이 추가 대상이면 추가하지 않는다.
