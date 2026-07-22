# 코드 컨벤션

이 문서는 현재 적용하는 원칙과 규칙만 다룹니다. 상세 구현 예시는 [코드 컨벤션 예시](Code-Convention-Examples)에서 확인합니다.

## 패키지 구조

- 패키지는 도메인 기준으로 분리합니다.
- 공통 설정, 응답, 예외, 보안, WebSocket 설정은 `global` 패키지에서 관리합니다.
- Controller, Service, Repository, Entity, DTO, Exception은 각 도메인 패키지 내부에서 관리합니다.
- 주요 도메인은 `member`, `product`, `search`, `promotion`, `order`, `chatroom`, `message`로 분리합니다.
- WebSocket 연결과 메시지 브로커 설정은 공통 인프라로 보고 `global.websocket`에서 관리합니다.

## 클래스 이름

| 클래스 | 규칙 |
| --- | --- |
| Controller | `XxxController` |
| WebSocket Controller | `XxxMessageController` 또는 `XxxWebSocketController` |
| Service | `XxxService` |
| Repository | `XxxRepository` |
| Entity | `Xxx` |
| Request DTO | `XxxRequest` 또는 `XxxCreateRequest` |
| Response DTO | `XxxResponse` |
| Mapper | `XxxMapper` |
| ErrorCode | `XxxErrorCode` |
| Exception | `XxxException` |

## Controller

- 요청과 응답 처리만 담당하고 비즈니스 로직은 Service에 위임합니다.
- Entity를 직접 반환하지 않고 Request DTO와 Response DTO를 사용합니다.
- REST API는 공통 응답 형식을 사용합니다.
- WebSocket 메시지는 실시간 전달 목적에 맞는 Response DTO로 반환합니다.

## Service

- 비즈니스 로직과 도메인 사용 흐름을 담당합니다.
- 채팅방 존재 여부, 참여 권한, 메시지 전송 권한 같은 업무 검증은 Service에서 수행합니다.
- 여러 도메인의 흐름을 조합할 때는 ApplicationService 또는 Facade 분리를 고려합니다.
- 트랜잭션은 필요한 범위에서만 사용합니다.
- Entity 상태는 setter가 아니라 의미 있는 도메인 메서드로 변경합니다.

## Entity

- JPA 기본 생성자는 `@NoArgsConstructor(access = AccessLevel.PROTECTED)`를 사용합니다.
- 모든 필드를 받는 생성자는 `@AllArgsConstructor(access = AccessLevel.PRIVATE)`를 사용합니다.
- 외부에서는 전체 필드 생성자를 직접 호출하지 않고 정적 팩토리 메서드나 의미 있는 생성 메서드로 Entity를 생성합니다.
- 생성 시 필요한 검증과 기본값 설정은 정적 팩토리 메서드에서 처리합니다.
- `@AllArgsConstructor`를 `public`으로 열지 않습니다.
- 테스트 편의를 위해 Entity 생성자를 과도하게 열지 않습니다.
- 테스트에서도 정적 팩토리 메서드나 테스트 전용 fixture를 사용합니다.
- Entity에는 `@Setter` 사용을 지양하고 상태 변경은 의미 있는 메서드로 표현합니다.

## Lombok

| 어노테이션 | 규칙 |
| --- | --- |
| `@Getter` | 사용 가능 |
| `@Setter` | Entity에서 사용 지양 |
| `@NoArgsConstructor(access = AccessLevel.PROTECTED)` | JPA 기본 생성자 |
| `@AllArgsConstructor(access = AccessLevel.PRIVATE)` | 전체 필드 생성자 |
| `@RequiredArgsConstructor` | 의존성 주입 시 사용 |
| `@Builder` | 필요한 경우에만 사용 |
| `@Data` | 사용 지양 |

## DTO

- 요청·응답 DTO는 가능하면 `record`를 사용합니다.
- DTO는 데이터 전달 목적이므로 불필요한 setter를 만들지 않습니다.
- 요청 DTO에는 Bean Validation 어노테이션을 사용할 수 있습니다.
- 복잡한 변환 로직을 DTO 내부에 과도하게 넣지 않습니다.
- Entity를 그대로 반환하지 않고 Response DTO로 변환합니다.
- DTO는 API 경계에서 사용하는 값 전달 객체이며 도메인 책임을 가지지 않습니다.
- REST와 WebSocket 요청의 목적이 다르면 DTO를 분리합니다.
- 단순 변환은 DTO의 `from()` 정적 메서드로 처리할 수 있고, 여러 객체를 조합하는 복잡한 변환은 Mapper 분리를 고려합니다.

