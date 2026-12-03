---
name: api-integration
description: "요청한 화면 기능에 맞는 백엔드 API를 찾아 설명하고, 사용자가 고르면 매핑해 integration-builder 로 목업 데이터를 API 호출로 바꾼 뒤 integration-reviewer 로 검증한다. 'API 연동', '화면 API 연결', '백엔드 연동', 'connect API to UI', 'integrate backend API' 요청 시 사용. 범위 정리만 하면 task-list, API 신규 개발에는 쓰지 않는다."
allowed-tools: Bash Read Write
---

# API Integration
사용자가 요청한 화면 기능에 맞는 백엔드 API를 찾아 설명하고 사용자가 고른 API를 화면에 매핑한 뒤, 화면의 목업·하드코딩 데이터를 실제 API 호출로 바꾼 뒤 검증한다.

## 준비
- 작업 파일은 현재 프로젝트의 `_workspace/` 에 둔다. 파일 이름에 `integration-` 을 붙인다.
- 입력. 화면과 기능을 말한 사용자 요청(예: '주문목록 화면에서 검색 기능 API 연동하자'). API 출처는 탐색으로 찾는다.

## Workflow
1. API 탐색.
   사용자 요청의 화면과 기능으로 화면 코드를 찾고, 백엔드 라우트·컨트롤러와 openapi/swagger 파일을 검색해 관련 API 를 찾는다. 사용자가 엔드포인트를 몰라도 기능만 말하면 되게 하기 위해서다.
   화면 코드를 못 찾으면 화면 위치만, API 출처를 못 찾으면(다른 저장소, 배포된 Swagger URL 등) 그 위치(경로나 URL)만 묻는다. 출처 없이 엔드포인트를 추측하면 존재하지 않는 API를 호출하는 코드가 생기므로 추측하지 않는다.
2. 후보 설명·선택.
   찾은 API 를 요청 기능과 관련 높은 순으로 숫자 목록으로 보여 준다. 항목마다 메서드·경로, 하는 일, 요청·응답 요약을 적는다. 사용자가 연동할 API 를 고른다(여러 개 가능). 어떤 API 를 쓸지는 사용자 결정이므로 선택 전에는 진행하지 않는다.
3. 매핑.
   메인 세션이 선택한 API 와 화면 코드를 대조해 `_workspace/integration-map.md` 를 쓴다. 내용은 아래와 같다.
   - 화면 기능 ↔ 엔드포인트(메서드·경로)
   - 요청·응답 필드 매핑 표
   - 불일치 목록(필드 이름·타입 차이, 화면에 있으나 API에 없는 기능 등)

   불일치가 있을 때만 처리 방법을 사용자에게 확인받는다. API 선택에서 이미 확인을 받았으므로 불일치가 없으면 다시 묻지 않고 4단계로 간다. 처리 방법이 정해지지 않은 불일치는 연동 대상에서 빼고 매핑에 남긴다.
4. 연동.
   integration-builder 를 호출해 매핑대로 프론트엔드 코드를 고친다. 산출물은 코드 변경과 `_workspace/integration-build.md` 이다.
   - 호출. `api-integration:integration-builder` (skills/api-integration/agents/integration-builder.md)
   - 역할. 확정된 매핑대로 화면의 목업·하드코딩 데이터를 실제 API 호출로 바꾼다. 프로젝트에 이미 있는 API 클라이언트·데이터 페칭·타입 패턴을 따르고 새 의존성이나 추상화를 추가하지 않는다. 매핑에 없는 코드는 고치지 않는다.
   - 프롬프트에 넣을 절대경로. `_workspace/integration-map.md`, 프로젝트 루트 경로. REDO 시 `_workspace/integration-review.md` 의 수정 지시도 넣는다.
   - 출력. 수정된 프론트엔드 소스 파일, `_workspace/integration-build.md`(바꾼 파일 목록, 매핑 항목별 처리 결과, 처리하지 못한 항목과 이유).
5. 검증.
   integration-reviewer 를 호출한다. 고친 쪽과 검증하는 쪽을 나눠야 스스로 승인하는 것을 막을 수 있기 때문이다.
   - 호출. `api-integration:integration-reviewer` (skills/api-integration/agents/integration-reviewer.md)
   - 역할. 변경된 코드를 매핑과 대조해 엔드포인트·메서드·필드 매핑이 맞는지, 매핑 밖 코드를 건드리지 않았는지 확인한다. 프로젝트에 타입체크·린트·테스트 명령이 있으면 실행한다. 코드는 고치지 않는다.
   - 프롬프트에 넣을 절대경로. `_workspace/integration-map.md`, `_workspace/integration-build.md`, 프로젝트 루트 경로.
   - 출력. `_workspace/integration-review.md`
   - 판정. PASS 면 6단계로 간다. REDO 면 리포트의 수정 지시를 넣어 4단계 builder 를 재호출하고 5단계를 반복한다. 재호출은 최대 3회이며, 같은 지적이 반복되면 자동 루프로 풀리지 않는 문제이므로 상한을 넘으면 "자동 승인 한계 도달 – 수동 검토 권장" 경고와 남은 사유를 보여 주고 멈춘다. 리포트 파일이 없으면 PASS 로 보지 않고 종료한다.
6. 보고.
   선택한 API, 바꾼 파일, 판정, 재작업 횟수, 연동하지 않고 남긴 불일치 항목을 알린다.

## 경계
description 250자 제한으로 다 담지 못한 경계다.
- 코드 수정 없이 연동 범위·수정 파일만 정리하면 task-list 를 쓴다.
- 새 프로젝트 뼈대가 필요하면 project-setup 을 쓴다.
- 데이터 페칭 라이브러리 사용법 자체는 tanstack-query 를 쓴다.
- 백엔드 API가 아직 없어 새로 만들어야 하면 이 스킬을 쓰지 않는다.
