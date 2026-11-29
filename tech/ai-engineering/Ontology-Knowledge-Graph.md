---
tags: [ai, ontology, knowledge-graph, data-model, entity-resolution, palantir, graph-database]
status: done
verified_at: 2026-11-29
category: "AI엔지니어링(AIEngineering)"
aliases: ["Ontology and Knowledge Graph", "온톨로지와 지식 그래프", "Palantir Foundry Ontology", "팔란티어 온톨로지", "Actionable Ontology"]
---

# 온톨로지와 지식 그래프

온톨로지는 한 업무 영역에서 쓰는 대상의 종류, 속성, 관계와 규칙을 정한 의미 모델이다. 지식 그래프는 실제 대상과 그 사이의 사실을 노드와 엣지로 연결한 데이터다. 문서에서 개체와 관계를 뽑아 그래프로 그렸다고 온톨로지가 생기지는 않는다. 같은 대상을 가려내는 식별자와 허용하는 관계가 정해져 있고, 들어오는 데이터가 규칙을 지키는지 판정해 반영하거나 반려하는 검사가 함께 있어야 그래프의 조회 결과를 믿을 수 있다.

이 문서의 그래프는 지식을 표현하는 구조다. 에이전트의 실행 순서를 노드와 엣지로 표현하는 그래프는 [[Agent-Graph-Engineering|그래프 엔지니어링]]에서 다룬다.

## 구성 요소

| 요소 | 뜻 | 배송 회사 예시 |
|---|---|---|
| 타입(클래스) | 대상의 종류 | 고객, 주문, 라이더, 허브 |
| 속성 | 대상의 특성과 식별자 | 고객 ID, 주문 번호, 라이더 ID, 허브 지역 |
| 관계 | 두 타입 사이에 허용한 연결과 방향 | 고객이 주문을 생성, 주문이 라이더에게 배정 |
| 인스턴스 | 타입에 속한 실제 대상 하나 | 라이더 R-102, 주문 1001 |
| 규칙과 제약 | 허용 조합, 필수 관계, 값과 개수 조건 | 주문마다 출발 허브가 하나 있음 |
| 행동과 함수 | 데이터를 바꾸는 정의된 작업과 그 위의 조회, 계산 | 주문 배정, 라이더별 월간 배송 건수 |

관계에는 방향이 있다. 고객은 주문을 생성하지만 주문이 고객을 생성하지는 않고, 라이더는 주문을 배송하지만 주문이 라이더를 배송하지는 않는다. 허용 관계를 (출발 타입, 관계, 도착 타입)으로 적어 두면 업무상 불가능한 연결을 걸러낼 기준이 생긴다.

| 출발 타입 | 관계 | 도착 타입 |
|---|---|---|
| Customer | PLACED | Order |
| Order | ASSIGNED_TO | Rider |
| Rider | BELONGS_TO | Hub |
| Order | ORIGIN_HUB | Hub |

W3C OWL 2는 대상을 개체(individual), 종류를 클래스, 관계를 속성(property)으로 부른다. 개체끼리 잇는 object property와 개체에 값을 붙이는 datatype property를 구분한다. 업무 플랫폼은 여기에 데이터를 바꾸는 행동과 계산 함수까지 온톨로지 정의에 포함하기도 한다(아래 Palantir 절).

## 온톨로지와 지식 그래프의 차이

친족 호칭으로 보면 구분하기 쉽다. 아버지의 형은 큰아버지라는 규칙이 온톨로지이고, 어떤 사람의 큰아버지가 누구라는 사실이 지식 그래프다. 규칙이 있으면 아버지와 그 형에 대한 사실만으로 큰아버지 관계를 추론할 수 있다. OWL 2는 부모의 부모를 조부모로 정의하는 property chain 공리를 제공하고, reasoner가 명시되지 않은 관계를 계산한다.

