---
tags: [messaging, kafka, aws, msk, iceberg, s3]
status: done
verified_at: 2026-10-07
category: "메시징&파이프라인(Messaging&Pipeline)"
aliases: ["MSK Streaming Tables", "MSK에서 S3 Tables로 적재"]
---

# MSK Streaming Tables

MSK Express의 Kafka 토픽을 S3 Tables의 Iceberg 테이블로 적재하는 관리형 기능이다. Channel이 Glue Schema Registry의 스키마로 JSON을 변환해 Parquet 파일로 쓰고 테이블에 반영한다.

## 구성 조건

- MSK Provisioned의 **Express broker**가 대상이다. Standard broker와 MSK Serverless는 지원하지 않는다.
- MSK, S3 Table bucket, Glue Schema Registry와 DLQ 버킷은 같은 계정과 리전에 있어야 한다.
- 입력은 스키마 ARN을 지정하는 일반 `JSON` 또는 레코드에 스키마 ID가 들어 있는 `JSON_SCHEMA_GSR`이다.
- 적재용 IAM 역할과 **S3 DLQ 버킷**이 필요하다. 여기서 DLQ는 SQS 큐를 뜻하지 않는다.

## 신규 적재와 과거 데이터 복구는 다르다

Channel은 활성화 이후 생성된 레코드만 적재하며 과거 토픽 데이터를 백필하지 않는다. 구성마다 새 Iceberg 테이블을 만들고 기존 테이블로 적재하지 않는다.

Schema evolution은 지원하지 않아 생성 후 스키마 변경이 적재 실패를 일으킬 수 있다. 시간 기반 파티셔닝만 지원한다. 전환 전후 데이터를 합쳐야 한다면 별도 백필과 중복 검증 경로를 설계한다.

## 신선도와 실패 레코드

신선도 설정은 5~15분이다. 최소 5분 설정에는 비압축 입력 약 2.4 MB/s 이상이 필요하므로, 저처리량 토픽은 더 긴 값을 선택한다. 초 단위 조회 요구에 적합하다고 가정하지 않는다.

공식 문서상 DLQ에는 처리하지 못한 레코드의 식별자와 오류 맥락이 기록되고 **전체 payload는 보존되지 않는다**. 따라서 복구 설계에서는 원본을 Kafka 보존 기간 안에 다시 읽을 수 있는지 확인한다. DLQ 파일이 있다는 사실만으로 재처리 가능성이 보장되지는 않는다.

운영 확인은 정상 이벤트의 조회 가능 시각, 스키마 오류의 기록, 원본 재조회 가능 여부를 나눠 수행한다. 자동 적재 성공률과 업무 데이터의 완전성은 별도 지표다.

## 비교: Confluent Tableflow

Confluent Cloud의 Tableflow도 Kafka 토픽을 Iceberg 또는 Delta Lake 테이블로 materialize하는 관리형 기능이다. 아래는 2026-12-01 Confluent 문서 기준이다.

- 범위: Confluent Cloud 기능이며 Confluent Platform에서는 쓸 수 없다.
- 스키마: Schema Registry의 스키마가 테이블 스키마의 정본이고 key와 value 모두 스키마가 있어야 한다. 입력은 Avro, Protobuf, JSON Schema다. Schemas 페이지 기준으로 컬럼 추가(optional이고 기본값 `null`)와 타입 확장(`int`에서 `long`, `float`에서 `double`, `Decimal` 정밀도 증가)을 지원하고, 기존 스키마에 nested field를 더하는 것은 지원하지 않는다. 컬럼 삭제는 overview가 자동 처리 대상으로 적지만 Schemas 페이지는 지원하지 않는다고 적어 문서끼리 다르므로, 삭제가 필요하면 먼저 시험한다. 규칙에 맞지 않는 데이터가 오면 해당 토픽의 materialization이 중단된다. 위 MSK 기능이 schema evolution을 지원하지 않는 것과 다르다.
- 저장: Confluent Managed Storage나 사용자 bucket(Kafka cluster와 같은 리전)에 둔다. Delta Lake 테이블은 사용자 bucket만 지원한다. Overview는 Delta Lake를 GA로 적지만 Concepts 페이지에는 외부 read-only 소비를 Iceberg와 함께 Preview로 표기한 문장이 있어, 도입 전에 현재 상태를 확인한다.
- 신선도: 새 데이터를 약 5분마다 테이블에 반영하고, 처리량이 높은 토픽은 데이터가 충분히 쌓이면 더 일찍 commit한다. Confluent Cloud for Apache Flink는 Tableflow 테이블을 snapshot query로만 읽을 수 있다.
- 기존 데이터: 이미 있는 토픽에서 켜면 현재 스키마로 로그의 처음부터 materialize하므로 토픽을 처음부터 읽을 수 있어야 한다. 보존 기간이 지나 지워진 레코드는 대상이 아니다. 활성화 이후 레코드만 적재하는 MSK Channel과 가장 크게 다른 점이다.

두 기능 모두 Kafka에 도착한 시각과 레이크 테이블에서 조회할 수 있는 시각 사이에 분 단위 간격이 있다. 대시보드가 늦으면 전달 지연, 테이블 commit 간격과 조회 엔진의 응답 시간을 나눠 측정한다(운영 제안).

## 출처

- [AWS, Amazon MSK streaming tables to Apache Iceberg](https://docs.aws.amazon.com/msk/latest/developerguide/msk-data-delivery-iceberg.html)
- [AWS, Key concepts](https://docs.aws.amazon.com/msk/latest/developerguide/msk-data-delivery-iceberg-concepts.html)
- [Amazon MSK data delivery to streaming tables — Amazon Web Services](https://www.youtube.com/watch?v=a6XIYDf-JKc)
- [Confluent, Tableflow in Confluent Cloud](https://docs.confluent.io/cloud/current/topics/tableflow/overview.html)
- [Confluent, Storage with Tableflow in Confluent Cloud](https://docs.confluent.io/cloud/current/topics/tableflow/concepts/tableflow-storage.html)
- [Confluent, Tableflow Concepts in Confluent Cloud](https://docs.confluent.io/cloud/current/topics/tableflow/concepts/overview.html)
- [Confluent, Schemas with Tableflow in Confluent Cloud](https://docs.confluent.io/cloud/current/topics/tableflow/concepts/tableflow-schemas.html)

## 관련 문서

- [[MQ-Kafka-Retention|Kafka 보존과 재생 가능 기간]]
- [[S3-Tables-Maintenance|S3 Tables 유지보수]]
- [[Kinesis|Kinesis의 스트리밍 적재]]
