---
tags: [messaging, aws, kinesis, streaming, decoupling, saa-c03]
status: done
verified_at: 2026-09-03
category: "메시징&파이프라인(Messaging&Pipeline)"
aliases: ["Kinesis", "Amazon Kinesis", "Kinesis Data Streams", "KDS", "Kinesis Firehose"]
---

# Amazon Kinesis

AWS 관리형 **실시간 데이터 스트리밍** 서비스군. 빠르게 생성되는 대규모 메시지, 로그, 이벤트를 수집, 저장, 변환, 분석한다. AWS Decoupling 3종(SQS=Queue / SNS=Pub-Sub / **Kinesis=Real-time Streaming**) 중 스트리밍 모델.

## 4가지 구성 서비스

| 서비스 | 역할 | 비고 |
|--------|------|------|
| **Kinesis Data Streams (KDS)** | 실시간 데이터 수집, 저장 | 시험 출제 핵심 |
| **Amazon Data Firehose** (구 Kinesis Data Firehose) | 캡처, 변환, 전송 (S3, Redshift, OpenSearch, Splunk 등) | 시험 출제 핵심 |
| **Amazon Managed Service for Apache Flink** (구 Kinesis Data Analytics) | Apache Flink 기반 스트림 처리 | 보조 |
| **Kinesis Video Streams** | 영상 스트리밍 수집, 저장 | 출제 빈도 낮음 |

SAA 자료에는 예전 이름인 Kinesis Data Firehose, Kinesis Data Analytics가 남아 있을 수 있다. 최신 명칭은 Amazon Data Firehose, Amazon Managed Service for Apache Flink다.

## Kinesis Data Streams (KDS)

생산자가 만든 대규모 실시간 데이터를 **수집, 저장**하여 소비자가 처리하게 한다. SQS와 다르게 데이터가 일정 기간 보존되어 **다수 소비자가 같은 데이터를 재읽기**할 수 있다.

### 핵심 용어

| 용어 | 의미 |
|------|------|
| **Data Record** | KDS에 저장되는 데이터의 단위 (Partition Key + Sequence Number + Data Blob) |
| **Shard** | 일정 수 이상의 Data Record가 모인 고유한 순서 — 처리량 단위 |
| **Data Stream** | 일련의 데이터 집합. Shard들이 모여 구성 |
| **Partition Key** | 기본 키 기반 분배에서 Shard를 고르는 키. 쓰기 순서는 API와 재시도 방식도 확인 |
| **Sequence Number** | 레코드가 Shard에 적재될 때 부여되는 고유 순서 번호 |

Data Record → Shard로 순서를 이루고 → Shard들이 모여 Data Stream.

### Shard 처리량 (시험 자주 나옴)

| 방향 | 한 Shard당 |
|------|-----------|
| 쓰기(Write) | **1 MB/s** 또는 **1,000 records/s** |
| 읽기(Read, 표준) | **2 MB/s** (소비자 공유) |
| 읽기(Enhanced Fan-out) | **소비자당 2 MB/s** (전용 처리량) |

처리량 부족 시 Shard 수를 늘려야 한다 (**Resharding** — Split/Merge).

### 보존 기간

- **기본 24시간**, 최대 **365일**까지 설정 가능
- 보존 기간 동안 같은 데이터를 **여러 소비자가 독립적으로 읽기/재처리** 가능 (Kafka와 동일한 모델)

## Producer, Consumer

### Producer
- AWS SDK / **KPL (Kinesis Producer Library)** — 배치, 재시도, 집계(Aggregation) 자동
- Kinesis Agent (로그 파일 수집)
- CloudWatch Logs Subscription, IoT 등

### Consumer
KDS에 적재된 데이터를 다음에서 수집/처리:
- **KCL (Kinesis Client Library)** — Shard별 리스 관리, 체크포인트 저장 지원. 처리 진도는 애플리케이션의 record processor가 checkpointer로 기록한다
- **AWS Lambda** (Event Source Mapping)
- **Amazon Data Firehose** (변환, 전송 파이프라인으로 위임)
- **Amazon Managed Service for Apache Flink**
- EC2 애플리케이션, EMR Cluster

대표 사용 예시: 다수 웹사이트의 **Click Stream Data** → KDS → Firehose → S3 (저장, 분석).

### 쓰기 순서와 중복의 경계

