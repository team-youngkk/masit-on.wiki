# 맛잇온(masit-on)

**영상 속 맛집을 한눈에**

맛잇온은 유튜버가 실제로 방문한 맛집을 지역, 음식 카테고리, 유튜버 기준으로 탐색하고 관련 영상까지 확인할 수 있는 웹 서비스입니다.

유튜브에 흩어진 맛집 정보를 맛집 중심으로 구조화해, 사용자가 원하는 조건으로 빠르게 찾고 방문 근거가 되는 원본 영상까지 이어서 확인할 수 있도록 돕습니다.

## 서비스가 해결하는 문제

- 맛집 정보가 여러 영상과 채널에 흩어져 있어 직접 찾아 정리해야 하는 불편
- 지역이나 음식 종류별로 맛집을 비교하기 어려운 문제
- 특정 유튜버가 방문한 맛집만 모아 확인하기 어려운 문제

맛잇온은 관리자가 검증한 맛집·유튜버·영상·방문 관계를 연결해 이 문제를 해결합니다.

## 제공 범위

### MVP

- 맛집 목록 조회, 이름 검색, 서울 자치구·음식 카테고리·유튜버 필터
- 맛집 상세 정보, 방문 유튜버, 관련 YouTube 원본 영상 확인
- 관리자 인증과 맛집·유튜버·영상·방문 관계 등록
- 계정 없이 공개 맛집 탐색

### 1차 확장

- 일반 회원 가입·로그인과 이메일 인증·비밀번호 재설정
- 맛집 찜하기와 최근 본 맛집
- 지도 기반 맛집 탐색
- 유튜버 상세 정보와 방문 맛집·영상 조회

### 2차 확장

- 개인 컬렉션
- 현재 찜 수 기준 인기 맛집
- 관리자가 편집·게시하는 공개 큐레이션
- 회원 제보·신고와 처리 결과 알림

### 3차 확장

- 기존 맛집 검색 조건으로 연결되는 자연어 검색
- 관리자 영상 등록과 YouTube 채널 Webhook을 이용한 AI 영상 정보 추출
- 사용자가 선택한 2~5개 맛집의 자동차 이동 순서를 제안하는 코스 추천

각 확장 기능의 세부 계약과 초기 제외 범위는 해당 단계의 Requirements·API Spec·ERD 문서에서 관리합니다.

## 운영 원칙

- 맛집과 유튜버의 방문 관계는 실제 방문을 확인할 수 있는 영상을 근거로 등록합니다.
- 서비스 데이터는 관리자가 검증한 뒤 공개합니다.
- YouTube 원본 영상은 저장하거나 재배포하지 않고 원본 링크와 필요한 메타데이터만 관리합니다.
- AI는 검색 조건 해석과 등록 후보 생성에 사용하며, 정해진 자동 검증 경계를 통과한 결과만 공개 데이터에 반영합니다.

## 기술 스택

- Backend: Java 21, Spring Boot, Spring Data JPA
- Frontend: Next.js App Router, TypeScript
- Data: PostgreSQL, Redis, Flyway
- External integrations: Kakao Local API, YouTube Data API
- Local integration: Docker Compose

## 문서 바로가기

- [요구사항 전체](Requirements)
- [비즈니스 플로우](Business-Flow)
- [아키텍처 결정](Architecture-Decisions)
- [MVP Requirements](Requirements-MVP) · [MVP API Spec](API-Spec-MVP) · [MVP ERD](ERD-MVP)
- [1차 확장 Requirements](Requirements-1차-확장) · [1차 확장 API Spec](API-Spec-1차-확장) · [1차 확장 ERD](ERD-1차-확장)
- [2차 확장 Requirements](Requirements-2차-확장) · [2차 확장 API Spec](API-Spec-2차-확장) · [2차 확장 ERD](ERD-2차-확장)
- [3차 확장 Requirements](Requirements-3차-확장) · [3차 확장 API Spec](API-Spec-3차-확장) · [3차 확장 ERD](ERD-3차-확장)
