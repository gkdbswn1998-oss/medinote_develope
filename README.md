# MediNote

> 안전한 데이터 관리와 실시간 상담을 지원하는 AI 복약 관리 플랫폼

- **기간**: 2026.05.10 ~ 2026.06.18 (6주) · IBM AI 부트캠프 팀 프로젝트
- **팀 구성**: 3인 (백엔드 1, AI 1, 프론트엔드 1)
- **담당**: 백엔드 전반 · 보안/인증 설계 · 쿼리 최적화 · 단위 테스트 · 배포 인프라

<br>

## 주요 기능

| 기능 | 설명 |
|---|---|
| 회원 / 권한 | 사용자·약사·관리자 3계층 권한, JWT + Redis Refresh Token(TTL), 소셜 로그인, SMS·이메일 인증 |
| 약사 승인 | 약사 면허증을 S3에 업로드하고 관리자 승인 후 활동 |
| 약사 1:1 상담 | WebSocket(STOMP) 실시간 채팅, 상담 종료 시 AI 요약 |
| 처방전 OCR | 처방전·약봉투 사진을 인식해 복약 일정 자동 생성 |
| AI 챗봇 | 복용 중인 약과 건강 정보를 바탕으로 복약 질문에 답변 |
| 스마트 약통 | ESP32-S3 센서로 복약 여부를 감지해 기록 |

<br>

## 아키텍처

```mermaid
flowchart LR
    Client["Web / App"] --> RP
    Pill["스마트 약통<br/>ESP32-S3"] --> RP

    subgraph EC2["AWS EC2 · Docker"]
        RP["Nginx<br/>Reverse Proxy"] --> Auth["Auth"]
        RP --> Med["Medication"]
        RP --> Consult["Consultation"]
        RP --> AI["AI Server"]
        Consult -. Internal API .-> Auth
        Consult -. Internal API .-> Med
    end

    Auth --> Redis[("Redis")]
    Auth --> S3[("S3")]
    Auth & Med & Consult --> DB[("MySQL")]
```

- 도메인별 책임 분리와 독립 배포 구조를 위해 `Auth · Medication · Consultation` 3개 Spring Boot 컨테이너로 분리하고, 초기 운영 복잡도를 고려해 MySQL은 스키마·도메인 단위로 논리 분리했습니다.
- 외부 요청은 모두 **Nginx 리버스 프록시**를 거치며, 서버 간 내부 통신 경로(`/api/internal/**`)는 Nginx 설정에서 외부 접근을 차단합니다.

<br>

## 기술 스택

| 구분 | 기술 |
|---|---|
| Backend | Java 21, Spring Boot, Spring Security, Spring Data JPA, WebSocket(STOMP), JUnit 5, Mockito |
| Database | MySQL, Redis |
| Infra | AWS (EC2, S3, RDS, ECR), Docker, Nginx, GitHub Actions |
| AI (팀원) | Python, FastAPI, OpenAI, Qdrant |
| Frontend (팀원) | React, TypeScript, Expo |

<br>

## 핵심 역할

### 1. 보안 및 인증 아키텍처 설계
- Spring Security와 JWT로 **사용자·약사·관리자 3계층 권한** 제어
- Refresh Token은 **Redis에 TTL과 함께 저장**해 만료 및 로그아웃을 자동 관리 (`RefreshTokenRepository`)
- OAuth2 소셜 로그인, SMS·이메일 인증, 약사 면허 승인 흐름 구현

### 2. 실시간 1:1 약사 상담 서버
- **STOMP 기반 Pub/Sub** 채팅 서버 구현
- `ChannelInterceptor`로 STOMP `CONNECT` 시점에 **JWT를 사전 검증**하고, `SUBSCRIBE` 시점에 해당 상담방 참여자만 구독할 수 있도록 제한
- 메시지를 브로드캐스트하기 전에 **DB에 먼저 저장**해 대화 내역을 영구 보존 (단일 인스턴스 환경에서 `SimpleBroker` 적용, 다중 서버 확장 시 Redis Pub/Sub 등 외부 브로커 전환을 고려해 설계)

```
연결·구독      클라이언트 CONNECT (JWT 검증) → 채팅방 Topic 구독 (참여자 검증)
발행·저장      메시지 발송 → DB 우선 저장 (대화 내역 영구 보존)
브로드캐스트   Message Broker 발행 → 구독자에게 실시간 Push 수신
```

### 3. 민감 의료 데이터 암호화 및 조회 성능 확보
- **JPA `@Convert`** 로 비즈니스 로직 수정 없이 저장·조회 시점에 **`AES-256-GCM` (12바이트 랜덤 IV, 128-bit Auth Tag)** 자동 양방향 암복호화 수행
- 랜덤 IV 특성상 동일 평문도 암호문이 매번 달라져 DB 인덱스 검색이 불가한 한계를, 정확 일치(`=`) 검색 전용 **`SHA-256` 단방향 해시 컬럼(`emailHash`) `UNIQUE` 인덱스**로 해결

