# AI 워크플로우

이 문서는 사용자가 AI Agent에게 어떤 요청을 하면 어떤 결과를 받을 수 있는지, Agent가 어떤 프로젝트 기준으로 작업하는지를 설명한다.

`CLAUDE.md`/`AGENTS.md`는 특정 Agent 전용 파일이 아니라 프로젝트의 공통 작업 규칙을 담은 기준 문서이고, `.claude/skills/`·`.claude/agents/`는 그 규칙 위에서 반복 작업을 자동화하는 Skill과 전문 서브에이전트 정의다.

> 이 저장소에는 Claude Code용 `.claude/`와 Codex용 `.codex/`가 함께 있다. 두 디렉터리는 같은 내용을 각 Agent Tool 형식으로 미러링한 것이며, 규칙의 원문은 `CLAUDE.md`(Claude Code)와 `AGENTS.md`(Codex)다.

## 문서와 규칙의 관계

- 이 Wiki는 팀원이 AI 작업 방식을 이해하고 활용하기 위한 안내서다.
- 실행 규칙과 산출물 형식의 원본은 저장소의 `CLAUDE.md`, `AGENTS.md`, `.claude/skills/`, `.codex/skills/`다.
- 코드 작성 기준은 [Code Convention](CodeConvention)을 따른다.
- Skill이나 산출물 형식을 변경할 때는 저장소의 원본 규칙과 이 Wiki가 서로 일치하는지 확인한다.

## 기본 원칙

이 프로젝트는 "문서가 계약이다"를 최우선 원칙으로 삼는다. 요구사항·PRD·API·데이터·아키텍처·ADR이 모두 확정 문서로 존재하고, Agent의 모든 작업은 이 계약 문서를 근거로 삼는다.

- Agent는 작업 전에 `CLAUDE.md`(Claude Code) 또는 `AGENTS.md`(Codex)를 읽는다.
- 구현 전에 관련 요구사항 ID를 [제품](Requirements)·API·데이터·ADR 추적표에서 찾아 근거 문서를 먼저 읽는다.
- 규칙이 충돌하면 임의로 해석하지 않고 다음 순서를 따른다: ① 확정된 요구사항·MVP 범위 ② Accepted ADR ③ API·데이터 계약 ④ 아키텍처 상세 설계 ⑤ 구현 컨벤션 ⑥ 외부 코딩 컨벤션(NAVER Java 컨벤션).
- 요구사항, MVP 범위, API 계약, DB 구조를 임의로 변경하지 않는다. 요청 범위 밖의 리팩터링과 파일 변경을 하지 않는다.
- 새로운 라이브러리·플러그인·외부 서비스를 임의로 추가하지 않는다. 버전은 ADR에 고정돼 있다.
- 비밀키, 실제 인증정보, 개인정보를 코드·테스트·로그·문서에 남기지 않는다.
- 생성한 코드는 컴파일하고 관련 테스트를 실행한다. **검증하지 못한 항목을 완료로 보고하지 않는다.**
- 실패한 테스트와 알려진 제약은 그대로 보고한다.
- 코드와 문서가 달라지면 관련 문서를 같은 PR에서 동기화한다.
- MVP 범위 밖 기능(지도, 찜, 테마 큐레이션, 일반 사용자 로그인, 평점·리뷰 등)은 단계마다 승인된 범위 밖이면 Route와 메뉴 자체를 만들지 않는다.
- Commit, Push, 브랜치 생성, PR 생성은 사용자가 명시적으로 요청한 경우에만 수행한다.

## 사용자의 요청과 내부 작업 흐름

사용자는 내부 단계를 하나씩 요청할 필요가 없다. Agent는 자연어 요청의 범위에 맞춰 필요한 단계만 수행한다.

```text
요구사항·계약 확인
→ 작업 분해(도메인/계층 경계 기준)
→ 병렬 구현 위임(전문 서브에이전트)
→ 빌드·테스트
→ 독립 리뷰(교차 검증)
→ 수정·재검증
→ Commit / PR (요청 시에만)
```

예를 들어 `"방문 관계 등록 기능 구현하고 리뷰까지 해줘"` 요청 하나에 계약 확인, 도메인별 병렬 구현, 빌드·테스트, 교차 리뷰가 함께 사용될 수 있다. 다음 단계에 검증된 입력이 필요하지만 아직 준비되지 않았다면(예: 요구사항 ID 불명, API 계약 미확정), Agent는 필요한 선행 내용을 먼저 확인하거나 멈추고 사용자에게 확인한다.

## Skill과 주요 결과

