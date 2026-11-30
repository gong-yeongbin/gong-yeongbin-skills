# 분석 제외 대상

`<대상경로>` 안의 `docs/`, `_workspace/`, 의존성, 빌드 산출물, 생성 코드, 바이너리, 로그·데이터 덤프는 대상에서 제외한다.

| 구분 | 제외 |
|---|---|
| 공통 | `.git`, `.svn`, `.idea`, `.vscode`, `vendor`, lock 파일, `*.log`, DB 덤프, 이미지, 폰트, 압축 파일 |
| Java/Kotlin | `target`, `build`, `out`, `.gradle`, `.m2`, `gradlew*`, `mvnw*`, `*.class`, `*.jar`, `*.war` |
| JS/TS | `node_modules`, `bower_components`, `dist`, `build`, `.next`, `.nuxt`, `coverage`, `*.min.js`, `*.map` |

- 폴더 이름만으로 제외하지 않는다. 빌드 설정(`package.json`, `pom.xml`, `build.gradle*` 등)이나 `.gitignore` 로 확인하고, 직접 작성한 소스나 스크립트가 있으면 대상에 포함한다.
- 빌드 설정(`pom.xml`, `*.gradle*`, `package.json`, `tsconfig*.json` 등), `gradle-wrapper.properties`, `Dockerfile`, `*.sql`, 설정 파일, 직접 작성한 셸 스크립트, CI 설정은 제외하지 않는다.
- 비밀 파일 규칙은 이 목록과 별개이며 항상 우선한다.
