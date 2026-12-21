# gong-yeongbin-skills

직접 만든 Claude Code 스킬을 플러그인 단위로 제공하는 개인 플러그인 마켓플레이스다. 이 저장소의 자체 플러그인뿐 아니라 외부 저장소의 플러그인도 함께 등록해 하나의 허브에서 설치할 수 있다.

## 설치

Claude Code에서 마켓플레이스를 한 번 등록한다.

```
/plugin marketplace add gong-yeongbin/gong-yeongbin-skills
```

이후 원하는 스킬을 골라 설치한다. 스킬 하나가 플러그인 하나로 포장되어 있다.

```
/plugin install <스킬명>@gong-yeongbin-skills
```

`/plugin` 명령만 입력하면 마켓플레이스 목록을 UI로 탐색하면서 골라 설치할 수도 있다.

- 설치 범위는 기본이 유저(모든 프로젝트에서 사용)이며, 프로젝트 범위로 설치하려면 터미널에서 `claude plugin install --scope project <스킬명>@gong-yeongbin-skills`를 쓴다.
- 업데이트는 `/plugin update <스킬명>`, 마켓플레이스 갱신은 `/plugin marketplace update gong-yeongbin-skills`로 한다.
- 업데이트를 자동으로 받으려면 `/plugin` → **Marketplaces** 탭 → `gong-yeongbin-skills` → **Enable auto-update**를 켠다. 서드파티 마켓플레이스는 기본이 off다. 켜 두면 세션 시작 후 백그라운드에서 자동 갱신되며, 다음 세션 또는 `/reload-plugins`부터 반영된다.
- 제거는 `/plugin uninstall <스킬명>`이다.

## 제공 스킬

