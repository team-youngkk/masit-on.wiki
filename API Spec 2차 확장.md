# API 명세 — 2차 확장

> [개요](API-Spec)로 돌아가기 · Base URL/인증/공통 응답 포맷은 개요 문서를 따른다.
> 기준 문서: `docs/05-specs/api/README.md` 4절, `docs/05-specs/api/common/second-expansion-contract.md`

---

## 0. 개요

2차 확장은 개인 컬렉션, 인기 맛집, 공개·관리자 큐레이션, 사용자 제보·신고, 사용자 알림을 추가한다. `/api/me/**`는 회원 인증, `/api/admin/**`는 ADMIN 권한이 필요하다. 생성 API는 `Idempotency-Key` 헤더가 필수이며 24시간 보존한다.

## 1. 도메인 → 엔드포인트 매핑 요약

| 도메인 | 기능(Workstream) | 엔드포인트 |
| --- | --- | --- |
| 개인 컬렉션 | 컬렉션 생성·관리 (WS-09) | `POST/GET/PATCH/DELETE /api/me/collections`, `PUT/DELETE /api/me/collections/{id}/restaurants/{id}`, `GET /api/me/collection-options` |
| 인기 맛집 | 찜 기준 상위 20 (WS-10) | `GET /api/restaurants/popular` |
| 큐레이션 | 공개·관리자 큐레이션 (WS-11) | `GET /api/curations`, `GET /api/curations/{id}`, `POST/GET/PATCH /api/admin/curations`, `PUT /api/admin/curations/{id}/restaurants`, `PUT /api/admin/curations/{id}/publication`, `PUT /api/admin/curations/main-order` |
| 사용자 제보·신고 | 제보/신고 접수·관리자 검토 (WS-12) | `POST/GET /api/me/submissions`, `POST/GET /api/me/reports`, `GET/PUT /api/admin/submissions`, `GET/PUT /api/admin/reports` |
| 사용자 알림 | 알림 조회·읽음 처리 (WS-13) | `GET /api/me/notifications`, `GET /api/me/notifications/unread-count`, `PUT /api/me/notifications/{id}/read`, `PUT /api/me/notifications/read-all` |

---

# REST API

## 2. 개인 컬렉션

모두 회원 `/api/me` 인증.

### 2.1 컬렉션 생성 / 목록 / 상세 / 수정 / 삭제

- **Method & Path:** `POST /api/me/collections`, `GET /api/me/collections`, `GET /api/me/collections/{collectionId}`, `PATCH /api/me/collections/{collectionId}`, `DELETE /api/me/collections/{collectionId}`
- **설명:** 컬렉션(`name` 1~50자)을 생성·조회·이름변경·삭제한다. 목록은 최근 수정순, 회원당 20개 상한.
- **인증:** 회원 Bearer, 생성은 `Idempotency-Key` 헤더 필수
- **Response 성공:** 생성 `201 Created`, 조회 `200 OK`, 삭제 `204 No Content`.
- **Response 실패:** `409`(20개 상한 초과), `404 COLLECTION_NOT_FOUND`(본인 소유 아닌 컬렉션은 형식오류도 `404`로 통일).

### 2.2 컬렉션 내 맛집 추가 / 제거

- **Method & Path:** `PUT /api/me/collections/{collectionId}/restaurants/{restaurantId}`, `DELETE /api/me/collections/{collectionId}/restaurants/{restaurantId}`
- **설명:** 공개·활성 맛집만 추가할 수 있다. 컬렉션당 100개 상한.
- **인증:** 회원 Bearer
- **Response 성공:** 추가 `200 OK`, 제거 `204 No Content`.
- **Response 실패:** `409`(100개 상한 초과), `422 REFERENCE_NOT_PUBLIC`(비공개 맛집).

### 2.3 맛집 기준 컬렉션 옵션 조회

- **Method & Path:** `GET /api/me/collection-options?restaurantId=`
- **설명:** 특정 맛집을 기준으로 내 컬렉션별 추가 가능 상태를 조회한다.
- **인증:** 회원 Bearer
- **Response 성공** `200 OK`

```json
{
  "items": [
    {
      "collectionId": "c1a2...",
      "name": "성수동 데이트 코스",
      "status": "AVAILABLE"
    }
  ]
}
```

> `status` 값: `AVAILABLE`, `ALREADY_INCLUDED`, `LIMIT_REACHED`. 컬렉션 내 직접 순서 변경은 승인 범위가 아니므로 제공하지 않는다.

---

## 3. 인기 맛집

### 3.1 인기 맛집 조회

- **Method & Path:** `GET /api/restaurants/popular`
- **설명:** 찜 1건 이상인 공개·활성 맛집 상위 20개를 `favoriteCount` 내림차순으로 조회한다(요청 시 실시간 집계).
- **인증:** 불필요
- **Query Parameters:** 없음(기간·정렬·페이지 옵션 미제공).
- **Response 성공** `200 OK`

```json
{
  "items": [
    {
      "id": "9f5a...",
      "name": "성수동 스시집",
      "district": "성동구",
      "category": "일식",
      "favoriteCount": 42
    }
  ]
}
```

---

## 4. 공개·관리자 큐레이션

### 4.1 공개 큐레이션 목록 / 상세

- **Method & Path:** `GET /api/curations`, `GET /api/curations/{curationId}`
- **설명:** 게시 중(`PUBLISHED`) 큐레이션 최대 5개를 메인 노출 순서로 조회한다.
- **인증:** 불필요
- **Response 실패:** `404`(초안이거나 없음).

