# API 명세 — MVP

> [개요](API-Spec)로 돌아가기 · Base URL/인증/공통 응답 포맷은 개요 문서를 따른다.
> 기준 문서: `docs/05-specs/api/README.md` 3절, `docs/02-analysis/mvp-workstreams.md`

---

## 0. 개요

MVP는 인증 없이 쓰는 공개 탐색·상세 조회, 그리고 관리자 전용 데이터 등록·방문관계 등록으로 구성된다. 회원(일반 사용자) 가입·로그인은 MVP에 없고, 관리자만 통합 로그인 엔드포인트로 로그인한다.

## 1. 도메인 → 엔드포인트 매핑 요약

| 도메인 | 기능(Workstream) | 엔드포인트 |
| --- | --- | --- |
| 맛집 탐색 | 맛집 목록·검색·필터 (WS-01) | `GET /api/restaurants` |
| 유튜버 탐색 | 유튜버 최소 목록 (WS-03) | `GET /api/creators` |
| 맛집 상세 | 맛집 상세 + 방문 유튜버 + 관련 영상 (WS-02) | `GET /api/restaurants/{restaurantId}` |
| 인증 | 통합 로그인·재발급·로그아웃·현재사용자 (관리자 접근용) | `POST /api/auth/tokens`, `POST /api/auth/tokens/refresh`, `DELETE /api/auth/tokens`, `GET /api/me` |
| 관리자 기본 데이터 | 맛집·유튜버·영상 검증·등록 (WS-04) | `POST /api/admin/restaurant-place-searches`, `POST /api/admin/restaurant-registration-previews`, `POST /api/admin/restaurants`, `POST /api/admin/creator-registration-previews`, `POST /api/admin/creators`, `POST /api/admin/video-registration-previews`, `POST /api/admin/videos` |
| 관리자 방문 관계 | 맛집·유튜버·영상 방문 관계 등록 (WS-04) | `POST /api/admin/visit-relationships` |

---

# REST API

## 2. 맛집 탐색

### 2.1 맛집 목록 조회

- **Method & Path:** `GET /api/restaurants`
- **설명:** 이름·자치구·카테고리·유튜버 조건을 AND로 조합해 공개 맛집을 검색한다.
- **인증:** 불필요
- **Query Parameters**

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `query` | string | N | 맛집 이름 부분 일치(최대 100자) |
| `district` | string | N | 자치구 필터(1개) |
| `category` | string | N | 대표 음식 카테고리(10개 값 중 1개) |
| `creatorId` | string | N | 특정 유튜버가 방문한 맛집만 필터 |
| `page` | int | N | 1-base 페이지 번호(기본 1) |
| `size` | int | N | 10/20/50(기본 20) |

- **Response 성공** `200 OK`

```json
{
  "items": [
    {
      "id": "9f5a2c1e-...",
      "name": "성수동 스시집",
      "district": "성동구",
      "category": "일식",
      "visitedBy": [
        { "id": "b7e1...", "channelName": "성수맛집TV" }
      ],
      "remainingVisitedByCount": 0
    }
  ],
  "page": {
    "number": 1,
    "size": 20,
    "totalElements": 45,
    "totalPages": 3,
    "hasNext": true
  }
}
```

- **Response 실패:** `400 INVALID_FIELD_VALUE`(지원하지 않는 `category`/`district` 값), `400 INVALID_IDENTIFIER`(`creatorId` 형식 오류).

> 여러 필터를 동시에 주면 모든 조건을 만족(AND)하는 맛집만 조회한다. 노출 조건을 만족하는 결과가 없어도 `200`과 빈 `items`를 반환한다.

---

## 3. 유튜버 기반 탐색

### 3.1 유튜버 목록 조회

- **Method & Path:** `GET /api/creators`
- **설명:** 공개 유튜버 최소 선택 목록을 채널명 오름차순으로 반환한다.
- **인증:** 불필요
- **Query Parameters:** 없음.
- **Response 성공** `200 OK`

```json
{
  "items": [
    { "id": "b7e1...", "channelName": "성수맛집TV" }
  ]
}
```

- **Response 실패:** 없음(빈 목록도 `200` + `items: []`).

> 특정 유튜버가 방문한 맛집은 별도 API 없이 `GET /api/restaurants?creatorId=...`를 재사용한다.

---

## 4. 맛집 상세

### 4.1 맛집 상세 조회

- **Method & Path:** `GET /api/restaurants/{restaurantId}`
- **설명:** 맛집 기본 정보와 방문 유튜버, 관련 영상을 통합 조회한다.
- **인증:** 불필요(선택적 회원 Bearer 허용 — 유효 시 서버 내부에서 "최근 본 맛집"에 upsert되는 부수효과가 있다)
- **Path Parameters**

| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `restaurantId` | string | Y | 맛집 식별자(불투명 문자열) |

- **Response 성공** `200 OK`

