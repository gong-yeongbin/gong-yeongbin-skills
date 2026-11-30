# Vue + Vite

## 생성
`npx create-vue@latest <경로> --ts` (선택값에 따라 `--vitest`, `--eslint`, `--prettier`, `--playwright`, `--cypress`)
Tailwind 는 생성 후 `@tailwindcss/vite` 로 붙인다.

## UI
shadcn-vue. `npx shadcn-vue@latest init`

## 구조
- `src/components`, `src/features/<기능>`. 라우터와 Pinia 는 넣지 않는다.
- 서버 상태는 TanStack Query. 예시는 API 의 health 를 호출하는 화면 하나만 만든다. API 주소는 환경변수로 받는다.
- 옵션은 버전마다 다르다. 실행 전에 `--help` 로 확인한다. git 초기화는 끈다.
