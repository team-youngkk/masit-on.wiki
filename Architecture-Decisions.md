# 아키텍처 · 기능 · 인프라 결정

> 관련 문서: [Tech Stack Decisions](Tech-Stack-Decisions), [Tech Stack Summary](Tech-Stack-Summary), [Code Convention](CodeConvention), [Business Flow](Business-Flow) · 작성 기준일: 2026-07-23

> ⚠️ **상태 표기**: 아래 항목들은 아직 확정 전인 새 영역입니다. 각 항목은 기존 스택·[MVP1 범위](Business-Flow)에 근거한 **제안(기본값)**이며, `✅ 확정` / `🟡 제안` / `🔵 향후(Post-MVP1)`로 표시합니다. `🟡` 항목은 검토 후 확정해 주세요.

---

## 요약

| # | 영역 | 제안 | 상태 |
| --- | --- | --- | --- |
| 1 | 백엔드 아키텍처 | 도메인별 레이어드 **모듈러 모놀리스** (도메인명 ✅) | 🟡 |
| 2 | 지도 API | **Kakao Local/Map** (국내 POI) | ✅ |
| 3 | AI 활용 | 맛집 추출·자연어 검색·챗봇 → **전부 Post-MVP1 확정** | 🔵 |
| 4 | AI 연동 | **Spring AI 1.1.8** + Gemini (스택만 선정, 활성화는 확장) | 🔵 |
| 5 | 챗봇 검색 | pgvector RAG + Gemini, WebSocket 스트리밍 | 🔵 |
| 6 | 데이터 검증 | DTO(Bean Validation) → Service(업무규칙) → DB(제약) 3단 | 🟡 |
| 7 | Docker Compose | 개발=인프라만 / 배포=app 포함 (범위 ✅확정) | 🟡 |
| 8 | 테스트 / Testcontainers | JUnit5 + Testcontainers(@ServiceConnection) | 🟡 |
| 9 | DB 마이그레이션 | **Flyway** (SQL 기반, 확장·스키마 버전 관리) | 🟡 |
| 10 | 임베딩 모델 + 차원 | **gemini-embedding-001 @ 1536차원** (HNSW ≤2000) — Post-MVP1 | 🔵 |
| 11 | CI/CD | **GitHub Actions** → 단일 VM + Docker Compose 배포 | ✅ |
| 12 | 캐싱 전략 | **Cache-Aside** + 키/TTL/무효화 + **on/off 토글** | 🟡 |

---

## 1. 백엔드 아키텍처 🟡

- **제안**: **도메인별 레이어드 모놀리스**(모듈러 모놀리스). 마이크로서비스 아님
- **근거**
  - [Code Convention](CodeConvention)에 이미 도메인별(Controller/Service/Repository/Entity/DTO/Exception) + `global` 공통 패키지 구조가 정의됨 → 그대로 계승
  - MVP1은 읽기 중심 단일 서비스라 MSA는 과설계(운영 복잡도·분산 트랜잭션 부담)
- **✅ 도메인(확정)**: `restaurant`(맛집), `youtuber`(유튜버), `video`(영상), `search`(검색/필터), `global`(공통 설정·응답·예외)
  - [Code Convention](CodeConvention)의 예시 도메인(`product`·`order`·`promotion`·`chatroom`)은 일반 템플릿 → 위 masit-on 실제 도메인으로 **정렬 확정**
- **경계 원칙**: n8n(추출)·Gemini·Kakao API는 **외부 연동 경계**로 분리해 어댑터/클라이언트로 감쌈 (교체 용이)

## 2. 지도 API ✅ 확정

- **결정**: **Kakao** (Local REST API + Map JS SDK)
- **근거**
  - 서비스 대상이 **서울 국내 맛집** → 국내 POI(장소) 데이터 품질이 관건. Kakao Local의 키워드 장소 검색·좌표·카테고리가 [Business Flow](Business-Flow)의 "장소 API로 맛집 검색·매칭 보조" 흐름에 가장 적합
  - 무료 티어 넉넉, 국내 위치 서비스의 사실상 표준

| 후보 | 강점 | 약점 |
| --- | --- | --- |
| **Kakao** ✅제안 | 국내 POI 최강, 키워드 장소 검색, 넉넉한 무료 티어 | 해외 데이터 약함 |
| Naver (NCP) | 지도·지오코딩 우수 | 장소 검색 API 제약, NCP 가입 필요 |
| Google Maps | 글로벌 표준 | 국내 POI 약함, 비용 |