| 스킬 | 설명 |
| --- | --- |
| `commit-message` | 스테이지된 변경(`git diff --cached`)과 최근 커밋 로그를 바탕으로 Conventional Commits 형식의 한국어 커밋 메시지를 만든다. `commit-msg-author` 에이전트가 초안을 쓰고 `commit-msg-reviewer` 에이전트가 형식과 diff 일치를 검증하며, REDO 판정이면 최대 2회까지 다시 쓴다. 메시지만 제시하고 커밋은 하지 않는다. `/commit-message`로 호출한다. |
| `agent-definition` | 사용자와 1문1답 인터뷰로 에이전트 명세(`_workspace/agent-spec.md`)를 굳힌 뒤, `agent-spec-reviewer`가 명세를 검증하고 `agent-def-author`가 `references/template.md` 규격(프론트매터 5필드, 본문 7섹션)으로 정의 파일 초안을 쓰며 `agent-def-reviewer`가 규격과 명세 일치를 검증한다. 각 검증은 REDO 판정이면 최대 3회까지 다시 한다. PASS면 소속 스킬이 플러그인일 때 `skills/<소속>/agents/<name>.md`, 그 밖에는 `.claude/agents/<name>.md`로 저장한다. `/agent-definition`으로 호출한다. |
| `skill-definition` | 사용자와 1문1답 인터뷰로 스킬 명세(`_workspace/skill-spec.md`)를 굳힌 뒤, `skill-spec-reviewer`가 명세를 검증하고 `skill-def-author`가 `references/template.md` 규격으로 SKILL.md 초안을 쓰며 `skill-def-reviewer`가 규격과 명세 일치를 검증한다. 각 검증은 REDO 판정이면 최대 3회까지 다시 한다. PASS면 플러그인(`skills/<name>/`, plugin.json·marketplace.json 포함)이나 프로젝트 스킬(`.claude/skills/<name>/`)로 등록하고, 명세에서 신규·수정으로 표시한 에이전트는 확인 후 `agent-definition`으로 이어서 만든다(`agent-definition` 플러그인을 함께 설치). `/skill-definition`으로 호출한다. |
| `project-analysis` | 지정한 경로(없으면 현재 폴더)의 프로젝트를 분석한다. 결과는 항상 현재 폴더에 쓴다. `tech-stack-writer`·`api-spec-writer`·`db-schema-writer`·`frontend-writer` 에이전트가 `docs/stack/<저장소명>.md`(기술 스택, 구성), `docs/api/<저장소명>.md`(API 명세서), `docs/db/<저장소명>.md`(DB 스키마, ERD), `docs/frontend/<저장소명>.md`(화면·라우트, 컴포넌트, 상태 관리, API 호출)를 병렬로 쓰고, 각 문서는 전용 reviewer(`tech-stack-reviewer`·`api-spec-reviewer`·`db-schema-reviewer`·`frontend-reviewer`)가 바로 `파일:줄` 근거와 누락을 검증한다(쌍마다 독립 재작업, 최대 3회). 이어서 `project-analyzer` 에이전트가 이를 읽어 `docs/analysis/<저장소명>.md`(분석 보고서)와 `docs/contracts/<저장소명>.md`(API, 데이터 저장소, 메시지·배치, 외부 연동, 설정)를 쓰고, `project-analysis-reviewer` 에이전트가 두 문서와 문서 간 대응(계약 문서↔API·DB 문서, 프론트엔드 API 호출↔API 명세서)을 검증한다. REDO 판정이면 지적된 문서를 쓴 에이전트만 다시 불러 지적된 곳만 고쳐 최대 3회까지 다시 검증한다. 재검증은 지적 사항과 바뀐 부분, 사라진 내용만 보며, PASS 뒤에 남은 보완 사항은 한 번 반영한다. 코드는 고치지 않는다. `/project-analysis [경로]`로 호출한다. 이전 이름 `legacy-analysis` 로 설치했다면 제거 후 다시 설치한다. |
| `node-project-setup` | 기존 프로젝트에는 있는 것은 두고 빠진 셋업만 추가한다. 비어 있는 폴더에는 Node 백엔드(NestJS, Express, Fastify) + 웹 프론트엔드(Next.js, React+Vite, Nuxt, Vue+Vite, SvelteKit, 없음) 프로젝트를 만든다. 배포 단위, 코드 구조(레이어드, 헥사고날, 클린, 어니언, DDD 레이어드, 버티컬 슬라이스), 추가 패턴(CQRS, 이벤트 드리븐, 이벤트 소싱. 기반만), 저장소 구성, DB·ORM, 개발 도구, Docker Compose, 버전을 묻고, 추천값에서 바꾼 항목은 이유를 한 줄 받는다. `setup-builder` 에이전트가 생성하며 `setup-reviewer` 에이전트가 선택값과 install·lint·build·test, 의존 방향, 문서와 실제의 일치를 검증하고 서버를 띄워 `/health` 와 첫 화면 응답을 확인한다. REDO 판정이면 최대 3회까지 다시 고친다. 대상 프로젝트에는 `CLAUDE.md`, 구조·규칙·디렉터리 구조도를 담은 `ARCHITECTURE.md`, 선택 결정을 담은 `docs/adr/0001~0007` 을 남긴다. git 초기화는 하지 않는다. `/node-project-setup [경로]`로 호출한다. 이전 이름 `project-setup` 으로 설치했다면 제거 후 다시 설치한다. |
| `task-list` | 유지보수 건이나 새 요구사항을 `grilling` 인터뷰로 확정한 뒤(`mattpocock-skills` 플러그인 의존, 확정 내용은 `_workspace/requirement-<slug>.md`) 현재 폴더의 코드와 대조해 작업 리스트 `docs/tasks/<slug>.md`(요약, 확인 필요·위험, 수정 파일, 체크박스 작업, 영향 확인 지점, 배포 시 주의)와 테스트 리스트 `docs/tasks/<slug>-test.md`(요약, 확인 필요, 대상 작업, 기능·회귀 테스트, 고쳐야 할 기존 테스트)를 쓴다. `task-list-author` 에이전트가 쓰고 `task-list-reviewer` 에이전트가 근거와 누락을 검증하며, REDO 판정이면 최대 3회까지 고친다. 코드는 고치지 않는다. `/task-list <요구사항 또는 문서 경로>`로 호출한다. |
| `task-run` | `task-list`가 만든 작업 리스트 `docs/tasks/<slug>.md`의 남은 작업을 시작 전 확인 후 선행 순서대로 메인 세션이 구현한다. 테스트 도구가 있으면 테스트 코드를 작성해 실행하고, 없으면 빌드·타입 검사와 코드 대조로 확인한다. 작업마다 `task-run-reviewer` 에이전트가 검증해 PASS한 작업만 체크하며, 한 작업의 수정이 3회를 넘으면 전체를 멈춘다. 커밋은 하지 않는다. `/task-run <slug>`로 호출한다. |
| `weekly-report` | 이번 주 한 일을 `없음`이라고 답할 때까지, 이어서 다음 주 할 일을 최대 3건까지 하나씩 입력받아, 로컬 규정 파일 `~/cheom/weekly-reports/rules.md`(저장소에 포함하지 않음)의 양식에 채워 화면에 출력한다. 입력으로 알 수 없는 값은 비우고, 쓸 값이 없는 칸은 `-`만 두되 핵심 지표는 비운다. 보고 파일 저장과 게시는 하지 않는다. `/weekly-report`로 호출한다. |

설치 예시.

```
/plugin install commit-message@gong-yeongbin-skills
/plugin install agent-definition@gong-yeongbin-skills
/plugin install skill-definition@gong-yeongbin-skills
/plugin install project-analysis@gong-yeongbin-skills
/plugin install node-project-setup@gong-yeongbin-skills
/plugin install task-list@gong-yeongbin-skills
/plugin install weekly-report@gong-yeongbin-skills
```

## 등록된 외부 플러그인

다른 저장소의 플러그인을 이 마켓플레이스에서도 설치할 수 있게 등록한 목록이다. 파일은 이 저장소에 복사하지 않고, 설치할 때 원 저장소에서 받는다.

| 플러그인 | 설명 | 출처 | 라이선스 |
| --- | --- | --- | --- |
| `vulnwatch` | JS 프로젝트의 악성·취약 패키지를 세션 시작과 `package.json`·lock 파일 변경 때 검사해 경고한다. 설치는 막지 않는다. 설치 후 `/vulnwatch:login`으로 Google 로그인을 한 번 한다. Node 24 이상이 필요하다. | [gong-yeongbin/vulnwatch](https://github.com/gong-yeongbin/vulnwatch) (`apps/plugin`) | MIT |

```
/plugin install vulnwatch@gong-yeongbin-skills
```
