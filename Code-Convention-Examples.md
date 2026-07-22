# Code Convention Examples

이 문서는 [코드 컨벤션](CodeConvention)의 규칙을 이해하기 위한 예시를 모아 둡니다. 규칙의 원본은 코드 컨벤션 문서이며, 실제 구현에서는 현재 코드 구조와 검증된 요구사항을 함께 확인합니다.

## 에러 상태 표현

좋지 않은 예:

```java
INTERNAL_SERVER_ERROR(
    HttpStatus.INTERNAL_SERVER_ERROR,
    "GLOBAL_500",
    "서버 내부 오류가 발생했습니다."
)
```

개선 예:

```java
INTERNAL_SERVER_ERROR(
    HttpStatus.INTERNAL_SERVER_ERROR,
    "서버 내부 오류가 발생했습니다."
)
```

HTTP 상태가 이미 오류의 종류를 명확히 표현하고 i18n이나 클라이언트 분기 요구가 없다면 `"GLOBAL_500"`은 같은 의미를 반복합니다.

## Entity 생성

```java
@Entity
@Getter
@AllArgsConstructor(access = AccessLevel.PRIVATE)
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Member {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String email;

    private String name;

    public static Member create(String email, String name) {
        return new Member(
            null,
            email,
            name
        );
    }
}
```

이 방식의 목적은 다음과 같습니다.

- JPA가 요구하는 기본 생성자는 열어 둡니다.
- 외부에서 Entity의 모든 필드를 임의로 넣어 생성하는 것을 막습니다.
- Entity 생성 의도를 정적 팩토리 메서드로 명확히 표현합니다.

## DTO

요청 DTO:

```java
public record MemberCreateRequest(
    @NotBlank String email,
    @NotBlank String password,
    @NotBlank String name
) {
}
```

응답 DTO:

```java
public record MemberResponse(
    Long id,
    String email,
    String name
) {
    public static MemberResponse from(Member member) {
        return new MemberResponse(
            member.getId(),
            member.getEmail(),
            member.getName()
        );
    }
}
```

## REST Controller

```java
@RestController
@RequiredArgsConstructor
@RequestMapping("/api/v1/chatrooms")
public class ChatRoomController {

    private final ChatRoomService chatRoomService;

    @PostMapping
    public ApiResponse<ChatRoomResponse> createChatRoom(
            @Valid @RequestBody ChatRoomCreateRequest request
    ) {
        return ApiResponse.success(chatRoomService.createChatRoom(request));
    }
}
```

## WebSocket Controller

```java
@Controller
@RequiredArgsConstructor
public class ChatMessageController {

    private final ChatMessageService chatMessageService;

    @MessageMapping("/chatrooms/{chatRoomId}/messages")
    @SendTo("/topic/chatrooms/{chatRoomId}")
    public ChatMessageResponse sendMessage(
            @DestinationVariable Long chatRoomId,
            @AuthenticationPrincipal AuthenticatedMember member,
            @Valid @Payload ChatMessageRequest request
    ) {
        return chatMessageService.sendMessage(chatRoomId, member.id(), request);
    }
}
```

## Service

```java
@Service
@RequiredArgsConstructor
public class ChatMessageService {

    private final ChatRoomRepository chatRoomRepository;
    private final ChatMessageRepository chatMessageRepository;

    public ChatMessageResponse sendMessage(
            Long chatRoomId,
            Long senderId,
            ChatMessageRequest request
    ) {
        ChatRoom chatRoom = chatRoomRepository.findById(chatRoomId)
                .orElseThrow(() -> new ServiceException(
                        ChatRoomErrorCode.CHAT_ROOM_NOT_FOUND
                ));

        ChatMessage message = ChatMessage.create(
                chatRoom,
                senderId,
                request.content()
        );

        return ChatMessageResponse.from(chatMessageRepository.save(message));
    }
}
```

## REST API와 WebSocket 경로

```text
GET  /api/v1/chatrooms
POST /api/v1/chatrooms
GET  /api/v1/chatrooms/{chatRoomId}
GET  /api/v1/chatrooms/{chatRoomId}/messages
```

상품 검색은 캐시 적용 전후 비교를 위해 두 경로를 유지합니다.

```text
GET /api/v1/products  # 캐시 미적용 Baseline
GET /api/v2/products  # Caffeine Cache, 도전 구현 시 Redis Cache
```

v1과 v2는 동일한 요청·응답 계약을 사용하며 캐시 적용 여부만 다릅니다.

```text
Client -> Server
/app/chatrooms/{chatRoomId}/messages

Server -> Client
/topic/chatrooms/{chatRoomId}
```

## 테스트

```java
@Test
void 존재하지_않는_채팅방이면_예외가_발생한다() {
    // given
    Long chatRoomId = 1L;
    given(chatRoomRepository.findById(chatRoomId))
            .willReturn(Optional.empty());

    // when & then
    assertThatThrownBy(() -> chatRoomService.getChatRoom(chatRoomId))
            .isInstanceOf(ServiceException.class)
            .hasMessage(ChatRoomErrorCode.CHAT_ROOM_NOT_FOUND.getMessage());
}
```

테스트에서도 Entity 생성자는 열지 않고 정적 팩토리 메서드나 fixture를 사용합니다.