```json
{
  "id": "9f5a2c1e-...",
  "name": "성수동 스시집",
  "category": "일식",
  "address": {
    "roadAddress": "서울특별시 성동구 성수이로 10",
    "detailAddress": "2층"
  },
  "phoneNumber": "02-123-4567",
  "kakaoPlaceUrl": "https://place.map.kakao.com/12345",
  "contentStatus": "AVAILABLE",
  "visitedBy": [
    {
      "id": "b7e1...",
      "channelName": "성수맛집TV",
      "channelUrl": "https://youtube.com/@sungsoo"
    }
  ],
  "videos": [
    {
      "id": "3d21...",
      "title": "성수동 스시 오마카세",
      "thumbnailUrl": "https://img.youtube.com/vi/abc/hqdefault.jpg",
      "channelName": "성수맛집TV",
      "sourceUrl": "https://youtube.com/watch?v=abc"
    }
  ]
}
```

- **Response 실패:** `404 RESTAURANT_NOT_FOUND` — 존재하지 않거나 비공개인 맛집(존재 여부를 노출하지 않고 동일하게 `404` 처리).

> `contentStatus`는 `AVAILABLE`(정상 노출) / `TEMPORARILY_UNAVAILABLE`(일시 비공개)이다.

---

## 5. 인증 (관리자 접근용 통합 로그인)

관리자 전용 로그인 API는 폐기(`admin/authentication-api.md`, `status: superseded`)되었고, 현재는 회원과 공유하는 통합 엔드포인트를 관리자도 그대로 사용한다.

### 5.1 로그인

- **Method & Path:** `POST /api/auth/tokens`
- **설명:** 이메일+비밀번호로 인증하고 토큰을 발급한다.
- **인증:** 불필요
- **Request Body**

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `email` | string | Y | 로그인 이메일 |
| `password` | string | Y | 비밀번호 |

- **Response 성공** `200 OK` — Access Token은 본문, Refresh Token은 `Set-Cookie: __Secure-masiton-refresh=...; HttpOnly; Secure; SameSite=Strict`.

```json
{
  "accessToken": "eyJhbGciOiJSUzI1Ni...",
  "tokenType": "Bearer",
  "expiresIn": 1800,
  "role": "ADMIN"
}
```

- **Response 실패:** `401 AUTHENTICATION_REQUIRED` — 이메일/비밀번호 불일치.

### 5.2 토큰 재발급

- **Method & Path:** `POST /api/auth/tokens/refresh`
- **설명:** Refresh Token으로 Access Token을 재발급한다.
- **인증:** Refresh Token 쿠키
- **Response 성공** `200 OK` — 새 Access Token + 새 Refresh Token 쿠키 재설정.
- **Response 실패:** `401 AUTHENTICATION_REQUIRED` — 만료·위조. 재사용 탐지 시 Token family 전체 폐기 후 거절.

### 5.3 로그아웃

- **Method & Path:** `DELETE /api/auth/tokens`
- **설명:** 현재 세션을 종료한다.
- **인증:** Bearer + Refresh 쿠키
- **Response 성공** `204 No Content`.
- **Response 실패:** `401 AUTHENTICATION_REQUIRED`.

### 5.4 현재 사용자 조회

- **Method & Path:** `GET /api/me`
- **설명:** 현재 인증된 계정의 최소 정보를 반환한다.
- **인증:** Bearer
- **Response 성공** `200 OK`

```json
{
  "id": "a1b2...",
  "email": "admin@masiton.test",
  "role": "ADMIN"
}
```

- **Response 실패:** `401 AUTHENTICATION_REQUIRED`.

---

## 6. 관리자 기본 데이터 등록

모두 `ADMIN` Bearer 필수.

### 6.1 맛집 장소 후보 검색

- **Method & Path:** `POST /api/admin/restaurant-place-searches`
- **설명:** 상호명+주소 힌트로 카카오 장소 후보를 검색한다(등록 전 보조 조회).
- **인증:** ADMIN
- **Response 성공** `200 OK`

```json
{
  "items": [
    {
      "placeName": "성수동 스시집",
      "kakaoPlaceUrl": "https://place.map.kakao.com/12345",
      "roadAddress": "서울특별시 성동구 성수이로 10",
      "phoneNumber": "02-123-4567",
      "district": "성동구"
    }
  ]
}
```

### 6.2 맛집 등록 미리보기

- **Method & Path:** `POST /api/admin/restaurant-registration-previews`
- **설명:** 카카오 동일성 확인 후 등록 가능 여부를 판정하고 `confirmationToken`을 발급한다.
- **인증:** ADMIN
- **Response 성공** `200 OK`

```json
{
  "decision": "READY",
  "confirmationToken": "01K...token"
}
```

- **Response 실패:** `409 IDENTITY_VERIFICATION_REQUIRED`(`decision: REVIEW_REQUIRED`), `409 DUPLICATE_RESTAURANT`(`decision: DUPLICATE`).

