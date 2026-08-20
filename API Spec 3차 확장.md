# API 명세 — 3차 확장

> [개요](API-Spec)로 돌아가기 · Base URL/인증/공통 응답 포맷은 개요 문서를 따른다.
> 기준 문서: `docs/05-specs/api/README.md` 5절, `docs/07-adr/architecture/arch-005-natural-language-filter-interpretation.md`, `docs/07-adr/integration/route-001-kakao-mobility-course-routing.md`

---

## 0. 개요

3차 확장은 관리자 AI 영상 추출·YouTube Webhook, 자연어 맛집 탐색, 맛집 코스 추천을 추가한다. 세 기능 API 계약은 정책 승인 상태이며 구현 전 계약 테스트를 요구한다.

## 1. 도메인 → 엔드포인트 매핑 요약

| 도메인 | 기능(Workstream) | 엔드포인트 |
| --- | --- | --- |
| 관리자 AI 영상 추출 | 추출 요청·재시도·사후검토·등록 (WS-15) | `POST/GET /api/admin/ai/video-extractions`, `POST .../retry`, `POST .../review`, `POST .../registration-units/{id}/registration`, `POST .../registration-units/discard-all` |
| YouTube Webhook | 채널 감시·구독 확인·알림 수신 (WS-15) | `GET/PUT /api/admin/ai/youtube-channel-watches`, `GET/POST /api/webhooks/youtube/channel-updates` |
| 자연어 맛집 탐색 | 문장 기반 조건 해석 (WS-14) | `POST /api/restaurants/natural-language-search` |
| 맛집 코스 추천 | 다중 맛집 이동 경로 계산 (WS-16) | `POST /api/restaurants/course-routes` |

---

# REST API

## 2. 관리자 AI 영상 추출

관리자 API는 `ADMIN` Bearer 필수. AI는 Google Gemini `gemini-3.5-flash-lite`(Free Tier 고정)를 사용하며, 자동 검증을 통과하면 관리자 승인 없이 정식 등록·공개된다.

### 2.1 추출 요청 / 목록 / 상세

- **Method & Path:** `POST /api/admin/ai/video-extractions`, `GET /api/admin/ai/video-extractions`, `GET /api/admin/ai/video-extractions/{jobId}`
- **설명:** 신규 영상(`videoUrl`+선택적 `supplementText`)에 대한 AI 추출을 요청하고 작업 목록·상세를 조회한다. 상세는 후보와 `registrationUnits`(장소 단위 등록 판정)를 포함한다.
- **인증:** ADMIN
- **Response 성공:** 신규 요청 `202 Accepted`, 기존 작업 재사용 `200 OK`.
- **Query Parameters(목록):** `executionStatus`, `source`, `reviewStatus`, `page`, `size`.

### 2.2 재시도 / 사후 검토 / 등록 단위 실행 / 일괄 폐기

- **Method & Path:** `POST /api/admin/ai/video-extractions/{jobId}/retry`, `POST /api/admin/ai/video-extractions/{jobId}/review`, `POST /api/admin/ai/video-extractions/{jobId}/registration-units/{unitId}/registration`, `POST /api/admin/ai/video-extractions/{jobId}/registration-units/discard-all`
- **설명:** 새 보완 텍스트로 재시도(새 버전 작업 생성)하거나, 사후 보정/롤백(`CONFIRM|DISCARD|ROLLBACK|ADJUST_CATEGORY`)하거나, 등록 단위를 수동 등록(맛집·유튜버·영상·방문관계 4종 원자 등록)하거나, `AUTO_BLOCKED` 단위를 일괄 폐기한다.
- **인증:** ADMIN
- **Response 성공:** 재시도 `202 Accepted`, 등록 실행 `201 Created`, 그 외 `200 OK`.

---

## 3. YouTube 채널 감시 / Webhook

### 3.1 채널 감시 목록 / 상태 조회 / 활성화·해지

- **Method & Path:** `GET /api/admin/ai/youtube-channel-watches`, `GET /api/admin/ai/youtube-channel-watches/{creatorId}`, `PUT /api/admin/ai/youtube-channel-watches/{creatorId}`
- **설명:** 등록된 유튜버의 채널 감시 상태를 조회하고 `enabled` 값으로 활성화·해지한다.
- **인증:** ADMIN

### 3.2 YouTube Webhook 수신