```
비즈니스 로직 (평문 객체) → JPA @Convert (AES-256-GCM 자동 암복호화) → MySQL (암호문 + SHA-256 해시 UNIQUE 인덱스)
```

### 4. 멀티 컨테이너 CI/CD 배포
- Nginx 리버스 프록시 앞단에서 도메인별 컨테이너로 요청을 라우팅하고 Docker 기반으로 AWS EC2에 배포
- **GitHub Actions → ECR → EC2** 자동 배포 파이프라인 구성

<br>

## 트러블슈팅

### 배포 환경 약사 면허증 S3 이미지 업로드 실패 (`Nginx 413 Request Entity Too Large`)
- **상황**: 로컬 환경에서는 정상 업로드되던 고화질 약사 면허증 이미지가 AWS EC2 + Docker 배포 환경에서만 실패·무응답 발생
- **원인 추적**: 요청 경로(`프론트엔드 → Nginx → Spring Boot → S3`)를 단계별로 점검. 컨트롤러·S3 서비스에 로그를 추가해 확인한 결과 요청이 Spring Boot까지 도달하지 못함을 확인했고, Nginx 컨테이너 에러 로그에서 기본 업로드 제한(`client_max_body_size 1MB`)으로 인한 `413 Request Entity Too Large` 차단 발견
- **해결 및 배운 점**: Nginx와 Spring Boot의 파일 업로드 제한을 모두 `15MB`로 통일하고, 초과 요청 시 명확한 `413` JSON 예외 응답을 반환하도록 `@RestControllerAdvice` 예외 처리를 추가했습니다. 장애 시 추측 대신 요청 경로를 따라 단계별 로그로 원인 구간을 좁히는 디버깅 기준을 세웠습니다.

<br>

## 수료 후 리팩토링 및 테스트

| 발견한 문제 | 개선 |
|---|---|
| 관리자 전체 회원·승인 대기 약사 조회 시 연관 엔티티(`UserProfileHealth`, `UserChronicDisease`, `PharmacistProfile`) 반복 조회로 **N+1 쿼리** 발생 | `JOIN FETCH` (`findAllWithDetails`, `findPendingPharmacistsWithProfile`)를 적용해 단건 쿼리로 최적화 |
| 일부 서비스(`AdminService`, `AuthService`)에서 `RuntimeException`을 직접 던져 500 에러가 노출되고 예외 규격이 불일치 | `@RestControllerAdvice` + `ErrorCode` Enum 기반 `CustomException`으로 글로벌 예외 처리 규격(`ErrorResponse`) 통일 |
| 역할만 확인해서 다른 약사도 환자 정보를 조회할 수 있음 | 해당 상담방의 담당 약사만 조회 가능하도록 이중 검증 (그 외 403) |
| 메시지 발신자 정보를 클라이언트가 직접 보내 위조 가능 | 발신자를 JWT 인증 객체 기준으로 서버에서 강제 설정 |
| 내부 API가 외부에 노출될 위험 존재 | Nginx 리버스 프록시에서 `/api/internal/**` 외부 접근 차단 |
| Nginx와 Spring의 업로드 한도가 달라 413 원인 파악이 어려움 | 15MB로 설정 동기화 및 초과 시 413 JSON 예외 응답 통일 |
| S3 이미지 삭제가 실제로 호출되지 않음 | S3 삭제 호출 추가 및 암호화 유틸 평문 디버그 로그 제거 |

JUnit 5 + Mockito 단위 테스트(`AdminServiceTest`, `GlobalExceptionHandlerTest`, `StompAuthChannelInterceptorTest`, `ConsultationServicePatientInfoTest`, `SmartPillTestControllerTest` 등)를 작성하고, Docker로 전체 백엔드를 실행해 실제 요청을 검증했습니다.

<br>

## 프로젝트 구조

```
├── backend-auth/           # 인증·회원·권한 (Spring Boot)
├── backend-medication/     # 복약 일정·약 정보 (Spring Boot)
├── backend-consultation/   # 약사 상담·챗봇 (Spring Boot)
├── ai-server/              # OCR·챗봇·상담 요약 (FastAPI)
├── frontend/               # 웹 (React)
├── mobile-expo/            # 앱 (Expo)
├── smartpill/              # 스마트 약통 (ESP32-S3)
├── infra/nginx/            # Nginx 리버스 프록시 설정
└── .github/workflows/      # GitHub Actions 배포 자동화
```

<br>

## 팀

| 이름 | 역할 |
|---|---|
| 하윤주 | 백엔드 |
| 팀원 1 | 프론트엔드 |
| 팀원 2 | AI |
