---
tags: [database, data-modeling, data-warehouse, dimensional-modeling, fact-table, dimension-table, analytics, sql]
status: done
category: "Data & Storage - RDB"
aliases: ["Dimensional Modeling", "차원 모델링", "팩트 테이블", "Fact Table", "디멘션 테이블", "Dimension Table", "스타 스키마", "Star Schema", "분석 전 테이블 파악", "사실 테이블", "차원 테이블"]
---

# 차원 모델링: 팩트, 디멘션과 집계 테이블

차원 모델링은 업무 프로세스에서 일어난 측정 사건을 분석하기 좋게 데이터를 나누는 방식이다. 데이터를 측정값(팩트)과 그 측정을 설명하는 맥락(누가, 무엇을, 어디서, 언제, 왜, 어떻게)으로 나눈다. 관계형 DB에서는 팩트 테이블이 기본 키와 외래 키로 디멘션 테이블에 연결된 스타 스키마로 구현한다. 거래 처리 쪽의 [[Normalization|정규화]]와 달리 디멘션은 조회 편의를 위해 비정규화하는 경우가 많다. 두 워크로드의 차이는 [[OLTP-vs-OLAP|OLTP와 OLAP]]에서, 분석 계층에서 grain과 fan-out을 다루는 방법은 [[Data-Infrastructure-Layers|데이터 인프라 계층]]에서 본다.

## 세 가지 테이블의 역할

| 종류 | 담는 것 | 행 하나의 의미 | 예시 |
|---|---|---|---|
| 팩트 테이블 | 실제 측정 사건이 만든 숫자 측정값과, 연결된 각 디멘션의 외래 키 | 가장 낮은 grain에서는 측정 사건 하나 | 주문 품목, 클릭 이벤트, 결제 |
| 디멘션 테이블 | 측정을 설명하는 서술 속성. 단일 기본 키를 갖는다 | 설명 대상 하나(SCD Type 2처럼 이력을 행으로 쌓으면 대상의 한 버전) | 고객, 상품, 캠페인, 날짜 |
| 집계 팩트 테이블 | 더 원자적인 팩트의 측정값을 합산한 결과와, 축소된 디멘션의 외래 키 | 집계 단위 하나 | 일자별 상품 매출 |

- **팩트 테이블**은 질의의 계산과 집계 대상이다. 측정이 일어난 경우에만 행이 생기는 거래 팩트 테이블은 시공간의 한 측정 사건이 한 행이다. 이력이 계속 쌓이므로 행이 빠르게 늘어나는 경우가 많다.
- **디멘션 테이블**은 보통 낮은 카디널리티의 텍스트 속성이 많은 넓고 평평한 비정규화 테이블이다. 보고서의 그룹 이름과 필터 값이 대개 디멘션 속성에서 나온다. 디멘션의 기본 키는 팩트 테이블에 외래 키로 들어간다. 속성이 시간에 따라 바뀌는 디멘션의 이력 관리는 [[SCD-Type2|SCD Type 2]]에 있다.
- **집계 팩트 테이블**은 질의 성능만을 위해 원자 팩트를 미리 합산한 것이다. BI 계층이 질의 수준에 맞는 테이블을 고르는 집계 탐색(aggregate navigation)으로 쓰여야 하며, 인덱스처럼 사용자가 직접 의식하지 않는 것이 바람직하다. 원자 팩트를 대체하지 않는다. 직접 운영하는 요약 테이블의 갱신과 재처리 설계는 [[Aggregate-Summary-Table-Patterns|집계 요약 테이블]]에서 본다.

## grain을 먼저 선언한다

grain은 팩트 테이블의 한 행이 정확히 무엇을 나타내는지에 대한 선언이다. 디멘션과 팩트를 고르기 전에 정하고, 이후 설계가 지켜야 할 계약으로 삼는다. 업무 프로세스가 데이터를 기록하는 가장 낮은 수준인 원자 grain부터 시작하면 예상하지 못한 질문에도 다시 쪼개거나 묶을 수 있다. 서로 다른 grain을 한 팩트 테이블에 섞지 않고 grain마다 별도 테이블을 둔다.

grain이 다른 테이블을 그대로 조인하면 한쪽 행이 반복되어 합계가 부풀 수 있다. 조인 결과의 grain이 바뀌는 문제는 [[Relational-Relationship-Modeling|관계형 관계 모델링]]의 fan-out과 같다.

## 분석 SQL을 쓰기 전에 확인할 것

목표와 질문을 정한 뒤 바로 SELECT를 쓰기보다 대상 범위를 좁혀 가며 테이블 구조를 먼저 파악하는 방법이 있다. 아래 순서는 한 데이터 분석 입문 강의의 체크리스트를 일반화한 것으로, 범위를 점점 구체화한다.