- **Method & Path:** `GET /api/webhooks/youtube/channel-updates`, `POST /api/webhooks/youtube/channel-updates`
- **설명:** GET은 YouTube 구독 확인(`hub.challenge` 에코), POST는 신규 영상 Atom 알림을 접수한다.
- **인증:** 불필요(POST는 HMAC 서명 검증)
- **Response 성공:** GET `200 OK`(challenge 에코), POST `204 No Content`.
- **Response 실패:** `401`(HMAC 서명 불일치).

> 관리자 신규 영상 추가와 채널 감시 Webhook은 같은 비동기 작업 경계(`video-extractions`)로 수렴한다.

---

## 4. 자연어 맛집 탐색

### 4.1 자연어 검색

- **Method & Path:** `POST /api/restaurants/natural-language-search`
- **설명:** `sentence`(1~500자)+선택적 직접 필터를 규칙 기반(P1, LLM 미사용)으로 해석해 기존 목록 API 조건으로 변환한다.
- **인증:** 불필요
- **Request Body**

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `sentence` | string | Y | 자연어 검색 문장(1~500자) |

- **Response 성공** `200 OK`

```json
{
  "interpretation": {
    "status": "APPLIED",
    "appliedConditions": {
      "district": "성동구",
      "category": "일식"
    },
    "ignoredConditions": [],
    "conflicts": [],
    "parserVersion": "p1-2026-08"
  },
  "results": {
    "items": [],
    "page": {
      "number": 1,
      "size": 20,
      "totalElements": 0,
      "totalPages": 0,
      "hasNext": false
    }
  }
}
```

> `interpretation.status` 값: `APPLIED`(정상 반영), `PARTIAL`(일부만 반영), `FAILED`(해석 실패, 조건 없이 원본 검색으로 폴백). 입력 원문과 검색 이력은 저장하지 않는다.

---

## 5. 맛집 코스 추천

### 5.1 코스 경로 계산

- **Method & Path:** `POST /api/restaurants/course-routes`
- **설명:** `restaurantIds`(2~5개, 첫 번째=출발점 고정)로 Kakao Mobility `/v1/directions`를 요청당 최대 1회 호출해 이동 경로를 계산한다.
- **인증:** 불필요
- **Request Body**

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `restaurantIds` | string[] | Y | 2~5개, 첫 번째가 출발점 |

- **Response 성공** `200 OK`

```json
{
  "status": "SUCCEEDED",
  "restaurants": [
    {
      "sequence": 1,
      "restaurantId": "9f5a...",
      "name": "성수동 스시집",
      "role": "START",
      "coordinate": {
        "latitude": 37.544512,
        "longitude": 127.055991
      }
    }
  ],
  "segments": [
    {
      "from": "9f5a...",
      "to": "b1c2...",
      "distanceMeters": 850,
      "durationSeconds": 600,
      "shapeStatus": "AVAILABLE",
      "path": []
    }
  ],
  "totalDistanceMeters": 850,
  "totalDurationSeconds": 600,
  "expiresAt": "2026-08-20T12:05:00Z"
}
```

- **Response 실패:** `422 RESTAURANT_COORDINATE_REQUIRED`(좌표 없는 맛집 포함), `422`(총 이동거리 30km 초과), `502 EXTERNAL_SERVICE_ERROR`(Kakao Mobility 실패).

> `role` 값: `START`, `WAYPOINT`, `DESTINATION`. 결과는 저장하지 않으며 재조회 API가 없다(매 요청 재계산, `expiresAt`은 응답 시점 기준 5분).

---

## 6. 상태값 / Enum 정리

| 엔티티.필드 | 값 | 비고 |
| --- | --- | --- |
| `video-extraction.reviewStatus` 사후 검토 action | `CONFIRM`, `DISCARD`, `ROLLBACK`, `ADJUST_CATEGORY` |  |
| `natural-language-search.interpretation.status` | `APPLIED`, `PARTIAL`, `FAILED` |  |
| `course-route.status` | `SUCCEEDED` | 실패는 4xx/5xx로 표현 |
| `course-route.restaurants[].role` | `START`, `WAYPOINT`, `DESTINATION` |  |

## 7. 비즈니스 에러 코드 정리

| code | 상태 | 의미 |
| --- | --- | --- |
| `RESTAURANT_COORDINATE_REQUIRED` | 422 | 코스 계산 대상 맛집에 좌표 없음 |
| `EXTERNAL_SERVICE_ERROR` | 502 | Kakao Mobility/YouTube/Gemini 필수 확인 실패 |

> HTTP 상태로 의미가 충분한 일반 오류는 [공통 응답 포맷](API-Spec#3-공통-응답-포맷)의 매핑을 따른다.
