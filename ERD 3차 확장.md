# ERD — 3차 확장

> [개요](API-Spec)로 돌아가기 · [2차 확장 ERD](ERD-2차-확장) 대비 신규 13개 테이블
> 기준: `src/main/resources/db/migration/V4__create_third_expansion_ai_schema.sql` ~ `V8__add_ai_registration_unit_and_food_category_mapping.sql`
> **V1~V8 누적 · 38개 테이블**

## 최초 초안 대비 정정 사항

최초 작성 당시(V1~V7·34개 테이블) 이후 추가된 마이그레이션을 반영해 아래 내용을 정정했다.

| 구분 | 내용 | 도입 버전 |
| --- | --- | --- |
| 신규 테이블 | `ADMIN_ACCOUNT_MIGRATION_MAP` — 통합 로그인 전환을 위한 관리자 계정 이관 매핑 | V6 |
| 신규 테이블 | `AI_REGISTRATION_UNIT` — AI 후보를 장소 단위로 분리한 등록 단위·판정 결과 | V8 |
| 신규 테이블 | `FOOD_CATEGORY_MAPPING` — Kakao 카테고리·메뉴 표현 → `food_category` 매핑 기준정보 | V8 |
| 신규 테이블 | `AI_REGISTRATION_UNIT_REVIEW` — 등록 단위 사후 조작(`CONFIRM`/`DISCARD`/`ROLLBACK`/`ADJUST_CATEGORY`) append-only 감사 이력 | V8 |
| 컬럼 추가 | `MEMBER_ACCOUNT.role` — 회원·관리자 통합 로그인을 위한 역할 컬럼(`MEMBER`\|`ADMIN`) | V6 |
| 컬럼 추가 | `YOUTUBE_CHANNEL_WATCH.last_error_at` | V5 |
| 컬럼 추가 | `AI_CANDIDATE_SNAPSHOT.candidate_truncated` | V8 |

---

