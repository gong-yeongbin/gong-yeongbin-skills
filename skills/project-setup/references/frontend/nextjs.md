# Next.js

## 생성
`npx create-next-app@<버전> <경로> --ts --tailwind <--eslint|--biome> --no-agent-feedback --app --src-dir --use-<pm> --disable-git --skip-install --yes`

## UI
shadcn/ui. `npx shadcn@latest init --cwd <경로> --defaults --yes` (선택한 패키지 매니저가 PATH 에 있어야 한다)

## 구조
- App Router. 화면은 `src/app`, 공용 컴포넌트는 `src/components`, 기능 코드는 `src/features/<기능>`.
- 서버 상태는 TanStack Query. 예시는 API 의 health 를 호출하는 화면 하나만 만든다. API 주소는 환경변수로 받는다.
- 옵션은 버전마다 다르다. 실행 전에 `--help` 로 확인한다. git 초기화는 끈다.
