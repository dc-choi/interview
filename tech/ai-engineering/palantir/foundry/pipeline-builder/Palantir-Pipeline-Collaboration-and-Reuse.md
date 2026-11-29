---
tags: [palantir, foundry, pipeline-builder, data-engineering]
status: done
verified_at: 2026-11-30
category: "AI엔지니어링(AIEngineering)"
aliases: ["Pipeline Builder 협업과 재사용 계약"]
---

# Pipeline Builder 협업과 재사용 계약

Pipeline branch는 pipeline에, global branch는 여러 application에 걸친 변경을 묶는다. 같은 이름의 Code Repositories branch와 input/fallback을 맞출 수 있지만 실제 dataset이 현재 branch에서 build되지 않았다면 fallback 목록 순서로 읽는다. Branch라는 이름만으로 모든 input이 격리되었다고 보지 않는다.

별도로 설정하지 않으면 default branch가 자동으로 fallback이 되며, branch마다 다른 fallback을 두거나 여러 개를 순서대로 둘 수 있다. 설정은 Settings > Manage branches의 Fallback branches 탭에서 branch를 펼쳐 확인할 branch를 입력해 추가하거나 끌어서 순서를 바꾼 뒤 Save한다. 목록에 없는 branch는 Add a new configuration으로 추가하고, 휴지통 아이콘은 그 branch의 fallback 설정을 지운다. Fallback이 default branch로 남아 있으면 새 branch에서 아직 build하지 않은 input은 default branch에 build된 버전을 읽을 수 있으므로, branch 격리를 기대하는 검증 전에 이 탭의 순서를 확인한다(운영 권고).

## 저장과 변경 검토

일반 pipeline 편집은 명시 Save가 필요하다. Text node는 입력 중 autosave라고 별도로 설명하므로 전체 graph의 저장 계약과 구분한다. 같은 pipeline이나 library를 두 탭에서 열었다면 2026-10-21 수정 뒤에는 오래된 탭에서 autosave 충돌 뒤 변경을 버려도 다른 탭의 autosave 편집을 지우지 않고 마지막 저장 작업을 다시 불러온다. Version mismatch 뒤 변경을 버리면 이전처럼 오래된 작업이 지워진다. 이 autosave가 편집 상태를 어디에 보존하는지는 확인하지 못했으므로 autosave된 편집을 branch에 Save한 변경으로 보지 않는다. History의 read-only detail/diff는 과거 상태 검토이며 되돌리기와 다르다. Archive한 branch는 복구 전 편집/사용할 수 없다.

Proposal은 ADD/MOD/DEL 변경과 column stats, unit test, comment를 검토한다. Reviewed 표시는 사용자별이고 대상이 바뀌면 해제된다. Comment resolve는 변경의 정확성이나 승인과 같은 사건이 아니다. 삭제한 node의 comment도 proposal sidebar에 남을 수 있다.

일반 approval은 기여자가 아닌 Edit 권한 사용자 조건을 쓴다. Protected branches는 같은 approval 규칙을 공유하며 Project approval policy가 추가될 수 있다. Enrollment default protection은 새 pipeline에만 적용하고 기존 pipeline은 바꾸지 않는다.

## Merge, rebase와 reset

일반 proposal merge는 squash이므로 장기 branch끼리 반복 merge하면 공통 이력이 달라져 충돌이 반복될 수 있다. Resolve changes의 fast-forward 경로는 이를 피하지만 protected target에는 직접 저장할 수 없어 proposal이 필요하다. Navigation의 main에서 merge 불가 문구는 최신 branch 가이드의 다중 branch/resolve 설명과 일치하지 않으므로 모든 merge 방향의 현재 제한으로 확대하지 않는다.

Rebase는 base의 non-conflicting 변경을 기본으로 받아들인다. Discard new changes from base는 이들까지 버릴 수 있으며 Squash intermediate versions는 중간 version을 줄인다. Reset branch는 saved/unsaved 변경과 이력을 다른 branch 상태로 바꾸며 되돌릴 수 없다고 설명한다. 단순 충돌 해결과 reset을 혼동하지 않는다.

