# 맛잇온 API 명세 — 개요

> 이 페이지는 확정 계약 문서(`docs/05-specs/api/`)를 기준으로 한 요약 명세다. 필드 단위 상세, 오류 코드 전체 목록, 계약 변경 이력은 저장소의 원문 계약 문서를 우선한다. 이 문서와 원문이 다르면 **원문이 우선**이다.

## 단계별 명세

| 단계 | 문서 | 범위 |
| --- | --- | --- |
| MVP | [API Spec MVP](API-Spec-MVP) | 맛집 탐색·상세, 유튜버 기반 탐색, 관리자 데이터·방문관계 등록, 관리자 로그인(통합 로그인 공유) |
| 1차 확장 | [API Spec 1차 확장](API-Spec-1차-확장) | 회원 가입·인증, 찜·최근 본 맛집, 지도 탐색, 유튜버 상세 |
| 2차 확장 | [API Spec 2차 확장](API-Spec-2차-확장) | 개인 컬렉션, 인기 맛집, 큐레이션, 사용자 제보·신고, 알림 |
| 3차 확장 | [API Spec 3차 확장](API-Spec-3차-확장) | 관리자 AI 영상 추출·YouTube Webhook, 자연어 탐색, 맛집 코스 추천 |

## 공통 원칙 (모든 단계 공통)

- 경계: 공개 조회 `/api`, 회원 개인 자원 `/api/me`, 관리자 명령 `/api/admin`.
- 응답: 별도 `data` 래퍼 없이 자원 자체를 반환한다. 목록은 `{ items: [...], page: {...} }`, 페이지가 필요 없는 최소 선택 목록은 `{ items: [...] }`만 사용한다. 정상 빈 목록도 `200 OK` + 빈 `items`이며, 존재하지 않는 단일 자원만 `404`다.
- 페이지: 1-base, `size`는 10/20/50(기본 20).
- 식별자: 모든 외부 노출 ID는 **불투명 문자열**이다. 클라이언트는 UUID 여부나 생성 규칙을 검증하지 않는다.
- 오류: 모든 오류 응답은 `code, message, errors[], traceId`를 포함하는 공통 오류 본문을 쓴다. `traceId`는 서버가 생성한다.
- 인증: `member_account` 단일 계정 원장(`MEMBER`/`ADMIN` role)에서 시작한다. Access Token은 RS256 JWT(30분, 응답 본문/메모리 보관), Refresh Token은 `HttpOnly/Secure/SameSite=Strict` 쿠키(14일)로 Redis에 저장한다. 로그인·재발급·로그아웃·현재사용자 4개 엔드포인트를 회원과 관리자가 공유한다.
- 날짜·시간: 날짜만은 `YYYY-MM-DD`, 시점은 UTC 오프셋을 포함한 RFC 3339.
- 좌표: WGS84 십진수(`latitude` -90~90, `longitude` -180~180). 지도 계열 API는 뷰포트·현재위치·반경을 요청/응답 어디에도 포함하지 않는다.

원문 계약: [API 계약 개요](../blob/develop/docs/05-specs/api/README.md), [공통 계약 디렉터리](../blob/develop/docs/05-specs/api/common/), [API 추적표](../blob/develop/docs/05-specs/api-traceability.md)

## 단계 구분 시 주의 사항

- **유튜버 상세**는 맛집 상세와 달리 **1차 확장** 범위다(MVP 맛집 상세와 혼동하지 않는다).
- **통합 계정·인증**은 하나의 API 문서(`account/member-authentication-api.md`)가 두 단계에 걸쳐 있다. 로그인/재발급/로그아웃/현재사용자 4개는 MVP(관리자 로그인 대체)와 1차 확장(회원 로그인)이 공유하고, 회원가입/이메일인증/비밀번호재설정/탈퇴는 1차 확장에서만 추가된다. 과거 관리자 전용 로그인 문서(`admin/authentication-api.md`)는 `status: superseded`로 현재 유효한 API가 아니다.
- 지도 탐색은 뷰포트 좌표 기반 조회가 아니라 기존 목록 필터(검색어/자치구/카테고리/유튜버) 기반 지도 표시 API다.