부분 검증(2026-10-15): `PutRecord`, `PutRecords` API와 중복 처리 문서를 대조했다. 기본 `USER_PARTITION_KEY` 분배를 전제로 하며, `AUTO` 분배에서는 전달한 partition key와 `ExplicitHashKey`가 무시된다.

- **배치 순서:** `PutRecords`는 일부 레코드가 실패해도 나머지를 처리하므로 레코드 순서를 보장하지 않는다. 응답 배열이 요청 배열 순서와 대응한다는 사실은 저장 순서의 보장이 아니다. 각 응답의 오류를 확인하고 실패한 레코드를 재시도한다.
- **직렬 쓰기:** 같은 클라이언트와 같은 partition key의 순서가 필요하면 `PutRecord`를 직렬 호출하고 직전 성공 응답의 sequence number를 다음 요청의 `SequenceNumberForOrdering`으로 전달한다. 서로 다른 shard 전체의 순서로 확대하지 않는다.
- **중복:** 응답을 받기 전 timeout이 나서 재전송하면 동일한 데이터가 서로 다른 sequence number로 저장될 수 있다. 업무 이벤트 ID를 레코드에 넣고 소비 단계에서 중복을 처리한다. 소비자 재시작 때 마지막 체크포인트 이후 레코드가 다시 처리되는 경우도 고려한다.

### 읽기 지연과 처리 완료를 구분한다

부분 검증(2026-10-15): CloudWatch의 Kinesis 지표 정의를 대조했다. `GetRecords.IteratorAgeMilliseconds`는 `GetRecords` 호출에서 마지막으로 반환된 레코드가 스트림에 기록된 뒤 지난 시간이다. 소비자의 DB 저장이나 외부 API 호출 완료까지 측정하는 지표는 아니다.

- `GetRecords` 경로는 위 지표의 최댓값과 `ReadProvisionedThroughputExceeded`를 함께 확인한다. 읽기 지연 상승만으로 shard 부족을 단정하지 않는다.
- Enhanced fan-out 경로는 `SubscribeToShardEvent.MillisBehindLatest`를 확인한다. 폴링과 구독 경로의 지표를 혼용하지 않는다.
- `IncomingRecords`, `IncomingBytes`와 소비자의 오류, 처리 시간을 대조하고, 업무 완료 시각은 별도로 측정한다(운영 점검 제안). 지표가 없다는 사실을 지연 0으로 간주하지 않는다.

두 절은 공식 문서 기반이며 실제 스트림에서 실행한 검증은 아니다. 기존 절 전체의 검증일은 유지한다.

## Lambda로 소비할 때의 실패 격리

부분 검증(2026-10-14): Lambda의 Kinesis와 Kafka 이벤트 소스 매핑 문서, CreateEventSourceMapping API와 Serverless Applications Lens를 대조했다. 문서의 다른 절과 quota 전체를 재검증한 것은 아니다.

Lambda는 shard마다 배치를 순서대로 처리하고, 함수가 오류를 반환하면 그 shard의 다음 레코드 처리를 멈춘다. 기본값은 재시도 횟수와 레코드 나이에 제한이 없어(-1) 실패한 배치를 레코드가 스트림에서 만료될 때까지 다시 시도한다. 그동안 잘못된 레코드 하나가 같은 shard의 뒤 레코드를 모두 막는다. 같은 오류 처리 설정은 DynamoDB Streams 소스에도 있다. Amazon MSK와 자체 관리 Kafka 소스는 provisioned mode에서 이 설정을 쓰며, 무제한 재시도와 실패 대상을 함께 두면 재시도가 최대 10회로 제한된다.

