# API 명세 — 2차 확장

> [개요로 돌아가기](API-Spec) · 공통 규약은 개요 페이지 참고. 원문: `docs/05-specs/api/README.md` 4절, `docs/05-specs/api/common/second-expansion-contract.md`.

2차 확장 전용 공통 규칙: `/api/me/**`는 회원 인증, `/api/admin/**`는 ADMIN. 생성 API는 `Idempotency-Key` 헤더가 필수(24시간 보존). 최대 20개로 제한되는 목록은 페이지 없이 `{ items }`만 반환한다.

## 1. 개인 컬렉션 (WS-09)

모두 회원 `/api/me` 인증.

| 메서드/경로 | 설명 |
| --- | --- |
| `POST /api/me/collections` | 컬렉션 생성(`name` 1~50자). 회원당 20개 상한(`409`) |
| `GET /api/me/collections` | 내 컬렉션 목록(최근 수정순, 최대 20개) |
| `GET /api/me/collections/{collectionId}` | 컬렉션 + 포함 맛집 상세(페이지) |
| `PATCH /api/me/collections/{collectionId}` | 이름 변경 |
| `DELETE /api/me/collections/{collectionId}` | 삭제. `204` |
| `PUT /api/me/collections/{collectionId}/restaurants/{restaurantId}` | 맛집 추가(공개·활성 맛집만, 컬렉션당 100개 상한 `409`) |
| `DELETE /api/me/collections/{collectionId}/restaurants/{restaurantId}` | 맛집 제거. `204` |
| `GET /api/me/collection-options?restaurantId=` | 특정 맛집 기준 컬렉션별 추가 가능 상태(`AVAILABLE\|ALREADY_INCLUDED\|LIMIT_REACHED`) |

컬렉션 내 직접 순서 변경은 승인 범위가 아니므로 제공하지 않는다.

## 2. 인기 맛집 (WS-10)

| 메서드/경로 | 인증 | 설명 |
| --- | --- | --- |
| `GET /api/restaurants/popular` | 없음 | 찜 1건 이상인 공개·활성 맛집 상위 20개(`favoriteCount` 내림차순, 요청 시 실시간 집계) |

기간·정렬 옵션이나 페이지 쿼리는 제공하지 않는다.

## 3. 공개·관리자 큐레이션 (WS-11)

| 메서드/경로 | 인증 | 설명 |
| --- | --- | --- |
| `GET /api/curations` | 없음 | 게시 중(`PUBLISHED`) 큐레이션 최대 5개(메인 노출 순서) |
| `GET /api/curations/{curationId}` | 없음 | `PUBLISHED`만 조회(그 외 `404`) |
| `POST /api/admin/curations` | ADMIN | 초안 생성(`DRAFT`) |
| `GET /api/admin/curations` / `{curationId}` | ADMIN | 관리용 목록/상세(초안 포함) |
| `PATCH /api/admin/curations/{curationId}` | ADMIN | 제목·설명 수정 |
| `PUT /api/admin/curations/{curationId}/restaurants` | ADMIN | 구성 완전 교체(0~20개, 공개·활성 맛집만) |
| `PUT /api/admin/curations/{curationId}/publication` | ADMIN | 게시 상태 설정(`DRAFT\|PUBLISHED`, 최대 5개 초과 시 `409`) |
| `PUT /api/admin/curations/main-order` | ADMIN | 메인 게시 순서 완전 교체 |

## 4. 사용자 제보·신고 (WS-12)

| 메서드/경로 | 인증 | 설명 |
| --- | --- | --- |
| `POST /api/me/submissions` | 회원 | 신규 맛집/유튜버 등 제보 접수(`targetType`별 candidate) |
| `GET /api/me/submissions` / `{submissionId}` | 회원 | 내 제보 목록/상세 |
| `POST /api/me/reports` | 회원 | 신고 접수(`targetType`+`targetId`+`reportType`) |
| `GET /api/me/reports` / `{reportId}` | 회원 | 내 신고 목록/상세 |
| `GET /api/admin/submissions` / `{submissionId}` | ADMIN | 관리자 제보 검토 목록/상세 |
| `PUT /api/admin/submissions/{submissionId}/status` | ADMIN | 상태 전이(`RECEIVED→IN_REVIEW→ACCEPTED→COMPLETED` 또는 `REJECTED`) |
| `GET /api/admin/reports` / `{reportId}`, `PUT /api/admin/reports/{reportId}/status` | ADMIN | 신고 검토 동일 구조 |

제보+신고는 하루 합산 5건 제한(`429`), 동일 대상에 열려 있는 요청이 있으면 중복 생성 방지(`409`).

## 5. 사용자 알림 (WS-13)

모두 회원 `/api/me` 인증.

| 메서드/경로 | 설명 |
| --- | --- |
| `GET /api/me/notifications` | 알림 목록 + `unreadCount`(생성일 내림차순) |
| `GET /api/me/notifications/unread-count` | 정확한 미읽음 수 |
| `PUT /api/me/notifications/{notificationId}/read` | 개별 읽음 처리(멱등, `readAt`은 최초 값 유지) |
| `PUT /api/me/notifications/read-all` | 전체 읽음 처리 |

알림은 외부 생성 API가 없다. 제보/신고 상태 전이 트랜잭션에서 서버가 자동 생성하며 90일 또는 최근 200개까지만 보존한다. 알림 설정 변경·동의·해지 경로는 제공하지 않는다(필수 서비스 내 고지이므로).
