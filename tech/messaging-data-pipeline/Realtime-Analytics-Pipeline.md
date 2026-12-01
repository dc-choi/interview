---
tags: [data-pipeline, streaming, real-time-analytics, kafka, flink, clickhouse, druid, exactly-once]
status: done
verified_at: 2026-12-01
category: "메시징&파이프라인(Messaging&Pipeline)"
aliases: ["Realtime Analytics Pipeline", "실시간 분석 파이프라인", "Real-time Analytics", "실시간 분석", "Flink 체크포인트", "정확히 한 번 처리", "증분 머티리얼라이즈드 뷰"]
---

# 실시간 분석 파이프라인: 전달, 상태 계산과 빠른 조회

광고비가 나가는 동안 어떤 상품이 팔리는지 보려면 계속 들어오는 방문, 클릭과 주문을 대시보드 숫자로 바꿔야 한다. 이 일은 셋으로 나뉜다. 이벤트를 보관해 여러 작업에 전달하는 일, 앞선 기록을 기억하며 계속 계산하는 일, 여러 사람의 분석 질문에 빠르게 답하는 일이다. 각 일은 다른 시각에 끝나므로 기록이 도착한 시각, 계산에 반영된 시각, 화면이 답을 받은 시각을 나눠 본다.

배치와 스트림의 기본 구분은 [[Stream-and-Batch-Processing|스트림과 배치 처리]], 센서 추적 데이터에 적용한 사례는 [[Realtime-Tracking-Analytics|실시간 추적 데이터 파이프라인]]에 있다.

## 세 역할

| 역할 | 맡는 일 | 대표 제품 | 끝났다고 볼 시각 |
|---|---|---|---|
| 전달 | 이벤트를 보관하고 여러 작업이 각자 읽게 한다 | Kafka, Amazon Kinesis Data Streams, Apache Pulsar, 관리형 Kafka(Confluent, Amazon MSK) | 브로커에 기록된 시각 |
| 상태 계산 | 앞선 기록을 기억해 연결하고 집계한다 | Apache Flink, Kafka Streams, Spark Structured Streaming | 결과를 내보내 읽는 쪽에 보이게 된 시각(늦은 기록으로 다시 갱신될 수 있다) |
| 빠른 조회 | 질문에 맞게 저장하고 일부를 미리 계산해 답한다 | ClickHouse, Apache Druid | 화면이 답을 받은 시각 |

광고의 예로 보면 쇼핑몰의 수집 코드가 고객 번호, 캠페인 번호와 방문 시각을 수집 서버로 보내고 서버가 Kafka에 기록한다. 실시간 집계 작업과 레이크 보관 작업은 같은 기록을 따로 읽는다. 광고비 같은 플랫폼 집계는 API로 따로 가져와 잇는다. 주문 취소처럼 DB에서 바뀐 내용은 Debezium 같은 CDC 도구가 같은 브로커로 보내므로, 출처가 달라도 계속 들어오는 기록으로 함께 처리한다([[Incremental-Data-Pipeline|증분 파이프라인]]). 기록의 구조와 해석은 Avro 같은 형식이 정한다([[Data-Lake-Table-Formats|파일 형식과 테이블]]).

모든 구성에 세 역할이 따로 필요하지는 않다. 캠페인별 클릭 수를 세는 정도는 분석 DB가 적재하면서 계산할 수 있고(아래 ClickHouse 절), 방문과 주문을 시간 조건으로 잇는 계산처럼 상태가 필요할 때 처리 엔진을 둔다(설계 판단).

## 전달: 보존 기간이 다시 읽을 여유다

Kafka와 Kinesis처럼 보존 기간을 두는 브로커(Pulsar는 retention 정책을 따로 설정한 경우)는 소비한 기록을 바로 지우지 않고 남겨 두므로, 여러 작업이 각자 읽은 위치부터 이어 읽는다. 분석 작업이 잠시 멈춰도 생산자는 그 속도에 맞춰 기다리지 않는다. 보존 기간은 장애 뒤 필요한 기록을 다시 읽을 수 있는 여유이기도 하다([[MQ-Kafka-Retention|Kafka 보존 정책]]).

