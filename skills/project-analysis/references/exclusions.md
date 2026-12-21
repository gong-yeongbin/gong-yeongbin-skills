# 분석 제외 대상

`<대상경로>` 안의 `docs/`, `_workspace/`, 의존성, 빌드 산출물, 생성 코드, 바이너리, 로그·데이터 덤프는 대상에서 제외한다.

| 구분 | 제외 |
|---|---|
| 공통 | `.git`, `.svn`, `.idea`, `.vscode`, `vendor`, lock 파일, `*.log`, DB 덤프, 이미지, 폰트, 압축 파일 |
| Java/Kotlin | `target`, `build`, `out`, `.gradle`, `.m2`, `gradlew*`, `mvnw*`, `*.class`, `*.jar`, `*.war` |
| JS/TS | `node_modules`, `bower_components`, `dist`, `build`, `.next`, `.nuxt`, `.output`, `.svelte-kit`, `.angular`, `.astro`, `.vite`, `.turbo`, `.parcel-cache`, `.expo`, `coverage`, `*.min.js`, `*.map` |
| Python | `__pycache__`, `*.pyc`, `.venv`, `venv`, `env`, `.tox`, `.nox`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`, `*.egg-info`, `.eggs`, `dist`, `build`, `htmlcov`, `.ipynb_checkpoints` |
| Go | `bin`, `vendor`(`go.mod` 의 `vendor` 디렉터리) |
| Rust | `target` |
| C#/.NET | `bin`, `obj`, `packages`, `*.dll`, `*.exe`, `*.pdb`, `*.nupkg` |
| PHP | `vendor`, `var/cache`, `bootstrap/cache`, `storage/framework` |
| Ruby | `vendor/bundle`, `.bundle`, `tmp`, `log`, `public/assets`, `public/packs` |
| Swift/iOS | `.build`, `DerivedData`, `Pods`, `Carthage/Build`, `*.xcarchive`, `*.ipa` |
| Android | `.gradle`, `build`, `.cxx`, `*.apk`, `*.aab` |
| Dart/Flutter | `.dart_tool`, `build`, `.flutter-plugins*`, `.pub-cache` |
| C/C++ | `build`, `cmake-build-*`, `CMakeFiles`, `*.o`, `*.obj`, `*.a`, `*.so`, `*.dylib`, `*.lib` |
| Scala/Elixir | `target`, `project/target`, `.bloop`, `.metals`, `_build`, `deps` |

- 폴더 이름만으로 제외하지 않는다. 빌드 설정(`package.json`, `pom.xml`, `build.gradle*`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `*.csproj` 등)이나 `.gitignore` 로 확인하고, 직접 작성한 소스나 스크립트가 있으면 대상에 포함한다.
- 빌드 설정(`pom.xml`, `*.gradle*`, `package.json`, `tsconfig*.json`, `pyproject.toml`, `setup.py`, `requirements*.txt`, `go.mod`, `Cargo.toml`, `*.csproj`, `*.sln`, `composer.json`, `Gemfile`, `Package.swift`, `Podfile`, `pubspec.yaml`, `CMakeLists.txt`, `Makefile`, `build.sbt`, `mix.exs` 등), `gradle-wrapper.properties`, `Dockerfile`, `*.sql`, 설정 파일, 직접 작성한 셸 스크립트, CI 설정은 제외하지 않는다.
- 아래 "비밀 파일" 규칙은 이 목록과 별개이며 항상 우선한다.

## 비밀 파일

다음 파일과 디렉터리는 열지 않고, `Grep`·`Glob` 검색 대상에서도 뺀다.

- `.env*`(`.env.example` 같은 예시 파일 포함)
- 자격 증명 파일: `credentials*`, `*.pem`, `*.key`, `*.p12`, `*.jks`, `*.keystore`, `.npmrc` 등
- 비밀 저장 디렉터리

코드나 설정에서 비밀 값(토큰, 비밀번호, 키, 접속 정보)을 보면 문서와 리포트에 옮겨 적지 않는다. 환경변수는 이름만 적고 값은 확인하지 않는다.
