---
tags: [testing, testcontainers, integration-test, docker, idempotent]
status: done
category: "테스트&품질(Testing&Quality)"
aliases: ["TestContainers Integration", "Testcontainers 통합 테스트", "멱등성 있는 테스트", "minipg", "단일 실행 파일 PostgreSQL"]
verified_at: 2026-09-03
---

# Testcontainers 통합 테스트: 기본 원리

통합 테스트의 오래된 딜레마: **"실제 환경에 가깝되 항상 같은 결과"**. 실제 DB는 공유 리소스 오염이 문제, H2 같은 인메모리는 DB 특화 기능 누락, Docker Compose는 포트 충돌, 설정 파일 분리. **Testcontainers**는 이 사이에서 **Java/Kotlin 코드로 Docker 컨테이너를 관리**해 각 테스트가 깨끗한 환경을 얻게 한다. 핵심 가치는 **멱등성**.

## 핵심 명제

- **멱등성** = 여러 번 실행해도 같은 결과
- 공유 DB, 외부 서비스에 의존하면 **타 팀 변경**으로 테스트가 깨진다
- **Testcontainers**는 Docker 컨테이너를 **테스트 수명주기에 맞춰** 생성, 파괴
- **Random 포트**, **코드로 관리**, 직접 격리 설계 시 **병렬화 가능**이 차별점

## 통합 테스트 환경 비교

| 방식 | 장점 | 단점 |
|---|---|---|
| **Local 실제 DB** | 실제 환경과 유사 | 멱등성 파괴, 타인 변경 영향, DDL 수동 관리 |
| **In-memory DB (H2 등)** | 빠름, 격리 | **DB 특화 기능 테스트 불가**(PostgreSQL JSONB, MySQL FullText 등) |
| **Embedded Library** | 특화 기능 가능 | 일부 DB만 지원, OS/버전 제약 |
| **Docker Compose** | 실 환경 재현 | 설정 파일 별도 관리, **포트 충돌**, 병렬 테스트 제약 |
| **Testcontainers** | 코드로 관리, Random 포트, 수명주기와 데이터 격리 설계 시 병렬화 가능 | Docker 필요 |
| **실제 엔진을 내장한 단일 실행 파일** (minipg) | Docker 없이 실제 PostgreSQL 바이너리, 폴더 하나에 데이터와 설정 | 초기 단계, 가상화 계층의 성능 비용, 지원 엔진이 하나 |

Testcontainers의 우위는 **테스트 코드 안에 인프라 선언**이 들어가는 것.

## Docker 없이 실제 엔진을 띄우는 단일 실행 파일

minipg(MIT)는 Docker Hub의 `postgres:18-alpine` 이미지를 실행 파일에 넣고, hyper9(h9)의 Linux 호환 계층으로 Alpine의 PostgreSQL 바이너리를 호스트 하이퍼바이저 위에서 직접 실행한다. Linux 커널을 부팅하지 않고 h9의 Plan 9 커널이 시스템 호출에 답한다. 아래는 2026-11-29 README 기준이며 실행해 보지 않았다.

