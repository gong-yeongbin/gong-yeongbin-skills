# 백엔드 공통

## 코드 구조
- 기능별 모듈+레이어드: `src/<기능>/` 아래 컨트롤러(라우트), 서비스, dto, (DB 있으면) repository.
- 헥사고날: `src/<기능>/domain`, `application`(유스케이스, 포트), `adapter/in`, `adapter/out`. domain 은 웹 프레임워크와 ORM 을 import 하지 않는다.
- 예시 기능은 `health` 하나만 만든다. 헥사고날도 같다. 빈 계층에 가짜 코드를 채우지 않는다.
- 프론트엔드가 있으면 `CORS_ORIGIN` 환경변수로 CORS 를 켠다. API 는 3000, web 은 3001 포트를 쓴다.
- `GET /health` 의 e2e 테스트를 하나 두고 `test:e2e` 스크립트로 실행한다.

## DB
- ORM 설치와 연결 설정만 한다. 예시 테이블이나 CRUD 는 만들지 않는다. `health` 가 연결 확인 쿼리(`SELECT 1` 등)로 DB 상태를 보여 준다.
- 클라이언트 코드를 생성하는 ORM(Prisma 등)은 `postinstall` 에서 생성한다.
- ORM 의 init 명령은 에이전트 설정 같은 부가 파일을 만들 수 있다. 필요 없는 파일이 생기면 남기지 않는다.
- 접속 정보는 환경변수로 받고 `.env.example` 에 둔다.
- DB 없이도 build 와 unit test 가 통과해야 한다.
