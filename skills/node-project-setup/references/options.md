# 선택 항목

먼저 추천값(각 행의 첫 번째) 전체를 보여 주고 "추천값으로 진행"할지, 바꿀 항목이 있는지 묻는다. 바꾸려는 항목만 다시 묻는다. 프로젝트 이름은 항상 확인한다.

## 구성
| 항목 | 선택지 (첫 번째가 추천) | 조건 |
|---|---|---|
| 백엔드 | NestJS, Express, Fastify | |
| 프론트엔드 | Next.js, React+Vite, Nuxt, Vue+Vite, SvelteKit, 없음(API만) | |
| 배포 단위 | 모듈형 모놀리식, MSA | |
| MSA 통신 | HTTP, gRPC, RabbitMQ, Kafka, TCP | MSA 일 때. TCP 는 NestJS 만 |
| 코드 구조 | 기능별 모듈+레이어드, 헥사고날, 클린, 어니언, DDD 레이어드, 버티컬 슬라이스 | |
| 추가 패턴 | 없음, CQRS, 이벤트 드리븐, 이벤트 소싱 | 복수 선택. 이벤트 소싱을 고르면 CQRS 와 이벤트 드리븐도 함께 켠다 |
| 저장소 구성 | 모노레포, 멀티레포 | |
| 모노레포 도구 | 워크스페이스만, Turborepo, Nx | 모노레포일 때 |
| DB | PostgreSQL, MySQL, MariaDB, SQLite, MongoDB, 없음 | |
| ORM | Prisma, TypeORM, Drizzle, MikroORM | DB 있을 때. MongoDB 는 Mongoose 만 |
| 패키지 매니저 | pnpm, npm, yarn, bun | |
| lint·포맷 | ESLint+Prettier, Biome, oxlint+Prettier | |
| 테스트 | Vitest, Jest | |
| E2E 테스트(웹) | 없음, Playwright, Cypress | 프론트엔드가 있을 때 |
| git 훅 | 없음, husky+lint-staged, lefthook | |
| Docker Compose | 인프라만(DB·브로커), 앱+인프라(Dockerfile 포함), 없음 | DB 서버와 브로커가 모두 없으면 "인프라만"은 빼고 "없음"을 추천 |

## 버전
| 대상 | 선택지 (첫 번째가 추천) | 기록하는 곳 |
|---|---|---|
| Node | 최신 LTS, 이전 LTS, 직접 입력 | `.nvmrc`, `engines` |
| 백엔드·프론트엔드 프레임워크 | 최신 안정판, 직전 메이저, 직접 입력 | `package.json` |
| DB·브로커 이미지(Compose 사용 시) | 최신 안정 메이저, 직접 입력 | Compose 파일. `latest` 태그 금지 |
| 패키지 매니저 | 최신 안정판, 직접 입력 | `packageManager` |

- 버전 번호는 외워 쓰지 않고 `npm view <패키지> version`, `npm view <패키지> versions`, 공식 배포 목록으로 조회한다. 조회에 실패하면 추측하지 않고 직접 입력받는다.
- ORM, lint, 테스트 도구는 선택한 프레임워크와 호환되는 최신판을 쓴다.
- 직전 메이저나 직접 입력한 버전을 골랐으면 "검증하지 않은 조합"이라고 알린다.

## 이유
- 추천값(각 행의 첫 번째)에서 바꾼 항목만 확정 단계에서 이유를 한 줄 묻고 `setup-spec.md` 에 `이유:` 로 적는다. 답이 없으면 `이유: 미기록`. ADR 배경에 쓰인다.

## 고정값
- TypeScript. 프론트엔드는 Tailwind, TanStack Query, 별도 클라이언트 상태 라이브러리 없음
- 인증과 CI 는 넣지 않는다