| Skill | 기준 문서 | 주요 결과 |
| --- | --- | --- |
| 구현-리뷰 워크플로 | `.claude/skills/implement-review-workflow/SKILL.md` | 계약 확인 → 도메인별 병렬 구현 → 빌드·테스트 → 교차 리뷰 → 수정·재검증까지 마친 변경분과 종료 보고 |
| PR 리뷰 트러블슈팅 | `.claude/skills/troubleshoot-pr-review/SKILL.md` | 미해결 리뷰 스레드별 판단(수정 필요/이미 해결/수정 불필요/결정 필요), 최소 수정, 트러블슈팅 기록, 스레드 답글·해결 |

전용 구현 Skill은 따로 없다. 단순 구현 요청에는 `CLAUDE.md`/`AGENTS.md` 공통 규칙, 관련 계약 문서, 현재 코드 구조, [Code Convention](CodeConvention)을 함께 적용한다.

### 전문 서브에이전트 (`.claude/agents/`)

Skill 안에서, 또는 사용자가 병렬 작업을 요청했을 때 위임 대상으로 사용하는 역할별 Agent다.

| 서브에이전트 | 담당 |
| --- | --- |
| `spring-boot-engineer` | Spring Boot 백엔드 로직·도메인·API |
| `nextjs-developer` | Next.js 프론트엔드 |
| `postgres-pro` | PostgreSQL 스키마·쿼리·인덱스 |
| `docker-expert` | Docker Compose·컨테이너 설정 |
| `code-reviewer` | 코드 품질, 버그, 보안, 컨벤션 위반 리뷰 |
| `architect-reviewer` | 계층 경계·의존성 규칙·도메인 경계 위반 리뷰 |
| `security-auditor` | 인증 경계, 비밀키·개인정보 노출, 관리자 API 보호 여부 리뷰 |
| `test-automator` | 테스트 규칙에 맞는 테스트 작성·보완 |

## 요청별 사용법

### 기능을 구현하고 리뷰까지 마치고 싶을 때

```text
"방문 관계 등록 기능 구현하고 리뷰까지 해줘."
(.claude/skills/implement-review-workflow)
```

- Agent가 하는 일: 요구사항·API·데이터·ADR 추적표에서 근거 문서를 찾고, 도메인/계층 경계로 작업을 쪼개 `spring-boot-engineer`·`nextjs-developer`·`postgres-pro`·`docker-expert`에 병렬 위임한 뒤 빌드·테스트를 실행하고, `code-reviewer`·`architect-reviewer`·`security-auditor`로 교차 리뷰해 확정된(CONFIRMED) 문제만 수정·재검증한다.
- 결과물: 검증된 코드·테스트 변경, 빌드/테스트 결과, 리뷰에서 수정한 항목과 스킵한 항목, 남은 제약 요약.
- 추가하면 좋은 조건: 요구사항 ID, 대상 Workstream, 바꾸면 안 되는 API/DB 계약.

### 단순 구현만 요청하고 싶을 때

```text
"이 API 엔드포인트 구현해줘."
(CLAUDE.md/AGENTS.md 공통 규칙, Wiki Code Convention)
```

- Agent가 하는 일: 관련 계약 문서와 현재 코드 구조를 확인하고 프로젝트 컨벤션에 맞춰 구현과 검증을 수행한다.
- 결과물: 요청 범위의 코드·테스트 변경, 변경 파일과 검증 결과 요약.
- 추가하면 좋은 조건: 대상 파일이나 도메인, 바꾸면 안 되는 동작, 실행할 테스트.

### PR 리뷰 피드백을 처리하고 싶을 때

```text
"내 PR에 달린 리뷰 코멘트 처리해줘."
(.claude/skills/troubleshoot-pr-review)
```

- Agent가 하는 일: 본인이 작성한 PR의 미해결 스레드를 모두 확인해 스레드별로 판단(수정 필요/이미 해결/수정 불필요/결정 필요)하고 문제 유형을 분류한 뒤, `수정 필요` 항목만 최소 범위로 고치고 테스트로 검증한다. 재사용 가치가 있는 문제는 `docs/troubleshooting/`에 기록을 남기고, 검증된 스레드에만 인라인 답글을 달아 해결 처리한다.
- 결과물: 스레드별 처리 결과 표, 수정된 코드와 테스트, 트러블슈팅 기록(해당 시), 스레드 답글·해결 상태.
- 추가하면 좋은 조건: PR 번호, 우선적으로 처리할 스레드, 커밋/푸시 권한 범위.

### 현재 변경사항만 리뷰해보고 싶을 때

```text
"지금까지 바꾼 거 리뷰해줘."
(code-reviewer, architect-reviewer, security-auditor 병렬 호출)
```

