# 유튜버 맛집 서비스 — API 명세 (MVP 1차)

> 범위: **MVP 1차 기능만**. 맛집 목록/검색/필터/상세 조회, 방문 유튜버·관련 영상 확인, 관리자 등록(맛집/유튜버/영상).
> 기준: 첨부 ERD(`YOUTUBER`, `VIDEO`, `RESTAURANT`, `VIDEO_RESTAURANT` 4개 테이블) + 기능 요구사항.

---

## 0. 문서를 읽기 전에 — ERD 대조 결과(가정 및 불일치)

명세는 **ERD를 우선**으로 작성했습니다. 요구사항에는 있으나 ERD에 컬럼/테이블이 없는 항목은 아래처럼 처리했습니다.

| 항목 | 요구사항 | ERD 현황 | 이 명세의 처리 |
| --- | --- | --- | --- |
| 회원/로그인/찜/리뷰 | 다수 기능 존재 | 관련 테이블 **없음** | MVP 1차 범위에서 제외. 사용자 조회 API는 **비로그인** 공개. |
| 조회수·찜수 정렬 | "조회수 순", "찜 많은 순" | count 컬럼/테이블 **없음** | 정렬은 `latest`, `youtuberCount`(방문 유튜버 수)만 제공. |
| 영상 내 등장 시간 | "맛집별 등장 시간" | `VIDEO_RESTAURANT`에 시간 컬럼 **없음** | 응답/요청에서 제외. ← ERD에 `appearance_time` 추가 시 반영 가능(2차 제안). |
| 인증/로그인/권한 | "관리자 로그인/권한" | — | **이번 범위에서 전부 제외.** 인증 없이 기능 API만 작성한다. 등록 API도 토큰 없이 호출 가능. |
| 맛집 공개 여부 | "공개/비공개 처리" | `RESTAURANT.status` = `ACTIVE`/`CLOSED`만 존재 | 노출 조건 = `status = ACTIVE` **AND** 연결된 `VIDEO`가 1개 이상(비즈니스 규칙). 별도 공개 플래그 없음. |

**적용한 비즈니스 규칙(노출 조건)**
- 사용자에게는 `status = ACTIVE`이고, 연결된 영상이 **1개 이상**인 맛집만 노출한다.
- 맛집은 반드시 유튜버·영상과 연결된 상태로만 등록한다(단순 언급 불인정).

---

## 1. 공통 규약

### 1.1 공통 응답 포맷
- 성공/실패 응답에는 클라이언트에 필요한 값만 담는다.
- HTTP 상태 코드로 성공/실패를 표현하고 본문에 의미를 중복하지 않는다(별도 `success` 불리언 없음).
- `message`는 처리 결과 설명, `data`는 데이터가 없거나 실패 시 `null`.
- 래퍼는 `ApiResponse<T>` (`ApiResponse.success(data)` 정적 팩토리).

**성공**
```json
{ "message": "요청이 정상적으로 처리되었습니다.", "data": { } }
```
데이터가 없는 성공(예: 로그아웃)은 `"data": null`.

**에러**
- 일반 에러(HTTP 상태로 충분): `code` 생략
  ```json
  { "message": "인증이 필요합니다.", "data": null }
  ```
- 비즈니스 에러(검증된 규칙만): 애플리케이션 `code` 포함
  ```json
  { "code": "RESTAURANT_001", "message": "이미 등록된 맛집입니다.", "data": null }
  ```

**페이징**
- 요청: `page`(0-base), `size`, `sort` 쿼리 파라미터.
- 응답:
  ```json
  {
    "message": "조회 성공",
    "data": {
      "content": [],
      "page": 0,
      "size": 20,
      "totalElements": 137,
      "totalPages": 7
    }
  }
  ```

### 1.2 공통 HTTP 상태 코드
| 상태 | 의미 |
| --- | --- |
| 200 OK | 조회/일반 처리 성공 |
| 201 Created | 리소스 생성 성공(맛집·유튜버·영상 등록) |
| 400 Bad Request | 요청 형식, 필수값, 타입 검증 실패 |
| 404 Not Found | 리소스 없음 |
| 409 Conflict | 중복 등록, 상태 충돌 |
| 503 Service Unavailable | 외부 API(지도/YouTube) 장애 시 거절 |

