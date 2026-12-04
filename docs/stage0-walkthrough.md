# 0단계 셋업 설명서

0단계는 관리자가 셋업했다(등급 C). 대신 **모든 줄을 설명할 수 있어야 0단계가 끝난다.** 파일을 하나씩 열어 아래 설명과 맞춰 보고, 끝의 확인 질문에 답을 적어 본다.

## 1. 파일 지도

| 파일 | 하는 일 |
| --- | --- |
| `settings.gradle.kts` | 프로젝트 이름과 JDK 자동 다운로드(foojay) 플러그인. 모듈이 늘면 `include(...)`가 여기 들어간다 |
| `gradle/libs.versions.toml` | 버전 카탈로그. 모든 의존성·플러그인 버전을 한 곳에 둔다 |
| `build.gradle.kts` | 플러그인, 의존성, 컴파일·테스트·린트 설정 |
| `gradlew`, `gradle/wrapper/*` | Gradle Wrapper. 누구 컴퓨터든 같은 Gradle 9.9.3을 내려받아 쓴다 |
| `.editorconfig` | 들여쓰기·줄바꿈 규칙. ktlint와 IDE가 같이 읽는다 |
| `compose.yaml` | 로컬 개발용 MySQL |
| `.env.example` / `.env` | DB 접속 정보. `.env`는 커밋하지 않는다 |
| `src/main/resources/application.yml` | 앱 설정 |
| `src/main/kotlin/.../FinCommerceApplication.kt` | 진입점 |
| `src/test/kotlin/.../TestcontainersConfiguration.kt` | 테스트용 MySQL 컨테이너 |
| `src/test/kotlin/.../HealthEndpointTest.kt` | 첫 테스트 |
| `src/test/kotlin/.../TestFinCommerceApplication.kt` | 로컬 DB 없이 컨테이너 MySQL로 앱을 띄우는 개발용 main |
| `.github/workflows/ci.yml` | PR·main push마다 `./gradlew check` |
| `docs/adr/0001-tech-stack.md` | 왜 이 스택인지 |

## 2. build.gradle.kts

- `alias(libs.plugins.kotlin.jvm)` — Kotlin을 JVM 바이트코드로 컴파일한다. `libs.plugins.kotlin.jvm`은 카탈로그의 `kotlin-jvm` 항목이다(`-`가 `.`이 된다).
- `kotlin.spring` — Kotlin 클래스는 기본이 `final`이다. Spring은 `@Transactional` 같은 기능을 **프록시(상속한 클래스)**로 구현하므로, `@Component`·`@Transactional` 등이 붙은 클래스를 자동으로 `open`으로 만든다.
- `kotlin.jpa` — JPA 엔티티는 인자 없는 생성자가 필요하다. `@Entity` 클래스에 그 생성자를 컴파일러가 만들어 준다. 클래스를 `open`으로 만들지는 않는다.
- `allOpen { annotation("jakarta.persistence.Entity") ... }` — 그래서 엔티티·`@MappedSuperclass`·`@Embeddable`을 따로 `open`으로 만든다. `final`이면 Hibernate가 지연 로딩용 프록시(엔티티를 상속한 클래스)를 만들 수 없다.
- `spring.boot` — `bootRun`, 실행 가능한 jar(`bootJar`)를 만든다.
- `spring.dependency.management` — Spring Boot BOM으로 스타터들의 버전을 맞춰 준다. 그래서 카탈로그의 `spring-boot-starter-*`에 버전이 없다.
- `spotless` — 포맷 검사. `spotlessCheck`가 `check`에 자동으로 붙는다.
- `java.toolchain 21` — Gradle을 실행한 JDK와 상관없이 JDK 21로 컴파일한다. JDK 21이 없으면 `settings.gradle.kts`의 `foojay-resolver-convention` 플러그인이 자동으로 내려받는다.
- 의존성
  - `implementation` 컴파일·실행 모두, `runtimeOnly` 실행에만(MySQL 드라이버는 코드에서 직접 안 부른다), `testImplementation` 테스트에서만.
  - `starter-webmvc` 서블릿 기반 웹(톰캣 포함). `starter-data-jpa` JPA+Hibernate+HikariCP. `starter-validation` `@Valid`, `@NotNull`. `starter-actuator` `/actuator/health` 등 운영 엔드포인트.
  - `kotlin-reflect` Spring이 Kotlin 생성자·nullable 정보를 읽는 데 필요. `jackson-module-kotlin` JSON ↔ data class(기본값·nullable 처리).
