# API 명세 — 1차 확장

> [개요](API-Spec)로 돌아가기 · Base URL/인증/공통 응답 포맷은 개요 문서를 따른다.
> 기준 문서: `docs/05-specs/api/README.md` 3절, `docs/02-analysis/first-expansion-workstreams.md`

---

## 0. 개요

1차 확장은 회원 개념(가입·이메일 인증·비밀번호 재설정·탈퇴)을 도입하고, 회원 전용 개인화 기능(찜·최근 본 맛집), 지도 탐색, 유튜버 상세를 더한다. 로그인/재발급/로그아웃/현재사용자 4개 엔드포인트는 [MVP](API-Spec-MVP)와 공유한다(관리자도 동일 엔드포인트 사용).

## 1. 도메인 → 엔드포인트 매핑 요약

| 도메인 | 기능(Workstream) | 엔드포인트 |
| --- | --- | --- |
| 회원 가입·인증 | 가입/이메일인증/비밀번호재설정/탈퇴 (WS-05) | `POST /api/auth/registrations`, `POST /api/auth/email-verifications`, `POST /api/auth/email-verifications/resend`, `POST /api/auth/password-resets/requests`, `POST /api/auth/password-resets/confirmations`, `DELETE /api/me` |
| 개인 맛집 관리 | 찜·최근 본 맛집 (WS-06) | `PUT/DELETE/GET /api/me/favorites/{restaurantId}`, `GET /api/me/favorites`, `GET /api/me/recent-restaurants`, `DELETE /api/me/recent-restaurants/{restaurantId}` |
| 지도 탐색 | 지도 표시용 좌표 목록 (WS-07) | `GET /api/restaurants/map-points` |
| 유튜버 상세 | 유튜버 표시정보·방문 맛집·근거 영상 (WS-08) | `GET /api/creators/{creatorId}`, `GET /api/creators/{creatorId}/restaurants`, `GET /api/creators/{creatorId}/videos` |

---

# REST API

## 2. 회원 가입·인증

### 2.1 회원가입

- **Method & Path:** `POST /api/auth/registrations`
- **설명:** 이메일+비밀번호로 회원가입을 접수한다.
- **인증:** 불필요
- **Request Body**

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `email` | string | Y | 로그인 이메일(unique) |
| `password` | string | Y | 비밀번호 |

- **Response 성공** `202 Accepted` — 접수 응답. role은 입력받지 않으며 항상 `MEMBER`로 생성한다.
- **Response 실패:** `400 MISSING_REQUIRED_FIELD`, `409 DUPLICATE_MEMBER_EMAIL`.

### 2.2 이메일 인증

- **Method & Path:** `POST /api/auth/email-verifications`
- **설명:** 8자리 인증 코드로 계정을 활성화한다.
- **인증:** 불필요
- **Response 성공** `204 No Content`.
- **Response 실패:** `400 INVALID_FIELD_VALUE`(코드 불일치/만료).

### 2.3 인증 메일 재발송

- **Method & Path:** `POST /api/auth/email-verifications/resend`
- **설명:** 인증 메일을 재발송 접수한다.
- **인증:** 불필요
- **Response 성공** `202 Accepted`.

### 2.4 비밀번호 재설정 요청 / 확인

- **Method & Path:** `POST /api/auth/password-resets/requests`, `POST /api/auth/password-resets/confirmations`
- **설명:** 재설정 메일을 요청하고, Token+새 비밀번호로 재설정을 확정한다. 확정 시 전 세션을 폐기한다.
- **인증:** 불필요(확인 단계는 Token)
- **Response 성공:** 요청 `202 Accepted`, 확인 `204 No Content`.
- **Response 실패:** `400 INVALID_CONFIRMATION_TOKEN`(만료·불일치).

### 2.5 회원 탈퇴

- **Method & Path:** `DELETE /api/me`
- **설명:** 본인 탈퇴를 접수한다(개인정보·찜·최근기록 정리 예약).
- **인증:** 회원 Bearer
- **Response 성공** `202 Accepted`.
- **Response 실패:** `401 AUTHENTICATION_REQUIRED`.

