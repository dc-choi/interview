---
tags: [palantir, security, collaboration]
status: done
verified_at: 2026-11-30
category: "AI엔지니어링(AIEngineering)"
---

# 조직 간 협업과 고객 격리 설계

## Organization, space와 Project

사용자는 하나의 Organization에 속하고 다른 조직에는 guest가 될 수 있다. Organization은 space나 Ontology 없이 만들 수 있지만 space는 같은 이름의 Ontology를 가진다. Space에 허용된 조직이 Ontology에도 반영된다. Functions는 이 의미의 Ontology resource로 분류하지 않는다.

Space는 project를 담고, project에 허용된 조직 집합은 space의 허용 집합의 부분집합이어야 한다. 조직에 space 접근을 허용해도 모든 project나 그 안의 자원에 역할을 자동 부여하지 않는다. 조직을 space에서 제거하려면 내부 project에 남은 접근부터 제거한다.

Resource import는 project/space를 넘어 입력을 재사용하는 방법이다. 실제 접근은 import 권한, target 역할과 markings를 함께 충족해야 한다. Guest membership만으로 서로 공유되지 않은 private space 사이의 데이터를 가져올 수는 없다. 구형 filesystem 분리 환경에서는 space 간 이동 제약이 추가될 수 있다.

## 고객 구조 선택

| 요구 | 구조와 주의점 |
|---|---|
| 고객별 독립 운영 | 고객별 Organization과 private space/Ontology, guest 지원 경로 |
| 고객 간 공동 workflow | shared space/Ontology, project별 조직 범위와 restricted view |
| 공통 앱과 고객별 custom 운영 | shared space와 private space 병행, 중복 배포/변경 관리 |
| 매우 많은 소규모 고객 | 외부 사용자용 단일 Organization, 사용자/그룹 발견 차단과 행 정책 |

Private/shared는 별도의 기술적 space 유형이 아니라 허용 조직 수의 설계 구분이다. B2B라도 고객 수, 사용자 수, 데이터 공유, 개별 사용량 귀속과 custom UI 필요에 따라 구조가 달라진다. 문서의 대규모 onboarding 가능성을 무제한 quota로 해석하지 않는다.

## Marking 합성과 행 정책

저장 위치의 Organization markings는 OR로 적용된다. 반면 여러 입력을 결합하면 각 입력의 요구가 AND로 결합된다. 예를 들어 (A OR B)인 입력과 (A OR C)인 입력의 결과는 (A OR B) AND (A OR C)를 요구한다. Shared project에 저장했다는 사실만으로 이 상속 요구가 사라지지 않는다.

일반 UI에서 붙이는 비조직 marking은 AND 요구다. 결과의 접근 범위를 넓히려면 허가된 unmarking/stop_propagating/stop_requiring 또는 restricted view 처리가 필요하다. Marking 제거와 이후 행 정책을 별도 변경으로 검토한다. 행 정책을 넣었다는 사실만으로 잘못 넓힌 상위 접근이 안전해졌다고 가정하지 않는다.

B2C에서는 사용자 discoverability 차단만으로 데이터 격리가 완성되지 않는다. Restricted view에 현재 user ID와 row의 owner ID를 비교하는 정책을 두고, 생성 Action이 owner ID를 현재 사용자로 채우게 하는 식으로 데이터 경계를 설계한다. Project 권한과 조직 간 visibility도 함께 검증한다.

## 인증 구조

고객별 IdP를 직접 연동하면 대형 고객이 자체 그룹과 lifecycle을 관리하기 쉽지만 고객별 SAML 설정 수집/구성은 수동 작업이 남는다. 제공자가 federation passthrough IdP를 운영하면 대량 onboarding을 자동화하기 쉽다. 이 경우 사용자 Organization 속성을 Foundry 배정 규칙까지 전달해야 한다.

조직 속성이 빠졌을 때는 No organization 그룹으로 보내는 기본 규칙을 둬 의도하지 않은 데이터 접근을 막는다. 제공자가 직접 계정을 만드는 중앙 IdP는 B2C에 적합할 수 있으며 고객 규모별로 방법을 혼합할 수 있다.

## 중앙 개발과 다중 배포

제품화할 자원은 전용 개발 Organization의 project에서 만들고 packaging 담당자에게 해당 조직 Expand 권한을 부여한다. 배포용 store는 대상 조직이 접근 가능한 space/project에 둔다. Organization이 store project를 허용하는 것과 개별 최종 사용자가 store를 열 수 있는 것은 다른 설정이다.

Self-service 설치에는 store project의 marketplace:install-from-local-marketplace와 target space/Ontology의 marketplace:install-in 권한을 확인한다. 보통 Viewer/Editor/Owner role에 포함되지만 role을 수정한 환경에서는 실제 operation을 확인한다. Input과 linked product 접근도 별도로 필요하다.