- `-Xjsr305=strict` — 예전 JSR-305 어노테이션(`javax.annotation.Nullable` 등)을 쓰는 Java 라이브러리의 null 표시를 경고가 아니라 컴파일 에러로 다룬다. Spring 7(Boot 4)은 JSpecify(`org.jspecify.annotations.Nullable`)로 바뀌었고, Kotlin 2.x는 JSpecify를 이 플래그 없이도 엄격하게 처리한다. 즉 Spring 자체보다는 아직 JSR-305를 쓰는 다른 라이브러리를 위한 설정이다(Initializr 기본값).
- `-Xemit-jvm-type-annotations` — `List<String?>`처럼 제네릭 안쪽의 nullable 정보까지 바이트코드에 타입 어노테이션으로 남긴다. Spring이 리플렉션으로 Kotlin 코드를 읽을 때 그 정보를 쓸 수 있다.
- `allWarningsAsErrors = true` — 경고도 빌드 실패. 경고를 쌓아 두지 않으려고.
- `useJUnitPlatform()` — JUnit 5로 테스트를 돌린다.
- `spotless { kotlin { ktlint(...) } kotlinGradle { ... } }` — `src`의 `.kt`와 `.gradle.kts`를 ktlint 1.8 규칙으로 검사한다.

## 3. application.yml

- `${DB_HOST:127.0.0.1}` — 환경변수 `DB_HOST`가 있으면 그 값, 없으면 `127.0.0.1`. 비밀번호는 기본값이 비어 있어서 `.env`를 안 읽으면 접속이 실패한다(일부러).
- `jpa.open-in-view: false` — 기본값 `true`면 HTTP 요청이 끝날 때까지 DB 커넥션을 붙잡는다. 지연 로딩이 컨트롤러에서 몰래 쿼리를 날리는 것도 막으려고 끈다.
- `hibernate.ddl-auto: validate` — Hibernate가 테이블을 만들거나 바꾸지 않고, 엔티티와 테이블이 맞는지만 본다. 스키마는 마이그레이션 도구로 관리한다(1단계).
- `management.endpoints.web.exposure.include: health` — actuator 중 `health`만 HTTP로 연다.

## 4. compose.yaml / .env

- `mysql:8.4` — 8.4는 LTS(장기 지원). `latest`는 이미 9.x이고, 새 버전이 나오면 말없이 바뀌어 재현이 깨진다.
- `"127.0.0.1:${DB_PORT:-3307}:3306"` — 내 컴퓨터의 3307을 컨테이너 3306으로. `127.0.0.1:`을 붙여 같은 와이파이의 다른 기기가 접속하지 못하게 한다. 3307인 이유는 이 컴퓨터에 Homebrew MySQL이 3306을 쓰고 있어서.
- `${DB_PASSWORD:?...}` — 값이 없으면 compose가 바로 에러를 낸다. 빈 비밀번호로 뜨는 사고를 막는다.
- `volumes: mysql-data` — 컨테이너를 지워도 데이터가 남는다. 완전히 지우려면 `docker compose down -v`.
- 함정: `MYSQL_PASSWORD`·`MYSQL_ROOT_PASSWORD`는 볼륨이 비어 있을 때 **처음 한 번만** 적용된다. 나중에 `.env` 비밀번호만 바꾸면 접속이 실패한다. 바꾸려면 `docker compose down -v` 후 다시 올린다.
- `healthcheck` — `mysqladmin ping`은 서버가 응답하면 성공한다(인증 실패여도). 그래서 비밀번호를 넘기지 않는다(넘기면 `docker inspect`에 값이 보인다). `docker compose up -d --wait`는 healthy가 될 때까지 기다린다.
- 앱은 `.env`를 자동으로 읽지 않는다. `set -a; . ./.env; set +a`로 셸 환경변수로 올린 뒤 `bootRun` 한다.