- Kafka는 4.0부터 ZooKeeper 없이 KRaft로만 실행된다([[MQ-Kafka-Internals#KRaft|KRaft]]).
- Kafka를 직접 운영하면 소프트웨어 사용료는 없지만 서버와 운영 인력이 든다. Kinesis Data Streams는 AWS가 서버를 운영하고 사용량과 고른 기능에 따라 요금을 낸다.
- 2026-12-01 AWS 요금 페이지 기준 Kinesis Data Streams의 과금 항목은 용량 모드마다 다르다. On-demand Standard는 쓴 데이터와 읽은 데이터의 GB, 스트림별 시간 요금, 24시간 초과 7일까지의 연장 보존과 7일 초과 365일까지의 장기 보존, enhanced fan-out으로 읽은 GB를 센다. Provisioned는 shard 시간, 25KB 단위 PUT payload, 연장과 장기 보존, enhanced fan-out의 소비자별 shard 시간과 읽은 GB를 센다. 스트림별 시간 요금 대신 계정 단위 최소 사용량이 있는 On-demand Advantage 모드도 있다. 그래서 비용은 처리량, 보존 기간과 읽는 작업 수를 함께 넣어 비교한다. 용량 모드와 처리 단위는 [[Kinesis|Amazon Kinesis]]를 따른다.

## 상태 계산: 앞선 기록을 기억해야 연결된다

광고로 들어온 고객이 무엇을 샀는지 알려면 주문이 도착했을 때 앞서 들어온 방문을 기억하고 있어야 한다. 캠페인별 클릭 수도 직전까지의 값을 기억해야 다음 클릭을 더한다. 계산을 위해 기억하는 이 정보가 상태다. Flink 2.3 문서는 여러 이벤트에 걸쳐 정보를 기억하는 연산을 stateful 연산으로 부르고, keyed state를 현재 이벤트의 키에 해당하는 값만 읽고 쓰는 내장 key/value 저장소로 설명한다. 최근 5분의 클릭 수처럼 계산할 시간 구간을 윈도우라고 한다.

| 도구 | 실행 형태 | 확인한 특징 |
|---|---|---|
| Apache Flink | 별도 처리 엔진에서 작업으로 실행 | 상태, 이벤트 시간과 체크포인트를 엔진이 관리한다 |
| Kafka Streams | Kafka를 읽는 Java 애플리케이션 안의 라이브러리 | 별도 처리 클러스터 없이 task와 로컬 상태 저장소로 처리한다([[MQ-Kafka-Streams|Kafka Streams]]) |
| Spark Structured Streaming | 기본은 작은 배치를 이어 실행하는 마이크로배치 | Spark 4.3.0 문서 기준 종단 지연은 최소 100ms 수준이고 재생 가능한 원천과 멱등 sink를 전제로 체크포인트와 write-ahead log로 종단 간 정확히 한 번을 보장한다. 2.3부터 있는 Continuous Processing은 실험 기능으로 표시돼 있고 최소 1ms 수준이지만 at-least-once다 |

Databricks는 이런 작업을 Lakeflow 안에서 구성하고 운영하게 한다([[Incremental-Data-Pipeline#서비스에 맡길 수 있는 범위|서비스에 맡길 수 있는 범위]]). 기록을 보관하는 Kafka와 그 기록으로 계산하는 프로그램을 구분해서 본다.

## 이벤트 시간과 워터마크: 언제까지 기다릴지 정한다

고객이 10시 58분에 클릭했는데 전송이 늦어 11시 5분에 서버에 도착했다면, 도착 시각으로 묶는 집계는 이 클릭을 11시대에 넣는다. 통신이 끊긴 기기가 모아 둔 센서 기록을 연결 뒤 한꺼번에 보내는 경우도 같다. 시간대별 결과는 실제로 일이 일어난 이벤트 시간으로 묶는다.

문제는 언제까지 기다리느냐다. 11시가 됐다고 10시대 기록이 다 도착한 것은 아니고, 끝없이 기다리면 결과를 보여 줄 수 없다. Flink는 이벤트 시간이 어디까지 진행됐다고 볼지를 워터마크로 표시하고, 워터마크가 윈도우 끝을 지나면 결과를 내보낸다. 워터마크가 아직 10시 55분이면 10시대 결과는 마감하지 않는다. 그 뒤의 동작은 2026-12-01 Flink 2.3 Windows 문서 기준으로 다음과 같다.

- allowed lateness의 기본값은 0이다. 워터마크가 윈도우 끝을 지난 뒤 도착한 기록은 버린다.
- allowed lateness를 주면 그 범위 안에서 늦게 온 기록을 윈도우에 더하고, 트리거에 따라 윈도우가 결과를 다시 낸다. 문서는 이를 앞선 결과의 갱신으로 다루라고 하므로, 받는 쪽은 같은 윈도우의 결과가 여러 번 올 수 있다고 보고 윈도우와 키로 덮어쓴다.
- 그 범위마저 지난 기록은 `sideOutputLateData`로 따로 모아 나중에 다시 계산해 반영한다.
- 윈도우의 상태는 시간이 윈도우 끝과 allowed lateness를 더한 시각을 지나면 지운다.

빨리 보여 준 잠정 결과와 늦은 기록까지 반영한 결과는 다를 수 있다. 화면에서 둘을 구분하는 방법은 [[Stream-and-Batch-Processing#실시간 표시와 확정 결과를 분리한다|실시간 표시와 확정 결과]]를 따른다.

## 체크포인트와 정확히 한 번

클릭을 하나 더한 직후 작업이 멈췄다면, 다시 시작해 같은 기록을 읽을 때 그 클릭을 또 세면 안 된다. 2026-12-01 Flink 2.3 문서 기준 체크포인트는 원천마다 스냅샷을 시작한 시점의 읽기 위치(예: Kafka 파티션의 offset)와 연산자마다의 상태를 함께 담은 일관된 스냅샷이다. 기본인 정렬(aligned) 체크포인트에서는 원천에서 끼워 넣은 barrier가 기록과 함께 흐르며 기록을 앞지르지 않는다. 역압으로 체크포인트가 길어질 때 쓰는 unaligned checkpoint는 barrier가 전송 중인 기록을 앞지르고, 그 기록을 상태에 함께 저장해 정확히 한 번을 유지한다. 장애가 나면 마지막으로 완료된 체크포인트의 상태를 각 연산자에 돌려주고 원천은 그 위치부터 다시 읽는다. 읽은 위치와 계산 상태를 함께 되돌려야 복구한 뒤에도 숫자가 맞는다.

- **정확히 한 번의 뜻:** 기록을 물리적으로 한 번만 처리한다는 뜻이 아니라, 모든 이벤트가 Flink가 관리하는 상태에 정확히 한 번 반영된다는 뜻이다. barrier 정렬을 생략하는 at-least-once 모드에서는 복구 뒤 중복이 생길 수 있다.
- **외부 결과까지:** 원천은 다시 읽을 수 있어야 하고 sink는 트랜잭션을 쓰거나 멱등해야 한다. Kafka sink(flink-connector-kafka 5.1.0-2.3)의 `EXACTLY_ONCE`는 체크포인트를 켜고 같은 Kafka 클러스터의 애플리케이션끼리 겹치지 않는 transactional id prefix를 지정해야 하며, 체크포인트 때 Kafka 트랜잭션을 커밋하므로 그때까지 결과가 보이지 않는다. 읽는 쪽은 커밋된 데이터만 읽어야(`isolation.level`) 재시작 뒤 중복을 보지 않는다. Kafka의 `transaction.timeout.ms`를 최대 체크포인트 시간과 최대 재시작 시간을 합친 것보다 충분히 길게 두지 않으면 커밋 전 트랜잭션이 만료돼 데이터를 잃을 수 있다. DB에 쓴다면 윈도우와 캠페인을 키로 덮어쓰는 upsert처럼 다시 써도 같은 결과가 되게 한다.
- **원천의 중복:** 앱이 재전송해 같은 클릭이 두 번 들어온 것은 체크포인트로 걸러지지 않는다. 이벤트 번호와 중복을 거르는 규칙을 따로 둔다([[Idempotent-Consumer|멱등 소비자]]).

savepoint는 사람이 직접 만드는 체크포인트로, 프로그램이나 클러스터를 바꿀 때 상태를 잃지 않게 하며 새 체크포인트가 생겨도 만료되지 않는다.

## SQL과 관리형 서비스로 나누는 일

- **SQL로 쓰는 스트림 처리:** Kafka의 기록을 SQL로 처리하는 도구로 ksqlDB가 있다. 2026-11-23 갱신된 Confluent Cloud 문서는 새 스트림 처리 작업에 Confluent Cloud for Apache Flink를 권장 엔진으로 들고, ksqlDB는 기존 애플리케이션에 계속 지원한다고 밝힌다.
- **엔진과 실행 환경의 분리:** Amazon Managed Service for Apache Flink는 compute 준비, AZ 장애 대응, 병렬 실행, 자동 확장과 체크포인트 및 스냅샷 기반 백업을 맡고, 사용자는 Flink의 DataStream API, Table API와 SQL로 애플리케이션을 쓴다([[Kinesis#Amazon Managed Service for Apache Flink|Managed Service for Apache Flink]]). Spark가 계산하고 Databricks가 실행 환경을 맡는 관계와 같은 분담이다.
- **브로커에서 레이크 테이블로:** Confluent Tableflow는 Kafka 토픽을 Iceberg나 Delta Lake 테이블로 만들어 Trino 같은 엔진이 읽게 한다. 2026-11-16 갱신 문서 기준 새 데이터를 약 5분마다 테이블에 게시하고 처리량이 많은 토픽은 더 일찍 커밋한다. Kafka에 도착한 시각과 레이크에서 조회할 수 있는 시각은 다르다. 스키마 조건과 MSK의 비슷한 기능과의 비교는 [[MSK-Streaming-Tables#비교: Confluent Tableflow|MSK Streaming Tables와 Tableflow 비교]]에 있다.

## 최신 데이터와 빠른 응답은 다른 문제다

방금 들어온 기록까지 계산했어도 담당자가 대시보드를 눌렀을 때 답이 한참 뒤에 나오면 여전히 느리다. 데이터가 얼마나 최근 것인지(신선도)와 질문한 뒤 얼마나 빨리 답이 나오는지(조회 지연)는 다른 문제다. Trino 같은 쿼리 엔진은 저장된 데이터를 질문마다 읽고 계산하므로 새로운 질문을 자유롭게 하기에 좋다([[Query-Engine-Execution|쿼리 엔진]]). 여러 사람이 캠페인과 상품 조건을 바꿔 가며 계속 조회한다면 그 질문에 맞게 저장하고 일부를 미리 계산해 두는 실시간 분석 DB를 둔다.

### ClickHouse: 읽을 양과 반복 계산을 줄인다

ClickHouse는 컬럼별로 저장해 질문에 필요한 컬럼만 읽고, 자주 거르는 조건에 맞춘 정렬 키로 관련 없는 구간을 건너뛴다. 오늘의 캠페인을 고를 때 모든 날짜와 모든 광고 기록을 읽지 않게 하는 구조다([[ClickHouse#희소 기본 인덱스 (sparse primary index)|희소 기본 인덱스]]). 반복해서 보는 숫자는 미리 계산하며, 방식은 2026-12-01 ClickHouse 문서 기준으로 둘이다.

- **증분 머티리얼라이즈드 뷰:** 원본 테이블에 들어오는 데이터 블록마다 질의를 실행해 대상 테이블에 쓰는 insert 트리거처럼 동작한다. 집계는 새로 들어온 블록에만 적용되고, 원본의 기존 데이터를 바꾸는 update, delete와 파티션 삭제는 뷰를 바꾸지 않는다. 합계는 SummingMergeTree에, 그 밖의 집계는 AggregatingMergeTree에 `-State` 함수로 부분 집계 상태를 쓰고 읽을 때 `-Merge`로 합친다. 대상 테이블은 백그라운드에서 비동기로 병합되므로 조회 때도 다시 합친다.
- **새로 고침 뷰(refreshable materialized view):** `REFRESH EVERY`나 `REFRESH AFTER`로 정한 주기마다 전체 질의를 다시 실행해 대상 테이블을 원자적으로 바꾼다(`APPEND`면 행을 덧붙인다). 증분 방식에 맞지 않는 복잡한 조인이나 실시간이 필요 없는 정기 재계산에 쓴다.

1분 단위 캠페인별 클릭 수를 증분 뷰로 갱신해 두면 대시보드는 긴 클릭 목록 대신 작은 집계를 읽는다. 주문 취소처럼 기존 결과를 고쳐야 하는 경우는 증분 뷰가 알아서 빼 주지 않으므로, 취소를 음수 행 같은 별도 이벤트로 넣어 더하거나 영향받은 구간을 주기적으로 다시 계산한다(설계 판단). 조인하는 테이블의 데이터가 원본보다 먼저 들어와 있어야 뷰가 행을 놓치지 않는다는 점도 문서가 경고한다.

### Druid: 시간 조건을 바꿔 가며 집계한다

Apache Druid는 데이터소스를 항상 시간 단위의 time chunk로 나눠 segment로 저장하고, Kafka나 Kinesis에서 받는 동안에도 조회할 수 있다. 최근 한 시간의 상품 클릭을 캠페인이나 기기 종류로 나눠 보는 탐색에 맞는다. 적재하면서 집계하는 rollup은 조회 부담을 줄이지만 개별 기록을 되돌릴 수 없다([[Druid|Druid의 이벤트 분석과 집계 경계]]).

이렇게 준비한 데이터는 사내 대시보드뿐 아니라 광고주에게 보여 주는 통계 화면에도 쓴다. 화면을 열 때마다 전체 방문 기록부터 다시 계산하지 않게 하는 것이 목적이다([[BI-Output-Layer#고객용 분석: 화면, 지표 계층과 계산 DB를 나눈다|고객용 분석]]).

### 제품과 회사를 구분한다

Druid와 ClickHouse는 오픈소스 분석 DB이고, 이를 바탕으로 서비스와 운영 지원을 파는 회사가 따로 있다. 2026-12-01 각 사이트 기준 Imply는 Druid의 원 개발자들이 세운 회사로 관리형 Druid인 Imply Polaris를 제공한다. Altinity는 ClickHouse의 관리형 서비스 Altinity.Cloud, 엔터프라이즈 지원, Kubernetes Operator와 Stable 빌드를 제공하며 ClickHouse, Inc.와 관계가 없다고 밝힌다. 같은 분류에 있던 Rockset은 OpenAI가 2024-06-21 인수를 발표한 뒤 서비스를 끝냈다(종료 시점은 2차 자료로만 확인, [[Druid#비교 자료의 시점|비교 자료의 시점]]). 관리형 분석 서비스는 회사의 결정으로 짧은 예고 뒤 끝날 수 있으므로 원본 데이터는 열린 형식으로 따로 보관한다(운영 제안).

## 대시보드가 늦을 때 나눠 볼 곳

1. **전달:** 소비자 lag이나 Kinesis의 iterator age로 브로커에서 밀렸는지 본다([[Kinesis#읽기 지연과 처리 완료를 구분한다|읽기 지연과 처리 완료]]).
2. **계산:** 워터마크가 윈도우 끝을 지나지 않아 늦은 기록을 기다리는지, 체크포인트가 길어 트랜잭션 커밋이 늦는지 본다.
3. **적재와 조회:** 분석 DB의 적재 배치, 뷰 갱신과 질의 지연(p95, 동시 조회 수)을 따로 잰다.
4. **레이크와 BI:** 레이크 테이블의 게시 주기, BI가 복사본을 읽는지 원본에 묻는지와 그 갱신 주기를 확인한다([[BI-Output-Layer#화면이 어느 데이터를 읽는가|BI의 연결 방식]]).
5. **표시:** 숫자 옆에 어느 시점까지 반영했는지와 잠정인지 확정인지를 보여 준다.

같은 데이터로 빠르게 보여 준 숫자도 팀마다 정의가 다르면 다르게 나온다. 광고를 클릭한 횟수와 광고로 들어온 사람 수가 다르고, 취소된 주문을 어느 날짜의 매출에서 뺄지도 정해야 한다([[Metric-Definition|지표 정의서]]).

## 확인 범위

2026-11-20 공개된 GeekCast 시즌2 EP06의 12분 12초 영상에서 사람이 단 한국어 자막 전체를 2026-12-01 읽었다. 세 역할의 구분, 이벤트 시간과 체크포인트, SQL 처리와 레이크 연결, 신선도와 조회 지연의 구분은 영상의 구성을 따랐고 제품 동작은 아래 공식 문서로 대조했다. Flink의 늦은 결과 갱신, Kafka sink의 트랜잭션 조건, ClickHouse 새로 고침 뷰와 Kinesis 과금 항목은 영상에 없는 내용을 공식 문서에서 더했다. Druid는 time chunk만 Partitioning 문서로 대조했고 Kinesis는 과금 항목만 요금 페이지로 대조했다. KRaft, Kafka Streams, Kinesis 용량 모드, Druid의 스트리밍 적재와 rollup, Databricks Lakeflow는 기존 문서의 검증을 링크로 참조했고 다시 대조하지 않았다. Rockset의 서비스 종료 시점은 2차 자료로만 확인했다. 화면에만 나온 도표는 확인하지 않았고 예시 구성을 실행하거나 비용을 계산해 보지 않았다. 다음 편(EP07)의 BI와 지표 정의는 [[BI-Output-Layer|BI와 분석 결과의 활용]]과 [[Metric-Definition|지표 정의서]]에 정리했다.

## 출처

- [GeekCast, 최신 데이터 인프라 이해하기 시즌2, EP06 실시간 데이터 처리와 분석: Kafka, Flink, ClickHouse의 역할](https://www.youtube.com/watch?v=as_RgKoy2Aw) — 2026-11-20 공개, 2026-12-01 한국어 수동 자막 전체 확인
- [Apache Flink 2.3 Documentation, Stateful Stream Processing](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/stateful-stream-processing/) — 2026-12-01 keyed state, 체크포인트 구성, barrier와 복구, 정확히 한 번의 뜻 대조
- [Apache Flink 2.3 Documentation, Fault Tolerance](https://nightlies.apache.org/flink/flink-docs-stable/docs/learn-flink/fault_tolerance/) — 종단 간 정확히 한 번의 원천과 sink 조건
- [Apache Flink 2.3 Documentation, Windows](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/operators/windows/) — allowed lateness, 늦은 결과 갱신과 side output
- [Apache Flink 2.3 Documentation, Kafka](https://nightlies.apache.org/flink/flink-docs-stable/docs/connectors/datastream/kafka/) — flink-connector-kafka 5.1.0-2.3, Kafka sink의 전달 보장과 트랜잭션 조건
- [Apache Spark 4.3.0 Documentation, Structured Streaming Programming Guide](https://spark.apache.org/docs/latest/streaming/index.html)
- [Confluent Cloud, Create Stream Processing Apps with ksqlDB on Confluent Cloud](https://docs.confluent.io/cloud/current/ksqldb/overview.html) — 2026-11-23 갱신본
- [Confluent Cloud, Tableflow in Confluent Cloud](https://docs.confluent.io/cloud/current/topics/tableflow/overview.html) — 2026-11-16 갱신본
- [AWS, What is Amazon Managed Service for Apache Flink?](https://docs.aws.amazon.com/managed-flink/latest/java/what-is.html)
- [AWS, Amazon Kinesis Data Streams pricing](https://aws.amazon.com/kinesis/data-streams/pricing/) — 2026-12-01 과금 항목 대조
- [ClickHouse Documentation, Incremental materialized view](https://clickhouse.com/docs/materialized-view/incremental-materialized-view)
- [ClickHouse Documentation, Refreshable materialized view](https://clickhouse.com/docs/materialized-view/refreshable-materialized-view)
- [ClickHouse Documentation, CREATE VIEW](https://clickhouse.com/docs/sql-reference/statements/create/view) — insert 트리거 동작, 원본 변경 미반영, REFRESH EVERY와 AFTER
- [Apache Druid, Partitioning](https://druid.apache.org/docs/latest/ingestion/partitioning/)
- [Imply 홈페이지 — Imply](https://imply.io/) — 2026-12-01 설립 배경과 Imply Polaris 설명 확인
- [Altinity 홈페이지 — Altinity](https://altinity.com/) — 2026-12-01 Altinity.Cloud, 지원과 오픈소스 프로젝트 설명 확인
- [OpenAI acquires Rockset — OpenAI](https://openai.com/index/openai-acquires-rockset/) — 2024-06-21
- [feat(db): remove Rockset DB support — Apache Superset GitHub](https://github.com/apache/superset/pull/33929) — 2025-06-27 병합, 서비스 종료 시점의 2차 확인

## 관련 문서

- [[Stream-and-Batch-Processing|스트림과 배치 처리]]
- [[Realtime-Tracking-Analytics|실시간 추적 데이터 파이프라인]]
- [[BI-Output-Layer|BI와 분석 결과의 활용]]
- [[Metric-Definition|지표 정의서]]
- [[MQ-Kafka-Streams|Kafka Streams]]
- [[Kinesis|Amazon Kinesis]]
- [[MSK-Streaming-Tables|MSK Streaming Tables]]
- [[ClickHouse|ClickHouse]]
- [[Druid|Druid의 이벤트 분석과 집계 경계]]
- [[Query-Engine-Execution|쿼리 엔진]]
- [[Incremental-Data-Pipeline|증분 파이프라인]]
- [[Idempotent-Consumer|멱등 소비자]]
