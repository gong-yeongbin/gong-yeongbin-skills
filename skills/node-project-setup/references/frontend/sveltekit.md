# SvelteKit

## 생성
`npx sv create <경로> --template minimal --types ts --no-add-ons --no-install`
Tailwind 는 `npx sv add tailwindcss` 로 붙인다.

## UI
shadcn-svelte. `npx shadcn-svelte@latest init`

## 구조
- `src/routes`, `src/lib/components`, `src/lib/features/<기능>`.
- 서버 상태는 TanStack Query. 예시는 API 의 health 를 호출하는 화면 하나만 만든다. API 주소는 환경변수로 받는다.
- 옵션은 버전마다 다르다. 실행 전에 `--help` 로 확인한다. git 초기화는 끈다.