### 1.3 엔드포인트 목록
| # | 구분 | 메서드 | 경로 | 설명 |
| --- | --- | --- | --- | --- |
| A1 | 조회 | GET | `/api/restaurants` | 맛집 목록(검색·필터·정렬·페이징) |
| A2 | 조회 | GET | `/api/restaurants/{restaurantId}` | 맛집 상세(방문 유튜버 + 관련 영상) |
| A3 | 조회 | GET | `/api/restaurants/filters` | 필터 옵션(지역·카테고리·유튜버) |
| B1 | 등록 | POST | `/api/youtubers` | 유튜버 등록 |
| B2 | 등록 | POST | `/api/restaurants` | 맛집 등록 |
| B3 | 등록 | POST | `/api/videos` | 영상 등록(유튜버·맛집 연결 포함) |

> 인증 없이 호출하는 순수 기능 API. (로그인/토큰/권한 없음)

---

# A. 조회 API

## A1. 맛집 목록 조회

**설명**: 공개 맛집 목록을 검색어·필터(지역/카테고리/유튜버)·정렬·페이징으로 조회한다. 노출 조건(`ACTIVE` + 영상 1개 이상)을 만족하는 맛집만 반환한다.

### 요청 `GET /api/restaurants`

**Path Parameter**: 없음

**Query Parameter**
| 이름 | 타입 | 필수 | 기본값 | 설명 |
| --- | --- | --- | --- | --- |
| `keyword` | string | N | — | 식당명 부분 검색(맛집 이름 기준) |
| `region` | string | N | — | 지역 필터. `region_depth1`(예: `서울특별시`) 또는 `region_depth2`(예: `성동구`) 값 |
| `category` | string | N | — | 음식 카테고리 필터(예: `일식`) |
| `youtuberId` | long | N | — | 특정 유튜버가 방문한 맛집만 필터 |
| `sort` | string | N | `latest` | `latest`(최신 등록순) \| `youtuberCount`(방문 유튜버 많은 순) |
| `page` | int | N | `0` | 0-base 페이지 번호 |
| `size` | int | N | `20` | 페이지 크기 |

> 여러 필터를 동시에 주면 **모든 조건을 만족(AND)** 하는 맛집만 조회한다.

**Header**: 없음

**Body**: 없음

### 응답 `200 OK`

**Body**
```json
{
  "message": "조회 성공",
  "data": {
    "content": [
      {
        "restaurantId": 12,
        "name": "성수동 스시집",
        "category": "일식",
        "regionDepth1": "서울특별시",
        "regionDepth2": "성동구",
        "address": "서울특별시 성동구 성수이로 10",
        "thumbnailUrl": "https://img.youtube.com/vi/abc123/hqdefault.jpg",
        "youtuberCount": 3,
        "status": "ACTIVE"
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 45,
    "totalPages": 3
  }
}
```
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `content[].restaurantId` | long | 맛집 ID |
| `content[].name` | string | 식당명 |
| `content[].category` | string | 음식 카테고리 |
| `content[].regionDepth1/2` | string | 지역(시/도, 시/군/구) |
| `content[].address` | string | 주소 |
| `content[].thumbnailUrl` | string | 대표 이미지(대표 영상 썸네일 활용, null 가능) |
| `content[].youtuberCount` | int | 이 맛집을 방문한 유튜버 수 |
| `content[].status` | string | `ACTIVE` |

### 실패 예시
- `400 Bad Request` — 잘못된 정렬 값
  ```json
  { "message": "지원하지 않는 정렬 조건입니다. (latest, youtuberCount)", "data": null }
  ```
- `400 Bad Request` — `page`/`size`가 음수
  ```json
  { "message": "page, size는 0 이상이어야 합니다.", "data": null }
  ```

---

## A2. 맛집 상세 조회

**설명**: 맛집 기본 정보와 함께 **방문한 유튜버 목록**, **관련 영상 목록**을 반환한다.

### 요청 `GET /api/restaurants/{restaurantId}`

**Path Parameter**
| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `restaurantId` | long | Y | 맛집 ID |

**Query / Header / Body**: 없음

### 응답 `200 OK`