## 여러 pipeline의 일괄 migration

Bulk migration은 pipeline을 직접 바꾸지 않고 적용 대상 pipeline마다 proposal을 만든다. 각 proposal을 검토하고 merge해야 그 pipeline의 main branch에 반영되므로, migration 실행과 변경 적용을 같은 사건으로 보지 않는다. 범위는 Projects(project와 그 안 folder의 pipeline 전체), Pipelines(개별 선택), All in enrollment 중에서 고른다. Projects와 Pipelines는 선택한 각 대상의 Edit 권한이 필요하고, enrollment 전체 migration은 별도 권한이 필요하며 enrollment 관리자가 기본으로 가진다. Migration 이름은 enrollment의 모든 사용자에게 보이지만 각 사용자는 권한이 있는 resource만 볼 수 있으므로, 이름에 공개하면 안 되는 project나 고객 정보를 넣지 않는다(운영 권고).

2026-11-17 수집한 문서 기준 migration 유형은 둘이다. Convert to Faster는 standard batch pipeline을 faster pipeline으로 바꾼다. 단일 pipeline 변환은 호환되지 않는 기능이 있으면 변환 전에 경고나 오류 메시지로 알리지만(tips와 faster pipelines 문서 기준), bulk migration은 호환되는 pipeline마다 proposal을 만들고 호환되지 않는 pipeline은 Skipped로 건너뛴다. 이미 faster인 pipeline처럼 standard batch가 아니거나 호환성 검사를 통과하지 못한 pipeline이 이에 해당한다. Replace model은 Use LLM node와 Text to embeddings expression의 모델을 현재 모델과 대체 모델의 mapping으로 바꾸며, 한 migration에 mapping을 여러 개 둘 수 있다. Source 모델을 쓰지 않거나 이미 바뀐 pipeline은 건너뛴다. 다른 유형은 향후 지원 예정이라고만 적혀 있다.

Pipeline별 상태는 Not started, In progress, Success, Failed, Skipped, Canceled다. Success는 proposal 생성 성공일 뿐 변경 적용이 아니며, Failed는 검사나 proposal 준비 중 오류다. 진행 중에도 이미 만든 proposal을 검토할 수 있고, 실행 중 취소하면 처리가 점차 멈추며 이미 만든 proposal은 남는다. 따라서 잘못된 설정으로 취소한 뒤에는 남은 proposal을 merge하지 않도록 따로 정리한다(운영 권고). Skipped와 Failed pipeline은 proposal이 없어 바뀌지 않으므로 상태 필터(Show all pipelines)로 따로 확인한다(운영 권고). 모델 교체 뒤의 출력 품질과 비용 변화는 proposal의 diff만으로 알 수 없으므로 preview와 평가로 확인한다(운영 권고).

## 재사용의 변경 반경

Global parameter는 constant/regex/struct locator/column/expression을 참조한다. 한 값을 바꾸면 모든 사용처의 논리가 달라진다. Placeholder를 쓰더라도 실제 값이 없으면 deploy error이며 column 존재도 각 사용 transform에서 확인한다.

Custom expression은 단일 expression, custom transform path는 여러 board를 재사용한다. Argument type은 구체적인 column 이름과 분리한다. Cast를 nested expression에 넣으면 다른 사용처의 원본 type을 바꾸지 않고 원하는 입력을 맞출 수 있다. Duplicate 제거를 대표 row 선택으로 쓸 때는 deterministic ordering을 별도 보장한다.

Subgraph는 transform, split, join 같은 logic을 정의된 input과 output을 가진 reusable block으로 묶는다. 2026-10-26 발표로 10월27일부터 모든 enrollment에서 GA가 됐고, 현재 subgraph 문서에는 Beta 표기가 없다. 같은 pipeline의 여러 위치나 branch에 적용할 수 있으며, reusable subgraph에 parameter input을 정의하면 instance마다 다른 설정 값을 줄 수 있다. 선택한 node가 모두 transform이면 Replace with subgraph로 기존 subgraph로 바꾼다.

