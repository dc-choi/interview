---
tags: [palantir, foundry, security, policy, migration]
status: done
verified_at: 2026-11-30
category: "AI엔지니어링(AIEngineering)"
aliases: ["Foundry 보안 관리와 이전 계약"]
---

# Foundry 보안 관리와 이전 계약

권한 구성은 사람의 membership, role operation, resource requirement와 policy 데이터의 계약을 함께 바꾼다. 기존 사용자를 새 marking에 넣으면 현재 Project 밖의 데이터 eligibility도 늘어날 수 있으므로 local 변경처럼 취급하지 않는다.

## 권한의 책임 분리

Marking의 manage/apply/remove/member 권한은 별도다. Apply나 manage를 가진 사람이 member라는 뜻은 아니다. 적용에는 marking의 Apply와 resource Update Markings가, 제거에는 Apply/Remove와 resource 변경 권한이 필요하다. Org requirement는 Apply organization과 Expand access라는 별도 권한으로 관리한다.

Marking/category는 생성 뒤 삭제할 수 없으며 marking은 다른 category로 옮길 수 없다고 명시한다. Visible/hidden category의 discovery와 membership을 구분한다. Category 내 한 marking 접근/관리 권한이 있으면 category의 다른 marking 존재도 보일 수 있다. API의 명시적 category-viewer 목록만으로 전체 발견 가능 대상을 계산하지 않는다.

## Transaction과 상속 변경

직접 적용한 marking을 제거하면 downstream requirement도 즉시 제거되며 rebuild가 필요하지 않다고 설명한다. 반대로 transform의 inherited marking 제거는 protected branch의 security approval 설정과 merge, output/downstream rebuild를 요구한다. 작업 branch preview에서는 제거가 아직 발효되지 않을 수 있다.

APPEND/UPDATE의 latest view는 예전 transaction 의존성을 포함할 수 있다. SNAPSHOT 예시처럼 최신 transform만 고쳐 모든 과거 marking이 정리되었다고 가정하지 않는다. Lineage simulation과 transaction Compare의 논리/security 변경을 함께 확인한다.

## Granular policy의 데이터 전제

Policy column null은 모든 사용자에게 inaccessible이 될 수 있다. Policy 전용 non-null column, domain invariant와 갑작스러운 hierarchy 변화를 확인하는 data check는 읽기 정확성을 유지하는 수단이다. 이 검증이 read-time policy를 downstream에 전파시키지는 않는다.

Equal/order 비교는 같은 타입의 single value가 필요하고 intersects/subset/superset은 해당 방향에 collection이 있어야 한다. OSv2 object type의 색인 제약으로 restricted view datasource policy, object security policy와 property security policy는 operand가 `String`이나 `Boolean`(배열 원소 포함)이어야 하고 less/greater 계열 순서 비교를 지원하지 않는다. Policy가 참조하지 않는 timestamp, date와 numeric 속성은 여전히 색인할 수 있다([[Palantir-Object-Restricted-View-and-MDO]]).

Policy 한도는 condition 개수가 아니라 comparison weight 합계 10,000이다(2026-11-09 확인한 개정본 기준, 이전 문서의 10 comparison 상한 표기는 현재 본문에 없다). Field 없이 user attribute와 constant만 비교하는 condition과 field를 참조하지 않는 marking condition은 0, field와 single value 비교는 1, field와 collection 비교는 1,000, field에 저장된 marking을 요구하는 condition은 3,000이다. 값이 하나뿐인 list나 사용자의 group 수와 관계없이 collection은 collection 가중치를 받는다. 중첩된 All(`AND`)과 Any(`OR`) group 모두 덧셈으로 합산하고 `NOT`은 감싼 condition의 가중치 외에 추가 가중치를 더하지 않는다. Weight 0은 무시된다는 뜻이 아니라 row나 object를 읽기 전에 사용자 기준으로 먼저 평가된다는 뜻이다. 같은 계산이 restricted view와 object security policy에도 적용되며 property security policy는 object policy와의 합산 한도를 따로 확인한다.