### 6.3 맛집 등록 확정

- **Method & Path:** `POST /api/admin/restaurants`
- **설명:** `confirmationToken` 제출로 맛집 등록을 확정한다.
- **인증:** ADMIN
- **Request Body**

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `confirmationToken` | string | Y | 6.2에서 발급받은 Token |

- **Response 성공:** 최초 생성 `201 Created`, 같은 관리자·같은 Token의 재시도는 기존 자원 `200 OK`.
- **Response 실패:** `400 INVALID_CONFIRMATION_TOKEN`, `409 VERIFICATION_EXPIRED`, `409 DUPLICATE_RESTAURANT`(동시 중복).

### 6.4 유튜버 등록 미리보기 / 등록

- **Method & Path:** `POST /api/admin/creator-registration-previews`, `POST /api/admin/creators`
- **설명:** YouTube 채널 검증 후 `confirmationToken`으로 유튜버를 등록한다(6.2~6.3과 동일한 미리보기→확정 흐름).
- **인증:** ADMIN
- **Response 실패:** `502 EXTERNAL_SERVICE_ERROR`(YouTube 확인 실패), `409 DUPLICATE_CREATOR`.

### 6.5 영상 등록 미리보기 / 등록

- **Method & Path:** `POST /api/admin/video-registration-previews`, `POST /api/admin/videos`
- **설명:** YouTube 영상 검증 후 `confirmationToken`으로 영상을 등록한다(6.2~6.3과 동일한 흐름).
- **인증:** ADMIN
- **Response 실패:** `502 EXTERNAL_SERVICE_ERROR`, `409 DUPLICATE_VIDEO`.

> 외부 API(Kakao/YouTube) 호출 중에는 DB 트랜잭션을 열지 않으며, 외부 호출 실패 시 핵심 Entity 저장은 0건이어야 한다.

---

## 7. 관리자 방문 관계 등록

### 7.1 방문 관계 등록

- **Method & Path:** `POST /api/admin/visit-relationships`
- **설명:** 맛집·유튜버·영상 세 참조를 근거로 방문 관계를 원자적으로 등록한다.
- **인증:** ADMIN
- **Request Body**

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `restaurantId` | string | Y | 대상 맛집 |
| `creatorId` | string | Y | 대상 유튜버 |
| `videoId` | string | Y | 근거 영상 |
| `visitEvidenceConfirmed` | boolean | Y | 반드시 `true` |

- **Response 성공** `201 Created`

```json
{
  "id": "c9d3...",
  "restaurantId": "9f5a...",
  "creatorId": "b7e1...",
  "videoId": "3d21..."
}
```

- **Response 실패:** `404 RESTAURANT_NOT_FOUND` / `CREATOR_NOT_FOUND` / `VIDEO_NOT_FOUND`, `422 REFERENCE_NOT_PUBLIC`(비공개 참조), `422`(영상-유튜버 채널 불일치), `409 DUPLICATE_VISIT_RELATIONSHIP`.

---

## 8. 상태값 / Enum 정리

| 엔티티.필드 | 값 | 비고 |
| --- | --- | --- |
| `member_account.role` | `MEMBER`, `ADMIN` | 단일 역할, MVP는 `ADMIN`만 로그인 |
| `restaurant.contentStatus` | `AVAILABLE`, `TEMPORARILY_UNAVAILABLE` | 상세 조회 응답 노출용 |
| 등록 미리보기 `decision` | `READY`, `DUPLICATE`, `REVIEW_REQUIRED` | 확정 API 호출 가부 판정 |

## 9. 비즈니스 에러 코드 정리

| code | 상태 | 의미 |
| --- | --- | --- |
| `RESTAURANT_NOT_FOUND` | 404 | 맛집 없음/비공개 |
| `CREATOR_NOT_FOUND` | 404 | 유튜버 없음/비공개 |
| `VIDEO_NOT_FOUND` | 404 | 영상 없음/비공개 |
| `DUPLICATE_RESTAURANT` / `DUPLICATE_CREATOR` / `DUPLICATE_VIDEO` / `DUPLICATE_VISIT_RELATIONSHIP` | 409 | 동일 자원 이미 존재 |
| `IDENTITY_VERIFICATION_REQUIRED` | 409 | 신규/기존 여부 판단 보류 |
| `VERIFICATION_EXPIRED` | 409 | 확인 토큰 만료 |
| `INVALID_CONFIRMATION_TOKEN` | 400 | 존재하지 않는 토큰·관리자 불일치 |
| `REFERENCE_NOT_PUBLIC` | 422 | 비공개 대상으로 관계 생성 시도 |
| `EXTERNAL_SERVICE_ERROR` | 502 | Kakao/YouTube 필수 확인 실패 |

> HTTP 상태로 의미가 충분한 일반 오류(400/401/403/500 등)는 [공통 응답 포맷](API-Spec#3-공통-응답-포맷)의 매핑을 그대로 따른다.
