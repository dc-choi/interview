---
tags: [ci-cd, dependency-management, package-manager]
status: done
category: "CICD&배포(CICD&Delivery)"
aliases: ["Dependency Management", "의존성 관리"]
verified_at: 2026-09-30
---

# 의존성 관리

프로젝트가 쓰는 **외부 라이브러리와 버전을 선언, 설치, 재현 가능하게** 관리하는 것. 언어마다 도구가 다르지만 **lock 파일로 정확한 버전을 고정**한다는 원칙은 공통이다. Maven처럼 표준 lock 파일이 없는 도구는 정확한 버전 선언과 BOM으로 같은 목적을 채운다.

## 왜 필요한가

- 팀원마다 **같은 버전으로 설치**되어야 "내 환경에서는 되는데"를 방지
- **추이적 의존성**(dep of dep) 해석을 자동화
- CI, 프로덕션에서 **같은 의존성 그래프를 설치할 기반**
- 취약점 스캔, 업데이트, 롤백 자동화의 전제

## 3계층 개념

| 파일 | 역할 |
|---|---|
| **직접 선언** (e.g. `pyproject.toml`, `package.json`) | 필요한 라이브러리 이름과 **버전 범위** |
| **Lock 파일** (`poetry.lock`, `package-lock.json`) | 해석된 **정확한 버전** + 해시 |
| **가상 환경/node_modules** | 실제 설치된 바이너리 |

- 사람은 **직접 선언**만 수정
- 도구가 **lock**을 생성, 갱신
- CI, 프로덕션은 **lock 기반으로만 설치** → 해석된 의존성 그래프와 무결성의 재현 가능성을 높임

애플리케이션과 배포 산출물의 재현성을 통제하는 lock 파일은 커밋한다. 라이브러리는 생태계별 배포 규칙과 지원할 버전 범위를 함께 고려해 정책을 정한다.

Lock 파일만으로 bit-identical 바이너리가 보장되지는 않는다. OS와 CPU별 optional dependency, native build, install script 결과가 달라질 수 있으므로 런타임, 패키지 매니저, toolchain과 base image도 고정한다. 환경별 동일 배포물을 보장하려면 한 번 빌드한 artifact를 검증 후 승격한다.

### 설치 결과와 빌드 산출물 정리

세 번째 층의 설치 결과와 빌드 산출물(`node_modules`, `.venv`, Rust의 `target` 등)은 선언, lock 파일과 소스로 다시 만들 수 있으므로 오래 손대지 않은 프로젝트에서 지워 디스크를 되찾을 수 있다. npkill 1.0(2026-11-12 릴리스, MIT)은 Node.js, Python, Java, Rust, Unity, Terraform 등 20개 프로필로 이런 폴더를 찾아 크기와 프로젝트의 마지막 수정 시점을 보여 준다. 아래는 2026-11-29 README와 프로필 문서 기준이며 실행해 보지 않았다.

- **이름만으로 판별하지 않는다:** `node_modules`와 `__pycache__`는 이름으로 찾지만 `target`은 옆에 `Cargo.toml`, `pom.xml`이나 `build.sbt`가 있을 때, `.venv`는 안에 `pyvenv.cfg`가 있을 때, `.pytest_cache` 같은 캐시는 안에 `CACHEDIR.TAG`가 있을 때만 후보가 된다. 같은 이름의 폴더가 생태계마다 다른 뜻이어서다.
- **지우면 함께 사라지는 것:** 프로필 문서는 Unity의 `Library`를 지우면 모든 에셋을 다시 가져오고, Godot의 `.godot`에는 편집기 로컬 상태와 export 자격 증명이 들어 있으며, Terraform의 `.terraform`을 지우면 선택한 workspace가 `default`로 돌아간다고 적는다. Terraform 1.3 CLI 문서도 현재 workspace 이름을 `.terraform`에 저장한다고 적는다. 파생물이라도 다시 만드는 시간과 그 안에만 있는 로컬 상태를 확인하고 지운다.
- **도구는 후보만 찾는다:** README는 결과가 관례에 기반하고 지워도 되는지는 범위에 달렸으니 검토한 뒤 지우라고 한다. 실행에 `node_modules`가 필요한 설치 앱은 경고로 표시하거나 기본으로 숨긴다. `--dry-run`, `--json`과 `--older-than 90` 같은 조건으로 대상을 먼저 확인하고, 화면 없는 일괄 삭제(`--delete-all -y`)는 `--targets`로 대상 이름을 지정해야 동작한다.