기술 논리(description logic)에서는 규칙 쪽을 TBox(terminological box), 사실 쪽을 ABox(assertional box)라 부르고 둘을 합쳐 지식 베이스라 한다. 교재는 TBox를 데이터베이스 스키마처럼 영역의 구조를 담는 부분으로, ABox를 데이터베이스 인스턴스처럼 구체적인 상황의 사실을 담는 부분으로 설명한다. 관계형 DB에 대응하면 행 데이터가 ABox에, 테이블의 뜻과 제약, 추론 규칙까지 정한 스키마가 TBox에 가깝다(대응 해석). 다만 TBox의 공리는 DB 제약처럼 어긋난 데이터를 거부하지 않고 추론과 모순 판정의 근거로 쓰이므로, 쓰기를 막는 검사는 아래 [[#검사 수단|검사 수단]]에서 따로 다룬다.

| 구분 | 온톨로지 | 지식 그래프 |
|---|---|---|
| 담는 것 | 타입, 관계 정의와 규칙 | 실제 대상과 관계의 사실 |
| 바뀌는 때 | 업무 정의나 정책이 바뀔 때 | 데이터가 들어올 때마다 |
| 흔한 결함 | 모호한 용어, 빠진 규칙, 과한 관계 종류 | 중복 노드, 규칙 위반 관계, 빠진 관계 |
| 점검 질문 | 업무 질문을 표현할 수 있는가 | 정의된 규칙을 지키는가 |

- 택소노미는 분류 계층이다. 온톨로지는 여기에 속성, 다른 타입과의 관계와 제약을 더한다. 분류 체계의 운영 사례는 [[Recommendation-System-Taxonomy-Content-Based|추천 시스템 택소노미]]에 있다.
- 그래프 DB에 데이터를 적재한다고 온톨로지가 생기지 않는다. 반대로 온톨로지는 그래프 DB 없이 관계형 스키마와 검증 규칙, 문서 메타데이터 규칙으로도 구현할 수 있다.
- 주문, 접수, 환불 같은 용어를 팀마다 다르게 쓰지 않도록 뜻을 정하는 일은 [[DDD#Ubiquitous Language — 공통 언어|DDD의 공통 언어]]와 목적이 같다.

## 규칙 없이 추출한 그래프의 결함

LLM으로 사내 문서에서 개체와 관계를 자유롭게 추출하면 그래프는 빨리 생기지만 다음 결함이 함께 들어온다.

- 중복 노드: 같은 라이더가 이름, 이름과 직함, 줄임말처럼 표기마다 다른 노드가 된다. 허브도 정식 명칭과 약칭으로 갈린다.
- 관계명 증식: 같은 고객과 주문의 관계가 문장마다 다른 동사로 추출되어 관계 종류가 계속 늘어난다.
- 불가능한 연결: 타입이 없으면 라이더가 고객을 주문했다는 식의 연결도 막을 기준이 없다.

이 상태에서 같은 허브의 동료 라이더를 조회하면 중복 노드 때문에 사람이 빠지거나 두 번 나오고, 다른 이름으로 저장된 관계는 조회에서 빠진다. 수집한 데이터를 그대로 그린 그래프는 질의 결과를 믿기 어려운 원시 데이터에 가깝다.

## 통제된 지식 그래프를 만드는 순서

1. **질문을 먼저 정한다.** 라이더별 월간 배송 건수, 허브별 환불액, 같은 허브의 동료 라이더처럼 반복되는 질문에 필요한 타입과 관계만 고른다. 질문을 고르는 기준과 질문에서 요소를 뽑는 방법은 [[Ontology-Question-Driven-Design|질문에서 시작하는 온톨로지 설계]]에 있다.
2. **허용 관계와 정본 이름을 정한다.** 관계마다 정본 이름 하나를 두고 같은 뜻의 다른 표현은 그 이름으로 매핑한다.
3. **추출 단계에 타입을 준다.** 엔터티 타입과 관계 타입을 추출기에 지정하면 노드에 라벨이 붙고 자유로운 관계명이 줄어든다. Graphiti는 Pydantic 모델로 엔터티 타입과 엣지 타입을 정의하고 `edge_type_map`으로 (출발 타입, 도착 타입) 쌍별 허용 엣지 타입을 정한다. 매핑이 없는 쌍은 추출된 술어를 엣지 이름으로 남기므로(2026-10-12 공식 문서 기준) 추출 설정만으로 관계명 증식이 사라지지 않는다.
4. **식별자를 부여하고 개체를 해소한다.** 이름이 같은 두 노드가 같은 대상인지 동명이인인지는 이름으로 판단할 수 없다. 대상마다 바뀌지 않는 식별자가 있어야 같은 식별자는 합치고 다른 식별자는 분리한다. OWL도 서로 다른 이름이 서로 다른 개체라고 가정하지 않으며, 같은 개체라는 사실은 `owl:sameAs`로 명시할 수 있다. 자동 판단이 어려운 후보는 사람이 검토하고 병합 근거를 남긴다. 사후 병합은 같은 대상인지 가릴 근거가 부족해지기 쉬우므로 원천 DB 설계 단계에서 식별자를 정해 둔다. 매칭, 병합과 분할 절차는 [[Content-Entity-Resolution|콘텐츠 식별과 중복 병합]]에서 다룬다.
5. **반영 전에 검사한다.** 허용 목록 밖의 관계, 필수 관계 누락과 식별자 중복을 찾아 통과하면 반영하고 위반하면 반려하거나 검토 대기열로 보낸다. 데이터는 계속 들어오므로 일회성 정리가 아니라 수집 파이프라인의 단계로 둔다.
6. **질의와 함수를 온톨로지 위에 만든다.** 용어와 관계가 통일되면 동료 라이더 조회는 같은 허브에 소속된 다른 라이더를 찾는 짧은 질의가 된다.

```cypher
MATCH (r:Rider {riderId: $riderId})-[:BELONGS_TO]->(:Hub)<-[:BELONGS_TO]-(peer:Rider)
WHERE peer <> r
RETURN peer.riderId
```

원시 데이터를 통제된 그래프로 바꾸고 그 위에 배송 건수, 환불액, 동료 조회 같은 함수를 붙이면 온톨로지를 쓰는 서비스가 된다.

## 검사 수단

- OWL은 열린 세계 가정(open world assumption)을 따른다. 문서에 없는 사실을 거짓으로 보지 않고 아직 모르는 것으로 본다. W3C는 OWL 2가 구문 적합성을 검사하는 스키마 언어가 아니라고 밝힌다. 필수 관계 누락 같은 검증은 별도 수단이 맡는다.
- 정의역과 치역(`rdfs:domain`, `rdfs:range`) 선언도 OWL에서는 위반을 막는 검사가 아니다. W3C OWL 2 입문서는 domain과 range 문이 지식에 대한 제약이 아니라 reasoner가 지식을 더 추론하게 하는 문장이라고 설명한다. 발주서의 승인권자 관계에 치역을 사람으로 두고 창고를 승인권자로 연결하면 reasoner는 오류를 내지 않고 그 창고를 사람으로 추론한다. 그 창고가 건물 클래스의 개체로 단언(또는 다른 공리로 추론)돼 있고 사람과 건물을 서로소(disjoint) 클래스로 선언해 두었을 때만 모순으로 드러난다(OWL 의미론에 따른 해석). 쓰기 전에 막아야 하면 아래 SHACL의 `sh:class`처럼 값이 특정 클래스의 인스턴스인지 보는 조건이나 애플리케이션 검사를 둔다.
- RDF 그래프는 SHACL로 검증한다. 조건을 담은 shapes graph로 data graph를 검사하고, 적합 여부와 위반 결과를 validation report로 받는다.
- Neo4j는 식별자 속성에 property uniqueness constraint를 둘 수 있다. 관계 유형별 출발, 도착 노드의 레이블은 Cypher 25의 graph type(Enterprise Edition)으로 강제할 수 있다. 2026.02에 preview로 도입되어 2026.06에 GA가 되었다(2026-10-12 Cypher Manual 기준). 충돌하는 기존 데이터를 고쳐야 설정할 수 있고, graph type이 제약하지 않은 데이터는 계속 추가할 수 있다. 정의하지 않은 관계명이 늘어나는 것은 허용 목록에 없는 (레이블, 관계 유형, 레이블) 조합을 찾는 검사 질의로 잡는다.

## 운영에서 무너지는 지점

| 위험 | 증상 | 대응 |
|---|---|---|
| 식별자 없음 | 같은 대상의 중복 노드, 동명이인의 잘못된 병합 | 원천 식별자 설계, 병합 근거와 사람 검토 |
| 관계명 증식 | 같은 뜻의 관계가 여러 이름으로 늘어남 | 정본 이름과 매핑, 허용 목록 밖 관계 반려 |
| 규칙 없음 | 그래프는 있지만 위반을 판정할 기준이 없음 | 타입, 허용 관계와 필수 관계 정의 |
| 검사 없음 | 처음 맞던 그래프가 수집이 이어지며 어긋남 | 반영 전 검사와 위반 지표 |
| 필요한 경로 누락 | 있어야 할 관계가 없어 질의 결과가 비거나 빠짐 | 필수 관계 검사와 업무 경로 점검 |

관계 종류를 줄이는 일과 필요한 경로를 남기는 일은 서로 당긴다. 너무 줄이면 업무 질문에 필요한 경로가 사라지고, 풀어 두면 같은 뜻의 관계가 증식한다. 이 균형은 구현보다 용어와 규칙을 합의하는 설계에서 정해지므로 도메인 담당자와 함께 정의하고 검토한다.

## 정의를 한곳에 두고 행동까지 잇는다

업무 AI가 여럿이면 같은 기준을 각자 프롬프트, 용어집, 검색 문서와 SQL에 따로 들고 있기 쉽다. 신입 직원이 첫날부터 일할 수 있는지 물으면 인사 AI는 입사 안내서 기준(계정과 장비)으로 가능하다고, 현업 AI는 보안 정책 기준(계정, 장비와 업무 시스템 승인)으로 승인 대기라고 답한다. 같은 대상에 다른 답이 나오는 원인은 데이터가 아니라 흩어진 정의다. 첫날 업무 가능의 조건을 온톨로지에 한 번 정의하고 모든 AI가 그 정의를 참조하게 한다.

답은 관계를 따라 다음 행동까지 이어진다. 직원에서 맡은 업무, 그 업무가 쓰는 시스템, 시스템의 필요 조건과 근거 문서, 조건별 현재 상태, 미충족 조건의 승인 요청과 승인 담당자 순으로 따라가면 "입사 전 그 시스템 관리자에게 승인 확인"이라는 조치가 나온다. 출발점만 바꾸면 같은 그래프가 보안팀의 승인 대기자 목록과 관리자의 처리할 요청 목록에도 답한다. 판단에 다음 행동을 붙인 모습을 실행 가능한 온톨로지(Actionable Ontology)라 부르기도 하며, 행동을 온톨로지 정의에 넣은 제품 구현은 아래 Palantir 절의 action type이 예다.

- **연결은 그래프, 상태는 원천:** 그래프는 대상과 관계를 잇고, 계정 상태나 승인 상태처럼 자주 바뀌는 값은 질의 시점에 원천 시스템에서 읽는다. 복사본에 상태를 담으면 갱신 전 값으로 판단하고, 원천의 접근 권한도 복사본에 따라오지 않는다.
- **RDF 그래프와 속성 그래프는 맡는 일이 다르다:** 둘은 대체 관계가 아니라 같은 시스템에서 함께 쓸 수 있다.

| 구분 | RDF 그래프 | 속성 그래프 |
|---|---|---|
| 단위 | 주어, 술어, 목적어 트리플 | 속성을 가진 노드와 엣지 |
| 강점 | 표준 어휘로 뜻 공유(RDFS, OWL, SKOS), 규칙 추론, SHACL 검증 | 속성 조건, 경로 탐색, 그래프 분석 |
| 질의 | SPARQL | SQL/PGQ, Cypher, PGQL |

SQL/PGQ는 ISO SQL 표준의 속성 그래프 질의 부분이며, Oracle AI Database 26ai는 SQL 안에서 속성 그래프를 만들고 질의하도록 지원한다(2026-11-09 Oracle 신기능 문서 기준). Oracle의 SQL 속성 그래프는 메타데이터만 저장하고 기반 테이블 데이터를 복사하지 않으므로 별도 그래프 저장소로 동기화하지 않고 현재 데이터를 질의한다. 다만 기반 테이블에 준 권한이 그래프 질의에 그대로 적용되지는 않는다. 질의에는 그래프 객체의 READ나 SELECT 권한만 있으면 되고 그래프 정의자 권한으로 실행되므로, 기반 테이블 권한이 없는 사용자도 그래프가 노출하는 데이터를 읽는다(키 컬럼을 속성으로 노출하지 않은 그래프의 VERTEX_ID, EDGE_ID 함수와 Flashback 질의는 기반 테이블 권한이 더 필요하다. 2026-11-09 SQL Language Reference와 Graph Developer's Guide 26.1 기준). 감사와 행 단위 보안(VPD)의 적용은 확인하지 못했으므로, 그래프 권한은 뷰처럼 기반 데이터를 읽을 자격과 같은 기준으로 부여한다. 그래프 질의 성능과 기능 범위는 전용 그래프 DB와 비교해 고른다.

- **사람이 읽고 고칠 수 있어야 진화한다:** OWL과 SHACL은 기계가 잘 읽지만 업무 담당자가 직접 쓰기 어렵고, 엔티티가 수천 개면 시각화해도 읽기 어렵다. 읽지 못하는 사람은 어디가 틀렸는지 말할 수 없어 정의가 고쳐지지 않는다. 업무 담당자가 읽는 문서(용어, 관계, 규칙 문장)를 원본으로 두고 OWL, SKOS, SHACL은 내보내기 결과로 만드는 경량 방식도 있다. 이때 승인 요청 같은 규칙의 실행은 문장에서 추론하지 않고 별도 워크플로가 맡는다. 질의 정확도에 미치는 효과는 [[LLM-Workflow-Patterns-Text-to-SQL#오류 없는 오답의 원인을 나눠 센다|Text-to-SQL의 오류 없는 오답]]에서 다룬다.

## Palantir Foundry Ontology

데이터와 모델 통합, 객체 백엔드, Actions와 Functions, 보안과 SDK의 세부 계약은 [[Palantir-Foundry]]에서 이어서 다룬다. 일반 온톨로지와 제품의 운영 계층을 구별하는 전체 구조는 [[Palantir-Operational-Ontology]]를 참조한다.

2026-10-12 Palantir 공식 문서 기준이다. Palantir는 Ontology를 조직의 운영 계층(operational layer)으로 정의한다. 플랫폼에 통합된 데이터셋, 가상 테이블과 모델 위에 놓이고, 많은 경우 조직의 디지털 트윈 역할을 한다. 의미 요소(object, property, link)와 실행 요소(action, function, dynamic security)로 구성되며, 데이터 요소를 기업의 명사로, 액션을 동사로 설명한다. Ontology가 단순한 데이터가 아니라 기업의 의사결정을 표현한다는 것이 Palantir의 설명이다.

| 일반 개념 | Foundry 용어 | 공식 문서의 정의와 제약 |
|---|---|---|
| 타입 | Object type | 현실의 엔터티나 이벤트에 대한 스키마 정의. object type은 데이터셋 정의, object는 데이터셋의 행에 대응한다 |
| 속성 | Property | 엔터티나 이벤트의 특성에 대한 스키마 정의 |
| 식별자 | Primary key | 원천의 모든 레코드에서 유일해야 하고 결정적인 값을 쓰도록 권한다. 행 번호나 난수로 만든 키는 빌드마다 바뀔 수 있어 피하고, 시간 값은 충돌 가능성 때문에 권하지 않는다. OSv2는 한 트랜잭션 안의 중복 키로 indexing이 실패하고, 트랜잭션 사이의 중복은 나중 트랜잭션의 값을 쓴다 |
| 관계 | Link type | 두 object type 사이 관계의 스키마 정의. 같은 타입끼리도 연결할 수 있고 many-to-many link는 datasource가 link 자체를 저장한다 |
| 공통 형태 | Interface | object type의 형태와 capability를 기술하는 타입. 여러 object type이 구현할 수 있다 |
| 행동 | Action type | object, 속성 값과 link에 대한 편집 묶음. rule이 파라미터를 object 생성, 수정, 삭제와 link 생성, 삭제로 바꾸고 알림, webhook 같은 side effect를 둘 수 있다 |
| 함수 | Function | TypeScript와 Python으로 속성을 읽고 link를 따라가며 Ontology 편집을 만든다. Workshop과 function-backed action에서 쓴다 |

- 스키마와 데이터의 권한을 나눈다. object type, link type, action type은 스키마를 정의하는 자원이고 object와 link는 실제 primary key와 속성 값을 가진 데이터다. 현재의 프로젝트 기반 권한 모델에서 object type과 object의 권한은 따로 확인하며, object를 보려면 object type의 View 권한과 데이터 접근 권한이 모두 필요하다.
- action은 submission criteria로 제출자의 ID와 그룹, 파라미터와 대상 object의 속성을 검사한다. 이 조건은 action type 자체를 편집하는 권한과 독립이다. 공식 예시는 항공편의 기체 재배정을 운항 관제 담당에게만 허용하고, 기체가 운항 가능 상태일 때만 제출을 받는다.
- Ontology scenario에서 적용한 편집은 격리된 sandbox에만 있고 main Ontology를 바꾸지 않는다. 적용하기로 하면 merge action이 쌓인 편집을 한 트랜잭션으로 반영한다. 주문이 몰리는 상황을 가정한 배정안처럼 실제 데이터를 바꾸기 전에 대안을 비교할 때 쓴다.

앞의 원칙과 대응해 보면 식별자 유일성은 indexing 단계의 primary key 검사로, 허용 관계는 object type 사이에 정의한 link type으로, 사용자 편집의 반영 전 검사는 action의 rule과 submission criteria로 제품에 들어 있다.

## 도입 점검

- 반복되는 업무 질문과 그 질문에 필요한 타입과 관계를 먼저 정했는가?
- 모든 타입에 원천과 연결된 안정적인 식별자가 있고 병합과 분할의 근거가 남는가?
- 허용 관계, 필수 관계와 위반 시 처리(반려, 검토 대기)가 수집 파이프라인에 있는가?
- LLM이 추출한 관계를 후보로 두고 원문 근거로 확인하는가? 검색되거나 추출된 관계가 참이라는 보장은 없다([[GraphRAG-Retrieval|GraphRAG 검색]]).
- 데이터를 바꾸는 행동에 실행 조건이 있고, 스키마 편집 권한과 데이터 접근 권한을 구분하는가?
- 그래프 DB나 플랫폼을 도입하기 전에 기존 관계형 스키마와 제약으로 같은 질문에 답할 수 있는지 비교했는가?

## 출처

- [YouTube, ZeroCho TV, 팔란티어의 핵심 기술, 온톨로지(Ontology) 5분 간단 정리 + 실습](https://www.youtube.com/watch?v=165vVglFnps) — 개념 설명과 실습 흐름을 반영했다. 화면의 실습 코드는 확인하지 않았다.
- [Palantir, Ontology overview](https://www.palantir.com/docs/foundry/ontology/overview/)
- [Palantir, Why create an Ontology?](https://www.palantir.com/docs/foundry/ontology/why-ontology)
- [Palantir, Object types overview](https://www.palantir.com/docs/foundry/object-link-types/object-types-overview/)
- [Palantir, Properties overview](https://www.palantir.com/docs/foundry/object-link-types/properties-overview/)
- [Palantir, Create an object type](https://www.palantir.com/docs/foundry/object-link-types/create-object-type)
- [Palantir, Object indexing data restrictions](https://www.palantir.com/docs/foundry/object-indexing/data-restrictions)
- [Palantir, Link types overview](https://www.palantir.com/docs/foundry/object-link-types/link-types-overview/)
- [Palantir, Interfaces overview](https://www.palantir.com/docs/foundry/interfaces/interface-overview/)
- [Palantir, Action types overview](https://www.palantir.com/docs/foundry/action-types/overview/)
- [Palantir, Action type rules](https://www.palantir.com/docs/foundry/action-types/rules/)
- [Palantir, Submission criteria](https://www.palantir.com/docs/foundry/action-types/submission-criteria/)
- [Palantir, Functions overview](https://www.palantir.com/docs/foundry/functions/overview/)
- [Palantir, Object permissioning](https://www.palantir.com/docs/foundry/object-permissioning/overview/)
- [Palantir, Ontology permissions](https://www.palantir.com/docs/foundry/object-permissioning/ontology-permissions)
- [Palantir, Merge scenarios](https://www.palantir.com/docs/foundry/ontology/merge-scenario)
- [W3C, OWL 2 Web Ontology Language Primer (Second Edition)](https://www.w3.org/TR/owl2-primer/) — 2026-11-29 4.6절과 4.8절의 domain, range 추론과 제약이 아니라는 설명 대조
- [W3C, Shapes Constraint Language (SHACL)](https://www.w3.org/TR/shacl/) — 2026-11-29 `sh:class` 조건과 위반 결과 대조
- [An Introduction to Description Logic — Cambridge University Press, Franz Baader, Ian Horrocks, Carsten Lutz, Uli Sattler](https://assets.cambridge.org/97805218/73611/excerpt/9780521873611_excerpt.pdf) — 출판사 공개 발췌(1장). 2026-11-29 TBox와 ABox의 정의와 데이터베이스 스키마, 인스턴스 비유 대조
- [YouTube, 양실장의 바이브코딩대학, 입문자부터 고수까지, 모든 바이브코더를 위한 길잡이 영상](https://www.youtube.com/watch?v=DwuZ5Rrj8Xo) — 2026-11-27 업로드, 음성 인식 전사 전체 확인. TBox와 ABox 구분과 정의역, 치역 항목의 계기이며 정의는 W3C 문서와 교재로 대조했다. 영상의 정의역과 치역이 잘못된 연결을 원천 차단한다는 설명은 OWL 의미론과 달라 쓰지 않았다
- [Neo4j, Cypher Manual: Set graph types](https://neo4j.com/docs/cypher-manual/current/schema/graph-types/set-graph-types/)
- [Neo4j, Cypher Manual: Constraints](https://neo4j.com/docs/cypher-manual/current/schema/constraints/)
- [Neo4j, Cypher Manual: Additions, deprecations, removals, and compatibility](https://neo4j.com/docs/cypher-manual/current/deprecations-additions-removals-compatibility/)
- [Zep, Graphiti: Custom entity and edge types](https://help.getzep.com/graphiti/core-concepts/custom-entity-and-edge-types)
- [Oracle, Oracle AI Database 26ai New Features: Graph](https://docs.oracle.com/en/database/oracle/oracle-database/26/nfcoa/graph.html) — 2026-11-09 SQL/PGQ 지원 대조. RDF와 SPARQL 지원 범위는 이 페이지에서 확인하지 못했다.
- [Oracle, SQL Language Reference 26: Graph Reference](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/graph-reference.html) — 2026-11-09 그래프 질의 권한과 Flashback 예외 대조
- [Oracle, Graph Developer's Guide 26.1: Privileges to Query a SQL Property Graph](https://docs.oracle.com/en/database/oracle/property-graph/26.1/spgdg/privileges-query-sql-property-graph.html) — 2026-11-09 정의자 권한 실행과 VERTEX_ID, EDGE_ID 예외 대조
- [Oracle, Graph Developer's Guide 26.1: Creating a SQL Property Graph](https://docs.oracle.com/en/database/oracle/property-graph/26.1/spgdg/creating-sql-property-graph.html) — 2026-11-09 메타데이터만 저장하고 데이터를 복사하지 않음 대조
- [[IT-Chosun-Monthly-AX-2026-11-03|IT조선 월간AX 세미나 기록]] — 2026-11-03 Oracle(김민지)과 제네시스랩(유대훈) 발표. 흩어진 정의, 관계를 따른 다음 조치와 경량 온톨로지 사례를 반영했다.

## 관련 문서

- [[Ontology-Question-Driven-Design|질문에서 시작하는 온톨로지 설계]] — 질문 선별, 읽기와 쓰기 경로, LLM, RAG와 온톨로지의 분담
- [[Personal-Knowledge-Graph-Privacy|기기 안 개인 지식 그래프]] — 사람 사이 관계를 추론해 쌓는 실제 개인 그래프와 추론 데이터의 삭제, 정정 한계
- [[Development-Ontology|이 vault의 개발 판단 온톨로지]]
- [[Ontology-Context-Platform-Implementation|Markdown Vault 기반 온톨로지 구축 방법]]
- [[Agentic-Context-Platform|에이전트 컨텍스트 플랫폼]]
- [[GraphRAG-Retrieval|GraphRAG 검색]]
- [[LLM-Workflow-Patterns-Text-to-SQL|Text-to-SQL과 데이터 디스커버리]]
- [[LLM-Wiki-Knowledge-Compilation|LLM 위키와 지식 합성의 영속화]]
- [[Content-Entity-Resolution|콘텐츠 식별과 중복 병합]]
- [[Recommendation-System-Taxonomy-Content-Based|추천 시스템 택소노미]]
- [[DDD|DDD]]
- [[IoT-Edge-Cloud-Pipeline#설비 관계 조회와 원인 판단을 구분한다|설비 관계 그래프와 원인 판단]]
- [[Agent-Graph-Engineering|그래프 엔지니어링 (에이전트 실행 흐름 그래프)]]
- [[AI-Command-and-Control-Targeting|AI 기반 지휘통제와 표적처리 (전출처 정보 융합과 온톨로지 기반 결심 지원)]]
