# 맛잇온 API 명세

> 기준 문서: [docs/05-specs/api/README.md](https://github.com/team-youngkk/masit-on/blob/develop/docs/05-specs/api/README.md), [docs/05-specs/api/common/](https://github.com/team-youngkk/masit-on/tree/develop/docs/05-specs/api/common), [API 추적표](https://github.com/team-youngkk/masit-on/blob/develop/docs/05-specs/api-traceability.md)
> 작성 기준일: 2026-08-20

---

## 0. 개요

유튜버가 방문한 맛집을 지역·음식 종류·유튜버별로 탐색하는 서비스의 API 계약을 정의한다. 현재 유효한 경로·상태·권한 결정은 저장소의 `docs/05-specs/api/` 원문 계약이 기준이며, 이 문서와 원문이 다르면 원문이 우선한다.

경로와 필드명은 영문을 사용한다. JSON 필드는 `camelCase`를 쓴다. 구현은 4단계(MVP → 1차 확장 → 2차 확장 → 3차 확장)로 나뉘며, 단계별 엔드포인트 상세는 아래 링크의 하위 문서를 따른다.

| 단계 | 문서 |
| --- | --- |
| MVP | [API Spec MVP](API-Spec-MVP) |
| 1차 확장 | [API Spec 1차 확장](API-Spec-1차-확장) |
| 2차 확장 | [API Spec 2차 확장](API-Spec-2차-확장) |
| 3차 확장 | [API Spec 3차 확장](API-Spec-3차-확장) |

---

## 1. Base URL

```text
공개 조회:      {scheme}://{host}/api/...
회원 개인 자원:  {scheme}://{host}/api/me/...
관리자 명령:    {scheme}://{host}/api/admin/...
외부 Webhook:   {scheme}://{host}/api/webhooks/...
```

- 경로에 버전(`/v1` 등)을 두지 않는다. `/api`, `/api/me`, `/api/admin` 세 경계로만 구분한다.
- host와 port는 배포 환경 설정으로 관리한다.

---

## 2. 인증 방식 (Spring Security + JWT)

| 항목 | 값 |
| --- | --- |
| 인증 프로토콜 | JWT (Spring Security) |
| 계정 원장 | `member_account` 단일 테이블. 회원·관리자를 역할 선택 없이 같은 로그인 API로 인증하고 서버가 `role`로 권한을 결정 |
| 서명 알고리즘 | RS256 |
| Access Token | 유효기간 **30분**, 응답 본문 + 브라우저 메모리 보관(localStorage 금지), `Authorization: Bearer <token>` 헤더 전달 |
| Refresh Token | 유효기간 **14일**, `HttpOnly; Secure; SameSite=Strict` 쿠키(`__Secure-masiton-refresh`)로 전달, Redis `auth:session:`에 저장 |
| 세션 상한 | `MEMBER` 최대 3개, `ADMIN` 최대 1개 동시 세션 |
| 재사용 탐지 | Refresh Token 재사용 탐지 시 해당 Token family 전체 폐기 |
| 기본 원칙 | **기본 거부(deny-by-default)**. 공개 GET 3종(`/api/restaurants`, `/api/creators`, `/api/restaurants/{id}`)만 무인증이고 나머지는 정의된 인증·권한을 요구 |
| 신뢰 경계 | 프론트 RBAC는 편의 기능일 뿐 최종 인가는 Spring Security가 수행 |

**계정 역할 `member_account.role`:** `MEMBER`(일반 회원, 가입 기본값) / `ADMIN`(관리자, MVP부터 존재하는 단일 관리 역할).

로그인 `POST /api/auth/tokens`, 재발급 `POST /api/auth/tokens/refresh`, 로그아웃 `DELETE /api/auth/tokens`, 현재 사용자 `GET /api/me` 4개 엔드포인트를 회원과 관리자가 공유한다(단계별 상세는 [MVP](API-Spec-MVP), [1차 확장](API-Spec-1차-확장) 참고).

---

## 3. 공통 응답 포맷

원칙: *"성공/실패 응답에는 클라이언트에 필요한 값만 유지"*, *"HTTP 상태 코드로 성공/실패를 표현하고 본문에 의미를 중복하지 않는다"*. 별도 `data`/`success` 래퍼를 두지 않고 자원 자체를 반환한다.

### 성공 응답

```json
{
  "id": "9f5a...",
  "name": "성수동 스시집"
}
```

- 단일 자원은 객체 그대로, 생성은 `201` + 생성된 자원.
- 빈 문자열은 유효값이 아니며 `null`은 "미등록"을 의미한다.

### 공통 에러 포맷

```json
{
  "code": "RESTAURANT_NOT_FOUND",
  "message": "요청한 맛집을 찾을 수 없습니다.",
  "errors": [],
  "resource": null,
  "traceId": "01K123ABC456DEF789GHJKMNPQ"
}
```

- `code`는 안정적인 서비스 오류 코드, `errors[]`는 필드 단위 상세 검증 오류(없으면 `[]`).
- `resource`는 관리자 중복 등록 오류에서 기존 자원을 재참조할 때만 채운다.
- `traceId`는 서버가 요청마다 생성하며 모든 오류 응답에 포함한다.

### 공통 HTTP 상태 코드

| 상태 | 의미 |
| --- | --- |
| 200 OK | 조회/일반 처리 성공(빈 목록 포함) |
| 201 Created | 리소스 생성 성공(맛집·유튜버·영상·방문관계 등록 등) |
| 202 Accepted | 비동기 접수(회원가입, AI 영상 추출 요청 등) |
| 400 Bad Request | 요청 형식, 필수값, 식별자·필드 값 검증 실패 |
| 401 Unauthorized | 미인증, 만료·위조 토큰 |
| 403 Forbidden | 인증됐으나 권한(ADMIN 등) 없음 |
| 404 Not Found | 리소스 없음(`*_NOT_FOUND`) |
| 409 Conflict | 중복 등록, 동시성 충돌, 상태 상한 초과 |
| 422 Unprocessable Entity | 입력 구조는 맞으나 비즈니스 규칙 위반(채널 불일치, 30km 초과 등) |
| 429 Too Many Requests | 일일 제보·신고 상한 등 요청 빈도 제한 |
| 502 Bad Gateway | 외부 API(Kakao/YouTube/Gemini) 필수 확인 실패 |
| 503 Service Unavailable | 인증 관련 Redis 장애 등 Fail-Closed 거절 |

### 페이지네이션

- 요청: `page`(1-base, 기본 1), `size`(10/20/50, 기본 20).
- 응답: `page.number/size/totalElements/totalPages/hasNext`.
- 목록 응답은 `{ "items": [...], "page": {...} }`, 페이지가 필요 없는 최소 선택 목록은 `{ "items": [...] }`.