```mermaid
erDiagram
    ADMIN_ACCOUNT ||--o{ ADMIN_ACCOUNT_MIGRATION_MAP : maps
    MEMBER_ACCOUNT ||--o{ ADMIN_ACCOUNT_MIGRATION_MAP : "promoted to"
    ADMIN_ACCOUNT ||--o{ AI_EXTRACTION_JOB : triggers
    AI_EXTRACTION_JOB ||--o| AI_EXTRACTION_TEMPORARY_INPUT : encrypts
    AI_EXTRACTION_JOB ||--o{ AI_CANDIDATE_SNAPSHOT : produces
    AI_EXTRACTION_JOB ||--o{ AI_EXTRACTION_ATTEMPT : logs
    AI_CANDIDATE_SNAPSHOT ||--o{ AI_CANDIDATE_TAG_REVIEW : reviews
    AI_CANDIDATE_SNAPSHOT ||--o{ TAG_DEFINITION : "created from"
    TAG_DEFINITION ||--o{ VISIT_TAG : tags
    VISIT ||--o{ VISIT_TAG : "tagged by"
    AI_CANDIDATE_SNAPSHOT ||--o{ VISIT_TAG : "created from"
    AI_CANDIDATE_SNAPSHOT ||--o{ AI_REGISTRATION_UNIT : splits
    AI_REGISTRATION_UNIT ||--o{ AI_REGISTRATION_UNIT_REVIEW : audits
    MEMBER_ACCOUNT ||--o{ AI_REGISTRATION_UNIT_REVIEW : performs
    FOOD_CATEGORY ||--o{ FOOD_CATEGORY_MAPPING : maps
    CREATOR ||--o| YOUTUBE_CHANNEL_WATCH : watches
    AI_CANDIDATE_SNAPSHOT ||--o{ AI_EXTRACTION_MANUAL_REVIEW : "manually reviewed"

    ADMIN_ACCOUNT_MIGRATION_MAP {
        uuid admin_account_id PK, FK
        varchar normalized_email UK
        varchar migration_disposition
        uuid member_account_id "optional, UK, FK"
        varchar approval_record_id
        timestamp created_at
    }

    AI_EXTRACTION_JOB {
        uuid id PK
        varchar source
        varchar priority
        varchar youtube_channel_id
        varchar youtube_video_id
        varchar video_url
        varchar input_mode
        bytea input_hash
        varchar provider
        varchar model_version
        varchar prompt_version
        varchar schema_version
        varchar execution_status
        varchar result_completeness "optional"
        smallint attempt_count
        varchar lease_owner "optional"
        timestamp lease_expires_at "optional"
        varchar error_category "optional"
        varchar retry_reason "optional"
        timestamp created_at
        timestamp started_at "optional"
        timestamp finished_at "optional"
    }

    AI_EXTRACTION_TEMPORARY_INPUT {
        uuid job_id PK, FK
        bytea ciphertext
        varchar encryption_key_id
        timestamp expires_at
        timestamp created_at
    }

    AI_CANDIDATE_SNAPSHOT {
        uuid id PK
        uuid job_id FK
        integer snapshot_version "UK with job_id"
        jsonb candidate_fields
        jsonb candidate_tags
        jsonb field_confidences
        jsonb evidence
        jsonb missing_fields
        varchar review_status
        uuid reviewed_by "optional, FK"
        varchar review_reason "optional"
        timestamp reviewed_at "optional"
        timestamp created_at
        uuid registered_restaurant_id "optional, FK"
        uuid registered_creator_id "optional, FK"
        uuid registered_video_id "optional, FK"
        uuid registered_visit_id "optional, FK"
        boolean restaurant_created "optional"
        boolean creator_created "optional"
        boolean video_created "optional"
        boolean visit_created "optional"
        boolean candidate_truncated "신규 컬럼 · V8"
    }

    TAG_DEFINITION {
        uuid id PK
        varchar tag_code UK
        varchar tag_type
        varchar display_name
        jsonb aliases
        varchar status
        varchar source
        uuid created_from_snapshot_id "optional, FK"
        timestamp created_at
        timestamp updated_at
    }

    AI_CANDIDATE_TAG_REVIEW {
        uuid id PK
        uuid snapshot_id FK
        varchar candidate_tag_id
        varchar decision
        uuid replacement_tag_definition_id "optional, FK"
        varchar reason "optional"
        varchar decision_source
        uuid reviewed_by "optional, FK"
        timestamp reviewed_at
        varchar manual_tag_code "optional, append-only"
    }

    VISIT_TAG {
        uuid id PK
        uuid visit_id FK
        uuid tag_definition_id FK
        varchar source
        numeric confidence "optional"
        jsonb evidence
        varchar extractor_version "optional"
        timestamp created_at
        uuid created_from_snapshot_id "optional, FK"
    }

    AI_EXTRACTION_ATTEMPT {
        uuid id PK
        uuid job_id FK
        smallint attempt_no "UK with job_id"
        varchar provider_request_id "optional"
        timestamp started_at
        timestamp finished_at
        varchar outcome
        varchar error_category "optional"
        integer input_tokens "optional"
        integer output_tokens "optional"
        bigint estimated_cost_minor "optional"
    }

    YOUTUBE_CHANNEL_WATCH {
        uuid id PK
        uuid creator_id UK, FK
        varchar youtube_channel_id UK
        boolean enabled
        varchar subscription_status
        bytea subscription_token_hash "optional"
        timestamp last_notification_at "optional"
        timestamp last_renewed_at "optional"
        varchar last_error_category "optional"
        timestamp last_error_at "optional, 신규 컬럼 · V5"
        timestamp created_at
        timestamp updated_at
    }

    AI_EXTRACTION_MANUAL_REVIEW {
        uuid id PK
        uuid snapshot_id FK
        varchar decision
        varchar previous_review_status
        uuid reviewed_by FK
        varchar reason
        timestamp reviewed_at
    }

    AI_REGISTRATION_UNIT {
        uuid id PK
        uuid snapshot_id FK
        integer unit_index "UK with snapshot_id"
        varchar restaurant_name
        varchar review_status
        varchar block_reason "optional"
        jsonb place_decision "optional"
        jsonb category_decision "optional"
        uuid registered_restaurant_id "optional, FK"
        uuid registered_creator_id "optional, FK"
        uuid registered_video_id "optional, FK"
        uuid registered_visit_id "optional, FK"
        jsonb reused_resources
        varchar executed_by
        timestamp decided_at
        timestamp rolled_back_at "optional"
        timestamp discarded_at "optional"
    }

    FOOD_CATEGORY_MAPPING {
        uuid id PK
        varchar source_type
        varchar pattern
        varchar match_type
        uuid food_category_id FK
        smallint priority
        boolean active
        timestamp created_at
        timestamp updated_at
    }

    AI_REGISTRATION_UNIT_REVIEW {
        uuid id PK
        uuid registration_unit_id FK
        varchar decision
        varchar reason "optional"
        jsonb submitted_supplements "optional"
        jsonb previous_category_decision "optional"
        jsonb reverted_registration "optional"
        uuid reviewed_by FK
        timestamp reviewed_at
    }
```

> `MEMBER_ACCOUNT`에는 [1차 확장 ERD](ERD-1차-확장) 대비 통합 로그인용 `role varchar NOT NULL DEFAULT 'MEMBER'` 컬럼이 V6에서 추가된다(`ADMIN_ACCOUNT_MIGRATION_MAP`을 통해 과거 관리자 계정을 이관). `REGION`, `FOOD_CATEGORY`, `ADMIN_ACCOUNT`, `RESTAURANT`, `CREATOR`, `VIDEO`, `VISIT`, `CONFIRMATION_TOKEN`과 1·2차 확장 테이블은 이전 단계 ERD와 동일하므로 반복 표기하지 않는다.