- **폴더 하나가 DB다:** `.pgdb` 디렉터리에 설정과 생성된 superuser 비밀번호(`minipg.toml`), 평범한 PostgreSQL 데이터 디렉터리(`pgdata/`)와 잠금 파일이 들어가고 옆에는 아무것도 쓰지 않는다. 멈춘 `.pgdb`는 폴더처럼 복사할 수 있지만 서버가 도는 동안 원본을 복사하면 일관성이 보장되지 않아 `pg_dump`를 쓴다.
- **필요할 때 켜고 쉬면 끈다:** 명령에 서버가 필요하면 백그라운드 서버를 띄워 이어지는 명령이 함께 쓰고, 클라이언트 연결이 없는 상태가 `MINIPG_IDLE`초(기본 60) 이어지면 멈춘다. 잠금으로 `.pgdb` 하나에 서버 프로세스를 하나만 둔다. `minipg run app.pgdb -- npm start`는 `DATABASE_URL`과 `PG*` 환경 변수를 넣어 앱을 실행하고 앱의 종료 코드를 그대로 돌려준다.
- **CI:** Linux 바이너리는 정적 링크라 따로 설치할 것이 없다. x86_64 Linux에서는 `/dev/kvm`이 없어도 Linux 5.11 이상이면 h9 네이티브 백엔드로 돌아 `--privileged`나 장치 권한도 필요 없지만, 네이티브 백엔드는 x86_64에만 있어 arm64 Linux에는 `/dev/kvm` 읽기 쓰기가 필요하다. 첫 명령이 내장 루트(약 90MB)를 풀므로 그 캐시 디렉터리를 CI 캐시에 둔다.
- **대가:** 제작자 측정으로 h9 네이티브 백엔드(KVM 없는 x86_64 Linux)는 클라이언트 하나에서 네이티브보다 약 2배, 부하에서 6~12배 느리고 새 연결에 약 27ms가 들며, KVM과 Hypervisor.framework 백엔드는 측정하지 않았다. README의 플랫폼 표 기준 실제로 실행해 시험한 것은 x86_64 Linux의 네이티브 백엔드와 Windows의 WHP뿐이고, arm64 Linux는 빌드만 확인했으며 Apple Silicon macOS에서는 실행한 적이 없다. h9이 fork 때 백엔드 프로세스의 메모리를 복사해 연결 하나가 약 33MB를 쓴다고도 적는다. 이미지에서 LLVM을 빼 PostgreSQL의 JIT도 꺼져 있다. README는 h9을 연구 프로토타입이라 부르고 다시 만들 수 없는 데이터를 맡기지 말라고 한다.
- **정렬 기준:** 새 클러스터는 PostgreSQL builtin 제공자의 `C.UTF-8` 로캘로 만든다. 코드 포인트 값만으로 정렬하고 libc를 쓰지 않아, README는 플랫폼과 버전에 관계없이 같게 정렬해 libc 갱신으로 텍스트 인덱스가 무효가 될 일이 없다고 설명한다. 내장 기본값인 PostgreSQL 18의 문서(19 문서도 같은 문장)는 같은 이름의 libc 로캘도 플랫폼마다 다르게 동작할 수 있다고 적는다. 같은 문서는 이 정렬(`pg_c_utf8`)이 코드 포인트로 정렬하면서 `lower`, `upper`, `initcap`과 정규식의 문자 분류에는 Unicode 규칙을 쓴다고 적고 그 동작 전체의 안정성을 같은 메이저 버전 안으로 둔다. 같은 코드 포인트 정렬에 ASCII 글자만 글자로 다루는 `ucs_basic`은 모든 버전에서 안정적이라고 적으므로, 메이저 버전에 묶이는 부분은 대소문자 변환과 문자 분류이고 코드 포인트 순서 자체는 아닌 것으로 읽힌다(두 항목을 비교한 해석).

운영 DB가 언어별 정렬을 쓰면 로컬의 `ORDER BY` 결과가 운영과 달라질 수 있다. 빠른 로컬 반복에 쓰더라도 지금 플랫폼이 시험된 조합인지 먼저 보고, 정렬, collation과 동시 연결 성능에 기대는 테스트는 운영과 같은 엔진 버전과 설정에서 돌린다([[Migration-Backed-Test-Database#Cache key와 결정적 dump|collation을 포함한 cache key]], 적용 제안).

## 기본 동작 원리

- JUnit, Kotest, Spring Boot Test에 통합
- 테스트 수명주기에 맞춰 컨테이너 **시작, 정지**
- 내부에서 **Random 포트**를 할당 → 포트 충돌 없음
- 컨테이너 종료 시 자동 정리

## 출처
- [Testcontainers for Java, JUnit 5 Quickstart](https://java.testcontainers.org/quickstart/junit_5_quickstart/)
- [Testcontainers for Java, JUnit 5 Integration](https://java.testcontainers.org/test_framework_integration/junit_5/)
- [minipg README — GitHub, progrium/minipg](https://github.com/progrium/minipg) — 2026-11-29 구조, `.pgdb` 구성, 서버 수명, CI 조건, 플랫폼 표의 백엔드와 시험 범위, 성능과 알려진 한계 대조. 성능은 제작자 측정이고 실행하지 않았다
- [PostgreSQL 18 Documentation, Locale Support](https://www.postgresql.org/docs/18/locale.html) — 2026-11-29 builtin 제공자의 `C.UTF-8`, libc 로캘의 플랫폼 차이 대조. 19 문서도 같은 문장이다
- [PostgreSQL 18 Documentation, Collation Support](https://www.postgresql.org/docs/18/collation.html) — 2026-11-29 `pg_c_utf8`과 `ucs_basic`의 정렬, 대소문자 변환과 문자 분류, 안정성 범위 대조. 19 문서도 같은 문장이다
- [minipg: PostgreSQL을 단일 실행 파일로 실행하기 — GeekNews](https://news.hada.io/topic?id=37897)