Group/user/organization 참조는 UUID 기준을 우선 확인한다. Org marking UUID와 `ri.multipass..organization` Org RID는 다르다. 일부 group-name legacy 안내는 realm을 요구하지만 granular-policy/reference 안내는 이름 대신 UUID를 요구해 설명이 상충한다. 이름 기반 정책을 신규 동작으로 보장하지 않는다. Membership NOT 조건은 scoped token에서 부적절한 grant를 만들 수 있다.

Restricted view transaction은 policy history를 남기지만 당시 모든 user attribute/group membership history를 보존하지 못한다. 과거 transaction을 현재 사용자로 열어 얻은 row를 사건 당시의 접근 결과라고 단정하지 않는다. View/build/edit와 object backing 변경 권한도 따로 필요하며 일부 안내는 legacy Ontology admin group 요건을 포함한다.

## Group, 사용자와 만료

Internal group은 Foundry에서, external group은 IdP에서 membership/metadata를 관리한다. External group에 Org가 없으면 모든 Org에 존재가 보일 수 있다. External group을 internal group에 nested하고 직접 사용자 부여를 줄이면 offboarding과 role bundle을 분리하기 쉽다.

Group 발견(discover)과 member 조회는 별도 권한이다. Group 페이지를 열려면 다음 중 하나로 group을 발견할 수 있어야 한다. 첫째, group의 Organizations visibility에 내 Organization이 선택되어 있고 그 Organization에서 group을 발견할 권한이 있다(Discover groups 설정이 켜져 있거나 `Create and manage groups in the organization` workflow를 포함한 Control Panel role). 둘째, 내 Organization과 group의 Organization 사이의 cross-organization collaboration이 group 발견을 허용한다. 셋째, group의 Organization에 guest access가 있고 그 Organization의 Discover groups 설정이 발견을 허용한다. Member 목록을 보려면 여기에 더해 다음 중 하나가 필요하다. Group의 Organization 중 하나에서 `View membership for groups in the organization` workflow를 포함한 role을 가지거나(Organization administrator, Organization settings viewer와 Users and groups administrator가 기본으로 포함), Foundry에서 관리하는 internal group이면 그 group의 Manage membership이나 Manage permissions를 가진다. IdP에서 동기화한 external group은 Organization 수준 권한만 인정한다. Organization settings viewer는 발견 권한을 주지 않으므로 이 role만 가진 사용자는 위의 발견 경로도 따로 갖춰야 한다. Member 목록에는 조회자가 발견할 수 있는 사용자와 group만 나오므로 다른 Organization의 member가 빠진 목록을 전체 membership으로 감사하지 않는다. 반대로 group을 발견하지 못하는 member도 group에 부여된 Project role 등 권한은 그대로 받으므로 발견 차단은 권한 경계가 아니다.

Group 페이지는 Workshop의 Iframe widget에 embed할 수 있다. `embedded=true`는 Foundry sidebar를, `hideSettingsMenu=true`는 settings navigation을, `hideGroupHeader=true`는 검색과 group 생성까지 포함한 Manage groups header를 숨기고, `section`은 처음 열 절(`members`, `attributes`, `contact-details`, `organizations`, `permissions`, `membership-approval`)을 고른다. Embed는 UI 노출을 줄일 뿐이며 Workshop 사용자도 위의 발견과 member 조회 권한을 갖춰야 내용이 보인다.

Latest expiration과 maximum duration을 함께 쓰면 더 이른 경계가 신규 membership을 제한한다. 만료 7일 전 reminder가 있지만 7일 미만으로 추가된 membership은 reminder가 없을 수 있다. Request form에서 group을 숨기는 것은 membership이나 다른 Project의 요청을 막는 보안 경계가 아니다. 승인된 membership은 그 group의 모든 Project role에 영향을 준다.