## 5. 테스트

- `TestcontainersConfiguration`
  - `@TestConfiguration(proxyBeanMethods = false)` — 테스트에서만 쓰는 설정. `proxyBeanMethods = false`는 `@Bean` 메서드끼리 부를 일이 없으니 CGLIB 프록시를 만들지 말라는 뜻(빠름).
  - `@ServiceConnection` — 컨테이너의 접속 주소·계정으로 `JdbcConnectionDetails` 빈을 만든다. 이 빈이 `spring.datasource.*` 프로퍼티보다 우선한다(프로퍼티 값 자체는 그대로). 그래서 테스트는 `.env`도 compose도 필요 없다(Docker만 있으면 된다).
- `HealthEndpointTest`
  - `@SpringBootTest` 앱 전체 컨텍스트를 띄운다. `@Import(...)`로 테스트 MySQL을 붙인다. `@AutoConfigureMockMvc` 실제 포트 없이 HTTP 요청을 흉내 내는 `MockMvc`를 준다.
  - 생성자 주입 `@Autowired private val mockMvc` — Kotlin에서 테스트 클래스도 생성자로 주입받을 수 있다.
  - 확인하는 것: `/actuator/health`가 200이고 `status`가 `UP`. health에는 DB 상태가 포함되므로 **DB 연결까지** 확인된다.
- `TestFinCommerceApplication` — `./gradlew bootTestRun`으로 실행하면 compose 없이 컨테이너 MySQL로 앱이 뜬다.

## 6. CI (.github/workflows/ci.yml)

- `on: pull_request`, `push: branches: [main]` — PR마다, main에 들어갈 때마다.
- `permissions: contents: read` — 워크플로 토큰 권한을 읽기만으로 줄인다.
- `concurrency ... cancel-in-progress` — PR에 새 커밋이 오면 이전 실행을 취소한다. main push는 취소하지 않는다(머지된 커밋마다 결과를 남기려고).
- `setup-java` temurin 21, `setup-gradle` Gradle 캐시, 그리고 로컬과 같은 `./gradlew check`.
- GitHub 러너에는 Docker가 있어서 Testcontainers가 그대로 돈다.
- main 브랜치 보호(GitHub 설정, 파일 아님): PR 필수, 필수 체크 `check`(job 이름) 통과, 브랜치가 main 최신이어야 함, 강제 푸시·삭제 금지.

## 7. 내가 해 볼 것 (0단계 완료 조건)

- [ ] `./gradlew check` 직접 실행해 통과 확인
- [ ] 아무 `.kt` 파일 들여쓰기를 망가뜨리고 `check`가 실패하는지 → `./gradlew spotlessApply`로 복구
- [ ] `.env` 없이 `bootRun` 해서 어떤 에러가 나는지 보고, 왜 나는지 설명
- [ ] 브랜치를 만들어 테스트를 일부러 깨뜨린 PR을 올리고, 머지 버튼이 막히는지 확인(확인 후 PR 닫기)
- [ ] 아래 질문에 답을 적어서 관리자에게 보여 주기
- [ ] 막혔던 것 3가지 메모

## 8. 확인 질문

1. `kotlin("plugin.spring")`을 빼면 1단계에서 `@Transactional`이 어떻게 되나?
2. 테스트에 H2 대신 Testcontainers를 쓰면 무엇을 얻고 무엇을 잃나?
3. `open-in-view`를 켜 두면 운영에서 어떤 문제가 생길 수 있나?
4. `ddl-auto: update`가 운영에서 위험한 이유는?
5. compose 포트에 `127.0.0.1:`을 빼면 무엇이 달라지나?
6. 버전 카탈로그에서 `spring-boot-starter-*`에 버전이 없는데 어떻게 버전이 정해지나?
7. `runtimeOnly`와 `implementation`의 차이를, MySQL 드라이버를 예로 설명하면?
