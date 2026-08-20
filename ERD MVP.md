# ERD — MVP

> [개요](API-Spec)로 돌아가기 · 기준: `src/main/resources/db/migration/V1__create_initial_schema.sql`
> V1 누적 · 8개 테이블

```mermaid
erDiagram
    REGION ||--o{ RESTAURANT : classifies
    FOOD_CATEGORY ||--o{ RESTAURANT : represents
    CREATOR ||--o{ VIDEO : publishes
    RESTAURANT ||--o{ VISIT : has
    CREATOR ||--o{ VISIT : visits
    VIDEO ||--o{ VISIT : proves
    ADMIN_ACCOUNT ||--o{ CONFIRMATION_TOKEN : issues

    REGION {
        uuid id PK
        varchar code UK
        varchar name UK
        smallint sort_order UK
        boolean active
        timestamp created_at
        timestamp updated_at
    }

    FOOD_CATEGORY {
        uuid id PK
        varchar code UK
        varchar name UK
        smallint sort_order UK
        boolean active
        timestamp created_at
        timestamp updated_at
    }

    ADMIN_ACCOUNT {
        uuid id PK
        varchar login_id UK
        varchar password_hash
        varchar role
        boolean active
        timestamp created_at
        timestamp updated_at
    }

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
    }

    VIDEO {
        uuid id PK
        uuid creator_id FK
        varchar external_video_id UK
        varchar publisher_external_channel_id FK
        text title
        varchar source_url
        varchar thumbnail_url
        timestamp published_at "optional"
        varchar publication_status
        varchar lifecycle_status
        varchar external_availability_status
        timestamp external_status_checked_at
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at "optional"
    }

    VISIT {
        uuid id PK
        uuid restaurant_id FK
        uuid creator_id FK
        uuid video_id FK
        varchar publication_status
        varchar lifecycle_status
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at "optional"
    }

    CONFIRMATION_TOKEN {
        uuid id PK
        bytea token_hash UK
        uuid admin_account_id FK
        varchar resource_type
        smallint candidate_schema_version
        varchar identity_key
        jsonb candidate_snapshot
        varchar status
        timestamp issued_at
        timestamp expires_at
        timestamp completed_at "optional"
        uuid result_resource_id "optional"
    }
```
