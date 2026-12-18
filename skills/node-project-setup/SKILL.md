---
name: node-project-setup
description: "새 Node 백엔드(NestJS, Express, Fastify) + 웹 프론트엔드 프로젝트의 코드 뼈대·개발 도구·아키텍처 문서를 만들고, 기존 프로젝트에는 빠진 셋업만 추가한다. setup-builder 로 생성하고 setup-reviewer 로 검증한다. '프로젝트 셋팅', '새 프로젝트 만들어줘', '프로젝트 초기 설정', 'project setup' 요청 시 사용한다. 기존 코드 분석은 legacy-analysis 를 쓴다."
---

# Node Project Setup

메인 세션이 선택값을 받고 setup-builder, setup-reviewer 를 순차로 호출해(병렬 호출 안 함) 새 프로젝트의 뼈대·개발 도구·아키텍처 문서를 만든다. 호출은 `/node-project-setup [경로]` 다.

## 준비
- 아래 1~7단계는 신규 모드 기준이다.
- 이 스킬의 base directory 를 `<SKILL_DIR>` 라 한다. 서브에이전트는 이 경로를 모른다.
- `<대상경로>` 는 사용자가 지정한 경로이고, 없으면 현재 폴더다. 절대경로로 바꾼다.

## Workflow
1. 대상 확인.
   `<대상경로>` 에 `_workspace/` 말고 다른 파일이 없으면 **신규** 모드로 2단계로 간다.
   있으면 **추가** 모드다. 아래 "추가 모드"를 따른다. 어느 모드든 기존 파일을 덮어쓰지 않는다.
2. 선택.
   `<SKILL_DIR>/references/options.md` 를 읽고 그 순서대로 선택값과 버전을 정한다. options.md 에는 코드 구조 6개(기능별 모듈+레이어드, 헥사고날, 클린, 어니언, DDD 레이어드, 버티컬 슬라이스)와 추가 패턴(CQRS, 이벤트 드리븐, 이벤트 소싱, 복수 선택, 추천값 없음)이 있다.
   이벤트 소싱을 고르면 CQRS 와 이벤트 드리븐을 함께 켜고 그 사실을 알린다. 이유: 이벤트 소싱만으로는 명령 처리와 조회 모델을 만드는 경로가 없어 반쪽 기반이 된다.
3. 환경 확인.
   Node, 선택한 패키지 매니저, (Compose 선택 시) Docker 가 설치돼 있고 버전이 맞는지 확인한다.
   Node 가 생성 CLI 나 프레임워크의 요구 버전(`npm view <패키지>@<버전> engines`)에 못 미치는지도 확인한다.
   Docker 가 없거나 실행 중이 아니면 설치(또는 실행) 방법을 보여 주고 "설치하고 계속"과 "Docker 없이 진행" 중에 묻는다. Docker 없이 진행하면 Compose 파일은 만들고, `setup-spec.md` 에 `Docker: 없음`, `컨테이너 확인: 아니오` 를 적는다.
   없거나 버전이 안 맞는 도구는 직접 설치하지 않는다. 사용자 환경(OS, nvm 등 버전 관리자)에 맞는 설치 명령을 보여 주고, 사용자가 직접 실행했다고 알리면 다시 확인한다. 확인되기 전에는 진행하지 않는다(Docker 없이 진행을 고른 경우는 예외).
   생성 CLI(`@nestjs/cli`, `create-next-app` 등)는 `npx` 로 실행하므로 설치를 안내하지 않는다.
4. 확정.
   만들 폴더 구조와 선택값을 보여 주고 확인받는다. 이때 추천값(각 항목의 첫 번째)에서 바꾼 항목마다 이유를 한 줄 묻는다. 답하지 않으면 "이유 미기록" 으로 둔다. 이유: ADR 의 배경에 사용자가 일부러 바꾼 이유를 남겨야 나중에 결정을 되짚을 수 있고, 추천값 항목까지 물으면 질문이 너무 많아진다.
   DB 나 브로커가 있고 Compose 를 만들면, Docker 를 쓸 수 있으면 검증 때 컨테이너를 띄워 연결까지 확인할지 묻고(기본 아니오) `컨테이너 확인: 예|아니오` 로 적는다. 현재 폴더의 `_workspace/setup-spec.md` 에 `<대상경로>`, 프로젝트 이름, 선택값, 버전, 바꾼 항목별 `이유:` 를 쓴다. 버전은 패키지 이름과 함께 적는다(예: `@nestjs/core`, `@nestjs/cli`).
5. 생성.
   `node-project-setup:setup-builder` 를 Agent 도구로 호출한다.
   - 에이전트. `node-project-setup:setup-builder` (`skills/node-project-setup/agents/setup-builder.md`)
   - 역할. setup-spec.md 의 선택값대로 프로젝트를 생성하고 개발 도구를 구성한다. 선택한 코드 구조의 폴더를 만들고 빈 계층 폴더에는 `.gitkeep` 을 둔다. 이유: 구조도와 실제 저장소가 어긋나지 않게 하기 위해서다. 추가 패턴은 기반만 만든다(라이브러리·모듈 연결, 버스·핸들러 등록 방식, 폴더 규칙. 예시 명령·이벤트 없음). 마지막에 `ARCHITECTURE.md`, `docs/adr/0001~0007`, `CLAUDE.md`(두 문서 링크)를 references 규칙대로 쓴다. 재호출 시 검증 리포트의 REDO 사유만 고친다.
   - 입력. 프롬프트에 `<대상경로>`, `_workspace/setup-spec.md` 절대경로, `<SKILL_DIR>/references` 절대경로를 넣는다. 재호출 시 `_workspace/review-setup.md` 도 넣는다.
   - 출력. `<대상경로>` 의 프로젝트, `README.md`, `CLAUDE.md`, `ARCHITECTURE.md`, `docs/adr/`(멀티레포면 폴더마다)
   - 판정. 없음.