Custom membership approval은 access request의 승인 조건이다. 2026-10-16 manage-groups 문서 기준 Beta여서 enrollment에서 제공되지 않을 수 있고 개발 중 기능이 바뀔 수 있다. 공식 설정 화면은 group manager가 추가 승인 조건과 관계없이 member를 직접 추가하거나 제거할 수 있다고 명시한다. 요청에 여러 승인자를 지정해도 관리자 직접 변경까지 같은 절차로 강제하는 것은 아니므로, membership 관리 권한과 변경 감사를 함께 검토한다. (2026-10-18 [공식 설정 화면](https://www.palantir.com/docs/resources/foundry/platform-security-management/manage-group-policy.png) 확인)

Group rename은 ID를 유지하면서 이전 이름의 compatibility group을 만드는 동작을 설명한다. 문구의 membership 방향을 추정해 migration하지 않고 실제 group graph를 확인한다. Preregister username은 login username과 정확히 같아야 한다.

30일 successful login이 없으면 inactive가 되어 token이 일시 invalid가 되지만 다시 login하면 token도 re-enable된다고 설명한다. 이를 영구 revoke로 대체하지 않는다. Account deleted/locked/inactive는 서로 다른 상태이며 undelete와 login reactivation도 구분한다.

## Role set, template와 이전

Role set은 Project/Ontology/Marketplace Installation 문맥을 구분하며 role 하나는 한 set에 속한다. Space role set 교체나 role 경계를 넘는 resource 이동은 기존 role→새 role mapping을 요구하고 grant를 갱신한다. Space permission custom role은 frozen이지만 Project default를 복사한 role set은 default update를 자동 수신하는 설명이 있으므로 대상 문맥을 확인한다.

Role은 operation의 묶음이다. Operation은 Foundry 애플리케이션이 동작 허용을 확인하는 개별 권한이며 이름과 고유 식별자를 가진다. Resource에 role을 부여하면 그 operation들이 하위 resource 전체에 함께 부여된다. 예를 들어 기본 Owner role에만 있는 `stemma:mutate-default-branch`는 Project Owner에게 그 안의 모든 Code Repository의 default branch 변경을 허용한다. 따라서 role 하나를 편집하면 그 role이 부여된 모든 하위 resource의 허용 동작이 함께 바뀐다고 보고 영향 범위를 확인한다(해석).

Viewer 같은 기본 role은 custom role set 안에서만 편집할 수 있다. 새 role set은 기존 role set의 role을 복사해 만들어야 하고, Organization의 `Manage roles and role sets` 권한(Control Panel의 Organization Administrator role이 부여)이 필요하다. Role set은 Space 수준에서만 적용되어 그 Space의 Project, folder와 file은 적용된 set의 role만 쓴다. Role set이 보이는 범위는 Organization discoverability가 정하며, 서로 discoverable한 Organization끼리만 상대가 소유한 role set을 본다. 모든 enrollment에는 최소 세 개의 기본 role set(Project defaults, Ontology defaults, Marketplace Installation defaults)이 있고 모든 Organization이 쓸 수 있다.

Space는 예전 이름이 namespace다. 생성할 때 정하는 access requirement는 사용자가 목록의 Organization 중 최소 하나의 권한을 가져야 Space에 접근한다는 조건이며, Space 안 Project는 이 목록의 Organization에만 보일 수 있다. Deletion policy의 Space는 정책에 든 모든 Organization이 삭제된 뒤에야 삭제된다. 생성 뒤에는 Space가 게시하는 resource를 식별하는 Maven identifier와, Space의 모든 Project가 물려받는 Project inherited roles를 설정할 수 있다. 상속 role 부여는 일반 Project와 잠긴 Marketplace Project에 따로 지정한다. Space 안 사용자 role은 Control Panel의 Space permissions 페이지에서 부여하며, 기본 role 외에 포함할 workflow를 골라 custom role을 만들 수 있다. Legacy Space에는 추가 설정이 남아 있을 수 있다. 그 Space에서 Project를 만들거나 Space 설정을 관리하려면 Space role을 가지면서 Space의 access requirement도 충족해야 하므로, role 부여만으로 생성 권한을 확인하지 않는다. Legacy Space의 folder와 file role grant 설정은 새 Project를 만들 때의 초기값만 정하고 기존 Project에는 강제하지 않는다. Foundry home folder가 켜져 있으면 home folder에 사용자의 Organization이 자동으로 적용되며, home folder를 끄는 설정은 Beta라 enrollment에서 제공되지 않을 수 있다. Resource를 다른 Organization으로 옮기거나 Organization requirement를 제거할 때 Expand access 부족 오류가 나면 관리자가 원래 Organization의 Marking permissions에서 그 권한을 준다.

Space filesystem은 생성 뒤 바꿀 수 없다. Usage account 기본값은 Project에서 override할 수 있고 resource queue는 Space Project에 공통 적용된다. Project template는 role/group/marking/constraint 초기값을 만들며 새 marking의 membership이 Project role grant 대상에게 자동 부여되는 점을 검토한다. Folder 구조까지 template가 구성한다고 가정하지 않는다.

Ignore inherited permissions와 Propagate view requirements는 planned deprecation의 legacy 설정이다. 전자는 parent grant를 차단하고 후자는 downstream에 source view requirement를 요구한다. 각각 2024-12/2024-10부터 대부분 enrollment에서 쓸 수 없다는 기준이며 모두에게 완전 제거되었다는 뜻은 아니다.

먼저 적절한 Project/marking과 사용자 eligibility를 구성한 뒤 legacy 기능을 끄는 방식으로 이전한다. 꺼진 설정은 다시 켤 수 없다고 명시한다. 기존 marking 재사용으로 access가 전역 확대되는지와 upstream 원천까지 보호하는지를 확인한다. 이 문서는 실제 이전/권한 변경을 실행하지 않았다.

## 출처

- [Palantir Object Permissioning, configuring-rv-access-controls](https://www.palantir.com/docs/foundry/object-permissioning/configuring-rv-access-controls/)
- [Palantir Security Management, platform-security-management](https://www.palantir.com/docs/foundry/platform-security-management)
- [Palantir Security Management, disabling-ignore-inherited-permissions](https://www.palantir.com/docs/foundry/platform-security-management/disabling-ignore-inherited-permissions)
- [Palantir Security Management, disabling-propagate-view-requirements](https://www.palantir.com/docs/foundry/platform-security-management/disabling-propagate-view-requirements)
- [Palantir Security Management, manage-granular-policies](https://www.palantir.com/docs/foundry/platform-security-management/manage-granular-policies)
- [Palantir Security Management, manage-groups](https://www.palantir.com/docs/foundry/platform-security-management/manage-groups)
- [Palantir Security Management, manage-markings](https://www.palantir.com/docs/foundry/platform-security-management/manage-markings)
- [Palantir Security Management, manage-orgs-and-spaces](https://www.palantir.com/docs/foundry/platform-security-management/manage-orgs-and-spaces)
- [Palantir Security Management, manage-project-constraints](https://www.palantir.com/docs/foundry/platform-security-management/manage-project-constraints)
- [Palantir Security Management, manage-project-templates](https://www.palantir.com/docs/foundry/platform-security-management/manage-project-templates)
- [Palantir Security Management, manage-restricted-views](https://www.palantir.com/docs/foundry/platform-security-management/manage-restricted-views)
- [Palantir Security Management, manage-roles](https://www.palantir.com/docs/foundry/platform-security-management/manage-roles)
- [Palantir Security Management, manage-users](https://www.palantir.com/docs/foundry/platform-security-management/manage-users)

## 관련 문서

- [[Palantir-Security-Governance]]
- [[Palantir-Security-Control-Propagation]]
- [[Palantir-Security-Projects-Roles-and-Collaboration]]
- [[Palantir-Security-Identity-Resilience-and-Shared-Responsibility]]
