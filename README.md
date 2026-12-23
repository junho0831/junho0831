# 박준호 (Junho Park)
### Data / Batch Backend Engineer

Java/Spring Boot 백엔드와 Python/Airflow 데이터 파이프라인을 개발합니다. 데이터 수집·적재부터 검색, 인증, 장애 재처리까지 운영 흐름을 연결하고, 데이터 정합성과 복구 가능성을 개선해 왔습니다.

- **현재**: 엔셀 프로 · 백엔드 개발자 (`2025.01 ~ 현재`)
- **관심 분야**: 데이터·배치 파이프라인, 백엔드 API, 실시간 상태 정합성
- **기술 블로그**: [so-dak.com](https://so-dak.com)
- **이메일**: junho6667@gmail.com

## 주요 성과

| 프로젝트 | 개선 내용 | 기록된 결과 |
| :--- | :--- | :--- |
| **Prism** | PostgreSQL 청크 조회·파싱과 파티션 COPY 적재 중첩 실행 | 약 **1,973만 건** RAW 처리 시간 **4,175초 → 2,896초 (30.6% 단축)** |
| **SMIP** | 공통 예외·검증 응답 표준화, JUnit5/Mockito 회귀 테스트 | 장애 분석 **40분 → 12분**, 동일 오류 재발률 **30% 감소** |
| **KMS** | GitLab CI/CD·Docker 기반 빌드·테스트·배포 표준화 | 릴리스 **1시간 → 25분**, 배포 실패 비율 **5% → 0%** |
| **SmartQ** | LangChain 기반 사내 문서 RAG 검색 API | 응답 정확도 **60% → 80%**, 답변 대기 **5분 → 1분**, 상담팀 **주당 12시간 절감** |
| **SafeCash** | 정기 배치 자동화 및 운영자 재처리 API | 데이터 정합성 이슈 **월 3건 → 0건** |

Prism 성능 수치는 약 1,973만 건 RAW 작업, `chunk_size=30000` 조건의 운영 비교 기록입니다.

## 기술 스택

- **Backend**: Java, Python, Spring Boot, JPA, MyBatis, REST API, FastAPI
- **Data / Batch**: PostgreSQL, MySQL, Airflow, FTP, Server-side Cursor, COPY, Range Partition, Crontab
- **State / Search**: Redis, Elasticsearch, Lua Script, DB Outbox, RabbitMQ, Redis Pub/Sub
- **Auth / Testing**: Spring Security, JWT, OAuth2, JUnit5, Mockito
- **Realtime / Infra**: LiveKit, WebRTC, Docker, Nginx, SSL, DNS
- **AI / Mobile**: OpenAI API, LangChain, RAG, Flutter, WebView, On-Device OCR

## 경력

### 엔셀 | 프로 · 백엔드 개발자
`2025.01 ~ 현재`

**Prism — Airflow 데이터 처리 자동화**

- Java FTP 배치를 Python/Airflow로 이관하고, 단일 작업 내부에 다운로드·검증·변환·업로드·DB 저장·원본 정리 흐름을 구성했습니다. ER Dose RAW/EUV 파싱은 별도 DAG로 분리했습니다.
- FTP 이미지·텍스트 결합 처리에서 업로드 성공과 DB commit 이후 원본을 삭제하도록 순서를 정리했습니다. RUPI 이미지 메타데이터에는 `source_file` unique constraint와 upsert를 적용했습니다.
- 운영 로그의 필드명 변형·단위·정수 표현을 정규화하고, 개별 필드 실패는 `NULL`로 처리해 전체 행 유실을 방지했습니다.
- 서버사이드 커서 기반 청크 조회·파싱과 range partition COPY 적재를 겹쳐 실행해 처리 시간을 단축했습니다.
- DIE 수율·불량 유형과 EUV Root Cause를 일별 집계했습니다. 날짜 범위별 DELETE 후 INSERT로 집계를 교체하며, 두 SQL이 별도로 실행되므로 삽입 실패 시 재시도가 필요합니다.

**DataForge — Spring 검색·인증·관리 API**

- Elasticsearch 비활성·예외 상황에서 DB fallback 검색을 제공하고, ES/DB 응답 형식과 정렬 정책을 통일했습니다.
- Refresh Token 저장·검증·회전·삭제를 Redis TTL 기준으로 일원화했습니다.
- 인덱스·unique constraint와 함께 신청·승인·반려·관리자 수정·재색인·시트 동기화 API를 구현했습니다.

**SMIP — 공통 예외 처리 및 회귀 테스트**

- 공통 예외 처리 계층과 validation 응답을 표준화하고, 반복 장애 사례를 JUnit5/Mockito 회귀 테스트로 고정했습니다.
- Vue.js 화면 상태를 MVVM·공통 스토어 구조로 정리했습니다.

### (주) 헥토 | AI개발팀 선임 · 백엔드 개발자
`2023.10 ~ 2024.07`

- **KMS**: GitLab CI/CD·Docker로 빌드·테스트·배포를 표준화하고, Nginx·Staging 환경에서 배포 전 API 검증 경로를 분리했습니다.
- **SmartQ**: OpenAI API·LangChain 기반 문서 맥락 검색 API를 모듈로 분리해 기존 시스템에 적용했습니다.

### (주) 헥토이노베이션 | 마이데이터팀 선임
`2022.08 ~ 2023.10`

- **SafeCash**: Crontab 정기 배치로 데이터 동기화를 자동화하고 실행 이력·결과 로그를 제공했습니다.
- Admin UI/API에 조회·수정·재처리를 연결해 운영자가 복구할 수 있는 흐름으로 개선했습니다.

## 개인 프로젝트

### VoiceLink | 실시간 매칭·음성 통화
`2024 ~ 현재` · 개인 서비스 · [서비스](https://voice-link.co.kr)

`Java` `Spring Boot` `Redis` `Lua` `DB Outbox` `RabbitMQ` `LiveKit` `Docker`

- AI를 구현·디버깅·문서화 보조 도구로 활용해 설계·개발·배포·운영을 1인으로 진행했습니다.
- Redis ZSET·Presence TTL·Lua Atomic Claim으로 후보 조회·선점을 원자화하고, 매칭 확정 전후 Cancel Marker를 재검증해 취소 후 이전 결과 반환과 중복 선점을 방지했습니다.
- DB Outbox와 TTL 결과 키로 결과 회수 경로를 확보했습니다. `FOR UPDATE SKIP LOCKED`·lease token으로 선점 및 완료 권한을 제어하고 지수 백오프·최대 재시도를 적용했습니다.
- RabbitMQ 발행기가 활성화된 경우 우선 발행하고, 실패 시 활성화된 Redis Pub/Sub 발행기로 전환하는 경로를 구현했습니다.
- DB 종료 상태와 `PESSIMISTIC_WRITE`로 세션 종료를 직렬화하고, Docker·Nginx·SSL·TURN 포트포워딩·DNS를 직접 구성했습니다.

### 쿠폰포켓 (Pocket Portal) | 쿠폰 관리·중고거래 준비 앱
`2026.08 ~ 현재` · 단독 개발 · `2026.11 Google Play 배포`

[Google Play에서 보기](https://play.google.com/store/apps/details?id=com.pocketportal.pocket_portal)

`Flutter` `Android` `WebView` `On-Device OCR` `로컬 알림`

- 기획·구현부터 스토어 심사·배포까지 단독으로 진행했습니다.
- 외부 통신 없는 온디바이스 OCR·이미지 로컬 처리, 유효기간 알림, 지도 연동 사용처 검색과 쿠폰 검색·보관·회수 흐름을 구현했습니다.
- 중고거래 준비에 바코드 마스킹·판매글 초안을 적용하고, WebView 자동 입력이 어려운 경우 복사·붙여넣기 fallback을 제공했습니다.
- 모바일 화면의 정보 우선순위·빈 상태·사진 접근 권한 안내와 고정 액션 바의 본문 겹침을 개선했습니다.

### Card Draft: Three Factions | 모바일 덱빌딩 카드 RPG
`2026.11 ~ 현재` · 1인 제작 · `Google Play 배포`

[Google Play에서 보기](https://play.google.com/store/apps/details?id=com.card_draft)

`Android` `Deck Building RPG` `AI-Assisted Development`

- AI 코딩 도구와 반복 프로토타이핑을 활용해 모바일 싱글플레이 덱빌딩 카드 RPG를 제작·출시했습니다.
- 3대 세력 필살기, 5칸 전장, 상태 이상·시너지 등 턴제 전투 규칙과 데이터 구조를 설계했습니다.
- Android 16 호환성을 검증하고 오프라인 환경의 모바일 조작 안정성을 점검했습니다.

## 오픈소스 기여

공개 저장소에 머지된 PR 10건 (2026.12) — Java/Spring 백엔드와 Python 데이터·CLI 품질 개선 중심입니다.

- **sdlc-pro/spring-lens** (Java/Spring) — 트랜잭션 실행 정보 저장 계층의 인터페이스 3종(`TransactionInfoRepository`, `TransactionExecutionInfoListener`, `TransactionInfoIdGenerator`)과 영속화 핸들러(`TransactionExecutionInfoPersistenceHandler`)를 추가한 PR 4건 머지 ([#703](https://github.com/sdlc-pro/spring-lens/pull/703), [#704](https://github.com/sdlc-pro/spring-lens/pull/704), [#705](https://github.com/sdlc-pro/spring-lens/pull/705), [#707](https://github.com/sdlc-pro/spring-lens/pull/707))
- **Vicente-MD/jev-resilience** (Java/WebFlux) — HTTP 200 응답 안의 성공·거절·점검 상태를 구분하는 의미적 실패 테스트 추가 ([#7](https://github.com/Vicente-MD/jev-resilience/pull/7)), 결제 예제 테스트를 Java 17·21 CI 매트릭스에서 실행하도록 워크플로 보강 ([#47](https://github.com/Vicente-MD/jev-resilience/pull/47)), 장애 탐지 휴리스틱 픽스처에서 놓친 장애와 오탐을 비교하는 테스트 추가 ([#57](https://github.com/Vicente-MD/jev-resilience/pull/57))
- **elkins-lab/synth-pdb** (Python) — f-string 로깅 호출 237곳을 lazy `%` formatting으로 전환하고 Ruff `G004` 규칙 도입 ([#71](https://github.com/elkins-lab/synth-pdb/pull/71))
- **arviz-devs/arviz-stats** (Python, 데이터 분석) — `fmt="long"` 요약 출력에서 좌표 컬럼이 반올림돼 원본 값이 왜곡되던 문제 수정 ([#639](https://github.com/arviz-devs/arviz-stats/pull/639))
- **memtomem/memtomem** (Python CLI) — `mm session events` 사용자를 올바른 `mm session list`/`start` 명령으로 안내하도록 CLI 동작 수정 및 분기 테스트 추가 ([#4283](https://github.com/memtomem/memtomem/pull/4283))

## 열린 PR

### 오픈소스 (검토 중)

- [checker-framework #8071](https://github.com/typetools/checker-framework/pull/8071) — Ensure soundness of StructuralEqualityComparer (`2026-08-29`)
- [testcontainers-java #12001](https://github.com/testcontainers/testcontainers-java/pull/12001) — Expose MySQL and PostgreSQL protocol ports in ClickHouseContainer (`2026-08-29`)
- [testcontainers-java #12000](https://github.com/testcontainers/testcontainers-java/pull/12000) — Support SHA256 digests and Image IDs in image cache lookup (`2026-08-29`)
- [spring-boot-migrator #1064](https://github.com/spring-projects-experimental/spring-boot-migrator/pull/1064) — docs(testing): add OpenRewrite test runner script and usage guide (`2026-04-12`)

### 개인 저장소

- [career-ops #1](https://github.com/junho0831/career-ops/pull/1) — docs: archive three So-dak article refinements (초안, `2026-10-11`)
- [PythonStudy #8](https://github.com/junho0831/PythonStudy/pull/8) — Feature/query refactor (`2026-09-03`)
- [loopers-junho #21](https://github.com/junho0831/loopers-junho/pull/21) — refactor: 코틀린 → 자바 변경 (`2025-09-21`)

## 학력 · 교육

- **동명대학교 로봇시스템공학과** (`2015.03 ~ 2019.03`) — 학점 3.72 / 4.5, 졸업 작품: 도립진자 제어 시스템 설계 및 구현
- **Loopers 백엔드 코스** (`2025.07 ~ 2025.10`) — Spring Boot 대용량 이커머스 플랫폼 설계·구현 과정 수료
- **비트컴퓨터 · 헥토그룹 Java Full-Stack 채용교육** (`2022.04 ~ 2022.07`) — 640시간
- **공공빅데이터 교육** (`2020.08 ~ 2020.09`) — 우수상
- **포스텍 · 포스코 AI / Big Data 교육** (`2019.04 ~ 2019.06`) — 최우수조 선정

## 링크

[기술 블로그](https://so-dak.com) · [VoiceLink](https://voice-link.co.kr) · [쿠폰포켓](https://play.google.com/store/apps/details?id=com.pocketportal.pocket_portal) · [Card Draft](https://play.google.com/store/apps/details?id=com.card_draft) · [GitHub](https://github.com/junho0831)