| 설정 | 동작 |
|---|---|
| `MaximumRetryAttempts` | -1(무제한, 기본)에서 10,000까지. 횟수를 넘긴 배치는 버리고 다음 레코드로 진행 |
| `MaximumRecordAgeInSeconds` | -1(무제한, 기본) 또는 60~604,800초. 더 오래된 레코드는 버린다. throttling으로 호출 전에 실패할 때도 적용 |
| `BisectBatchOnFunctionError` | 함수 오류 시 배치를 둘로 나눠 다시 시도해 문제 레코드를 좁힌다. 분할은 재시도 횟수를 소모하지 않는다 |
| 실패 대상(`OnFailure`) | 버린 배치의 정보를 SQS, SNS 또는 S3로 보낸다(Kafka topic 대상은 provisioned mode를 켠 Kafka 이벤트 소스 매핑 전용이다). SQS와 SNS에는 shard ID, 시작과 끝 sequence number 같은 메타데이터만 가므로 보존 기간 안에 스트림에서 원본을 다시 읽어야 한다. S3에는 원래 호출 레코드도 함께 저장된다 |
| `ReportBatchItemFailures` | 함수가 실패 레코드의 sequence number를 `batchItemFailures`로 돌려주면 가장 작은 번호부터 다시 처리한다. 켜지 않으면 일부 실패도 배치 전체 실패로 처리한다 |
| `MaximumBatchingWindowInSeconds` | 0~300초. 저유량 스트림에서 레코드를 모아 적은 레코드로 자주 호출하는 것을 줄인다 |
| `ParallelizationFactor` | 1~10. shard 하나의 배치를 동시에 여러 개 처리하며 partition key 단위 순서는 유지한다. KPL 집계 레코드와 함께 쓸 때 enhanced fan-out이 없으면 내부 레코드의 partition key가 모두 집계 레코드와 같아야 순서가 보장되고, enhanced fan-out에서는 partition key가 맞지 않는 내부 레코드가 처리되지 않고 실패 대상에도 가지 않는다 |

이벤트 소스 매핑은 레코드를 최소 한 번 처리하고, 부분 실패 뒤에는 체크포인트 이후의 성공 레코드도 다시 처리하므로 소비 코드를 멱등하게 만든다([[Idempotent-Consumer|멱등 소비자]]). Serverless Lens는 비동기 처리의 동시성을 함수 동시성 제한 대신 shard 수와 병렬화 계수로 조절하는 방법도 제시한다.

설정 제안: 업무가 허용하는 지연에 맞춰 최대 재시도와 레코드 나이를 정하고 실패 대상과 `IteratorAge` 경보를 함께 둔다. SQS나 SNS 실패 대상의 메시지만으로 원본을 복구할 수 있다고 가정하지 않는다. 실제 스트림에서 실행한 결과는 아니다.

## KDS에서 S3 Tables로 직접 적재

2026-10-07 AWS 공식 문서 기준, **Streaming tables**는 KDS 레코드를 Amazon S3 Tables의 Apache Iceberg 테이블로 전달한다. Shard에서 읽은 데이터를 버퍼링하고 스키마 검증 후 Parquet로 변환해 inline compaction과 Iceberg commit을 수행한다. Athena 같은 엔진으로 결과를 조회할 수 있다.

| 설정 | 제약과 운영 의미 |
|---|---|
| 스키마 | AWS Glue Schema Registry 필수. 일반 JSON도 `GSRSchemaARN`으로 스키마를 지정하며, `GSR_JSON`은 레코드의 schema ID를 사용 |
| 대상 | Delivery마다 새 테이블을 생성. 기존 테이블로 전달 불가 |
| 신선도 | 최대 버퍼링 시간 300~900초, 기본 300초. 전체 조회 지연의 SLA로 해석하지 않음 |
| 오류 | S3 기반 DLQ 필수. 전체 원문이 아니라 레코드 식별자와 오류 문맥을 저장 |
| 배치 범위 | Source stream, S3 table bucket, Glue Schema Registry는 같은 계정과 리전에 위치 |
| 암호화 키 | Source stream을 AWS managed key로 암호화한 경우 delivery 생성 불가. 대상에서 SSE-KMS를 선택하면 customer managed key 필요 |

따라서 DLQ만 보관하면 원문을 재처리할 수 있다고 가정하지 않는다. 복구 설계에서는 원본 보존 기간과 식별자로 원문을 찾는 방법을 함께 검증한다. 별도 consumer 운영을 줄일 수 있어도 오류 대응 책임까지 사라지는 것은 아니다.

이 경로는 아래 Firehose 전송과 별개의 선택지다. 기존 Iceberg 테이블 사용 여부, 변환 요구와 목적지를 먼저 비교한다.

## Amazon Data Firehose

생산자 실시간 데이터를 **캡쳐, 변환하여 지정 대상으로 전송**하는 fully-managed ETL 파이프라인.

| 특징 | 내용 |
|------|------|
| **변환** | Lambda를 끼워 레코드 변환, 필터링 가능 |
| **전송 대상** | **S3, Redshift, OpenSearch, Splunk** + HTTP Endpoint, 서드파티(Datadog, New Relic) |
| **버퍼링** | 간격 0~900초, 크기 1~128MB. S3, Iceberg, Redshift, OpenSearch 기본값은 300초, 5MB이고 HTTP endpoint와 서드파티 대상의 기본 간격은 60초 |
| **샤드 관리** | 없음 (서버리스, 자동 스케일) |
| **데이터 보존** | 없음 (전송만, 재읽기 불가) |

