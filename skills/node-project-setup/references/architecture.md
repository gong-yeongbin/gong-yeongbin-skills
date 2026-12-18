# 폴더 구조

## 저장소 구성 × 배포 단위
| | 모놀리식 | MSA |
|---|---|---|
| 모노레포 | `apps/api`, `apps/web`, `packages/*` | `apps/gateway`, `apps/example-service`, `apps/web`, `packages/*` |
| 멀티레포 | `<이름>-api/`, `<이름>-web/` | `<이름>-gateway/`, `<이름>-example-service/`, `<이름>-web/` |

- 프론트엔드가 "없음"이면 web 폴더를 만들지 않는다.
- 모노레포: 루트에 `package.json` 과 워크스페이스 설정(pnpm 은 `pnpm-workspace.yaml`, 그 외는 `workspaces`)을 둔다. lint·포맷 설정과 lock 파일은 루트에 하나만 둔다. 생성 CLI 가 앱 폴더에 만든 `pnpm-workspace.yaml` 과 lock 파일은 필요한 설정을 루트로 옮기고 지운다. 앱 `package.json` 의 `packageManager` 도 지운다. `packages/*` 에는 실제로 두 곳 이상이 쓰는 것만 만든다.
- Turborepo·Nx 는 선택했을 때만 넣고, `build`, `lint`, `test` 를 루트에서 실행할 수 있게 한다.
- 멀티레포: 폴더마다 단독으로 install, lint, build, test 가 돼야 한다. 타입 공유 패키지는 만들지 않는다. Compose 파일은 `<대상경로>` 루트에 둔다.

## MSA
- gateway 하나와 예시 서비스 하나만 만든다.
- gateway 의 `GET /health` 가 예시 서비스를 선택한 통신 방식으로 한 번 호출한다.
- 통신 라이브러리는 `backend/<이름>.md` 를 따른다. DB 는 예시 서비스에만 연결한다.

## Compose
- 데이터 볼륨 경로는 선택한 이미지 버전의 공식 문서로 확인한다(postgres 18 부터 `/var/lib/postgresql`).
- 파일 이름은 `docker-compose.yml`. 비밀번호는 파일에 적지 않고 환경변수로 받으며 `.env.example` 에 둔다. `.env.example` 에는 이름과 가짜 값만 적는다. `.env` 는 `.gitignore` 에 넣는다.
- "인프라만"은 DB·브로커만, "앱+인프라"는 앱의 Dockerfile 과 `.dockerignore` 까지 만든다.
