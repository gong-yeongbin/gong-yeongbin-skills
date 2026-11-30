# React + Vite

## 생성
`npx create-vite@latest <경로> --template react-ts --no-interactive` (ESLint 선택 시 `--eslint`)
Tailwind 는 생성 후 `@tailwindcss/vite` 로 붙인다.

## UI
shadcn/ui. `npx shadcn@latest init`

## 구조
- `src/components`, `src/features/<기능>`. 라우터는 넣지 않는다.
- 서버 상태는 TanStack Query. 예시는 API 의 health 를 호출하는 화면 하나만 만든다. API 주소는 환경변수로 받는다.
- 옵션은 버전마다 다르다. 실행 전에 `--help` 로 확인한다. git 초기화는 끈다.
