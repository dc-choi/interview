---
tags: [palantir, functions, ontology]
status: done
verified_at: 2026-11-29
category: "AI엔지니어링(AIEngineering)"
---

# 실행 한도와 serverless/deployed 선택

## 시간과 메모리

일반 함수의 기본 elapsed time은 60초이며 설정 가능하다. Live preview 최대 280초, Automate 비동기 최대 4시간은 서로 다른 실행 경계다. TypeScript v1의 CPU 시간 30초와 메모리 128MB는 elapsed time과 별도로 제약된다.

v2/Python serverless 메모리는 기본 1,024MiB, 구성 범위 512~5,120MiB로 문서화되어 있다. v2는 최대 8 vCPU와 약 5GB 환경을 설명한다. deployed Python은 기본 2GB이며 현재 함수 설정 페이지에서 메모리를 바꿀 수 없다. 이 기본값과 배포 resource 설정은 구분한다. 함수 페이지에서 조정하는 한도와 배포 서비스의 CPU/GPU/memory 구성은 같은 UI가 아니다.

TypeScript v1은 단일 스레드로 실행되어 한 번에 한 계산만 한다. 대신 object set과 link 로드는 병렬로 걸 수 있다. TypeScript v2와 Python은 Node.js `worker_threads`와 Python `threading`으로 멀티스레딩을 쓸 수 있다.

## 게시한 함수의 조회와 설정

게시한 함수는 Ontology Manager의 Functions 탭에서 이름, 설명, API name, RID 등 메타데이터로 찾는다. overview에서 입력/출력, 사용 이력과 성공/실패 수, P95 실행 시간을 보고, 설정을 지원하는 함수만 Configuration 탭이 나타난다.

함수 설정은 버전별이다. template TypeScript v1 3.512.0/Python 0.423.0 이상에서 이전 버전의 설정을 상속하는 계약이 있으므로 구형 template에서 새 release가 같은 설정을 가진다고 가정하지 않는다. stable release는 이전 stable, prerelease는 이전 버전 선택 규칙을 확인한다.

## 배포 모드

Serverless는 지원되는 환경에서 기본이며 여러 버전을 실행 시 사용할 수 있다. deployed는 장기 실행 서비스로 GPU와 service discovery 같은 기능이 필요할 때 사용하며 실행하지 않아도 할당 자원 비용이 생긴다. repository의 한 버전이 전체 함수를 제공하므로 일부 함수만 업그레이드한 것처럼 소비자를 방치하지 않는다.

Deployed 설정 변경은 restart와 중단을 만들 수 있다. in-memory cache는 restart 때 사라지며 영속 상태가 아니다. 외부 OAuth token 갱신이 필요한 워크플로는 deployed의 제한을 확인하고 serverless를 검토한다.

## Snapshot 설정

Snapshot은 함수 안의 연속된 Ontology 조회가 같은 시점의 데이터를 보게 하며, 하나의 snapshot을 재사용해 읽기 성능도 높인다. Function-backed Action의 snapshot 동작은 action type의 isolation level과 함수의 snapshot 설정이 함께 정한다. Snapshot isolation 모드의 action은 읽기 성능 이점을 받고, read committed 모드의 action은 snapshot을 끈다.

| 설정 | 쓰는 경우 |
|---|---|
| Default (권장) | snapshot 관련 오류가 없으면 그대로 둔다 |
| Disable snapshots | 실행 중 매 조회마다 최신 데이터가 필요하거나, 긴 실행으로 snapshot 오류가 날 때 |
| Enable snapshots | 모든 읽기에 일관된 시점과 더 나은 읽기 성능이 필요하고 실행 중 데이터가 갱신되지 않아도 될 때. 대부분에는 권장하지 않는다 |

Function-backed Action의 backing function은 Default로 둔다. Disable snapshots는 snapshot isolation과, Enable snapshots는 read committed와 호환되지 않아 실행이 실패할 수 있다([[Palantir-Actions-and-Functions|Action 격리 수준]]).

Source를 쓰는 함수는 기본적으로 snapshot 없이 live 데이터로 실행된다. 이런 함수는 쓰기나 외부 시스템 호출을 할 수 있어 snapshot 강제를 권장하지 않는다. 긴 실행의 stale snapshot 오류와 외부 효과를 함께 검토하고, 자원 한도를 늘려 데이터 일관성 문제를 해결했다고 보지 않는다.

## 출처

- [Palantir, enforced-limits](https://www.palantir.com/docs/foundry/functions/enforced-limits)
- [Palantir, manage-functions](https://www.palantir.com/docs/foundry/functions/manage-functions)
- [Palantir, functions-deployed](https://www.palantir.com/docs/foundry/functions/functions-deployed)
- [Palantir, consistency-guarantees](https://www.palantir.com/docs/foundry/action-types/consistency-guarantees)

## 관련 문서

- [[Palantir-Functions]]

공식 문서를 대조한 내용이며 실제 Foundry 환경에서 실행 검증하지 않았다.
