# Express

## 생성
공식 TypeScript 생성기를 쓰지 않는다. `express-generator` 는 JavaScript 만 만든다.
`package.json`, `tsconfig.json`, `src/app.ts`(앱 구성), `src/main.ts`(서버 시작), `src/health/`, 테스트를 직접 작성한다.

- ESM, `strict: true`. `dev`(watch 실행), `build`(`tsc`), `start`(`node dist/main.js`) 스크립트를 둔다.
- 의존성은 `npm view` 로 확인한 최신 안정판을 쓴다.
- DI 프레임워크를 넣지 않는다. 의존성은 `src/app.ts` 에서 인자로 넘겨 조립한다.
- 테스트는 서버 포트를 열지 않고 `supertest` 로 확인한다.
- 요청 검증이 필요한 입력은 라우트에서 검증하고, 에러 처리 미들웨어를 하나 둔다.

## MSA 통신
HTTP 는 내장 `fetch`, gRPC 는 `@grpc/grpc-js`, RabbitMQ 는 `amqplib`, Kafka 는 유지보수 중인 클라이언트를 확인해 쓴다.