Subgraph input은 필요한 column을 정의하고, 빈 input은 필요한 column이 없다는 뜻이다. Node input은 Files나 Table 유형이며 schema는 기존 dataset에서 복사하거나 column을 직접 더한다. Parameter input은 List(element type Column, data type String 등)처럼 유형별 필드를 갖고 subgraph 안의 호환 transform 필드에서 참조한다. 필요한 column은 적용할 때 각각 main graph의 호환 column에 mapping하며 multi-input도 input마다 mapping한다. 한 번의 수정이 모든 instance에 영향을 주므로 실제 instance와 output schema를 검토한다. 다른 pipeline에서의 재사용과 공유 방식은 현재 subgraph 문서가 설명하지 않으므로 별도로 확인한다.

기존 join, sort, aggregation 같은 node 묶음은 선택 뒤 Create subgraph로 옮길 수 있고, 이때 input schema는 자동으로 채워진다. 그 뒤 main graph에서 input을 mapping하고 Start, Apply를 거쳐야 instance가 된다. 필요한 input이 빠지면 Errors 탭과 graph에 schema error가 표시되고 output preview에는 `Missing 1 input` 같은 메시지가 나타나므로, subgraph 생성만으로 기존 흐름이 그대로 이어졌다고 보지 않고 mapping과 preview를 확인한다. 기존 subgraph는 toolbar의 Apply subgraph to table로 선택한 source node 뒤에 붙이거나 Replace with subgraph로 transform을 대체한다(2026-11-09 수집한 subgraph 문서 개정본 기준).

## 화면 구조와 실행 구조

Color group, folder, hidden node와 text node는 탐색을 돕는다. Hidden edge는 점선으로 남고 숨긴다고 실행이 제외되지 않는다. Folder 삭제는 안의 node도 지운다. Folder는 다른 folder로 끌어 넣거나 메뉴의 Create folder로 sub-folder를 만들 수 있다. Folder의 눈 아이콘은 그 folder의 node 묶음을 보이거나 숨기고, target 아이콘은 graph를 그 folder의 node 중심으로 옮긴다. 그래서 큰 pipeline은 folder 단위로 일부만 보며 편집할 수 있다. Folder는 탐색용 정리 단위이며 job group 같은 실행 경계 설정과 별개다(운영 해석). Color assignment는 copy/paste에 보존된다. Search/replace는 column/reference/RID/constant/schema 등 범위를 선택하고 replacement preview와 제외 대상을 검토한다.

Color-group 안내는 Cmd/Ctrl+D를 duplicate로, tips 안내는 child selection으로 설명해 shortcut이 상충한다. 실제 Hotkeys UI를 확인하며 이 문서는 어느 쪽도 공통 보장으로 고정하지 않는다. Pseudocode는 시각적 표현이며 특정 언어 문법이나 code editing 기능이 아니다. 2026-11-29 수집한 transform 문서 기준, collapsed board와 pseudocode 중 고른 보기는 개인 보기 설정이며 바꾸면 Palantir platform 전체에서 내 보기가 함께 바뀐다. Join, union과 LLM node는 pseudocode 설정과 관계없이 기존 형태로 보이므로 graph 전체가 한 형식으로 바뀐다고 보지 않는다.

Nested expression 안의 expression을 다른 것으로 바꾸면 기본으로 앞서 채운 field와 값이 지워진다. 옆의 Reuse values를 고르면 이전 값을 새 expression으로 복사한다. 복사된 값이 새 expression의 인자 의미와 맞는지는 교체 뒤 preview로 확인한다(운영 권고).

