# 아키텍처 결정 기록 (ADR)

> 기준 문서: [ADR 인덱스](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/adr-index.md), [기술 정책](https://github.com/team-youngkk/masit-on/blob/develop/docs/06-architecture/technology-policy.md), [ADR 백로그](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/adr-backlog.md) · [Requirements](Requirements) · [API Spec](API-Spec) · [Code Convention](CodeConvention)
> 이 페이지는 `develop` 브랜치의 ADR 인덱스를 요약한다. 이 문서와 원문이 다르면 원문이 우선한다. 버전 고정·업그레이드 정책은 기술 정책 문서를, 아직 결정되지 않은 항목은 ADR 백로그를 따른다.

모든 항목은 **Accepted**(현재 유효) 아니면 **Superseded**(다른 ADR로 대체)다. 초기 기획 단계의 제안·검토 중 표기는 쓰지 않는다 — 확정 전 요구사항은 구현에 반영하지 않는다는 원칙에 따라, 이 저장소의 ADR은 팀이 승인한 뒤에만 문서화한다.

## 1. 언어·빌드·백엔드 프레임워크

| ADR | 결정 | 상태 |
| --- | --- | --- |
| [ADR-LANG-001](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/platform/lang-001-java-21-runtime.md) | Java 21 (JDK 21.0.12 LTS) 런타임 기준 | Accepted |
| [ADR-BUILD-001](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/platform/build-001-gradle-groovy.md) | Gradle 8.14.3 + Groovy DSL, 단일 모듈 빌드 | Accepted |
| [ADR-FRAME-001](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/platform/frame-001-spring-boot.md) | Spring Boot 4.1.0 + Spring Security 7.1.0 BOM | Accepted |

## 2. 프론트엔드

| ADR | 결정 | 상태 |
| --- | --- | --- |
| [ADR-WEB-001](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/platform/web-001-frontend-platform.md) | Node.js 24.18.0, Next.js 16.2.11 App Router, TypeScript 7.0.2 | Accepted |
| [ADR-WEB-002](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/platform/web-002-data-state.md) | 데이터·상태 책임 분리 — Server Components `fetch`, TanStack Query, URL Query Parameter, `useState` | Accepted |
| [ADR-WEB-003](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/platform/web-003-routing-boundary.md) | 웹 화면·API·운영 경로 경계 | Superseded — ADR-WEB-006이 전체 경계를 대체 |
| [ADR-WEB-004](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/platform/web-004-supported-browser-matrix.md) | 지원 브라우저 매트릭스(PC Chrome·Edge, Android Chrome, 화면 폭 5종) | Accepted |
| [ADR-WEB-005](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/platform/web-005-application-port-binding.md) | 운영 애플리케이션 포트 loopback 바인딩 | Accepted |
| [ADR-WEB-006](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/platform/web-006-unified-login-rbac-route.md) | 통합 로그인과 역할 기반(RBAC) 관리자 화면 진입, `/api`·`/internal` 경계 | Accepted |

## 3. 백엔드 아키텍처

| ADR | 결정 | 상태 |
| --- | --- | --- |
| [ADR-ARCH-001](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/architecture/arch-001-domain-monolith.md) | 단일 모듈 도메인 중심 계층형 모놀리스 | Accepted |
| [ADR-ARCH-002](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/architecture/arch-002-external-ports-adapters.md) | 외부 연동 Port/Adapter 경계 | Accepted |
| [ADR-ARCH-005](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/architecture/arch-005-natural-language-filter-interpretation.md) | 자연어 조건 해석(P1 규칙·사전)과 기존 필터 조회 경계 분리 | Accepted |

루트 패키지 `com.masiton`, 최상위 도메인 `restaurant`/`creator`/`video`/`visit`/`orchestration`/`security`/`common`. Domain은 Spring·JPA·제공자 SDK에 의존하지 않고, Application은 자신이 소유한 `port.out`만 호출한다. 상세는 [패키지 구조](https://github.com/team-youngkk/masit-on/blob/develop/docs/06-architecture/package-structure.md), [의존성 규칙](https://github.com/team-youngkk/masit-on/blob/develop/docs/06-architecture/dependency-rules.md).

## 4. 데이터

| ADR | 결정 | 상태 |
| --- | --- | --- |
| [ADR-DATA-001](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/data/data-001-postgresql.md) | PostgreSQL 17.10 주 데이터베이스 | Accepted |
| [ADR-DATA-002](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/data/data-002-database-placement.md) | 개발 Docker와 운영 Amazon RDS 분리 | Accepted |
| [ADR-DATA-003](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/data/data-003-spring-data-jpa.md) | Spring Data JPA 기본 데이터 접근 | Accepted |
| [ADR-DATA-004](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/data/data-004-flyway.md) | Flyway 12.4.0 스키마 마이그레이션 | Accepted |
| [ADR-DATA-005](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/data/data-005-redis-refresh-token.md) | Redis 관리자 Refresh Token 저장소 | Superseded — ADR-AUTH-007이 통합 세션 저장으로 대체 |
| [ADR-DATA-007](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/data/data-007-uuid-v4-identifiers.md) | 애플리케이션 생성 UUID v4 내부 식별자(외부 계약은 불투명 문자열) | Accepted |
| [ADR-DATA-008](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/data/data-008-publication-lifecycle-soft-delete.md) | 공개 상태(`publicationStatus`)와 논리 삭제(`lifecycleStatus`) 생명주기 분리 | Accepted |
| [ADR-DATA-009](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/data/data-009-pre-release-migration-consolidation.md) | 운영 배포 전 마이그레이션 통합 범위(1회 한정) | Accepted |
| [ADR-DATA-010](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/data/data-010-recent-view-retention-cleanup.md) | 최근 본 맛집 보존 기간 정리 실행(Spring Scheduler) | Accepted |
| [ADR-DATA-011](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/data/data-011-popular-restaurant-request-time-aggregation.md) | 인기 맛집 요청 시점 실시간 집계(사전 배치 없음) | Accepted |
| [ADR-DATA-012](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/data/data-012-second-expansion-retention-cleanup.md) | 2차 확장(제보·신고·알림) 보존 정책 정리 실행 | Accepted |

트랜잭션은 Application Service의 public 메서드에서 시작하고 조회는 `@Transactional(readOnly = true)`, OSIV 비활성화, `ddl-auto=validate`다. **PostGIS·pgvector·임베딩·챗봇은 이 프로젝트의 계약이 아니다** — 지도·좌표는 WGS84 십진수 컬럼만 사용하고([공통 계약](API-Spec#3-공통-응답-포맷)), 자연어 검색은 규칙 기반 P1 해석(ADR-ARCH-005)만 쓴다.

## 5. 인증·보안

| ADR | 결정 | 상태 |
| --- | --- | --- |
| [ADR-AUTH-001](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/security/auth-001-spring-security-jwt.md) | 관리자 Spring Security JWT 인증·인가 | Superseded — ADR-AUTH-007이 대체 |
| [ADR-AUTH-002](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/security/auth-002-member-jwt-refresh-token.md) | 회원 JWT와 Refresh Token | Superseded — ADR-AUTH-007이 대체 |
| [ADR-AUTH-003](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/security/auth-003-confirmation-token.md) | 관리자 등록 확인 Token(SHA-256 해시, JSONB Snapshot)의 저장·소비·재시도 | Accepted |
| [ADR-AUTH-005](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/security/auth-005-member-action-mail-outbox.md) | 회원 Action 메일(AES-GCM 암호화) 신뢰성 전달 — Outbox 패턴 | Accepted |
| [ADR-AUTH-006](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/security/auth-006-cookie-origin-defense.md) | 쿠키 기반 Refresh·Logout Origin 방어 | Accepted |
| [ADR-AUTH-007](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/security/auth-007-unified-account-rbac-session.md) | **통합 계정 RBAC와 세션** — `member_account.role`(MEMBER/ADMIN) 단일 원장, JWT(RS256) + Redis 8.8 Refresh Token | Accepted |
| [ADR-SEC-001](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/security/sec-001-secrets-workload-identity.md) | 비밀정보 관리 — AWS Parameter Store, KMS, IAM Role, GitHub OIDC | Accepted |

인증·인가 아키텍처는 ADR-AUTH-001·002·005(초기 관리자 전용 JWT/회원 JWT)에서 ADR-AUTH-007(통합 계정·역할 기반 세션)로 수렴했다 — 회원과 관리자가 같은 로그인 API를 쓰고 서버가 `role`로 권한을 결정한다. 상세는 [보안 경계](https://github.com/team-youngkk/masit-on/blob/develop/docs/06-architecture/security-boundary.md).

## 6. 외부 연동

| ADR | 결정 | 상태 |
| --- | --- | --- |
| [ADR-EXT-001](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/integration/ext-001-reference-verification.md) | 관리자 외부 기준정보 확인 — Kakao Local REST API V2, YouTube Data API v3 | Accepted |
| [ADR-AI-001](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/integration/ai-001-video-extraction-candidate-boundary.md) | AI 영상 추출 후보 경계와 제공자 — Gemini Free Tier 전용, `gemini-3.5-flash-lite` | Accepted |
| [ADR-EXT-003](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/integration/ext-003-ai-extraction-async-reliability.md) | AI 추출 비동기 작업과 단일 EC2 복구 경계(PostgreSQL lease, 내부 Worker) | Accepted |
| [ADR-ROUTE-001](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/integration/route-001-kakao-mobility-course-routing.md) | Kakao Mobility `/v1/directions` 자동차 경로와 코스 결과 경계 | Accepted |
| [ADR-MAP-001](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/integration/map-001-map-bounds-search.md) | Kakao Maps JavaScript API V3 지도 표시와 뷰포트 비종속(필터 기반) 마커 조회 | Accepted |
| [ADR-NOTIFY-002](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/integration/notify-002-in-app-notification-reliability.md) | 서비스 내 사용자 알림의 단일 트랜잭션 저장 신뢰성 경계 | Accepted |

외부 호출 중에는 DB 트랜잭션을 열지 않고, 실패 시 핵심 Entity 저장 0건을 보장한다. 3차 확장 AI·Mobility는 모두 공급자 Free Tier에서만 사용하며 유료 호출을 금지한다(자세한 수치는 [3차 확장 요구사항](Requirements-3차-확장) 비기능 요구사항 참고).

## 7. 품질·테스트

| ADR | 결정 | 상태 |
| --- | --- | --- |
| [ADR-TEST-001](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/quality/test-001-automation-strategy.md) | 계층별 자동화 테스트 — JUnit 5, Mockito, Spring Boot Test, Testcontainers 2.0.5, WireMock | Accepted |
| [ADR-OBS-001](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/quality/obs-001-logging-observability.md) | 애플리케이션 로그·운영 관측 — SLF4J, Logback, Actuator, CloudWatch | Accepted |
| [ADR-PERF-001](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/quality/perf-001-k6-load-testing.md) | k6 v2.1.0 부하 테스트 도구와 GitHub Actions `workflow_dispatch` 실행 체계 | Accepted |
| [ADR-PERF-002](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/quality/perf-002-operational-participant-load-testing.md) | 검증 참여자 전용 운영 직접 부하 검증 예외(이슈 #190, 일회성) | Accepted |
| [ADR-PERF-003](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/quality/perf-003-isolated-performance-terraform.md) | 격리 성능 검증 환경 Terraform + S3 backend + DynamoDB locking(이슈 #207) | Accepted |

## 8. 플랫폼·배포·Git

| ADR | 결정 | 상태 |
| --- | --- | --- |
| [ADR-RUNTIME-001](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/platform/runtime-001-docker.md) | Docker 기반 실행 환경(개발·테스트·배포 산출물 공통) | Accepted |
| [ADR-CI-001](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/platform/ci-001-github-actions-quality-gate.md) | GitHub Actions 빌드·테스트 품질 게이트 | Accepted |
| [ADR-GIT-001](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/platform/git-001-branch-merge-strategy.md) | 브랜치 병합 방식(GitHub ruleset — Squash/Merge Commit)과 역동기화 정책 | Accepted |
| [ADR-DEPLOY-001](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/platform/deploy-001-release-sequencing.md) | 단계별 로컬 검증과 최종 AWS 배포 순서 | Superseded — ADR-DEPLOY-002가 대체 |
| [ADR-DEPLOY-002](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/platform/deploy-002-validation-deployment-before-expansion.md) | 초기 운영 배포 선행과 확장 단계별 인프라 반영(M2) | Accepted |
| [ADR-DEPLOY-003](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/platform/deploy-003-validation-cookie-session.md) | 검증 참여자 제한 공개 쿠키 세션(Nginx `auth_request`) | Superseded — ADR-DEPLOY-004가 gate 범위를 대체 |
| [ADR-DEPLOY-004](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/platform/deploy-004-public-api-validation-gate-boundary.md) | 비관리자 공개 API 검증 세션 gate 경계(정식 공개 전) | Accepted |
| [ADR-DEPLOY-005](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/platform/deploy-005-asg-blue-green-rollout.md) | ASG 기반 Blue-Green 운영 배포(ALB, ASG, CodeDeploy, Redis, GitHub Actions) | Accepted |

MVP는 로컬 Docker Compose 통합까지이며 AWS 배포는 하지 않는다(ADR-DEPLOY-001 폐기 후 ADR-DEPLOY-002가 "초기 운영 배포 선행" 순서를 정의). 배포 고도화(ASG Blue-Green)는 ADR-DEPLOY-005로 기준만 확정했고 실제 운영 전환은 별도 runbook·승인·리허설을 거친다.

## Superseded 결정의 대체 흐름

| 폐기된 결정 | 대체한 결정 | 이유 |
| --- | --- | --- |
| ADR-WEB-003 | ADR-WEB-006 | 통합 로그인 도입으로 라우팅 경계 전체 재정의 |
| ADR-AUTH-001, ADR-AUTH-002 | ADR-AUTH-007 | 회원·관리자 인증을 `member_account` 단일 원장·통합 세션으로 통합 |
| ADR-DATA-005 | ADR-AUTH-007 | Refresh Token Redis 저장이 통합 세션 저장 방식에 흡수 |
| ADR-DEPLOY-001 | ADR-DEPLOY-002 | 배포 순서를 "초기 운영 배포 선행 + 확장 단계별 인프라 반영"으로 재정의 |
| ADR-DEPLOY-003 | ADR-DEPLOY-004 | 검증 세션 gate 범위를 비관리자 공개 API 경계로 재정의 |

## 문서 갱신 절차

ADR을 추가·변경할 때는 다음을 함께 갱신한다.

1. 새 ADR 문서를 `docs/07-adr/<영역>/`에 작성하고 상태를 `Accepted`로 확정한다.
2. [ADR 인덱스](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/adr-index.md)와 [ADR 추적표](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/adr-traceability.md)에 반영한다.
3. 기존 결정을 대체하면 그 ADR의 상태를 `Superseded`로 바꾸고 대체 관계를 명시한다.
4. 이 Wiki 페이지를 같은 내용으로 동기화한다.
