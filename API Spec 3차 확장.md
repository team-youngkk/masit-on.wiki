# API 명세 — 3차 확장

> [개요로 돌아가기](API-Spec) · 공통 규약은 개요 페이지 참고. 원문: `docs/05-specs/api/README.md` 5절, `docs/07-adr/architecture/arch-005-natural-language-filter-interpretation.md`, `docs/07-adr/integration/route-001-kakao-mobility-course-routing.md`.

3차 확장 세 기능은 정책 승인 상태이며 구현 전 계약 테스트가 필요하다.

## 1. 관리자 AI 영상 추출 · YouTube Webhook (WS-15)

관리자 API는 `ADMIN` Bearer 필수. AI는 Google Gemini `gemini-3.5-flash-lite`(Free Tier 고정)를 사용하며, 자동 검증을 통과하면 관리자 승인 없이 정식 등록·공개된다.

| 메서드/경로 | 인증 | 설명 |
| --- | --- | --- |
| `POST /api/admin/ai/video-extractions` | ADMIN | 신규 영상 추가·AI 추출 요청(`videoUrl`+선택적 `supplementText`). `202`, 기존 작업 재사용 시 `200` |
| `GET /api/admin/ai/video-extractions` | ADMIN | 작업 목록(`executionStatus`/`source`/`reviewStatus` 필터, 페이지) |
| `GET /api/admin/ai/video-extractions/{jobId}` | ADMIN | 작업·후보·`registrationUnits`(장소 단위 등록 판정) 상세 |
| `POST /api/admin/ai/video-extractions/{jobId}/retry` | ADMIN | 수동 재시도(새 보완 텍스트로 새 버전 작업 생성). `202` |
| `POST /api/admin/ai/video-extractions/{jobId}/review` | ADMIN | 사후 보정/롤백(`CONFIRM\|DISCARD\|ROLLBACK\|ADJUST_CATEGORY`) |
| `POST /api/admin/ai/video-extractions/{jobId}/registration-units/{unitId}/registration` | ADMIN | 등록 단위 수동 등록 실행(맛집·유튜버·영상·방문관계 4종 원자 등록) |
| `POST /api/admin/ai/video-extractions/{jobId}/registration-units/discard-all` | ADMIN | `AUTO_BLOCKED` 등록 단위 일괄 폐기 |
| `GET /api/admin/ai/youtube-channel-watches` | ADMIN | 채널 감시 목록 |
| `GET /api/admin/ai/youtube-channel-watches/{creatorId}` | ADMIN | 채널 감시 상태 조회 |
| `PUT /api/admin/ai/youtube-channel-watches/{creatorId}` | ADMIN | 채널 감시 활성화/해지(`enabled`) |
| `GET /api/webhooks/youtube/channel-updates` | 없음(외부) | YouTube 구독 확인(`hub.challenge`) |
| `POST /api/webhooks/youtube/channel-updates` | 없음(HMAC 서명) | 신규 영상 Atom 알림 접수. `204` |

관리자 신규 영상 추가와 채널 감시 Webhook은 같은 비동기 작업 경계로 수렴한다.

## 2. 자연어 맛집 탐색 (WS-14)

| 메서드/경로 | 인증 | 설명 |
| --- | --- | --- |
| `POST /api/restaurants/natural-language-search` | 없음 | `sentence`(1~500자)+선택적 직접 필터를 규칙 기반(P1, LLM 미사용)으로 해석해 기존 목록 API 조건으로 변환 |

**응답**: `interpretation{ status(APPLIED|PARTIAL|FAILED), appliedConditions, ignoredConditions[], conflicts[], parserVersion }, results{ items, page }`
입력 원문과 검색 이력은 저장하지 않는다.

## 3. 맛집 코스 추천 (WS-16)

| 메서드/경로 | 인증 | 설명 |
| --- | --- | --- |
| `POST /api/restaurants/course-routes` | 없음 | `restaurantIds`(2~5개, 첫 번째=출발점 고정)로 이동 경로 계산 |

Kakao Mobility `/v1/directions`를 요청당 최대 1회 호출한다.
**응답**: `status: SUCCEEDED, restaurants[]{ sequence, restaurantId, name, role(START|WAYPOINT|DESTINATION), coordinate }, segments[]{ from, to, distanceMeters, durationSeconds, shapeStatus, path[] }, totalDistanceMeters, totalDurationSeconds, expiresAt(5분)`
총 이동거리 30km 초과 시 `422`. 결과는 저장하지 않으며 재조회 API가 없다(매 요청 재계산).
