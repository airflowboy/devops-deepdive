# Phase 0 — Foundation (Linux/Bash/Git + Spring 앱 + Docker) 실행 계획

> **협업 모델 (중요):** 이 계획은 일반 구현 플랜과 다릅니다. **모든 코드/스크립트/설정은 사용자가 직접 작성**합니다. Claude는 각 태스크의 목표·배경·완료 기준·힌트를 제공하고, 작성된 결과물을 **시니어 리뷰**합니다. 따라서 각 태스크에는 정답 코드가 들어있지 않습니다 — 대신 "무엇을, 왜, 어디까지" 만들어야 하는지가 명시됩니다.

**Goal:** Spring Boot + Postgres 2-tier 앱을, git 워크플로우·멀티스테이지 Docker·bash 자동화와 함께 로컬에서 손으로 직접 구축한다.

**Architecture:** 단일 Spring Boot REST API + Postgres. Phase 0에서는 클라우드/K8s 없이 전부 로컬. 컨테이너는 멀티스테이지 빌드, 로컬 오케스트레이션은 docker compose.

**Tech Stack:** Java 21 + Spring Boot 3.x, Postgres 16, Docker / docker compose, Bash, Git.

**완료 기준(Phase 전체):** `./scripts/up.sh` 한 번으로 앱+DB가 컨테이너로 뜨고, health 엔드포인트와 최소 1개 CRUD API가 동작하며, 모든 변경이 의미있는 단위로 커밋되어 있다. 그리고 아래 "DeepDive 질문"에 스스로 답할 수 있다.

---

## 진행 방식 (태스크마다 반복)

1. Claude가 태스크 목표/배경/완료기준 제시 → 2. 사용자가 직접 작성 → 3. "리뷰 요청" → Claude 시니어 리뷰 → 4. 통과 시 커밋 후 다음 태스크.

각 태스크 끝의 **DeepDive 질문**은 리뷰 시 구두로 점검합니다 (개념 체득 확인용).

---

## 먼저 결정할 것 (Task 1 시작 전)

- **빌드 도구**: Gradle vs Maven — Task 2 착수 시 함께 결정. (추천: Gradle Kotlin DSL, 다만 이유는 그때 설명)
- **자바 버전**: 21 LTS 가정. 로컬에 JDK 21 설치 여부 확인 필요.

---

## Task 1: 디렉토리 구조 & Git 워크플로우 확립

**목표:** 앞으로 모든 Phase가 얹힐 레포 구조와 git 규율을 세운다.

**만들 것:**
- `app/` (Spring 프로젝트가 들어갈 자리), `scripts/` (bash 자동화), `docs/` (이미 존재).
- 브랜치 전략 결정 (추천: `main` + `feat/*` 단기 브랜치). 직접 `feat/phase0-bootstrap` 브랜치를 만들어 작업.
- 커밋 컨벤션 결정 (추천: Conventional Commits — `feat:`, `chore:`, `docs:`).

**완료 기준 (acceptance criteria):**
- [ ] `feat/phase0-bootstrap` 브랜치에서 작업 중이다.
- [ ] 최상위 `.gitignore`가 빌드 산출물/시크릿/IDE 파일을 제외한다 (이미 초안 존재 — 검토·보완).
- [ ] 최소 2개 이상의 커밋이 Conventional Commits 형식으로 존재한다.

**DeepDive 질문:** `git switch -c`와 `git checkout -b`의 차이는? `.gitignore`에 이미 추적 중인 파일을 넣으면 왜 안 빠지나? merge vs rebase는 각각 언제?

**리뷰 포인트(Claude):** 브랜치/커밋 메시지 품질, .gitignore 누락 항목(예: `.gradle/`, `HELP.md`).

---

## Task 2: Spring Boot 앱 스켈레톤 생성

**목표:** 최소한의 실행 가능한 Spring Boot REST 앱을 만든다 (아직 DB 없이).