**Body**
```json
{
  "message": "조회 성공",
  "data": {
    "restaurantId": 12,
    "name": "성수동 스시집",
    "category": "일식",
    "address": "서울특별시 성동구 성수이로 10",
    "regionDepth1": "서울특별시",
    "regionDepth2": "성동구",
    "latitude": 37.544512,
    "longitude": 127.055991,
    "phoneNumber": "02-123-4567",
    "status": "ACTIVE",
    "youtubers": [
      {
        "youtuberId": 5,
        "channelName": "성수맛집TV",
        "channelUrl": "https://youtube.com/@sungsoo",
        "thumbnailUrl": "https://.../channel.jpg"
      }
    ],
    "videos": [
      {
        "videoId": 88,
        "title": "성수동 스시 오마카세 다녀옴",
        "thumbnailUrl": "https://img.youtube.com/vi/abc123/hqdefault.jpg",
        "videoUrl": "https://youtube.com/watch?v=abc123",
        "publishedAt": "2026-05-01T12:00:00",
        "youtuberId": 5,
        "channelName": "성수맛집TV"
      }
    ]
  }
}
```
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `latitude` / `longitude` | decimal | 지도 좌표(null 가능) |
| `phoneNumber` | string | 전화번호(null 가능) |
| `youtubers[]` | array | 이 맛집을 방문한 유튜버 목록 |
| `videos[]` | array | 이 맛집이 등장한 관련 영상 목록(YouTube 원본 링크 `videoUrl`) |

> 요구사항의 "영상 내 등장 시간"은 ERD에 컬럼이 없어 현재 응답에서 제외됨(0장 참고).

### 실패 예시
- `404 Not Found` — 존재하지 않거나 비공개(`CLOSED`/영상 0개) 맛집
  ```json
  { "message": "존재하지 않는 맛집입니다.", "data": null }
  ```

---

## A3. 필터 옵션 조회

**설명**: 목록 화면의 필터 UI(지역/카테고리/유튜버 드롭다운)를 채우기 위한 선택지 목록을 반환한다.

### 요청 `GET /api/restaurants/filters`

**Path / Query / Header / Body**: 없음

### 응답 `200 OK`

**Body**
```json
{
  "message": "조회 성공",
  "data": {
    "regions": ["서울특별시", "성동구", "강남구"],
    "categories": ["일식", "한식", "카페"],
    "youtubers": [
      { "youtuberId": 5, "channelName": "성수맛집TV" },
      { "youtuberId": 6, "channelName": "혼밥로그" }
    ]
  }
}
```
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `regions[]` | string | 등록된 맛집에서 추출한 지역 목록 |
| `categories[]` | string | 등록된 카테고리 목록 |
| `youtubers[]` | array | `youtuberId`, `channelName` |

### 실패 예시
- 특별한 실패 없음(빈 목록도 `200`으로 `[]` 반환).

---

# B. 등록 API

> 인증 없이 호출하는 순수 기능 API. (로그인/토큰/권한 없음)

## B1. 유튜버 등록

**설명**: 유튜버(채널)를 등록한다. 채널 URL/채널 ID 기준으로 중복을 방지한다.

### 요청 `POST /api/youtubers`

**Header**: `Content-Type: application/json`

**Body**
| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `channelName` | string(100) | Y | 채널명 |
| `youtubeChannelId` | string(100) | Y | YouTube 채널 ID(고유) |
| `channelUrl` | string(500) | Y | 채널 URL |
| `thumbnailUrl` | string(500) | N | 프로필 이미지 URL |

```json
{
  "channelName": "성수맛집TV",
  "youtubeChannelId": "UCabc123",
  "channelUrl": "https://youtube.com/@sungsoo",
  "thumbnailUrl": "https://.../channel.jpg"
}
```

### 응답 `201 Created`
```json
{
  "message": "유튜버가 등록되었습니다.",
  "data": { "youtuberId": 5 }
}
```

### 실패 예시
- `409 Conflict` — 채널 중복(`youtube_channel_id` 또는 `channel_url` 기준)
  ```json
  { "code": "YOUTUBER_001", "message": "이미 등록된 유튜버 채널입니다.", "data": null }
  ```
- `400 Bad Request` — 필수값 누락
  ```json
  { "message": "channelName, youtubeChannelId, channelUrl은 필수입니다.", "data": null }
  ```

---

## B2. 맛집 등록

**설명**: 맛집을 등록한다. 식당명 + 주소 기준으로 중복을 방지한다.
> 비즈니스 규칙상 맛집은 최소 1개의 방문 영상과 연결되어야 사용자에게 노출된다. 영상 연결은 B3에서 수행한다.

### 요청 `POST /api/restaurants`

**Header**: `Content-Type: application/json`