KDS와 Firehose는 자주 함께 쓰인다: KDS로 수집, 재읽기 가능하게 보존 → Firehose로 S3 적재.

버퍼 간격을 0초로 설정하면 데이터를 수 초 내 전달한다. 60초 미만으로 설정한 S3 전송은 멀티파트 업로드를 사용하므로 S3 PUT 비용이 늘 수 있다.

### Iceberg에 CDC를 적재할 때의 갱신 계약

부분 검증(2026-10-09): 아래 내용은 Firehose의 Iceberg 대상 설정과 제한을 공식 문서로 대조했다. 앞선 KDS 직접 적재와는 별개의 경로다.

AWS 공개 예제는 MySQL 변경 데이터를 DMS와 KDS로 전달하고, Firehose의 Lambda 변환을 거쳐 S3의 Iceberg 테이블에 반영한다. 이 서비스 조합은 구현 예시이며 모든 CDC 파이프라인의 필수 구성은 아니다.

| 확인할 계약 | 동작과 실패 조건 |
|---|---|
| 작업 종류 | `insert`, `update`, `delete`를 구분한다. 작업을 생략하면 `insert`이며 동일한 레코드도 새 행으로 추가될 수 있다 |
| 대상 행 식별 | `UniqueKeys`를 설정하거나 Iceberg의 `identifier-field-ids`를 사용한다. 둘 다 없으면 update/delete 전달이 실패한다 |
| 갱신 의미 | `update` 대상 행이 없으면 삽입한다. 내부적으로 delete file과 insert를 사용하므로 S3 객체의 일부를 제자리 수정하는 것으로 설명하지 않는다 |
| 라우팅 | 단일 테이블 insert는 테이블 설정만으로 라우팅할 수 있다. update/delete는 JSONQuery 또는 Lambda로 레코드별 작업 정보를 전달한다 |
| 파일 유지보수 | 데이터 파일이 많아지면 읽기 성능에 영향을 준다. Glue 자동 compaction이나 Athena `OPTIMIZE` 같은 유지보수 방법을 별도로 검토한다 |

같은 테이블에 여러 Firehose stream을 동시에 쓰는 구성은 AWS가 권장하지 않는다. 낙관적 동시성 제어의 commit 충돌로 재시도할 수 있으며, 재시도 기간이 끝나면 데이터와 delete file의 S3 경로가 오류 prefix로 전달된다. 오류 기록을 성공 적재로 세지 않는다.

검증 제안: 대표 키의 삽입, 값 변경, 삭제와 존재하지 않는 키의 update를 각각 수행하고 최종 테이블을 조회한다. DMS의 처리 건수만으로 완료를 판정하지 않고, 목적지의 행 값과 오류 prefix를 함께 확인한다. 버퍼링 지연과 실제 전달 실패도 구분한다. 이는 문서 기반 점검안이며 AWS 계정에서 실행한 결과는 아니다.

## Amazon Managed Service for Apache Flink

실시간 스트림을 Apache Flink 기반으로 처리, 분석한다. 예전 Kinesis Data Analytics for SQL Applications는 중단되어 2026년 1월 27일부터 삭제 절차가 진행되므로 신규 설계에 쓰면 안 된다.

- Source: KDS, Amazon MSK 등 Flink source connector가 지원하는 스트림
- Sink: KDS, Firehose, S3 등 Flink sink connector가 지원하는 대상
- **Studio Notebook**으로 대화형 분석

## Kinesis vs Kafka vs SQS vs SNS

| 기준 | SQS | SNS | Kinesis Data Streams | Kafka |
|------|-----|-----|---------------------|-------|
| 모델 | Queue (Polling) | Pub-Sub (Push) | Real-time Streaming | Pub-Sub Streaming |
| 소비 후 메시지 | **Delete** (소비 후 제거) | Subscriber로 전송 후 종료 | **보존**(24h~365d), 다수 소비자 재읽기 | 보존(설정), 다수 컨슈머 재읽기 |
| 순서 보장 | Standard 미보장 / FIFO O | Standard 미보장 / FIFO O | 키 기반 분배와 직렬 쓰기 조건 확인, `PutRecords` 순서 미보장 | Partition 단위 보장 |
| 처리량 단위 | Standard 거의 무제한 / 일반 FIFO 기본 한도는 API 작업별 초당 300회, 최대 10개 배치 시 API 작업별 초당 3,000개 메시지 / 고처리량 FIFO는 리전별 API 할당량 | 리전별 quota(Standard) | **Shard 단위 1MB/s, 1,000 rec/s** | Partition 단위 |
| 운영 | 완전 관리형 | 완전 관리형 | 관리형 (Shard 직접 조정 또는 On-Demand) | 자체 운영 or MSK |
| 적합 | 작업 큐, decouple | Fan-out 알림 | 로그/클릭스트림/IoT 실시간 | 동일 + 더 큰 생태계 |