> 로그인(`POST /api/auth/tokens`)·재발급·로그아웃·현재사용자(`GET /api/me`)는 [MVP 5절](API-Spec-MVP#5-인증-관리자-접근용-통합-로그인)과 동일 엔드포인트를 회원도 공유한다.

---

## 3. 개인 맛집 관리 — 찜 · 최근 본 맛집

모두 회원 Bearer 필수.

### 3.1 찜 추가 / 해제 / 상태 조회

- **Method & Path:** `PUT /api/me/favorites/{restaurantId}`, `DELETE /api/me/favorites/{restaurantId}`, `GET /api/me/favorites/{restaurantId}`
- **설명:** 특정 맛집의 찜 상태를 추가·해제·조회한다.
- **인증:** 회원 Bearer
- **Response 성공** `200 OK`

```json
{
  "restaurantId": "9f5a...",
  "favorited": true
}
```

- **Response 실패:** `404 RESTAURANT_NOT_FOUND`.

### 3.2 찜 목록 조회

- **Method & Path:** `GET /api/me/favorites`
- **설명:** 내 찜 목록을 `favoritedAt` 내림차순으로 조회한다.
- **인증:** 회원 Bearer
- **Response 성공** `200 OK`

```json
{
  "items": [
    {
      "restaurant": {
        "id": "9f5a...",
        "name": "성수동 스시집",
        "district": "성동구",
        "category": "일식"
      },
      "favoritedAt": "2026-08-01T09:00:00Z"
    }
  ],
  "page": {
    "number": 1,
    "size": 20,
    "totalElements": 1,
    "totalPages": 1,
    "hasNext": false
  }
}
```

### 3.3 최근 본 맛집 조회 / 삭제

- **Method & Path:** `GET /api/me/recent-restaurants`, `DELETE /api/me/recent-restaurants/{restaurantId}`
- **설명:** 최근 본 맛집(최신 50개·30일 이내)을 조회하거나 개별 기록을 삭제한다.
- **인증:** 회원 Bearer
- **Response 성공:** 조회 `200 OK`(3.2와 동일 형태, `lastViewedAt` 내림차순), 삭제 `204 No Content`(멱등).

> 최근 본 맛집 기록 생성은 별도 공개 API가 없다. [맛집 상세 조회](API-Spec-MVP#4-맛집-상세)를 회원 Bearer로 성공 호출하면 서버 내부 부수효과로만 upsert된다. 컬렉션 직접 순서 변경처럼 승인 범위 밖 기능은 경로를 제공하지 않는다.

---

## 4. 지도 탐색

### 4.1 지도 좌표 목록 조회

- **Method & Path:** `GET /api/restaurants/map-points`
- **설명:** 기존 목록 필터(검색어/자치구/카테고리/유튜버)로 지도 표시용 좌표 목록을 조회한다.
- **인증:** 불필요
- **Query Parameters:** `query`, `district`, `category`, `creatorId` (뷰포트 bounds 미지원)
- **Response 성공** `200 OK`

```json
{
  "resultStatus": "AVAILABLE",
  "limit": 200,
  "items": [
    {
      "id": "9f5a...",
      "name": "성수동 스시집",
      "category": "일식",
      "addressSummary": "서울특별시 성동구",
      "coordinate": {
        "latitude": 37.544512,
        "longitude": 127.055991
      }
    }
  ]
}
```

- **Response 실패:** `400 INVALID_FIELD_VALUE`, `429`(초당 4회 rate limit 초과).

> `resultStatus`가 `TOO_MANY_RESULTS`이면 `items`는 비어 있고 필터를 좁혀야 함을 뜻한다. 뷰포트·현재위치·반경은 요청/응답 어디에도 포함하지 않는다.

---

## 5. 유튜버 상세

맛집 상세와 달리 1차 확장 범위다. 모두 인증 없음.

### 5.1 유튜버 상세 조회

- **Method & Path:** `GET /api/creators/{creatorId}`
- **설명:** 저장된 채널 표시정보를 조회한다.
- **인증:** 불필요
- **Response 성공** `200 OK`

```json
{
  "id": "b7e1...",
  "channelName": "성수맛집TV",
  "profileImageUrl": "https://.../channel.jpg",
  "description": "성수동 맛집 전문",
  "handle": "@sungsoo",
  "channelUrl": "https://youtube.com/@sungsoo"
}
```

### 5.2 유튜버 방문 맛집 목록

- **Method & Path:** `GET /api/creators/{creatorId}/restaurants`
- **설명:** 이 유튜버가 방문한 맛집을 최신 유효 관계순으로 조회한다(페이지).
- **인증:** 불필요

### 5.3 유튜버 근거 영상 목록

- **Method & Path:** `GET /api/creators/{creatorId}/videos`
- **설명:** 근거 영상 목록을 조회한다(페이지).
- **인증:** 불필요

- **Response 실패(5.1~5.3 공통):** `404 CREATOR_NOT_FOUND` — 없음/비공개/삭제/외부 이용불가를 구분하지 않고 통일한다.

---

## 6. 상태값 / Enum 정리

| 엔티티.필드 | 값 | 비고 |
| --- | --- | --- |
| `favorite.favorited` | `true`, `false` | 찜 상태 |
| 지도 조회 `resultStatus` | `AVAILABLE`, `TOO_MANY_RESULTS` | 후자는 `items` 비어있음 |

## 7. 비즈니스 에러 코드 정리

| code | 상태 | 의미 |
| --- | --- | --- |
| `DUPLICATE_MEMBER_EMAIL` | 409 | 이메일 중복 가입 |
| `RESTAURANT_NOT_FOUND` | 404 | 찜/최근기록 대상 맛집 없음 |
| `CREATOR_NOT_FOUND` | 404 | 유튜버 없음/비공개(존재 여부 비노출) |

> HTTP 상태로 의미가 충분한 일반 오류는 [공통 응답 포맷](API-Spec#3-공통-응답-포맷)의 매핑을 따른다.