- Agent가 하는 일: 현재 diff를 기준으로 코드 품질·계층 경계·보안 관점을 병렬로 검토하고, 재현 가능한 지적(CONFIRMED)과 취향에 가까운 의견을 구분해 보고한다. 이 단계만으로는 자동 수정하지 않는다.
- 결과물: 우선순위가 매겨진 CONFIRMED 지적 목록, 참고용 의견 목록.
- 추가하면 좋은 조건: 리뷰 범위(전체/특정 도메인), 특히 우려되는 부분(예: 인증 경계, 트랜잭션 원자성).

## 요청할 때 알아둘 점

- 사용자는 Skill 이름을 외우지 않고 원하는 결과를 자연어로 요청하면 된다.
- 요청 예시 아래 괄호는 참고 정보이며 반드시 입력할 명령어가 아니다.
- 대상 기능, 요구사항 ID, 바꾸면 안 되는 계약(API/DB), 완료 조건을 함께 알려주면 결과가 더 정확해진다.
- 실제 Commit, Push, PR 생성처럼 외부 상태를 변경할 작업은 명시적으로 요청해야 진행된다 — 확정 승인 없이 자동으로 진행하지 않는다.
- MVP 범위 밖 기능(지도, 찜, 큐레이션, 일반 로그인 등은 단계별로 이미 승인된 확장에서만 취급)을 요청하면 Agent가 범위 확인을 먼저 요청할 수 있다.

## 산출물과 저장 위치

