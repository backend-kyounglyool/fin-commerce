# 0001. 기술 스택과 저장소 기본 구성

- 상태: 채택
- 날짜: 2026-12-04

## 맥락

채용 공고 백엔드 필수 요건 1위가 Kotlin/Java + Spring이고, 이력에는 Spring 경험이 짧다. 원장·동시성·주문 흐름을 직접 구현하며 배우는 것이 목표라 익숙함보다 공고 적합성과 학습 가치를 우선한다.

## 결정

| 항목 | 선택 | 버린 대안 | 이유 |
| --- | --- | --- | --- |
| 언어 | Kotlin 2.4, JDK 21 | Java 21 | 공고에서 Kotlin 비중이 늘고, null 안전성이 금액·상태 코드 실수를 줄인다 |
| 프레임워크 | Spring Boot 4.2 | Ktor | 공고 대부분이 Spring, 트랜잭션·JPA 생태계 |
| 빌드 | Gradle Kotlin DSL + 버전 카탈로그 | Groovy DSL, Maven | 타입 안전한 빌드 스크립트, 버전을 한 파일에서 관리 |
| DB | MySQL 8.4 (LTS) | PostgreSQL | 국내 공고 빈도, 락·격리 수준 학습 자료가 많음 |
| 테스트 DB | Testcontainers MySQL | H2, 로컬 compose DB | 운영과 같은 엔진으로 테스트, 로컬 상태와 무관하게 재현 |
| 린트 | Spotless + ktlint 1.8 | ktlint-gradle, detekt | ktlint-gradle 14.2가 Kotlin 2.4 빌드 스크립트를 파싱하지 못함(2026-12-04 확인). detekt는 규칙이 많아 1단계 이후 검토 |
| CI | GitHub Actions `./gradlew check` | 없음 | 로컬과 같은 명령 하나로 린트+테스트 |

## 결과

- `./gradlew check` 하나가 통과 기준이다. main은 PR과 check 통과 없이 머지할 수 없다.
- 로컬 MySQL은 127.0.0.1:3307에만 연다(로컬에 3306 MySQL이 따로 있어서).
- 비밀번호는 `.env`에만 두고 커밋하지 않는다. `.env.example`만 커밋한다.
- `ddl-auto: validate` — 스키마는 1단계에서 마이그레이션 도구(Flyway 예정)로 만든다.
