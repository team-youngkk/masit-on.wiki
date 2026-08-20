# API 명세 — MVP

> [개요로 돌아가기](API-Spec) · 공통 규약은 개요 페이지 참고. 원문: `docs/05-specs/api/README.md` 3절, `docs/02-analysis/mvp-workstreams.md`.

MVP 범위는 인증 없이 쓰는 공개 탐색·상세 조회, 그리고 관리자 전용 데이터 등록·방문관계 등록이다. 회원(일반 사용자) 가입·로그인은 MVP에 없고, 관리자만 통합 로그인 엔드포인트로 로그인한다.

## 1. 맛집 탐색 (WS-01)

| 메서드/경로 | 인증 | 설명 |
| --- | --- | --- |
| `GET /api/restaurants` | 없음 | 이름·자치구·카테고리·유튜버 조건을 AND로 조합한 공개 맛집 검색 |

**쿼리**: `query`(이름 부분일치, 최대 100자), `district`, `category`, `creatorId`, `page`, `size`
**응답**: `items[]{ id, name, district, category, visitedBy[](최대 3명 + remainingVisitedByCount) }, page`

## 2. 유튜버 기반 탐색 (WS-03)

| 메서드/경로 | 인증 | 설명 |
| --- | --- | --- |
| `GET /api/creators` | 없음 | 공개 유튜버 최소 선택 목록(채널명 오름차순, 페이지 없음) |

**응답**: `items[]{ id, channelName }`
특정 유튜버가 방문한 맛집은 별도 API 없이 `GET /api/restaurants?creatorId=...`를 재사용한다.

## 3. 맛집 상세 (WS-02)

| 메서드/경로 | 인증 | 설명 |
| --- | --- | --- |
| `GET /api/restaurants/{restaurantId}` | 없음(선택적 회원 Bearer) | 맛집 기본정보 + 방문 유튜버 + 관련 영상 통합 조회 |

**응답**: `id, name, category, address{roadAddress, detailAddress}, phoneNumber, kakaoPlaceUrl, contentStatus(AVAILABLE|TEMPORARILY_UNAVAILABLE), visitedBy[]{id, channelName, channelUrl}, videos[]{id, title, thumbnailUrl, channelName, sourceUrl}`
**오류**: 존재하지 않거나 비공개 → `404`

> 유효한 회원 Bearer로 호출하면 서버 내부적으로 "최근 본 맛집"에 upsert되는 부수효과가 있다(1차 확장 기능과 연결).

## 4. 통합 로그인 — 관리자 접근용 (MVP가 사용하는 부분)

관리자 전용 로그인 API는 폐기(`admin/authentication-api.md`, `status: superseded`)되었고, 현재는 회원과 공유하는 통합 엔드포인트를 관리자도 그대로 사용한다.

| 메서드/경로 | 인증 | 설명 |
| --- | --- | --- |
| `POST /api/auth/tokens` | 없음 | 이메일+비밀번호 로그인. 응답에 `role` 포함 |
| `POST /api/auth/tokens/refresh` | Refresh 쿠키 | Access Token 재발급 |
| `DELETE /api/auth/tokens` | Bearer + Refresh 쿠키 | 로그아웃 |
| `GET /api/me` | Bearer | 현재 계정 최소 정보 + role |

## 5. 관리자 기본 데이터 등록 (WS-04)

모두 `ADMIN` Bearer 필수.

| 메서드/경로 | 설명 |
| --- | --- |
| `POST /api/admin/restaurant-place-searches` | 상호명+주소힌트로 카카오 장소 후보 검색(등록 전 보조 조회) |
| `POST /api/admin/restaurant-registration-previews` | 맛집 입력 검증 미리보기. 카카오 동일성 확인 후 `decision: READY\|DUPLICATE\|REVIEW_REQUIRED` + `confirmationToken` 반환 |
| `POST /api/admin/restaurants` | `confirmationToken` 제출로 맛집 등록 확정(최초 `201`, 재시도 `200`, 중복 `409`) |
| `POST /api/admin/creator-registration-previews` | YouTube 채널 검증 미리보기 |
| `POST /api/admin/creators` | 유튜버 등록 확정 |
| `POST /api/admin/video-registration-previews` | YouTube 영상 검증 미리보기 |
| `POST /api/admin/videos` | 영상 등록 확정 |

외부 API(Kakao/YouTube) 호출 중에는 DB 트랜잭션을 열지 않으며, 외부 호출 실패 시 핵심 Entity 저장은 0건이어야 한다.

## 6. 관리자 방문 관계 등록 (WS-04)

| 메서드/경로 | 인증 | 설명 |
| --- | --- | --- |
| `POST /api/admin/visit-relationships` | ADMIN | `restaurantId, creatorId, videoId, visitEvidenceConfirmed(true 필수)` — 세 참조의 존재·공개상태·채널 일치·중복을 검증한 뒤 원자적으로 등록(`201`) |
