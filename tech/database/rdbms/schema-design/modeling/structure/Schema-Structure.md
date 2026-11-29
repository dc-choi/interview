---
tags: [database, rdbms, relationship, inheritance, hierarchy, recurrence]
status: index
category: "Data & Storage - RDB"
aliases: ["Schema Structure", "구조와 관계 모델링"]
---

# 구조와 관계 모델링

엔티티 사이의 관계와 구조를 테이블로 옮기는 패턴을 모은다.

- [[Relational-Relationship-Modeling|관계형 관계 모델링]]: 1:1, 1:N, M:N, 식별/비식별 관계
- [[Relational-Inheritance-Mapping|관계형 상속 매핑]]: concrete, single table, joined
- [[Hierarchical-Data-Modeling|계층형 데이터 모델링]]: adjacency list, recursive CTE, closure table
- [[Recurring-Event-Modeling|반복 일정 모델링]]: series, exception, occurrence 투영
- [[Dimensional-Modeling|차원 모델링]]: 팩트, 디멘션과 집계 테이블, grain 선언, 분석 SQL 전 테이블 파악 점검표

## 함께 볼 문서

- [[Schema-Modeling|스키마 모델링 패턴]]
