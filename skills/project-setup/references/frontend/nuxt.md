# Nuxt

## 생성
`npx create-nuxt@latest <경로> --template minimal --packageManager <pm> --no-gitInit --no-install`
Tailwind 는 생성 후 `@tailwindcss/vite` 로 붙인다.

## UI
shadcn-vue. `npx shadcn-vue@latest init`

## 구조
- Nuxt 기본 디렉터리 규칙을 따른다. TanStack Query 는 플러그인으로 등록한다.
- 서버 상태는 TanStack Query. 예시는 API 의 health 를 호출하는 화면 하나만 만든다. API 주소는 환경변수로 받는다.
- 옵션은 버전마다 다르다. 실행 전에 `--help` 로 확인한다. git 초기화는 끈다.
