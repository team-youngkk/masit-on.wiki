# API 명세 — 1차 확장

> [개요로 돌아가기](API-Spec) · 공통 규약은 개요 페이지 참고. 원문: `docs/05-specs/api/README.md` 3절, `docs/02-analysis/first-expansion-workstreams.md`.

1차 확장은 회원 개념을 도입한다(`account/member-authentication-api.md`의 가입·탈퇴 계열)와 회원 전용 개인화 기능(찜·최근 본 맛집), 지도 탐색, 유튜버 상세를 더한다.

## 1. 회원 가입·인증 (WS-05)

로그인/재발급/로그아웃/현재사용자 4개는 MVP와 공유(관리자도 동일 엔드포인트 사용, [MVP 페이지](API-Spec-MVP) 참고).

| 메서드/경로 | 인증 | 설명 |
| --- | --- | --- |
| `POST /api/auth/registrations` | 없음 | 이메일+비밀번호 가입 접수. role 입력 불가(항상 MEMBER). `202` |
| `POST /api/auth/email-verifications` | 없음 | 8자리 인증 코드로 계정 활성화. `204` |
| `POST /api/auth/email-verifications/resend` | 없음 | 인증 메일 재발송 접수. `202` |
| `POST /api/auth/password-resets/requests` | 없음 | 비밀번호 재설정 메일 요청. `202` |
| `POST /api/auth/password-resets/confirmations` | 없음(Token) | Token+새 비밀번호로 재설정, 전 세션 폐기. `204` |
| `DELETE /api/me` | 회원 Bearer | 본인 탈퇴 접수(개인정보·찜·최근기록 정리 예약). `202` |

가입/재설정 등 접수형 API는 공통 접수 응답을 쓰고, 실제 처리 결과를 API 응답에서 즉시 노출하지 않는다.

## 2. 개인 맛집 관리 — 찜·최근 본 맛집 (WS-06)

모두 회원 Bearer 필수.

| 메서드/경로 | 설명 |
| --- | --- |
| `PUT /api/me/favorites/{restaurantId}` | 찜 추가. `200 { restaurantId, favorited: true }` |
| `DELETE /api/me/favorites/{restaurantId}` | 찜 해제. `200 { favorited: false }` |
| `GET /api/me/favorites/{restaurantId}` | 특정 맛집의 찜 상태 조회 |
| `GET /api/me/favorites` | 찜 목록(페이지, `favoritedAt` 내림차순). `items[]{ restaurant{id,name,district,category}, favoritedAt }` |
| `GET /api/me/recent-restaurants` | 최근 본 맛집 목록(페이지, `lastViewedAt` 내림차순, 최신 50개·30일 이내만) |
| `DELETE /api/me/recent-restaurants/{restaurantId}` | 최근 기록 개별 삭제(멱등) |

최근 본 맛집 기록 생성은 별도 공개 API가 없다. [맛집 상세 조회](API-Spec-MVP)를 회원 Bearer로 성공 호출하면 서버 내부 부수효과로만 upsert된다. 컬렉션 직접 순서 변경처럼 승인 범위 밖 기능은 경로를 제공하지 않는다.

## 3. 지도 탐색 (WS-07)

| 메서드/경로 | 인증 | 설명 |
| --- | --- | --- |
| `GET /api/restaurants/map-points` | 없음 | 기존 목록 필터(`query/district/category/creatorId`)로 지도 표시용 좌표 목록 조회 |

**응답**: `resultStatus(AVAILABLE|TOO_MANY_RESULTS), limit: 200, items[]{ id, name, category, addressSummary, coordinate{latitude, longitude} }`
뷰포트(bounds)·현재위치·반경은 요청/응답 어디에도 포함하지 않는다. 초당 4회 rate limit이 있다.

## 4. 유튜버 상세 (WS-08)

맛집 상세와 달리 1차 확장 범위다. 모두 인증 없음.

| 메서드/경로 | 설명 |
| --- | --- |
| `GET /api/creators/{creatorId}` | 저장된 채널 표시정보. `id, channelName, profileImageUrl, description, handle, channelUrl` |
| `GET /api/creators/{creatorId}/restaurants` | 이 유튜버가 방문한 맛집 목록(페이지, 최신 유효관계순) |
| `GET /api/creators/{creatorId}/videos` | 근거 영상 목록(페이지) |

세 API 모두 대상이 없거나 비공개·삭제·외부 이용불가인 경우를 구분하지 않고 `404 CREATOR_NOT_FOUND`로 통일한다.