핵심 구분: **SQS는 소비 후 삭제, Kinesis는 보존 → 다수 소비자 재읽기**. 같은 이벤트를 여러 시스템이 각자 속도로 처리해야 하면 KDS, 한 워커가 처리하고 끝이면 SQS.

### MSK와 비교할 때는 용량 관리 방식까지 구분한다

부분 검증(2026-10-15): KDS 용량 모드, MSK Serverless와 KCL Java 소비자 문서를 대조했다. 기존 절 전체의 검증일은 유지한다.

- **KDS:** Provisioned는 shard 수를 지정하고 조절한다. On-demand는 서비스가 shard를 관리하므로 모든 KDS 사용자가 직접 shard 수를 운영한다고 설명하지 않는다.
- **MSK Serverless:** Kafka 클러스터 용량을 자동으로 준비하고 확장한다. Kafka 호환 클라이언트를 사용할 수 있지만 IAM 접근 제어가 필수이고 Kafka ACL은 지원하지 않는다. 따라서 MSK 전체를 브로커 용량 수동 관리 모델로 묶지 않는다.
- **선택 기준:** 기존 Kafka 클라이언트와 인증 방식의 호환성, 필요한 설정과 quota를 확인한다. 자동 확장만으로 KDS와 MSK를 구분하거나 처리량에 한계가 없다고 판단하지 않는다.
- **소비자 책임:** KCL이 리스와 체크포인트 저장을 지원해도 업무 로직의 완료를 자동 판단하지 않는다. record processor가 처리 진도를 checkpoint하고, 재시작으로 다시 전달될 레코드를 멱등하게 처리한다. 이는 공식 API 계약의 설명이며 실행 시험 결과는 아니다.

## 시험 체크포인트 (SAA-C03)

- AWS Decoupling 3종 = SQS(Queue) / SNS(Pub-Sub) / **Kinesis(Real-time Streaming)** 모델 차이
- Kinesis 계열 = **Data Streams, Data Firehose, Managed Service for Apache Flink, Video Streams**. 옛 시험 자료의 Data Analytics 명칭은 Flink 서비스로 읽기
- KDS 용어: Data Record / **Shard** / Data Stream / **Partition Key** / Sequence Number
- Shard 처리량: 쓰기 1MB/s, 1,000 rec/s, 읽기 2MB/s — 부족하면 Resharding
- 보존 기간: 기본 24시간, 최대 365일 — 다수 소비자 재읽기 가능
- 기본 `USER_PARTITION_KEY` 분배에서 같은 Partition Key는 같은 Shard로 매핑되지만, `ExplicitHashKey`로 매핑을 바꿀 수 있다. 순서가 필요하면 같은 클라이언트와 키에서 `PutRecord`를 직렬 호출하고 `SequenceNumberForOrdering`을 연결한다. `PutRecords`는 순서를 보장하지 않으며, `AUTO` 분배는 Partition Key와 `ExplicitHashKey`를 무시한다.
- Firehose는 **변환, 전송 전용**, 데이터 보존 X, 대상은 **S3, Redshift, OpenSearch, Splunk** 등
- KCL(Consumer Library) / KPL(Producer Library)
- 실시간 분석은 Managed Service for Apache Flink. 예전 Data Analytics SQL 앱은 신규 설계 금지
- 다수 소비자가 같은 스트림을 재읽는 요구사항에는 **KDS**를 검토한다.
- S3로 near real-time 적재하는 요구사항에는 **Firehose**를 검토한다(서버리스, 변환 가능).

