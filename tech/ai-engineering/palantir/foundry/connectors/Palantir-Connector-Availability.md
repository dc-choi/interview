---
tags: [palantir, foundry, data-connection, connectors]
status: done
verified_at: 2026-10-16
category: "AI엔지니어링(AIEngineering)"
---

# 커넥터 목록, 과거 연동과 번역 자료의 범위

커넥터 목록에 있는 제품 이름과 전용 connector의 현재 실행 가능성은 다르다. NoSQL Stores와 Other source types 페이지는 Cassandra, MongoDB 등 과거 연동 예시와 범용 연결 가능성을 설명한다. 목록만으로 모든 제품에 동일한 전용 UI, export나 CDC가 있다고 판단하지 않는다.

원본이 JDBC/REST/file 방식 중 어느 경로인지 먼저 확인한다. custom JDBC의 driver, Generic/REST의 외부 코드, 파일 전송 source는 credential과 데이터 모델이 다르다. source가 보이지 않으면 enrollment availability나 Palantir 지원 경로를 확인한다.

## 커넥터 개요의 분류

Data Connection의 커넥터 개요 페이지는 source를 여섯 묶음으로 나눈다.

| 묶음 | 하위 분류와 예 |
|---|---|
| 파일시스템과 blob 저장소 | Amazon S3, OneLake와 ABFS, 에이전트 수준 Directory, FTP/FTPS, Google Cloud Storage, HDFS, NFS, SMB, SFTP, SharePoint Online |
| JDBC sources | 데이터베이스(PostgreSQL, Oracle, SQL Server 등), 데이터 웨어하우스(Redshift, BigQuery, Databricks, Snowflake 등), ERP와 CRM(SAP, Salesforce, NetSuite, HubSpot) |
| Streaming sources | Kafka, Kinesis, SNS, SQS, Pub/Sub, MQTT, RabbitMQ 등 |
| NoSQL stores | DynamoDB, Cassandra, MongoDB, Elasticsearch, Redis 등 |
| REST APIs | 하위 목록 없이 REST API 페이지로 연결 |
| Other source types | IoT/IIoT(OPC-UA, OSI PI 등), 지리공간 시스템(ArcGIS, PostGIS, WFS 등), 생산성 도구(GitHub, JIRA, Slack 등) |

각 목록은 Including 뒤에 붙은 예시이며 페이지는 목록이 전부라고 쓰지 않는다. 읽을 때는 다음을 구분한다.

- 개요의 링크 여부로 전용 connector의 유무를 판단하지 않는다. 개요에서 이름만 있는 Apache Hive와 Google Pub/Sub도 Available connectors 목록에 자기 페이지가 있고, 그 페이지에 지원 기능과 출시 단계가 따로 적혀 있다. 반대로 개요에 이름이 있다고 전용 페이지가 있는 것도 아니다. 커넥터의 존재와 기능은 Available connectors 목록과 해당 커넥터 페이지에서 확인한다.
- 개요는 SAP를 JDBC sources 아래 ERP와 CRM에 두지만 그 링크는 SAP 설치 문서로 간다. 개요의 분류 위치만으로 연결 방식을 정하지 않고 각 커넥터 페이지에서 확인한다.
- 문서는 custom JDBC source가 대부분(most)의 관계형 데이터베이스와 데이터 웨어하우스에 연결한다고 쓰고, 커넥터 유형이 목록에 없으면 JDBC를 고르라고 안내한다. 맞는 JDBC driver가 있어야 하므로 목록에 없는 제품 전부가 연결된다는 보장은 아니다. 연결 설정에서는 driver class만 지정하고 특정 driver를 고르지 않는다. driver JAR는 Foundry worker에서는 연결을 설정할 때 올리고, 에이전트 worker에서는 에이전트에 직접 올린다. 에이전트 worker는 보안상 Palantir가 서명한 JDBC driver를 요구하고 Foundry worker는 이 서명을 요구하지 않는다. 에이전트 worker는 legacy 단계다. 에이전트에 직접 올린 driver는 에이전트에 이미 있는 JDBC driver와 classpath 충돌을 일으킬 수 있어, 에이전트 worker 절은 Palantir가 제공하는 driver를 권한다.

## 문서 안의 불일치

자동 생성 driver 문서의 default와 설명이 충돌하면 추정으로 하나를 고르지 않는다. Azure Table Storage의 AuthScheme 설명/SAS와 기본값 표, Couchbase의 Cloud/Direct 표현 등은 실제 UI, 선택한 auth mode와 해당 driver 매뉴얼을 대조한다.

Airtable의 PAT/metadata API/BaseID 조건, Smartsheet의 고정 JDBC URL과 properties, WordPress Basic credential 전달은 제품 이름만으로 추론할 수 없다. driver별 reference 표와 공식 source를 함께 사용한다.

## Authorize.Net 번역 alias

확인일의 영어 `authorizenet` 주소는 본문을 확보하지 못했고 공개 중국어 번역 alias에서 652자 본문을 확인했다. 이 페이지는 AIP 기계번역이며 번역 정확성이 검증되지 않았다는 경고를 포함한다. 현재 영어 계약을 직접 확인한 자료와 구분한다.

그 번역은 Palantir-provided JDBC driver 및 CData CWJ 매뉴얼을 안내하며 직접 연결 egress를 `UseSandbox=FALSE`이면 api.authorize.net, TRUE이면 apitest.authorize.net으로 나눈다. agent 연결은 agent의 대상 도달과 원본의 inbound 허용이 필요하다고 설명한다. 이 한정된 내용으로 auth 필수 속성, export나 현재 영어 기능을 추가 추론하지 않는다.

## 출처

- [Palantir, Overview (Data integration, source types)](https://www.palantir.com/docs/foundry/data-integration/source-type-overview) — 2026-12-02 여섯 묶음과 Including 예시 목록, SAP 링크 대상 확인
- [Palantir, custom-jdbc-sources](https://www.palantir.com/docs/foundry/available-connectors/custom-jdbc-sources/) — 2026-12-02 driver class 지정, driver 업로드 위치, 서명 요구와 에이전트 worker의 legacy 단계 확인
- [Palantir, apache-hive](https://www.palantir.com/docs/foundry/available-connectors/apache-hive/) — 2026-12-02 개요에 링크 없는 항목의 전용 페이지 확인
- [Palantir, pubsub](https://www.palantir.com/docs/foundry/available-connectors/pubsub/) — 2026-12-02 개요에 링크 없는 streaming 항목의 전용 페이지 확인
- [Palantir, nosql-stores](https://www.palantir.com/docs/foundry/available-connectors/nosql-stores)
- [Palantir, other-source-types](https://www.palantir.com/docs/foundry/available-connectors/other-source-types)

- [Palantir, Authorize.Net (중국어 기계번역)](https://palantir.com/docs/zh/foundry/available-connectors/authorizenet/)

## 관련 문서

- [[Palantir-Connector-Contracts]]