AI generate는 선택한 node 뒤에 prompt로 새 transform node를 만들고, AI explain은 선택한 node나 transform board의 논리를 글로 요약한다. AIP regex helper는 regex 함수의 pattern을 prompt로 생성하며 Apply 뒤 graph의 preview로 결과를 확인하라고 안내한다. AI FDE는 pipeline 링크를 resource로 받아 node 추가를 지시받는 별도 application이다. 이 도구 설명은 2026-11-09 수집한 tips 개정본 기준이며 실제 생성 결과는 시험하지 않았다. 원문은 regex helper 외의 검토 절차를 적지 않으므로, 생성된 node를 일반 편집과 같이 preview, unit test와 proposal로 검토하는 것은 운영 권고다.

## 출처

- [Palantir Pipeline Builder, bulk-migrate-pipelines](https://www.palantir.com/docs/foundry/pipeline-builder/bulk-migrate-pipelines)
- [Palantir Pipeline Builder, branches-approve-a-change](https://www.palantir.com/docs/foundry/pipeline-builder/branches-approve-a-change)
- [Palantir Pipeline Builder, branches-create-a-branch](https://www.palantir.com/docs/foundry/pipeline-builder/branches-create-a-branch)
- [Palantir Pipeline Builder, branches-fallback-branches](https://www.palantir.com/docs/foundry/pipeline-builder/branches-fallback-branches)
- [Palantir Pipeline Builder, branches-overview](https://www.palantir.com/docs/foundry/pipeline-builder/branches-overview)
- [Palantir Pipeline Builder, branches-propose-a-change](https://www.palantir.com/docs/foundry/pipeline-builder/branches-propose-a-change)
- [Palantir Pipeline Builder, branches-protected-branches](https://www.palantir.com/docs/foundry/pipeline-builder/branches-protected-branches)
- [Palantir Pipeline Builder, management-color-groups](https://www.palantir.com/docs/foundry/pipeline-builder/management-color-groups)
- [Palantir Pipeline Builder, management-create-custom-functions](https://www.palantir.com/docs/foundry/pipeline-builder/management-create-custom-functions)
- [Palantir Pipeline Builder, management-file-tree](https://www.palantir.com/docs/foundry/pipeline-builder/management-file-tree)
- [Palantir Pipeline Builder, management-find-and-replace](https://www.palantir.com/docs/foundry/pipeline-builder/management-find-and-replace)
- [Palantir Pipeline Builder, management-overview](https://www.palantir.com/docs/foundry/pipeline-builder/management-overview)
- [Palantir Pipeline Builder, management-parameter-overview](https://www.palantir.com/docs/foundry/pipeline-builder/management-parameter-overview)
- [Palantir Pipeline Builder, management-show-hide-nodes](https://www.palantir.com/docs/foundry/pipeline-builder/management-show-hide-nodes)
- [Palantir Pipeline Builder, management-text-nodes](https://www.palantir.com/docs/foundry/pipeline-builder/management-text-nodes)
- [Palantir Pipeline Builder, navigation](https://www.palantir.com/docs/foundry/pipeline-builder/navigation)
- [Palantir Pipeline Builder, subgraphs](https://www.palantir.com/docs/foundry/pipeline-builder/subgraphs)
- [Palantir Pipeline Builder, tips-and-tricks](https://www.palantir.com/docs/foundry/pipeline-builder/tips-and-tricks)
- [Palantir Pipeline Builder, transforms-transform-data](https://www.palantir.com/docs/foundry/pipeline-builder/transforms-transform-data)
- [October 21, 2026, Abandoning an autosave conflict no longer discards edits from other tabs — Palantir release notes](https://www.palantir.com/docs/foundry/announcements/release-notes/2026/#7bf38969d1cf68c9435180d88bc895c9a5e3db35704260ec4f8607a705e62722)
- [October 26, 2026, Package and reuse pipeline logic with subgraphs in Pipeline Builder — Palantir release notes](https://www.palantir.com/docs/foundry/announcements/release-notes/2026/#32ec54b9-ac2b-4948-91f5-070c3d3e702b)

## 관련 문서

- [[Palantir-Pipeline-Builder]]
- [[Palantir-Pipeline-Transforms]]
- [[Palantir-Pipeline-Expressions]]
