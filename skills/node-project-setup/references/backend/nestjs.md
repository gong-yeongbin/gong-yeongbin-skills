# NestJS

## 생성
`npx @nestjs/cli@<CLI 버전> new <이름> --directory <경로> --package-manager <pm> --skip-git --skip-install --skip-skills --no-observe --no-interactive --type <esm|cjs>`

- `@nestjs/cli` 와 `@nestjs/core` 는 버전 번호가 다르다. CLI 는 따로 조회하고, 선택한 NestJS 버전은 `@nestjs/*` 의존성에 맞춘다.
- CLI 가 넣는 lint·포맷 도구가 선택값과 다를 수 있다. `tooling.md` 에 따라 교체한다.
- CLI 가 만든 e2e 테스트는 지우지 말고 `health` 에 맞춘다. CLI 가 만든 `AGENTS.md` 는 지운다.
- 테스트가 Vitest 면 `--type esm`, Jest 면 `--type cjs`.
- 옵션은 버전마다 다르다. 실행 전에 `new --help` 로 확인한다.

## MSA 통신
`@nestjs/microservices` 를 쓴다. HTTP 선택 시에는 HTTP 클라이언트를 쓴다.

## 추가 패턴
- CQRS·이벤트 드리븐: `@nestjs/cqrs` 를 설치하고 `CqrsModule` 을 루트 모듈에 연결한다. `CommandBus`, `QueryBus`, `EventBus` 를 쓴다.
- 이벤트 소싱: `EventStore` 는 provider 로 등록하고 인메모리 구현을 기본으로 바인딩한다.