6. 검증.
   `node-project-setup:setup-reviewer` 를 Agent 도구로 호출한다. 프롬프트는 5단계와 같다. 출력은 `_workspace/review-setup.md`.
   이번 호출에서 리포트를 쓰지 않았으면 PASS 로 보지 않고 종료한다.
   - 에이전트. `node-project-setup:setup-reviewer` (`skills/node-project-setup/agents/setup-reviewer.md`)
   - 역할. 결과가 setup-spec.md 선택값대로인지, install·lint·build·test 가 통과하는지 직접 확인하고 서버를 띄워 응답을 확인한다. 추가로 아키텍처 문서의 경로·환경변수·의존 규칙·디렉터리 구조도가 실제와 맞는지, ADR 0001~0007 이 빠짐없는지, 바꾼 항목에 이유(또는 "이유 미기록")가 있는지, 코드 구조의 의존 방향(헥사고날·클린·어니언·DDD 레이어드는 도메인이 프레임워크·ORM 을 import 하지 않음, 버티컬 슬라이스는 슬라이스끼리 직접 import 하지 않음), 추가 패턴의 모듈 연결과 (Express·Fastify 의 직접 작성 버스) 단위 테스트, 비밀 값, 추가 모드에서 기존 문서·ADR 불변을 확인한다. 하나라도 어긋나면 REDO.
   - 입력. 5단계와 같다.
   - 출력. `_workspace/review-setup.md`
   - 판정.
     - PASS. 7단계로.
     - REDO. `setup-builder` 를 다시 호출해 "검증 리포트를 반영해 고친다" 를 적고, 6단계를 반복한다.
       **재작업은 최대 3회.** 3회 뒤에도 REDO 면 "자동 승인 한계 도달 – 수동 검토 권장" 경고와 남은 사유를 알린다. 이유: 같은 지적이 반복되면 자동 루프로 풀리지 않는다.
7. 보고.
   Docker 없이 진행했으면 Compose 파일은 검증하지 않았다고 알린다.
   만든 구조, 만든 아키텍처 문서(ARCHITECTURE.md, ADR 목록), 실행 방법, 판정, 재작업 횟수, 건너뛰거나 확인하지 못한 것을 알린다.
   git 초기화는 하지 않는다. git 저장소가 필요한 도구(husky, lefthook)를 골랐으면 `git init` 과 훅 설치 명령을 안내한다.

## 추가 모드
`<SKILL_DIR>/references/existing.md` 와 `options.md` 를 읽는다. 2~4단계를 아래로 바꾸고 5~7단계는 같다.

1. 현재 구성 표를 보여 주고 맞는지 확인받는다. `_workspace/setup-spec.md` 가 이미 있으면(중간에 끊긴 실행) 그 선택값을 목표로 삼을지 묻는다.
2. 빠진 항목만 선택지로 묻는다. 추가할 것이 없으면 알리고 종료한다.
3. 위 3단계의 환경 확인을 한다.
4. 변경 전 상태를 남긴다. 의존성이 설치돼 있지 않으면 설치해도 되는지 묻는다.
   - 기존 `lint`, `build`, `test` 를 실행해 결과를 `_workspace/baseline.md` 에 쓴다. `--fix` 처럼 파일을 고치는 스크립트는 고치지 않는 형태로 실행한다.
   - `node_modules`, 빌드 산출물, `.env*`, `_workspace/` 를 뺀 파일의 해시를 `_workspace/before.sha` 에 쓴다.
5. 추가할 항목을 보여 주고 확인받는다. 검증 때 서버를 띄울지 묻는다. 기존 `.env` 의 실제 DB·외부 서비스에 접속할 수 있다고 알리고(기본 아니오) `실행 확인: 예|아니오` 로 적는다. `CLAUDE.md` 가 이미 있으면 덧붙일 내용도 보여 주고 확인받는다. 거절하면 `CLAUDE.md` 는 건드리지 않는다. 여기에 더해 `ARCHITECTURE.md` 가 없으면 파악한 현재 구성으로 만들 내용, 있으면 끝에 덧붙일 내용을 보여 주고 확인받는다. 거절하면 기존 `ARCHITECTURE.md` 는 건드리지 않는다. `docs/adr/` 가 있으면 기존 ADR 은 건드리지 않고 이번에 추가한 항목만 다음 번호로 새 ADR 을 만든다는 목록을 보여 준다. 그 뒤 `setup-spec.md` 에 `모드: 추가`, 현재 구성, 추가 항목, `CLAUDE.md`·`ARCHITECTURE.md` 에 덧붙일 내용(또는 "수정 안 함"), 새 ADR 목록을 쓴다.

코드 구조와 추가 패턴은 추가 모드에서 바꿀 수 없다. 추가 모드는 이미 있는 것은 건드리지 않고 없는 것만 추가하며, 코드 구조나 패턴을 바꾸면 기존 소스를 고쳐야 하기 때문이다.

보고에는 새 파일과 바뀐 기존 파일 목록을 넣는다.