lock 파일이 없는 프로젝트의 설치 결과는 지운 뒤 같은 버전으로 다시 만든다는 보장이 없으므로, 정리 전에 lock 파일이 커밋돼 있는지 본다(적용 제안).

## 언어별 도구

Python(pip, pipenv, Poetry, uv와 가상 환경), JavaScript/TypeScript(npm, Yarn, pnpm과 `package.json`의 특수 의존성 필드, `overrides`), Java/Kotlin(Maven과 Gradle), Go와 Rust의 도구별 사용법과 버전별 변경은 [[Dependency-Management-Language-Tools|언어별 의존성 관리 도구]]에서 다룬다.

## 버전 범위 표기

```
"^1.2.3"  → >=1.2.3, <2.0.0  (caret, 메이저 고정)
"~1.2.3"  → >=1.2.3, <1.3.0  (tilde, 마이너 고정)
"1.2.3"   → 정확히 1.2.3
"*"       → 어떤 버전이든 (위험)
"^1.2.0 || ^2.0.0" → 두 범위 중 하나를 만족 (1.x 또는 2.x)
```

**Semver 원칙**: `MAJOR.MINOR.PATCH`. MAJOR는 호환 깨짐, MINOR는 기능 추가, PATCH는 버그 수정.

팀 정책:
- 라이브러리 개발: 넓은 범위 (`^1.2.3`) — 소비자가 최신 사용 가능
- 애플리케이션: **lock 파일로 정확 버전 고정** → 재현 가능성 최우선

## 보안, 유지보수

### 취약점 스캔
- **Dependabot** (GitHub 내장) — 취약한 의존성에 자동 PR
- **Snyk**, **Renovate** — 정기 스캔 + 업데이트 제안
- **npm audit** — npm 내장
- `pip-audit` — PyPA가 별도로 배포하는 도구로, `pip install pip-audit` 등으로 설치
- `gradle dependencyCheckAnalyze` — OWASP `org.owasp.dependencycheck` 플러그인을 적용한 뒤 실행하는 Gradle task

### 업데이트 전략
- **주기적 소규모** 업데이트가 **드물고 대규모**보다 안전
- 의존성 업데이트 PR은 **CI 전체가 통과**해야 머지

### License 체크
- 의존성 라이선스가 **자사 라이선스와 호환**되는지 확인
- GPL 계열이 프로프라이어터리 프로젝트에 섞이면 위험
- 자동화: `license-checker`, FOSSA

## 흔한 실수

- **Lock 파일을 gitignore** → 팀원마다 버전 불일치 → "왜 내 로컬에서만 깨지지?"
- **전역 설치 남용** (`npm install -g`) → 프로젝트 간 버전 충돌
- **`*` 버전 사용** → 어느 날 갑자기 메이저 업데이트로 CI 빨개짐
- **오래 방치** → 한 번에 수십 개 major 업데이트 → 지옥
- **devDependencies 혼동** — 빌드용 도구가 프로덕션에 설치됨

## Dev vs Prod 의존성

- **Dependencies** (prod): 런타임에 필요한 것 (express, pg, requests)
- **DevDependencies**: 개발, 빌드, 테스트에만 필요 (jest, eslint, prettier, typescript)

