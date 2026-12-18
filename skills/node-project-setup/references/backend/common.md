# 백엔드 공통

## 코드 구조
- 기능별 모듈+레이어드: `src/<기능>/` 아래 컨트롤러(라우트), 서비스, dto, (DB 있으면) repository.
- 헥사고날: `src/<기능>/domain`, `application`(유스케이스, 포트), `adapter/in`, `adapter/out`. domain 은 웹 프레임워크와 ORM 을 import 하지 않는다.
- 클린: `src/<기능>/entities`, `use-cases`(유스케이스, 포트), `interface-adapters`(controller, presenter, gateway 구현), `frameworks`(웹·ORM 설정). 의존은 바깥에서 안쪽으로만. entities·use-cases 는 웹 프레임워크와 ORM 을 import 하지 않는다.
- 어니언: `src/<기능>/domain/model`, `domain/services`, `application`, `infrastructure`(웹·ORM). domain·application 은 웹 프레임워크와 ORM 을 import 하지 않는다.
- DDD 레이어드: `src/<기능>/domain`(엔티티, 값 객체, 리포지토리 인터페이스), `application`(서비스), `infrastructure`(리포지토리 구현), `presentation`(컨트롤러). domain 은 웹 프레임워크와 ORM 을 import 하지 않는다.
- 버티컬 슬라이스: `src/features/<유스케이스>/` 에 핸들러, 입력 검증, DB 접근을 함께 둔다. 공용 코드는 `src/shared/` 에만 둔다. 슬라이스끼리 서로 import 하지 않는다. 예시 슬라이스는 `get-health` 하나다.
- 내용이 없는 계층 폴더(포트, 명령·조회 폴더 등)에는 `.gitkeep` 을 둔다. `ARCHITECTURE.md` 의 디렉터리 구조도와 커밋된 저장소가 어긋나지 않게 하기 위해서다. `.gitkeep` 말고 가짜 코드는 넣지 않는다.
- 예시 기능은 `health` 하나만 만든다. 헥사고날도 같다. 빈 계층에 가짜 코드를 채우지 않는다.
- 프론트엔드가 있으면 `CORS_ORIGIN` 환경변수로 CORS 를 켠다. API 는 3000, web 은 3001 포트를 쓴다.
- `GET /health` 의 e2e 테스트를 하나 두고 `test:e2e` 스크립트로 실행한다.

## 추가 패턴
기반만 만든다. 예시 명령·조회·이벤트는 만들지 않고 `health` 도 버스를 거치지 않는다.
- CQRS: 명령·조회 버스를 연결하고, 핸들러 폴더(`commands/`, `queries/`)를 코드 구조의 유스케이스 계층 아래에 둔다(레이어드는 기능 폴더 아래, 버티컬 슬라이스는 슬라이스 안에 둔다).
- 이벤트 드리븐: 이벤트 버스를 연결하고 구독자 폴더(`events/`)를 같은 위치에 둔다.
- 이벤트 소싱: `EventStore` 인터페이스(`append`, 스트림 읽기)와 테스트용 인메모리 구현을 `src/shared/event-store/` 에 둔다. 운영 저장소는 만들지 않는다. 인메모리 구현의 append·읽기 단위 테스트를 하나 둔다.
- 프레임워크별 구현은 `backend/<이름>.md` 의 "추가 패턴" 을 따른다.

## DB
- ORM 설치와 연결 설정만 한다. 예시 테이블이나 CRUD 는 만들지 않는다. `health` 가 연결 확인 쿼리(`SELECT 1` 등)로 DB 상태를 보여 준다.
- 클라이언트 코드를 생성하는 ORM(Prisma 등)은 `postinstall` 에서 생성한다.
- ORM 의 init 명령은 에이전트 설정 같은 부가 파일을 만들 수 있다. 필요 없는 파일이 생기면 남기지 않는다.
- 접속 정보는 환경변수로 받고 `.env.example` 에 둔다.
- DB 없이도 build 와 unit test 가 통과해야 한다.
