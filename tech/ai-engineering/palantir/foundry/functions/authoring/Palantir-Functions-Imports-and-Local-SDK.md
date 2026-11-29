---
tags: [palantir, functions, ontology]
status: done
verified_at: 2026-11-29
category: "AI엔지니어링(AIEngineering)"
---

# Ontology imports, 생성 SDK와 로컬 개발

## 권한과 생성물의 단위

Ontology type은 저장소를 담은 Project에 import되어 있어야 하고, 한 Project에 여러 Ontology를 import하는 구성은 지원하지 않는다. 같은 Project의 한 저장소에서 imports를 바꾸면 다른 저장소에도 영향을 주는지는 공식 문서에서 확인하지 못했다(미검증). 최신 TypeScript v1 template은 저장소별 `resources.json`으로 import 상태를 관리한다. 객체 타입을 선택한 것과 생성할 Ontology를 선택한 것은 별도 단계다.

TypeScript v1의 `resources.json`은 object/link/source RID, 함수와 value type의 버전을 Git으로 관리한다. format version 1이 현재 형식이며 0은 이전 방식에서 자동 migration이 필요한 상태다. value type의 서로 다른 버전을 동시에 요구하는 imports는 컴파일 충돌을 일으킨다. source와 live deployment imports에는 대응하는 `functions.json` 기능 플래그도 필요하다(아래 기능 플래그 항목).

## TypeScript v1 Resource imports sidebar

2026-11-29 resource-imports-sidebar 문서를 다시 대조한 절이다. TypeScript v1 전용이며 공식 문서는 TypeScript v2 migration을 권장한다. `resources.json`에 관한 항목은 최신 TypeScript v1 template 기준이고, 이전의 저장소 전체 imports 방식을 쓰던 저장소는 `version: 0` commit 때 patch로 자동 migration된다.

- 분류: sidebar는 import한 resource를 Ontology(object, interface, link type), Models(LMS 모델과 live deployment), Sources(REST API 같은 외부 시스템)로 나눈다. Link type은 해당 object type 아래에 의존 관계로 표시된다.
- Ontology 교체: 저장소의 모든 import resource는 같은 Ontology에 속해야 한다. 선택한 Ontology를 바꾼 뒤 import하면 다른 Ontology의 기존 imports를 덮어쓴다.
- 코드 생성: 선택을 확정하면 Code Assist가 재시작되어 코드 생성을 다시 돌린다. Import한 resource는 생성 package로 노출되므로 상대 경로가 아니라 `@foundry/ontology-api` 같은 생성 package 경로로 import하며, 정확한 경로는 resource 유형에 따라 다르다.
- API name: 코드에서 참조하려면 resource에 API name이 있어야 한다. 없으면 sidebar가 경고를 표시하고 그 자리에서 API name을 추가하는 경로를 준다.
- `resources.json` 형식: 파일은 JSON 객체 하나이며 `objectTypes`, `linkTypes`, `sources`는 `{ rid }` 배열, `functions`, `valueTypes`, `functionInterfaces`는 `{ rid, version }` 배열이고 `_comment`(string)와 `version`(integer)을 둔다. Sidebar가 이 파일을 처리할 수 없다는 경고를 띄우면 이 형식을 확인하고, Git 이력으로 동작하던 상태로 되돌릴 수 있다.
- 기능 플래그: 공식 문서가 예시로 든 일반적인 기본 `functions.json`에서는 `enableModelFunctions`와 `enableExternalSystems`가 false다. 실제 값은 저장소의 `functions.json`에서 확인한다. Import한 live deployment를 쓰려면 `enableModelFunctions`, source를 쓰려면 `enableExternalSystems`를 true로 바꾼다. 플래그 없이 import하면 저장소 checks가 실패할 수 있다.

Python/v2의 SDK는 entity를 import한 뒤 생성하고 설치해야 한다. 생성 package 이름은 첫 생성 후 바꿀 수 없다. 객체 속성이 바뀌거나 새 타입을 추가해도 기존 생성 package가 자동으로 새 계약이 되는 것은 아니다. 새 버전을 생성/설치하고, `meta.yml` 수동 수정 뒤에는 Code Assist도 갱신한다.

## 로컬 SDK와 실행 환경

Local SDK 방식은 저장소에 기록한 Ontology revision을 기준으로 SDK를 생성하고 Global branch와 연결한다. migration은 SDK 설정과 lockfile을 바꾸므로 생성 결과와 기존 imports를 함께 확인한다. 저장소의 `environments prepare`와 SDK 생성 절차를 사용하며 일반 npm 설치만으로 동일한 Ontology 계약을 얻었다고 보지 않는다.

Python 로컬 개발 가이드는 Java 21, 최신 template, Apple Silicon의 Rosetta 2 조건과 `CI`, `JEMMA`, `CA` 환경변수 간섭을 명시한다. `./gradlew vsCode` 또는 `condaDevelop`로 환경을 구성하고 테스트에는 test environment를 고른다. clone token은 짧은 수명이며 게시와 플랫폼 checks는 Foundry에 push한 뒤 수행한다.

VS Code/Code Repositories preview와 실제 배포의 인증 주체와 실행 한도는 다르다. imports, SDK 생성 성공, preview 성공을 운영 권한 검증으로 대신하지 않는다.

## 출처

- [Palantir, ontology-imports](https://www.palantir.com/docs/foundry/functions/ontology-imports)
- [Palantir, resource-imports-sidebar](https://www.palantir.com/docs/foundry/functions/resource-imports-sidebar)
- [Palantir, local-sdks](https://www.palantir.com/docs/foundry/functions/local-sdks)
- [Palantir, python-functions-on-objects](https://www.palantir.com/docs/foundry/functions/python-functions-on-objects)
- [Palantir, python-functions-local-development](https://www.palantir.com/docs/foundry/functions/python-functions-local-development)
- [Palantir, navigating-vscode](https://www.palantir.com/docs/foundry/functions/navigating-vscode)

## 관련 문서

- [[Palantir-Functions]]

공식 문서를 대조한 내용이며 실제 Foundry 환경에서 실행 검증하지 않았다.