빌드 단계에는 TypeScript 같은 dev 의존성이 필요할 수 있다. 실행용 이미지나 배포 단계에서는 필요하지 않은 dev 의존성을 제외한다. npm CLI v11과 v12는 `--omit=dev`, pnpm은 `--prod`, Yarn의 modern release는 `yarn workspaces focus --production`을 쓴다. npm v11과 v12의 `--production`은 `--omit=dev`의 deprecated alias다.

## 면접 체크포인트

- Lock 파일을 커밋해야 하는 이유 (재현 가능성)
- `^`와 `~`의 의미 차이
- Poetry가 pip보다 나은 점
- pnpm이 npm, yarn 대비 디스크를 절약하는 방법 (content-addressable store와 하드링크, 심링크는 non-flat `node_modules` 구조에 사용)
- Dependabot, Snyk 같은 취약점 스캔 자동화

## 출처
- [velog @city7310 — 백엔드가 이정도는 해줘야 함 8. 의존성 관리 도구 결정](https://velog.io/@city7310/%EB%B0%B1%EC%97%94%EB%93%9C%EA%B0%80-%EC%9D%B4%EC%A0%95%EB%8F%84%EB%8A%94-%ED%95%B4%EC%A4%98%EC%95%BC-%ED%95%A8-8.-%EC%9D%98%EC%A1%B4%EC%84%B1-%EA%B4%80%EB%A6%AC-%EB%8F%84%EA%B5%AC-%EA%B2%B0%EC%A0%95)
- [pnpm, Motivation](https://pnpm.io/motivation)
- [Poetry, Managing dependencies](https://python-poetry.org/docs/managing-dependencies/)
- [Yarn, `workspaces focus`](https://yarnpkg.com/cli/workspaces/focus)
- [npm Docs, Config production](https://docs.npmjs.com/cli/v11/using-npm/config#production)
- [npm Docs, Config production (v12)](https://docs.npmjs.com/cli/v12/using-npm/config#production)
- [Maven, Introduction to the Dependency Mechanism](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html)
- [OWASP Dependency-Check Gradle Plugin — OWASP](https://github.com/dependency-check/dependency-check-gradle)
- [npkill README — GitHub, voidcosmos/npkill](https://github.com/voidcosmos/npkill) — 2026-11-29 기능, 옵션, 민감 결과 숨김과 삭제 전 검토 안내 대조
- [npkill Profiles — GitHub, voidcosmos/npkill](https://github.com/voidcosmos/npkill/blob/main/docs/profiles.md) — 프로필별 대상, `nextTo`와 `contains` 판별 규칙, 삭제 시 주의
- [npkill v1.0.0 릴리스 — voidcosmos](https://github.com/voidcosmos/npkill/releases/tag/v1.0.0) — 2026-11-12 공개
- [Terraform CLI v1.3.x, Managing Workspaces](https://developer.hashicorp.com/terraform/cli/v1.3.x/workspaces) — 현재 workspace 이름을 `.terraform`에 저장한다는 문장. 최신판 문서에서는 같은 문장을 찾지 못했다
- [npkill - node_modules와 빌드 캐시를 찾아 지우는 터미널 도구 — GeekNews](https://news.hada.io/topic?id=38033)
- [인프런, 가장 쉬운 Node.js, package.json](https://www.inflearn.com/courses/lecture?courseId=336276&unitId=276704)
- [인프런, 가장 쉬운 Node.js, npm](https://www.inflearn.com/courses/lecture?courseId=336276&unitId=277123)

## 관련 문서
- [[Dependency-Management-Language-Tools|언어별 의존성 관리 도구]] — Python, JavaScript/TypeScript, Java/Kotlin, Go, Rust의 도구별 사용법
- [[Version-Control-Tooling|버전 관리 도구]]
- [[Development-Workflow|개발 워크플로]]
- [[Dependency-Selection|의존성 선택]]
- [[Dependency-Catalogs|의존성 카탈로그와 모노레포 운영 정책]]
- [[Dependency-Vulnerability-Scanning|의존성 취약점 스캔]]
- [[Supply-Chain-Security|공급망 보안]]