- **용도 분리**: **좌표·장소 검색·지오코딩 = Kakao Local REST API**(서버), **지도 표시 = Kakao Map JS SDK**(프론트)
- **PostGIS와 관계**: Kakao로 얻은 좌표를 **PostGIS에 원본 저장**, 조회는 Redis GEO 캐시 (→ [Tech Stack Decisions #3](Tech-Stack-Decisions))
- **확인 필요**: 팀 보유 API 키 provider(Kakao/Naver) 유무

## 3. AI 활용 🔵 (전부 Post-MVP1 확정)

> **결정**: 아래 AI 기능 3종은 **모두 MVP1 범위 밖**으로 확정. MVP1은 필터·키워드(SQL) 검색 + 사람 검수로 진행하고, AI는 확장 단계에서 도입한다. (pgvector·Gemini·Spring AI는 스택으로만 선정해 두고 활성화는 이후)

AI를 쓰는 지점을 용도별로 구분합니다.

| 용도 | 내용 | 위치 | 상태 |
| --- | --- | --- | --- |
| **맛집 추출** | 영상 → 맛집 정보 정형화 | n8n + Gemini | 🔵 (MVP1은 사람이 검수 — [Business Flow](Business-Flow)) |
| **자연어 검색** | "강남 혼밥하기 좋은 곳" 같은 질의 → 임베딩 유사도 | Spring AI + pgvector | 🔵 |
| **챗봇** | 대화형 맛집 추천/질의응답 | Spring AI + pgvector RAG | 🔵 (아래 5번) |

- **원칙**: 추출 결과는 **구조화 출력(JSON 스키마)** 강제 → 파싱 안정성 + 벤더 락인 완화 (→ [Tech Stack Decisions #5](Tech-Stack-Decisions))
- **MVP1 경계**: 현재 [Business Flow](Business-Flow) 기준 **AI 자동 추출은 범위 밖, 검수는 사람**. AI 기능을 MVP1에 넣을지 여부 확인 필요

## 4. AI 연동 🔵 (스택 선정 완료, 활성화는 Post-MVP1)

- **제안**: **Spring AI 1.1.8** (Boot 3.5 라인) + **Gemini**
- **근거**: Boot 3.5가 지원하는 Spring AI 라인이 1.1.x (→ [Tech Stack Decisions #1](Tech-Stack-Decisions)). VectorStore·EmbeddingModel·ChatModel 추상화로 pgvector·Gemini를 표준 방식으로 연결
- **구성**
  - `spring-ai-starter-vector-store-pgvector` — 임베딩 저장·검색
  - Gemini 연동 — Spring AI의 Google/Vertex 모델 스타터
- **주의**: Gemini 연동 스타터의 아티팩트명·인증 방식(API Key vs Vertex AI)은 도입 시 최신 문서로 확인 (Spring AI 1.1.x 기준)
- **접근 분리**: 일반 엔티티=Spring Data JPA / 벡터=Spring AI VectorStore / 공간=Hibernate Spatial·네이티브 (→ 같은 PostgreSQL 커넥션 공유)

## 5. 챗봇 검색 🔵 (Post-MVP1)

- **제안**: **RAG 방식** — 사용자 질의 임베딩 → pgvector 유사도 검색 → 관련 맛집 컨텍스트 + Gemini 응답 생성
- **실시간 전달**: [Code Convention](CodeConvention)에 이미 **WebSocket(STOMP)** 인프라(`global.websocket`, `/app`·`/topic`·`/queue`)가 정의됨 → 챗봇 응답 스트리밍에 재사용 가능
- **흐름(안)**: 질의 → 임베딩 → pgvector Top-K 맛집 검색 → 프롬프트 컨텍스트 구성 → Gemini 생성 → WebSocket으로 스트리밍
- **상태**: MVP1 범위 밖. **검색은 우선 필터·키워드(SQL) 기반으로 시작**하고, 챗봇/자연어 검색은 확장 단계에서 도입 권장 (초기 과설계 방지)
- **확인 필요**: 챗봇을 MVP 포함할지, 포함 시 REST(단발) vs WebSocket(스트리밍) 중 무엇으로 시작할지

## 6. 데이터 검증 🟡

[Code Convention](CodeConvention)의 검증 원칙을 **3단 방어선**으로 구체화합니다.

| 단계 | 위치 | 담당 | 예 |
| --- | --- | --- | --- |
| 1. 형식 검증 | Request DTO | Jakarta Bean Validation (`@Valid`) | 필수값·형식·길이 |
| 2. 업무 규칙 | Service | 도메인 로직 | 중복 방지(식당명+주소, 채널 URL, YouTube URL), 노출 조건 |
| 3. 최종 무결성 | DB | 제약조건 | `UNIQUE`, FK, NOT NULL |
| 예외 처리 | `global.exception` | `@RestControllerAdvice` 공통 처리 | 검증 실패 → 공통 응답 |

- **근거**: 형식은 경계(DTO)에서 빠르게, 업무 규칙은 Service에서, 동시성·최종 무결성은 DB 제약으로 이중 보장 ([Business Flow](Business-Flow)의 중복 방지 규칙과 정합)
- **주의**: 중복 방지는 Service 검증만으로는 동시 요청에 취약 → **DB UNIQUE 제약을 반드시 병행**

## 7. Docker Compose 구성 🟡 (범위 ✅확정)

- **✅ 결정 — 환경별로 Compose 범위를 분리**
  - **개발 환경**: 인프라(`postgres`·`redis`·`n8n`)만 Compose로 띄우고, **`app`은 IDE에서 실행** (핫 리로드·디버깅 편의)
  - **배포 환경**: **`app`까지 Compose에 포함**해 전체를 함께 실행

- **서비스 구성**

| 서비스 | 이미지 | 역할 | 개발 | 배포 |
| --- | --- | --- | --- | --- |
| `postgres` | PostGIS 포함 (pgvector는 AI 착수 시 추가) | 메인 DB·공간 | ✅ | ✅ |
| `redis` | redis 또는 **valkey** | 캐시(랭킹·GEO) | ✅ | ✅ |
| `n8n` | n8nio/n8n | 추출 자동화 | ✅ | ✅ |
| `app` | (프로젝트 빌드) | Spring Boot API | ❌ (IDE 실행) | ✅ |

- **구현 방식**(택1)
  - **Compose Profiles** — `app` 서비스에 `profiles: ["deploy"]` 부여 → `docker compose up`은 인프라만, `docker compose --profile deploy up`은 앱까지. **단일 파일로 관리, 권장**
  - **파일 분리** — `docker-compose.yml`(인프라) + `docker-compose.deploy.yml`(app 추가 override)
- **개발 시 접속**: IDE의 앱은 Compose 인프라를 `localhost:{매핑포트}`로 접속 (DataSource/Redis URL을 dev 프로파일에 설정 → [11. 설정·시크릿](#11-cicd-)과 연계)
- **MVP1**: `postgis/postgis` 공식 이미지로 충분 (pgvector 불필요)
- ⚠️ **AI 착수 시 주의 — pgvector + PostGIS 동시 탑재**: 두 확장을 한 이미지에 함께 넣는 공식 단일 이미지는 없음. 그때 해결책:
  - `postgis/postgis` 이미지를 베이스로 **pgvector를 추가 설치하는 커스텀 Dockerfile** 작성, 또는
  - 두 확장을 모두 포함한 커뮤니티 이미지 사용
  - 초기화 스크립트로 `CREATE EXTENSION vector;` 추가 실행
- **볼륨**: postgres·redis·n8n 데이터 영속화 볼륨 지정

## 8. 테스트 및 Testcontainers 구성 🟡

- **제안**: **JUnit 5 + Spring Boot Test + Testcontainers**
- **근거**: 실제 PostgreSQL(pgvector·PostGIS 확장 포함)·Redis에 대해 통합 테스트 → H2 같은 인메모리 DB로는 확장·방언 차이를 못 잡음
- **구성**

| 대상 | 방식 |
| --- | --- |
| PostgreSQL | `PostgreSQLContainer` — **커스텀 이미지(pgvector+postgis)** 사용, 7번과 동일 |
| Redis | Testcontainers Redis 모듈 또는 `GenericContainer` |
| 연결 | Spring Boot 3.5 **`@ServiceConnection`**으로 컨테이너 → 데이터소스 자동 배선 |

- **테스트 우선순위**: [Code Convention](CodeConvention)의 순서 계승 (Service 로직 → 예외 → Controller/Validation → Entity → Repository 커스텀 쿼리)
- **부하 테스트는 분리**: 성능·캐싱 전후 비교는 Testcontainers가 아니라 **k6**로 별도 수행 (→ [Tech Stack Decisions #4](Tech-Stack-Decisions))
- **주의**: Testcontainers는 실행 환경에 **Docker 데몬 필요** → CI에 Docker-in-Docker 또는 호스트 Docker 소켓 설정 필요

## 9. DB 마이그레이션 🟡

- **제안**: **Flyway** (SQL 기반 버전 마이그레이션)
- **근거**
  - PostgreSQL 단일 스택이므로 DB 중립성(Liquibase의 장점)이 불필요 → **SQL 그대로 쓰는 Flyway가 단순·직관적**
  - pgvector·PostGIS **확장 설치, 인덱스(HNSW/GiST), 스키마 변경**을 버전 파일로 추적 → 재현 가능·롤포워드
  - Spring Boot가 기동 시 자동 실행 (`org.flywaydb:flyway-core` + `flyway-database-postgresql`)
- **대안**: Liquibase(XML/YAML changelog, DB 중립) — 멀티 DB가 아니므로 이점 상쇄
- **규칙**
  - `V1__init_extensions.sql`에서 `CREATE EXTENSION IF NOT EXISTS postgis;` (MVP1 필수). **pgvector 확장은 AI 착수 시점의 마이그레이션에서 추가** — 미리 설치해도 무해하나, 범위상 MVP1은 PostGIS만
  - 이후 `V2__create_restaurant.sql` … 순차 버전
  - JPA는 **`ddl-auto: validate`** (스키마 생성은 Flyway가, JPA는 검증만) — `update`/`create` 금지
- **주의**: `CREATE EXTENSION`은 권한이 필요 → 매니지드 PostgreSQL에서는 사전 프로비저닝이 필요할 수 있음

## 10. 임베딩 모델 + 차원 🔵 (Post-MVP1 — AI 검색에 종속)

> **범위 메모**: 임베딩·pgvector는 **자연어 검색/챗봇(AI) 전용**이라, 2번 결정(AI 전부 Post-MVP1)에 따라 **이 항목도 Post-MVP1**. MVP1의 PostgreSQL은 **PostGIS + 일반 테이블만** 필요하며 pgvector는 확장 착수 시 활성화. 아래는 그때 적용할 사전 결정.

- **제안**: **`gemini-embedding-001`**, 출력 **1536차원**으로 truncate
- **⚠️ 핵심 제약**: 이 모델의 **기본 출력은 3072차원**인데, **pgvector HNSW 인덱스는 최대 2000차원**만 지원 → **3072 그대로는 인덱스 불가**. 반드시 2000 이하로 축소해야 함
- **왜 1536인가**: 이 모델은 **Matryoshka** 방식이라 3072 → **1536 / 768 / 256**으로 재임베딩 없이 잘라도 품질 유지. 1536은 HNSW 한계(2000) 아래이면서 품질·저장비용 균형이 좋음

| 차원 옵션 | 저장 비용 | 품질 | HNSW 인덱스 | 비고 |
| --- | --- | --- | --- | --- |
| 3072 (기본) | 높음 | 최고 | ❌ 불가(>2000) | 인덱스 못 검 |
| **1536** ✅제안 | 중간 | 높음 | ✅ 가능 | 균형점 |
| 768 | 낮음(3072의 1/4) | 양호 | ✅ 가능 | 저장비 최적화 시 |

- **규칙**
  - pgvector 컬럼을 **`vector(1536)`**로 고정 (스키마 = 차원 확정 필요, 그래서 이 결정이 마이그레이션보다 선행)
  - **문서 임베딩과 쿼리 임베딩은 반드시 같은 모델·같은 차원** 사용
  - 임베딩 대상: 맛집명·카테고리·대표 메뉴·영상 맥락 등 검색에 쓰일 텍스트
- **대안/축소 여지**: 더 높은 차원이 꼭 필요하면 `halfvec`(반정밀, 최대 4000) 사용 여지 있으나 MVP엔 불필요
- **확인 필요**: Gemini 임베딩 연동 방식(AI Studio API Key vs Vertex AI) 및 Spring AI 1.1.x의 해당 스타터 아티팩트명은 도입 시 최신 문서로 확정

## 11. CI/CD 🟡

- **제안**: **GitHub Actions** (레포가 git 기반)
- **파이프라인(안)**

| 단계 | 내용 |
| --- | --- |
| build | Gradle 빌드 (Kotlin DSL) |
| test | JUnit5 + **Testcontainers** 통합 테스트 |
| package | 컨테이너 이미지 빌드 → 레지스트리 push (예: GHCR) |
| deploy | **단일 서버(VM)에 Docker Compose로 배포** (✅확정) |

- **✅ 배포 대상**: **단일 서버(VM) + Docker Compose**. 클라우드 VM 또는 자체 서버에서 `docker compose --profile deploy up -d`로 전체 스택 실행 (→ [7. Docker Compose](#7-docker-compose-구성--범위-확정)의 배포 프로파일과 일치)
- **배포 흐름(안)**: Actions에서 이미지 빌드·push → VM에서 최신 이미지 pull → Compose로 재기동 (SSH 또는 웹훅 트리거)
- **근거**: GitHub 호스티드 러너는 **Docker 데몬 내장** → Testcontainers(8번)가 CI에서 그대로 동작
- **주의**
  - Testcontainers가 **pgvector+PostGIS 커스텀 이미지**를 pull/build해야 함 → 캐싱으로 시간 단축 고려
  - Gemini/Kakao 키·VM 접속 키 등 시크릿은 **GitHub Actions Secrets**로 주입 (코드/로그 노출 금지)

## 12. 캐싱 전략 상세 🟡

> 이 프로젝트의 **핵심 목적(캐싱 성능 측정, k6)**에 직결되는 항목이라 별도로 상세화합니다.

- **패턴**: **Cache-Aside (Look-Aside)** — 조회 시 Redis 먼저 확인, 미스면 DB 조회 후 캐시에 채움
- **캐시 대상 · 키 · TTL · 무효화**

| 대상 | Redis 자료구조 / 키(예) | TTL | 무효화 시점 |
| --- | --- | --- | --- |
| 맛집 목록(필터+정렬+페이지) | String/Hash `rst:list:{filterHash}:{sort}:{page}` | 짧음(수 분) | 맛집 등록·수정·상태변경 |
| 방문 유튜버 랭킹 | ZSET `rank:visited` | 중간 | 영상-맛집 연결 변경 |
| 맛집 상세 | Hash `rst:detail:{id}` | 중간 | 해당 맛집 수정 |
| 위치(근접) | GEO `geo:rst` (원본은 PostGIS) | 중간 | 좌표 변경 |
| 필터 옵션(지역·카테고리·유튜버) | String `filter:options` | 김(자주 안 변함) | 옵션 데이터 변경 |

- **무효화 원칙**: 관리자 등록/수정 흐름([Business Flow](Business-Flow) 2번)에서 **관련 키를 evict**. 광범위 무효화보다 **키 네임스페이스 단위**로 정밀 삭제
- **폴백**: 캐시 미스 → **PostgreSQL/PostGIS 원본** 조회 후 캐시 적재 (→ [Tech Stack Decisions #3](Tech-Stack-Decisions)의 Redis GEO↔PostGIS 역할 분담)
- **스탬피드(stampede) 방지**: 인기 키 만료 시 동시 재계산 폭주 방지 — 조기 갱신 또는 짧은 락 고려 (MVP에선 과하면 생략, 부하 테스트로 필요성 판단)
- **워밍(warming)**: 인기 목록·랭킹을 기동/배치 시 사전 적재 (선택)
- **k6 연계**: "캐싱 ON vs OFF"로 **p95/p99·throughput 비교** → 캐싱 효과를 정량 측정하는 것이 프로젝트 목표
- **✅ 캐싱 토글**: 캐시 계층을 **설정(프로퍼티/프로파일)으로 on/off 가능**하게 구현. 예) `app.cache.enabled=true|false` → OFF면 캐시 조회·적재를 건너뛰고 DB 직접 조회. k6로 동일 시나리오를 ON/OFF 각각 돌려 비교
- **구현 유의**: 토글 지점을 한 곳(캐시 어댑터/Aspect 또는 조건부 빈)으로 모아 분기가 코드 전반에 흩어지지 않게 함

---

## 확정이 필요한 열린 질문

1. ~~**지도 API provider**~~ — ✅ 확정: **Kakao** (Local REST API + Map JS SDK)
2. ~~**AI/챗봇 MVP 포함 여부**~~ — ✅ 확정: **전부 Post-MVP1** (MVP1은 필터·키워드 검색 + 사람 검수)
3. ~~**도메인 네이밍**~~ — ✅ 확정: `restaurant` / `youtuber` / `video` / `search` / `global`
4. ~~**Docker Compose 범위**~~ — ✅ 확정: 개발=인프라만(app은 IDE) / 배포=app 포함
5. ~~**배포 대상**~~ — ✅ 확정: **단일 서버(VM) + Docker Compose** (GitHub Actions로 이미지 push → VM pull·재기동)
6. ~~**Gemini 연동 방식**~~ — ⏸️ 보류: AI가 Post-MVP1로 미뤄져 **확장 착수 시 결정** (AI Studio API Key vs Vertex AI)
7. ~~**캐싱 토글**~~ — ✅ 확정: **설정으로 on/off 가능** (`app.cache.enabled`)