### 4.2 관리자 큐레이션 생성 / 목록 / 상세 / 수정

- **Method & Path:** `POST /api/admin/curations`, `GET /api/admin/curations`, `GET /api/admin/curations/{curationId}`, `PATCH /api/admin/curations/{curationId}`
- **설명:** 초안(`DRAFT`)을 생성하고 제목·설명을 수정한다. 관리 목록/상세는 초안도 포함한다.
- **인증:** ADMIN, 생성은 `Idempotency-Key` 필수
- **Response 성공:** 생성 `201 Created`.

### 4.3 큐레이션 구성 / 게시 상태 / 메인 순서

- **Method & Path:** `PUT /api/admin/curations/{curationId}/restaurants`, `PUT /api/admin/curations/{curationId}/publication`, `PUT /api/admin/curations/main-order`
- **설명:** 구성 맛집을 완전 교체(0~20개, 공개·활성만), 게시 상태를 설정(`DRAFT`↔`PUBLISHED`), 메인 노출 순서를 완전 교체한다.
- **인증:** ADMIN
- **Response 실패:** `409`(`PUBLISHED` 5개 초과), `422 REFERENCE_NOT_PUBLIC`.

---

## 5. 사용자 제보·신고

### 5.1 제보 접수 / 목록 / 상세

- **Method & Path:** `POST /api/me/submissions`, `GET /api/me/submissions`, `GET /api/me/submissions/{submissionId}`
- **설명:** 신규 맛집/유튜버 등 `targetType`별 candidate를 제보 접수하고 내 제보를 조회한다.
- **인증:** 회원 Bearer, 생성은 `Idempotency-Key` 필수
- **Response 성공:** 접수 `201 Created`, 상태값 `RECEIVED`.
- **Response 실패:** `429`(제보+신고 합산 하루 5건 제한), `409`(동일 대상 열린 요청 중복).

### 5.2 신고 접수 / 목록 / 상세

- **Method & Path:** `POST /api/me/reports`, `GET /api/me/reports`, `GET /api/me/reports/{reportId}`
- **설명:** `targetType`+`targetId`+`reportType`으로 신고를 접수하고 내 신고를 조회한다.
- **인증:** 회원 Bearer
- **Response 실패:** 5.1과 동일한 빈도·중복 제한 공유.

### 5.3 관리자 제보·신고 검토

- **Method & Path:** `GET /api/admin/submissions`, `GET /api/admin/submissions/{submissionId}`, `PUT /api/admin/submissions/{submissionId}/status`, `GET /api/admin/reports`, `GET /api/admin/reports/{reportId}`, `PUT /api/admin/reports/{reportId}/status`
- **설명:** 관리자가 제보·신고를 검토하고 상태를 전이한다(`RECEIVED → IN_REVIEW → ACCEPTED → COMPLETED` 또는 `REJECTED`).
- **인증:** ADMIN
- **Response 실패:** `409`(허용되지 않은 상태 전이).

---

## 6. 사용자 알림

모두 회원 `/api/me` 인증.

### 6.1 알림 목록 / 미읽음 수 조회

- **Method & Path:** `GET /api/me/notifications`, `GET /api/me/notifications/unread-count`
- **설명:** 알림 목록(생성일 내림차순) + `unreadCount`, 정확한 미읽음 수를 조회한다.
- **인증:** 회원 Bearer
- **Response 성공** `200 OK`

```json
{
  "items": [
    {
      "id": "n1a2...",
      "type": "SUBMISSION_STATUS_CHANGED",
      "message": "제보가 반영되었습니다.",
      "readAt": null,
      "createdAt": "2026-08-10T09:00:00Z"
    }
  ],
  "unreadCount": 1
}
```

### 6.2 읽음 처리

- **Method & Path:** `PUT /api/me/notifications/{notificationId}/read`, `PUT /api/me/notifications/read-all`
- **설명:** 개별 또는 전체 알림을 읽음 처리한다(멱등, `readAt`은 최초 값 유지).
- **인증:** 회원 Bearer
- **Response 성공** `200 OK` 또는 `204 No Content`.

> 알림은 외부 생성 API가 없다. 제보/신고 상태 전이 트랜잭션에서 서버가 자동 생성하며 90일 또는 최근 200개까지만 보존한다. 알림 설정 변경·동의·해지 경로는 제공하지 않는다(필수 서비스 내 고지이므로).

---

## 7. 상태값 / Enum 정리

| 엔티티.필드 | 값 | 비고 |
| --- | --- | --- |
| `collection-option.status` | `AVAILABLE`, `ALREADY_INCLUDED`, `LIMIT_REACHED` |  |
| `curation.publicationStatus` | `DRAFT`, `PUBLISHED` | `PUBLISHED` 최대 5개 |
| `submission.status` / `report.status` | `RECEIVED`, `IN_REVIEW`, `ACCEPTED`, `COMPLETED`, `REJECTED` |  |

## 8. 비즈니스 에러 코드 정리

| code | 상태 | 의미 |
| --- | --- | --- |
| `COLLECTION_NOT_FOUND` | 404 | 컬렉션 없음/본인 소유 아님 |
| `REFERENCE_NOT_PUBLIC` | 422 | 비공개 맛집을 컬렉션/큐레이션에 추가 시도 |

> HTTP 상태로 의미가 충분한 일반 오류(429 포함)는 [공통 응답 포맷](API-Spec#3-공통-응답-포맷)의 매핑을 따른다.