**만들 것:**
- [start.spring.io](https://start.spring.io) 또는 CLI로 프로젝트 생성. 의존성: **Spring Web, Spring Data JPA, PostgreSQL Driver, Spring Boot Actuator, Validation**.
- 가장 단순한 도메인 1개를 직접 정함 (예: `Memo`, `Task`, `Book` 중 택1) — 필드 3~4개.
- `GET /actuator/health`가 200을 반환하도록 actuator 활성화.

**완료 기준:**
- [ ] `./gradlew bootRun` (또는 `mvnw`)으로 앱이 8080에서 뜬다.
- [ ] `curl localhost:8080/actuator/health` → `{"status":"UP"}`.
- [ ] 아직 DB 연결은 없으므로 JPA 자동설정이 앱 기동을 막지 않도록 처리 (datasource 미설정 시 동작 방식을 직접 확인).

**DeepDive 질문:** Spring Boot의 "자동 설정(auto-configuration)"이란? `@SpringBootApplication`이 합치고 있는 3개 애노테이션은? Actuator는 왜 운영에서 중요한가 (K8s liveness/readiness와 연결됨 — Phase 1 복선)?

**리뷰 포인트:** 패키지 구조(layered vs feature), 불필요 의존성 여부, 버전 호환성.

---

## Task 3: 도메인 + REST API + SQL 직접 작성

**목표:** 선택한 도메인에 대해 Entity / Repository / Controller와 스키마 SQL을 손으로 작성한다.

**만들 것:**
- JPA Entity 1개 + Spring Data `JpaRepository`.
- REST 컨트롤러: 최소 `POST`(생성), `GET /{id}`(조회), `GET`(목록). 입력 검증(`@Valid`) 포함.
- **스키마 SQL 직접 작성** (`app/src/main/resources/schema.sql` 또는 마이그레이션 도구 — Flyway/Liquibase 도입은 선택). DDL을 직접 써보는 게 목적이므로 `ddl-auto=none` 또는 `validate` 권장.

**완료 기준:**
- [ ] (DB 연결 후 검증할 항목이므로 Task 4와 연동) API 3종이 정상 동작.
- [ ] 잘못된 입력 시 400과 의미있는 에러 응답.
- [ ] DDL을 사용자가 직접 작성했고 ORM 자동생성에 의존하지 않는다.

**DeepDive 질문:** `ddl-auto`의 옵션(none/validate/update/create)별 위험성은? ORM이 생성하는 SQL을 어떻게 로그로 확인하나? N+1 문제란?

**리뷰 포인트:** SQL 타입 선택, 인덱스/제약조건, 컨트롤러-서비스-레포 책임 분리, 에러 응답 일관성.

---

## Task 4: 로컬 Postgres 연결 (env 기반 설정 / 12-factor)

**목표:** 앱을 로컬 Postgres에 연결하되, 설정을 **환경변수**로 주입한다(하드코딩 금지).

**만들 것:**
- 로컬 Postgres를 Docker로 단독 기동 (`docker run ... postgres:16`).
- `application.yml`에서 datasource URL/user/password를 **환경변수 placeholder**(`${DB_URL}` 등)로 읽게 구성.
- 연결 확인 후 Task 3의 API를 실제로 호출해 데이터가 DB에 들어가는지 확인.

**완료 기준:**
- [ ] 코드/설정 어디에도 비밀번호가 하드코딩되어 있지 않다.
- [ ] `POST`로 만든 데이터가 `GET`으로 조회되고, 컨테이너 재기동(볼륨 유지) 후에도 남아있다.
- [ ] DB 접속정보를 바꿔도 코드 수정 없이 환경변수만으로 동작한다.

**DeepDive 질문:** 12-factor의 "config in environment"가 왜 중요한가 (Phase 1의 ConfigMap/Secret, Phase 3의 CI 시크릿과 직결)? 커넥션 풀(HikariCP)이란?

**리뷰 포인트:** 시크릿 노출 여부, 프로파일 분리(local/docker), 연결 실패 시 동작.

---

## Task 5: 멀티스테이지 Dockerfile 작성

**목표:** 빌드 단계와 런타임 단계를 분리한 최적화된 이미지를 손으로 작성한다.

**만들 것:**
- `app/Dockerfile`: stage 1에서 Gradle/Maven으로 빌드, stage 2에서 JRE 슬림 이미지에 jar만 복사.
- `.dockerignore`로 빌드 컨텍스트 최소화.
- 레이어 캐싱을 고려한 순서 (의존성 다운로드 레이어 분리).

**완료 기준:**
- [ ] `docker build`로 이미지가 빌드되고 `docker run`으로 앱이 뜬다(외부 DB 필요).
- [ ] 최종 이미지에 빌드 도구/소스가 포함되지 않는다 (멀티스테이지 효과 확인 — `docker history` 또는 이미지 크기로).
- [ ] 코드 변경 없이 재빌드 시 의존성 레이어가 캐시된다.

**DeepDive 질문:** 멀티스테이지가 왜 이미지 크기/보안에 유리한가? `COPY` 순서가 캐시에 미치는 영향은? JRE vs JDK 이미지 차이? distroless란?

**리뷰 포인트:** 베이스 이미지 선택, non-root 유저 실행 여부, 레이어 순서, 이미지 크기.

---

## Task 6: docker compose로 앱+DB 오케스트레이션

**목표:** 앱과 Postgres를 한 번에 띄우고, 헬스체크/의존성/네트워크/볼륨을 직접 구성한다.

**만들 것:**
- `compose.yaml`: `app` 서비스 + `db` 서비스.
- `db`에 healthcheck, `app`은 `depends_on: condition: service_healthy`.
- named volume으로 DB 데이터 영속화, 사용자 정의 network.
- 환경변수는 `.env` 파일로 주입 (`.env`는 gitignore 확인).

**완료 기준:**
- [ ] `docker compose up`만으로 DB→앱 순서로 정상 기동.
- [ ] `docker compose down` 후 다시 `up` 해도 데이터 유지(볼륨), `down -v`면 초기화.
- [ ] 앱이 DB 준비 전에 떠서 죽지 않는다(헬스체크 동작 확인).

**DeepDive 질문:** `depends_on`만으로는 왜 "DB 준비 완료"를 보장 못 하나? compose network에서 서비스 디스커버리는 어떻게 되나(서비스명=호스트명)? volume vs bind mount?

**리뷰 포인트:** 헬스체크 정확성, 시크릿 처리, 재시작 정책, 포트 노출 범위.

---

## Task 7: Bash 자동화 스크립트

**목표:** 반복 작업을 멱등성 있는 bash 스크립트로 묶고, 셸 스크립팅을 체득한다.

**만들 것:**
- `scripts/up.sh` (빌드+기동), `scripts/down.sh`(정리), `scripts/smoke.sh`(health + 샘플 API를 curl로 검증).
- 모든 스크립트에 `set -euo pipefail`, 사용법 출력, 종료 코드 처리.

**완료 기준:**
- [ ] `./scripts/up.sh` → 전체 스택 기동 → `./scripts/smoke.sh`가 통과(실패 시 비-0 종료).
- [ ] 스크립트가 실행 권한(`chmod +x`)을 갖고, 어떤 디렉토리에서 호출해도 동작(경로 처리).
- [ ] `set -euo pipefail`의 각 옵션 효과를 설명할 수 있다.

**DeepDive 질문:** `set -e`/`-u`/`-o pipefail` 각각의 의미? `$?`, `$@`, `$0`은? 스크립트가 호출 위치에 독립적이려면(`cd "$(dirname "$0")"`) 왜 필요한가?

**리뷰 포인트:** 에러 핸들링, 멱등성, 하드코딩된 경로/값, 셸 호환성(bash vs sh).

---

## Task 8: Phase 0 마무리 & 회고

**목표:** 브랜치를 정리하고 Phase 0 산출물을 통합한 뒤, 학습을 정리한다.

**완료 기준:**
- [ ] `feat/phase0-*` 브랜치를 `main`에 병합 (PR 형식 권장 — 단, 원격은 Phase 3에서. 로컬 merge로 진행).
- [ ] README에 "로컬 실행 방법"(up/down/smoke) 문서화.
- [ ] Phase 0 회고: 위 DeepDive 질문 중 막혔던 것 정리 → `docs/`에 짧은 노트.

**다음 Phase 연결:** Phase 0의 actuator health → Phase 1의 liveness/readiness probe. env 설정 → ConfigMap/Secret. compose 서비스 디스커버리 → K8s Service. 이 연결고리를 회고에 적어두면 Phase 1이 자연스러워짐.

---

## Self-Review (계획 vs 스펙 점검)

- **스펙 커버리지:** 스펙 Phase 0 항목(Linux/Bash, Git, Spring 앱, Docker)을 Task 1·7(bash/git), 2~4(Spring), 5~6(Docker)이 모두 커버. ✅
- **협업 제약 반영:** 정답 코드 미포함, 완료기준+힌트+리뷰포인트 중심 — 사용자 직접 작성 원칙 준수. ✅
- **용어 일관성:** actuator/health, env 주입, 멀티스테이지, 헬스체크 용어가 태스크 간 일관. ✅
- **미결정 사항:** 빌드 도구(Gradle/Maven), 마이그레이션 도구(Flyway 여부)는 의도적으로 해당 태스크에서 결정하도록 남김. ✅