| 산출물 | 저장 위치 | 형식 기준 |
| --- | --- | --- |
| 요구사항·PRD | `docs/01-requirements/`, `docs/04-product/prd/` | 저장소 문서 컨벤션(`related_documents` frontmatter, 한국어 서술) |
| API·데이터 계약 | `docs/05-specs/api/`, `docs/05-specs/data/` | [API Spec](API-Spec) 및 하위 단계 문서와 동기화 |
| ADR | `docs/07-adr/` | Accepted ADR 형식, [ADR 인덱스](https://github.com/team-youngkk/masit-on/blob/develop/docs/07-adr/adr-index.md) |
| 트러블슈팅 기록 | `docs/troubleshooting/pr-<번호>-<이름>.md`, `ops-<날짜>-<이름>.md` | `.claude/skills/troubleshoot-pr-review/assets/troubleshooting-record-template.md` |
| PR 리뷰 스레드 코멘트·답글 | GitHub PR 인라인 스레드 | `.claude/skills/*/assets/review-thread-*-template.md` |
| Wiki 문서 | Wiki 전용 저장소(`masit-on.wiki`) | 이 문서와 [API Spec](API-Spec)/[ERD](ERD-MVP) 페이지 스타일 |

Template에 필요한 정보가 없으면 임의로 채우지 않는다. 미확정 정보는 문서에 맞는 별도 항목(가정, 확인 필요)으로 구분한다.

## 작업 단계별 확인 기준

### 계약 확인과 작업 분해

- 요구사항·API·데이터·ADR 추적표에서 근거 문서를 찾아 확인한다.
- [소유권](https://github.com/team-youngkk/masit-on/blob/develop/docs/03-team/ownership.md)에서 이 작업이 어느 Workstream에 속하는지, 공통 파일(Spring Boot/Docker, 프론트 공통 Layout, Flyway 순서, 인증 공통) 소유자와 충돌하지 않는지 확인한다.
- [트러블슈팅 기록](https://github.com/team-youngkk/masit-on/blob/develop/docs/troubleshooting/README.md)에서 같은 파일·도메인·계약을 다룬 과거 기록을 찾아, 여전히 유효한 재발 방지 항목만 이번 작업의 제약으로 삼는다.
- 서로 파일이 겹치지 않는 독립 단위로 나누고, 도메인(`restaurant`/`creator`/`video`/`visit`/`orchestration`/`security`)이나 계층(`presentation`/`application`/`domain`/`infrastructure`) 경계를 분해 기준으로 쓴다.

### 구현과 테스트

- 현재 코드 구조와 컨벤션을 확인하고 요청된 범위만 변경한다.
- Application은 자신의 `port.out`만 호출하고, 다른 도메인 Entity를 직접 참조하지 않으며, Entity를 API에 노출하지 않는다.
- 빌드·테스트를 실행한다(`docker compose up -d postgres redis wiremock` 후 `./gradlew clean build`). 실패한 테스트나 컴파일 오류는 통과할 때까지 반복해서 고친다.
- 검증하지 못한 항목은 완료로 보고하지 않는다.

### 리뷰

- 코드·diff·계약 문서처럼 확인 가능한 근거를 사용한다.
- 구체적인 실패 시나리오(입력→결과)가 있는 지적만 CONFIRMED로 분류하고, 취향에 가까운 의견과 구분한다.
- 서로 다른 리뷰어가 같은 지점을 다른 이유로 지적하면 우선순위를 올린다.
- API 계약, DB 스키마, 라이브러리 버전을 바꿔야 하는 지적은 자동으로 고치지 않고 소유자 합의가 먼저 필요함을 보고한다.

### Commit과 Pull Request

- Commit은 하나의 이해 가능한 작업 단위로 구성한다.
- PR에는 실제 diff, 관련 Issue, 수행한 테스트와 확인하지 못한 항목을 구분해 기록한다.
- 브랜치명, Conventional Commits, `Closes #이슈번호`, AI 생성 표기 금지, 최소 2인 승인 등 `CLAUDE.md` 9절(Git 협업) 규칙을 따른다.

## Agent Tool별 사용법

### Claude Code

1. 프로젝트 루트에서 Claude Code를 실행한다.
2. 작업 전에 `CLAUDE.md`를 먼저 확인하도록 요청한다.
3. 구현 대상, 변경 범위, 지켜야 할 계약(API/DB/ADR)과 실행할 검증 명령을 함께 명시한다.
4. 병렬 위임이나 교차 리뷰가 필요하면 Skill 사용을 명시적으로 요청한다(예: "구현하고 리뷰까지 해줘").
5. 코드 수정 후 변경 파일, 수행한 테스트, 확인하지 못한 항목을 구분해 요약하게 한다.
6. Commit, PR, Issue처럼 외부 상태가 변경될 수 있는 작업은 사용자가 명시적으로 요청한 범위 안에서만 진행하게 한다.

```text
"CLAUDE.md와 관련 계약 문서를 먼저 확인하고,
방문 관계 등록 API 구현하고 리뷰까지 해줘.
구현 컨벤션과 기존 패키지 구조를 지켜줘.
수정 후 변경 파일, 실행한 테스트, 확인하지 못한 항목을 요약해줘."
```

이 요청은 내부적으로 `implement-review-workflow` Skill과 관련 서브에이전트(`spring-boot-engineer`, `code-reviewer`, `architect-reviewer`, `security-auditor` 등)를 함께 사용할 수 있다.

### Codex

1. 프로젝트 루트에서 Codex를 실행한다.
2. 작업 전에 `AGENTS.md`와 `.codex/skills/`, `.codex/agents/` 문서를 먼저 확인하도록 요청한다.
3. `AGENTS.md`는 `CLAUDE.md`의 규칙을 Codex 작업 방식에 맞게 옮긴 문서이므로, 두 문서의 규칙이 다르게 보이면 임의로 한쪽을 택하지 않고 권위 순서와 원문을 확인하도록 요청한다.
4. 구현 대상과 적용할 계약·컨벤션을 지정한다.

```text
"AGENTS.md와 .codex 문서를 먼저 읽고,
찜 목록 조회 API를 요구사항과 API 계약 기준으로 구현해줘.
구현 컨벤션과 기존 패키지 구조를 지켜줘."
```

## Agent Tool 공통 사용 원칙

- 사용자가 기준 문서를 직접 지정하면 해당 기준을 우선한다.
- 문서, 커밋 메시지와 PR 설명은 저장소 기준(`CLAUDE.md` 9절)에 맞춰 작성한다.
- 일반적인 AI 답변 패턴보다 검증된 프로젝트 계약을 우선한다.
- 저장소 문서와 실제 코드가 충돌하면 임의로 결정하지 않고 최신 기준을 검증하거나 사용자에게 확인한다.
- 결과에는 변경한 파일이나 산출물, 실제 수행한 검증, 확인하지 못한 항목을 구분해 요약한다.
- Claude Code, Codex 중 어떤 도구를 사용하더라도 기준은 동일하다. 도구의 기본 동작보다 저장소의 `CLAUDE.md`, `AGENTS.md`, `.claude/`, `.codex/`, Wiki 문서를 우선한다.

## 원본 기준

- 프로젝트 규칙(Claude Code): [CLAUDE.md](https://github.com/team-youngkk/masit-on/blob/develop/CLAUDE.md)
- 프로젝트 규칙(Codex): [AGENTS.md](https://github.com/team-youngkk/masit-on/blob/develop/AGENTS.md)
- 구현-리뷰 워크플로 Skill: `.claude/skills/implement-review-workflow/SKILL.md`, `.codex/skills/implement-review-workflow/SKILL.md`
- PR 리뷰 트러블슈팅 Skill: `.claude/skills/troubleshoot-pr-review/SKILL.md`, `.codex/skills/troubleshoot-pr-review/SKILL.md`
- 전문 서브에이전트: `.claude/agents/`, `.codex/agents/`
- 코드 규칙: [Code Convention](CodeConvention)