## REST 응답

- 성공과 실패 응답에는 클라이언트에 필요한 값만 유지합니다.
- HTTP 상태는 실제 HTTP Status로 전달하고 응답 본문에 같은 의미를 중복하지 않습니다.
- i18n을 구현하지 않는 경우 별도의 메시지 코드 값을 무조건 두지 않습니다.
- HTTP 상태가 의미를 명확히 표현한다면 `"GLOBAL_500"` 같은 중복 상태 코드 문자열을 제거합니다.
- 상태, 메시지, 도메인 예외의 책임이 겹치지 않도록 합니다.
- `message`는 처리 결과를 설명하고, `data`는 성공 데이터가 없거나 실패한 경우 `null`을 사용할 수 있습니다.
- WebSocket 메시지는 REST 공통 응답으로 감싸지 않습니다.

## 예외와 ErrorCode

- 공통 예외는 `global.exception`, 도메인 예외는 각 도메인의 `exception` 패키지에서 관리합니다.
- 공통 예외와 도메인 비즈니스 예외를 분리합니다.
- ErrorCode는 예외 응답에 실제로 필요한 `HttpStatus`와 메시지를 기본으로 유지합니다.
- 클라이언트 분기나 i18n처럼 검증된 요구가 있을 때만 별도의 애플리케이션 코드를 둡니다.
- 전역 예외와 도메인 예외의 책임을 하나의 enum에 섞지 않습니다.
- 상태 자체가 의미를 표현하는데 동일한 의미의 문자열 코드를 추가하지 않습니다.

## Validation

- 입력 형식 검증은 Request DTO에서 처리합니다.
- REST Controller에서는 `@Valid`, WebSocket 요청에서는 `@Valid @Payload`를 사용합니다.
- 업무 규칙 검증은 Service나 적절한 도메인 객체에서 처리합니다.
- Validation 실패 응답은 공통 예외 처리에서 관리합니다.

## REST API

- RESTful API 스타일과 리소스 중심 URL을 지향합니다.
- URL은 복수형을 사용하고 `/api`로 시작합니다.
- 상태 변경은 HTTP Method 의미에 맞게 표현합니다.

## WebSocket

- 설정은 `global.websocket` 또는 `global.config`에서 관리합니다.
- 클라이언트가 서버로 보내는 destination은 `/app`으로 시작합니다.
- 서버가 구독자에게 발행하는 destination은 `/topic` 또는 `/queue`로 시작합니다.
- 채팅방 전체 브로드캐스트는 `/topic`, 특정 사용자 전달은 `/queue` 사용을 고려합니다.
- 메시지 저장, 검증, 권한 확인은 Controller가 아니라 Service에서 처리합니다.
- Entity가 아닌 Response DTO를 전송합니다.

## 테스트

- 핵심 비즈니스 로직과 위험한 예외 흐름을 우선 검증합니다.
- 테스트는 given / when / then 구조를 사용합니다.
- 테스트 이름은 검증하려는 동작이나 실패 조건이 드러나게 작성합니다.
- 하나의 테스트는 하나의 동작 또는 예외 상황만 검증합니다.
- 단순 getter, setter, Lombok 동작은 테스트하지 않습니다.
- Entity 생성은 정적 팩토리 메서드나 테스트 fixture를 사용합니다.
- Controller 테스트는 요청, 응답, Validation, HTTP Status를 검증하고 Service는 Mock으로 대체합니다.
- Service 테스트는 핵심 업무 흐름과 예외를 검증하며 단순 호출 여부만 확인하는 테스트는 지양합니다.
- Mock은 테스트 대상의 직접 의존성에만 사용하고 검증 목적이 없는 `verify`는 피합니다.
- WebSocket 테스트는 주요 destination 흐름만 다루고 저장·권한·변환은 Service 테스트에서 우선 검증합니다.

테스트 우선순위는 다음과 같습니다.

1. Service 핵심 비즈니스 로직
2. 예외 상황
3. Controller 요청·응답과 Validation
4. Entity 도메인 메서드
5. Repository 커스텀 쿼리
6. WebSocket 주요 메시지 흐름

## 개발 원칙

- 과도한 추상화를 지양하고 반복이 확인된 뒤 공통화를 고려합니다.
- 가독성과 유지보수성을 우선합니다.
- 기능을 작은 단위로 나누고 도메인 책임과 역할 분리를 먼저 고려합니다.

## 관련 문서

- [코드 컨벤션 예시](Code-Convention-Examples)
