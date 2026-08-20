# ERD — 1차 확장

> [개요](API-Spec)로 돌아가기 · [MVP ERD](ERD-MVP) 대비 신규 8개 테이블 + 기존 2개 테이블 컬럼 추가
> 기준: `src/main/resources/db/migration/V2__add_expansion_1_schema.sql`
> V1~V2 누적 · 16개 테이블

이번 단계에서 `RESTAURANT`에 `latitude`/`longitude`, `CREATOR`에 `profile_image_url`/`description`/`handle`이 추가된다(아래 다이어그램에 반영).

```mermaid
erDiagram
    REGION ||--o{ RESTAURANT : classifies
    FOOD_CATEGORY ||--o{ RESTAURANT : represents
    CREATOR ||--o{ VIDEO : publishes
    RESTAURANT ||--o{ VISIT : has
    CREATOR ||--o{ VISIT : visits
    VIDEO ||--o{ VISIT : proves
    ADMIN_ACCOUNT ||--o{ CONFIRMATION_TOKEN : issues
    MEMBER_ACCOUNT ||--o{ MEMBER_ACTION_TOKEN : requests
    MEMBER_ACTION_TOKEN ||--o{ MEMBER_ACTION_MAIL_OUTBOX : sends
    MEMBER_ACCOUNT ||--o{ MEMBER_DELETION_JOB : schedules
    MEMBER_ACCOUNT ||--o{ FAVORITE : marks
    RESTAURANT ||--o{ FAVORITE : "marked by"
    MEMBER_ACCOUNT ||--o{ RECENT_RESTAURANT_VIEW : views
    RESTAURANT ||--o{ RECENT_RESTAURANT_VIEW : "viewed by"

    RESTAURANT {
        uuid id PK
        uuid region_id FK
        uuid food_category_id FK
        varchar name
        varchar kakao_place_id UK
        varchar kakao_place_url
        varchar road_address
        varchar detail_address "optional"
        varchar phone_number
        varchar publication_status
        varchar lifecycle_status
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at "optional"
        numeric latitude "optional, 신규 컬럼"
        numeric longitude "optional, 신규 컬럼"
    }

    CREATOR {
        uuid id PK
        varchar external_channel_id UK
        text channel_name
        varchar channel_url
        varchar publication_status
        varchar lifecycle_status
        varchar external_availability_status
        timestamp external_status_checked_at
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at "optional"
        varchar profile_image_url "optional, 신규 컬럼"
        text description "optional, 신규 컬럼"
        varchar handle "optional, 신규 컬럼"
    }

    MEMBER_ACCOUNT {
        uuid id PK
        varchar email UK
        varchar password_hash
        timestamp email_verified_at "optional"
        varchar status
        timestamp deletion_requested_at "optional"
        timestamp created_at
        timestamp updated_at
    }

    MEMBER_ACTION_TOKEN {
        uuid id PK
        uuid member_id FK
        bytea token_hash UK
        varchar purpose
        varchar status
        timestamp issued_at
        timestamp expires_at
        timestamp completed_at "optional"
    }

    MEMBER_SESSION_REVOCATION {
        uuid session_id PK
        timestamp revoked_at
        timestamp expires_at
    }

    MEMBER_ACTION_MAIL_OUTBOX {
        uuid id PK
        uuid member_action_token_id FK, UK
        varchar purpose
        bytea encrypted_token
        bytea encryption_nonce
        varchar encryption_key_id
        varchar status
        integer attempt_count
        timestamp next_attempt_at
        timestamp locked_until "optional"
        timestamp sent_at "optional"
        timestamp created_at
    }

    MEMBER_DELETION_JOB {
        uuid member_id PK
        timestamp requested_at
        timestamp next_attempt_at
        integer attempt_count
        timestamp last_attempt_at "optional"
    }

    MEMBER_SESSION_REVOCATION_RECOVERY {
        uuid session_id PK
        timestamp revoked_at
        timestamp expires_at
        timestamp next_attempt_at
        integer attempt_count
        timestamp last_attempt_at "optional"
    }

    FAVORITE {
        uuid member_id PK, FK
        uuid restaurant_id PK, FK
        timestamp favorited_at
    }

    RECENT_RESTAURANT_VIEW {
        uuid member_id PK, FK
        uuid restaurant_id PK, FK
        timestamp last_viewed_at
    }
```

> `VIDEO`, `VISIT`, `ADMIN_ACCOUNT`, `CONFIRMATION_TOKEN`, `REGION`, `FOOD_CATEGORY`는 [MVP ERD](ERD-MVP)와 동일하므로 반복 표기하지 않는다.
