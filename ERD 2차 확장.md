# ERD — 2차 확장

> [개요](API-Spec)로 돌아가기 · [1차 확장 ERD](ERD-1차-확장) 대비 신규 9개 테이블
> 기준: `src/main/resources/db/migration/V3__add_expansion_2_schema.sql`
> V1~V3 누적 · 25개 테이블

```mermaid
erDiagram
    MEMBER_ACCOUNT ||--o{ PERSONAL_COLLECTION : owns
    PERSONAL_COLLECTION ||--o{ COLLECTION_RESTAURANT : contains
    RESTAURANT ||--o{ COLLECTION_RESTAURANT : "included in"
    ADMIN_ACCOUNT ||--o{ CURATION : "creates/updates"
    CURATION ||--o{ CURATION_RESTAURANT : contains
    RESTAURANT ||--o{ CURATION_RESTAURANT : "included in"
    MEMBER_ACCOUNT ||--o{ SUBMISSION : submits
    MEMBER_ACCOUNT ||--o{ REPORT : reports
    SUBMISSION ||--o{ MODERATION_HISTORY : records
    REPORT ||--o{ MODERATION_HISTORY : records
    ADMIN_ACCOUNT ||--o{ MODERATION_HISTORY : performs
    MEMBER_ACCOUNT ||--o{ NOTIFICATION : receives
    SUBMISSION ||--o{ NOTIFICATION : triggers
    REPORT ||--o{ NOTIFICATION : triggers

    PERSONAL_COLLECTION {
        uuid id PK
        uuid member_id FK
        varchar name
        timestamp created_at
        timestamp updated_at
    }

    COLLECTION_RESTAURANT {
        uuid collection_id PK, FK
        uuid restaurant_id PK, FK
        timestamp added_at
    }

    CURATION {
        uuid id PK
        varchar title
        varchar description
        varchar publication_status
        smallint main_position "optional, UK with publication_status"
        uuid created_by FK
        uuid updated_by FK
        timestamp created_at
        timestamp updated_at
        timestamp published_at "optional"
    }

    CURATION_RESTAURANT {
        uuid curation_id PK, FK
        uuid restaurant_id PK, FK
        smallint position "UK with curation_id"
        timestamp added_at
    }

    SUBMISSION {
        uuid id PK
        uuid member_id FK "optional, SET NULL"
        varchar target_type
        jsonb candidate
        bytea target_fingerprint
        text description
        varchar evidence_url "optional"
        varchar status
        varchar member_reason "optional"
        text internal_note "optional"
        varchar result_action_type "optional"
        varchar result_target_type "optional"
        uuid result_target_id "optional"
        timestamp created_at
        timestamp updated_at
        timestamp terminal_at "optional"
        timestamp member_unlinked_at "optional"
    }

    REPORT {
        uuid id PK
        uuid member_id FK "optional, SET NULL"
        varchar target_type
        uuid target_id
        varchar report_type
        text description
        varchar evidence_url "optional"
        varchar status
        varchar member_reason "optional"
        text internal_note "optional"
        varchar result_action_type "optional"
        varchar result_target_type "optional"
        uuid result_target_id "optional"
        timestamp created_at
        timestamp updated_at
        timestamp terminal_at "optional"
        timestamp member_unlinked_at "optional"
    }

    MODERATION_HISTORY {
        uuid id PK
        uuid submission_id FK "optional, CASCADE"
        uuid report_id FK "optional, CASCADE"
        uuid admin_account_id FK
        varchar from_status
        varchar to_status
        varchar member_reason "optional"
        text internal_note "optional"
        varchar result_action_type "optional"
        varchar result_target_type "optional"
        uuid result_target_id "optional"
        varchar trace_id
        timestamp created_at
    }

    NOTIFICATION {
        uuid id PK
        uuid member_id FK "CASCADE"
        uuid submission_id FK "optional, CASCADE"
        uuid report_id FK "optional, CASCADE"
        varchar status
        varchar title
        varchar message
        timestamp read_at "optional"
        timestamp created_at
    }

    IDEMPOTENCY_RECORD {
        uuid id PK
        varchar actor_type
        uuid actor_id
        varchar api_scope
        bytea key_hash
        bytea request_hash
        smallint response_status
        jsonb response_body
        uuid resource_id
        timestamp created_at
        timestamp expires_at
    }
```

> `REGION`, `FOOD_CATEGORY`, `ADMIN_ACCOUNT`, `RESTAURANT`, `CREATOR`, `VIDEO`, `VISIT`, `CONFIRMATION_TOKEN`, `MEMBER_ACCOUNT` 및 1차 확장 회원 부가 테이블은 [1차 확장 ERD](ERD-1차-확장)와 동일하므로 반복 표기하지 않는다.