통제된 설치는 내부 관리자만 store에 접근시키고 고객 대신 설치한다. 이를 위해 공통 입력이 있는 shared space를 쓰거나 고객 Organization에 guest로 참여한 개발자에게 target 설치와 입력 접근 권한을 준다. Packaging 때의 조직 확장 검사를 정상 통과했다는 사실이 모든 input/installation 권한을 보장하는 것은 아니다.

## 협력사를 같은 enrollment에 들이는 순서

Enrollment는 Foundry 플랫폼의 한 인스턴스이며 하나 이상의 Organization으로 이뤄진다. 보통 회사 하나가 Organization 하나를 쓰고, 사용자 집단을 엄격히 분리해야 하면 Organization을 여럿 둔다(예: 여러 회사가 같은 플랫폼에서 협업할 때). 아래는 2026-11-30 Cross-Organization collaboration 튜토리얼과 대조한 흐름이며 실제 enrollment에서 실행하지는 않았다.

1. **Organization 생성:** Enrollment 관리자가 Control Panel에서 협력사 Organization을 만든다. 생성 과정에서 협업 조직 설정과 private space/Ontology 생성을 선택할 수 있다. 협업 조직을 더하면 두 조직 구성원이 상대 조직의 이름을 발견할 수 있고, 사용자와 그룹의 발견 여부는 조직마다 따로 설정한다.
2. **신원 연결:** Control Panel에서 추가 설정이 필요할 수 있다. 튜토리얼이 예로 드는 단계는 협력사 IdP 추가, 그 사용자의 새 Organization 배정, 협력사 네트워크에서 접근하도록 하는 ingress 규칙이며, 이를 마치면 협력사 직원이 자기 IdP로 로그인할 수 있다고 안내한다. 이미 구성된 환경에서는 필요한 단계만 한다.
3. **관리 역할 부여:** 협력사 관리자가 Foundry에 로그인한 뒤, 그에게 줄 Organization 관리 역할은 그 IdP와 동기화되는 provider group에 부여한다. 그룹 구성원이 로그인할 때 역할을 자동으로 받으므로 개인별 부여를 반복하지 않는다.
4. **Shared space:** 두 Organization을 함께 표시한 shared space를 만들면 shared Ontology가 자동으로 생긴다. 보통 Enrollment Administrator가 직접 만들 수 있고, 만들 수 없으면 Palantir Support에 요청한다. 양쪽 관리자에게 space 역할을 줘 Project 생성과 space 설정 변경을 맡긴다.
5. **Shared Project:** 각 조직은 private space에서 공유할 데이터를 먼저 만든다. 그 뒤 shared space에 Project를 만들고 두 Organization을 적용하는데, 적용하는 사람은 두 조직 모두의 `Apply organization` 권한이 필요하다(Foundry Settings에서 관리). 권한 관리용 그룹 3개도 기존 Project와 같은 틀로 만들고 두 조직 모두에게 보이게 한다.
6. **상속 조직 제거:** Private 데이터를 shared Project로 reference해도 원래 Organization 요구는 명시적으로 지울 때까지 남아 상대 조직이 볼 수 없다. 공유하는 쪽 개발자가 shared Project의 코드 저장소에서 브랜치를 만들고, 민감 열을 빼고(튜토리얼 예시는 상대 회사 기체 행만 남긴다), `stop_requiring`으로 상속 Organization을 지운 뒤, PR 승인을 받아 병합한다. 출력이 빌드되면 두 조직이 함께 보며, 그 위에 쌓는 작업도 양쪽에 보인다.

6단계의 승인 대상은 열과 행을 줄인 결과와 상속 제거를 한 묶음으로 본다. 상속 제거로 풀리는 것은 Organization 요구뿐이고 Project role(위의 그룹)과 남은 marking은 계속 적용되지만([[Palantir-Security-Projects-Roles-and-Collaboration|Foundry Project, role과 조직 경계]]), 그 출력 위의 파생물은 Organization 경계로는 더 막히지 않는다. 그래서 리뷰에서는 남은 열과 행이 공유 합의 범위 안인지를 먼저 확인한다(적용 해석). Marking 제거 권한과 승인 경계는 [[Palantir-Pipeline-Markings-and-Declassification|Pipeline Marking 제거와 승인 경계]]를 따른다.

## 출처

- [Palantir Foundry, Cross-Organization collaboration](https://www.palantir.com/docs/foundry/security/cross-organization-collaboration)
- [Palantir Foundry, Manage B2B and B2C collaboration](https://www.palantir.com/docs/foundry/guides-and-workflows/b2b-b2c-collaboration/)
- [Palantir Foundry, End-to-end guides and workflows](https://www.palantir.com/docs/foundry/guides-and-workflows/overview/)

## 관련 문서

- [[Palantir-Foundry-Security]]
- [[Palantir-Security-and-Governance]]