**Body**
| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `name` | string(150) | Y | 식당명 |
| `address` | string(255) | Y | 주소 |
| `regionDepth1` | string(50) | Y | 시/도(예: `서울특별시`) |
| `regionDepth2` | string(50) | Y | 시/군/구(예: `성동구`) |
| `category` | string(50) | Y | 음식 카테고리 |
| `latitude` | decimal(10,7) | N | 위도 |
| `longitude` | decimal(10,7) | N | 경도 |
| `phoneNumber` | string(30) | N | 전화번호 |
| `placeExternalId` | string(100) | N | 외부 지도 장소 ID(고유) |
| `status` | string(20) | N | `ACTIVE`(기본) \| `CLOSED` |

```json
{
  "name": "성수동 스시집",
  "address": "서울특별시 성동구 성수이로 10",
  "regionDepth1": "서울특별시",
  "regionDepth2": "성동구",
  "category": "일식",
  "latitude": 37.544512,
  "longitude": 127.055991,
  "phoneNumber": "02-123-4567",
  "placeExternalId": "kakao_12345"
}
```

### 응답 `201 Created`
```json
{
  "message": "맛집이 등록되었습니다.",
  "data": { "restaurantId": 12 }
}
```

### 실패 예시
- `409 Conflict` — 식당명 + 주소 중복(또는 `placeExternalId` 중복)
  ```json
  { "code": "RESTAURANT_001", "message": "이미 등록된 맛집입니다.", "data": null }
  ```
- `400 Bad Request` — 필수값 누락
  ```json
  { "message": "name, address, regionDepth1, regionDepth2, category는 필수입니다.", "data": null }
  ```

---

## B3. 영상 등록 (유튜버·맛집 연결)

**설명**: YouTube 영상을 등록하고, 유튜버 및 등장 맛집(1개 이상)을 연결한다(`VIDEO`, `VIDEO_RESTAURANT` 생성). YouTube 영상 ID 기준으로 중복을 방지한다.

### 요청 `POST /api/videos`

**Header**: `Content-Type: application/json`

**Body**
| 이름 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `youtuberId` | long | Y | 연결할 유튜버 ID |
| `youtubeVideoId` | string(100) | Y | YouTube 영상 ID(고유) |
| `title` | string(255) | Y | 영상 제목 |
| `videoUrl` | string(500) | Y | YouTube 원본 URL |
| `thumbnailUrl` | string(500) | N | 썸네일 URL |
| `publishedAt` | datetime | N | 업로드 일시(ISO-8601) |
| `restaurantIds` | long[] | Y | 이 영상에 등장한 맛집 ID 목록(1개 이상) |

```json
{
  "youtuberId": 5,
  "youtubeVideoId": "abc123",
  "title": "성수동 스시 오마카세 다녀옴",
  "videoUrl": "https://youtube.com/watch?v=abc123",
  "thumbnailUrl": "https://img.youtube.com/vi/abc123/hqdefault.jpg",
  "publishedAt": "2026-05-01T12:00:00",
  "restaurantIds": [12, 13]
}
```

### 응답 `201 Created`
```json
{
  "message": "영상이 등록되었습니다.",
  "data": {
    "videoId": 88,
    "linkedRestaurantIds": [12, 13]
  }
}
```

### 실패 예시
- `409 Conflict` — 영상 중복(`youtube_video_id` 기준)
  ```json
  { "code": "VIDEO_001", "message": "이미 등록된 영상입니다.", "data": null }
  ```
- `404 Not Found` — 연결 대상 유튜버/맛집 없음
  ```json
  { "message": "존재하지 않는 유튜버 또는 맛집입니다.", "data": null }
  ```
- `400 Bad Request` — `restaurantIds`가 비어 있음
  ```json
  { "message": "영상에는 최소 1개 이상의 맛집을 연결해야 합니다.", "data": null }
  ```

---

## 부록. 비즈니스 code 정리(비즈니스 에러만)
| code | HTTP | 의미 |
| --- | --- | --- |
| `YOUTUBER_001` | 409 | 유튜버 채널 중복 |
| `RESTAURANT_001` | 409 | 맛집 중복(식당명+주소 / placeExternalId) |
| `VIDEO_001` | 409 | 영상 중복(youtube_video_id) |

> 그 외 인증·검증·리소스 없음 등은 HTTP 상태만으로 표현하고 `code`를 생략한다(공통 규약).