1. **저장 위치:** 파일, DB 테이블, 외부 API 중 어디에 있는가. 위치에 따라 접근 방법과 코드가 달라진다.
2. **대상 범위:** 어느 DB와 스키마에 있는가. 테이블이 수천 개인 환경에서는 분석 주제에 해당하는 테이블 후보부터 추린다. 강의의 사례(테이블 수천 개 중 약 100개 추리기)에서는 이 단계가 가장 오래 걸렸다.
3. **테이블 크기:** 행 수와 컬럼 수를 확인한다. 큰 테이블은 전체 스캔 비용과 샘플링 필요 여부를 판단하는 근거다.
4. **테이블 성질과 기본 키:** 팩트, 디멘션, 집계 중 무엇인지와 grain, 기본 키를 확인한다. 행이 아주 많고 계속 쌓이면 팩트, 행 하나가 고유한 대상을 설명하면 디멘션일 가능성이 높지만, 행 수는 힌트일 뿐이므로 한 행의 의미로 판정한다. 자연 키가 여러 행에 반복되면 이력형 디멘션일 수 있고, 기본 키가 선언되지 않았으면 유일해야 할 컬럼 조합을 집계해 grain을 확인한다.
5. **컬럼 의미와 타입:** 같은 이름의 컬럼도 시스템마다 의미가 다를 수 있다. 단위, 코드값, NULL의 뜻을 확인한다.
6. **조인 키:** 테이블을 잇는 키와 관계의 수량을 확인하고, 조인 뒤 결과 grain이 의도와 같은지 본다.

ERD는 테이블 사이의 관계를, 테이블과 컬럼 정의서(데이터 사전)는 각 테이블과 컬럼의 의미를 기록한다. 정의서가 있으면 키워드 검색으로 후보 테이블을 빠르게 추릴 수 있고, 사람마다 컬럼을 다르게 해석하는 일을 막는다. 정의서가 없거나 오래되었으면 실제 값 샘플과 집계로 의미를 확인한다. 같은 이유로 AI 에이전트가 데이터를 질의하게 할 때도 테이블과 컬럼의 업무 설명이 정확도를 좌우한다([[Agent-Ready-Data|에이전트가 읽을 수 있는 데이터]]).

작은 CSV 몇 개로 이 점검을 연습할 때는 서버 없이 파일 하나로 동작하는 SQLite에 올려 질의하면 된다([[SQLite-Fundamentals#CSV에서 SQL로|CSV에서 SQL로]]).

## 이해 확인

- 주문 테이블과 주문 품목 테이블을 조인해 주문 금액을 합하면 왜 합계가 부풀 수 있는가?
- 행 수가 많다는 이유만으로 팩트 테이블이라고 판정하면 어떤 테이블을 잘못 분류할 수 있는가?
- 일자별 매출 집계 테이블이 있어도 원자 grain의 팩트 테이블을 남겨 두는 이유는 무엇인가?
- 테이블이 수천 개인 DB에서 분석 대상 테이블을 추릴 때 무엇을 먼저 찾는가?

## 출처

- [Kimball Group, Fact Table Structure](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/fact-table-structure/)
- [Kimball Group, Dimension Table Structure](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/dimension-table-structure/)
- [Kimball Group, Grain](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/grain/)
- [Kimball Group, Transaction Fact Tables](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/transaction-fact-table/)
- [Kimball Group, Aggregate Fact Tables or Cubes](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/aggregate-fact-table-cube/)
- [Kimball Group, Star Schemas and OLAP Cubes](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/star-schema-olap-cube/)
- [YouTube, 현수IT HyunsooIT, AI 시대의 데이터 분석 EP4. SQL 환경 구축과 분석 전 체크리스트 6가지](https://www.youtube.com/watch?v=xRHSCw4q8ek) — 2026-11-17 공개 강의. 분석 전 점검 순서는 이 강의의 체크리스트를 일반화했다. 행 수로 팩트를 가르는 설명은 Kimball 문서에 없어 힌트로만 적었다.

## 관련 문서

- [[Schema-Structure|구조와 관계 모델링]]
- [[OLTP-vs-OLAP|OLTP와 OLAP]]
- [[Aggregate-Summary-Table-Patterns|집계 요약 테이블]]
- [[SCD-Type2|SCD Type 2]]
- [[Relational-Relationship-Modeling|관계형 관계 모델링]]
- [[Data-Measurement-and-Tidy-Data|데이터 측정과 tidy data]]
- [[Data-Infrastructure-Layers|데이터 인프라 계층]]
- [[SQLite-Fundamentals|SQLite 기초]]