## 출처
- [Amazon Kinesis Data Streams, Choose the right mode to stream in](https://docs.aws.amazon.com/streams/latest/dev/how-do-i-size-a-stream.html)
- [Amazon MSK, What is MSK Serverless?](https://docs.aws.amazon.com/msk/latest/developerguide/serverless.html)
- [Amazon Kinesis Data Streams, Develop consumers with KCL in Java](https://docs.aws.amazon.com/streams/latest/dev/develop-kcl-consumers-java.html)
- [Amazon Kinesis Data Streams, PutRecord](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_PutRecord.html)
- [Amazon Kinesis Data Streams, PutRecords](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_PutRecords.html)
- [Amazon Kinesis Data Streams, Handle duplicate records](https://docs.aws.amazon.com/streams/latest/dev/kinesis-record-processor-duplicates.html)
- [Amazon Kinesis Data Streams, Monitor the Amazon Kinesis Data Streams service with Amazon CloudWatch](https://docs.aws.amazon.com/streams/latest/dev/monitoring-with-cloudwatch.html)
- [Amazon Data Firehose, Set up the Firehose stream](https://docs.aws.amazon.com/firehose/latest/dev/apache-iceberg-stream.html)
- [Amazon Data Firehose, Route incoming records to a single Iceberg table](https://docs.aws.amazon.com/firehose/latest/dev/apache-iceberg-format-input-record.html)
- [Amazon Data Firehose, Considerations and limitations](https://docs.aws.amazon.com/firehose/latest/dev/apache-iceberg-considerations.html)
- [Transactional Data Lake using Apache Iceberg with Amazon Data Firehose and DMS — AWS Samples](https://github.com/aws-samples/transactional-datalake-using-amazon-datafirehose-iceberg)
- [Amazon Kinesis Data Streams, Streaming tables](https://docs.aws.amazon.com/streams/latest/dev/data-delivery-st.html)
- [Amazon Kinesis Data Streams, How streaming table delivery works](https://docs.aws.amazon.com/streams/latest/dev/data-delivery-st-about.html)
- [AWS 공식 문서, Amazon SQS message quotas](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html)
- [Amazon Kinesis Data Streams, Quotas and limits](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html)
- [Amazon Kinesis Data Streams, Change the data retention period](https://docs.aws.amazon.com/streams/latest/dev/kinesis-extended-retention.html)
- [Amazon Data Firehose, Configure settings](https://docs.aws.amazon.com/firehose/latest/dev/create-configure-backup.html)
- [Managed Service for Apache Flink, Add streaming data sources](https://docs.aws.amazon.com/managed-flink/latest/java/how-sources.html)
- [Managed Service for Apache Flink, Java examples](https://docs.aws.amazon.com/managed-flink/latest/java/examples-new-java.html)
- [Amazon Kinesis Data Analytics for SQL Applications, Discontinuation](https://docs.aws.amazon.com/kinesisanalytics/latest/dev/discontinuation.html)
- [AWS Lambda, Using Lambda to process records from Amazon Kinesis Data Streams](https://docs.aws.amazon.com/lambda/latest/dg/with-kinesis.html)
- [AWS Lambda, Retain discarded batch records for a Kinesis Data Streams event source](https://docs.aws.amazon.com/lambda/latest/dg/kinesis-on-failure-destination.html)
- [AWS Lambda, Configuring partial batch response with Kinesis Data Streams and Lambda](https://docs.aws.amazon.com/lambda/latest/dg/services-kinesis-batchfailurereporting.html)
- [AWS Lambda API Reference, CreateEventSourceMapping](https://docs.aws.amazon.com/lambda/latest/api/API_CreateEventSourceMapping.html)
- [AWS Lambda, Using a Kafka topic as an on-failure destination](https://docs.aws.amazon.com/lambda/latest/dg/kafka-on-failure-destination.html)
- [AWS Lambda, Configuring error handling controls for Kafka event sources](https://docs.aws.amazon.com/lambda/latest/dg/kafka-retry-configurations.html)
- [Serverless Applications Lens, Failure management](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/failure-management.html)
- [Serverless Applications Lens, Foundations](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/rel-foundations.html)
- AWS SAA C03 학습 자료 (로컬)

## 관련 문서
- [[Kinesis-Queues|Kinesis Data Streams queues]]
- [[SQS|SQS]]
- [[SNS|SNS]]
- [[MQ-Kafka|Kafka]]
- [[Messaging-Broker-Comparison|브로커 비교]]
- [[Delivery-Semantics|전달 보장]]
- [[Messaging-Patterns|메시징 패턴]]
- [[Fan-Out-Architecture|Fan-out 아키텍처]]
