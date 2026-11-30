---
tags: [messaging, aws, kinesis, sqs, streaming, queue]
status: done
verified_at: 2026-11-30
category: "메시징&파이프라인(Messaging&Pipeline)"
aliases: ["Kinesis Data Streams queues", "Kinesis queue", "Kinesis 큐"]
---

# Kinesis Data Streams queues

Kinesis Data Streams(KDS)의 queue는 기존 data stream 위에 붙이는 관리형 queue로, Amazon SQS 기반이다. Producer와 기존 stream consumer를 바꾸지 않고, queue consumer는 shard, lease, checkpoint를 관리하지 않은 채 record를 받아 record 단위로 처리하고 확인(acknowledge)한다. 2026-11-17에 발표된 기능이며 아래 내용은 2026-11-30에 확인한 AWS 문서 기준이다.

## 언제 쓰는가

한 stream을 쓰기 한 번, 읽기 두 방식으로 나눈다.

| 처리 성격 | 읽는 방법 | 이유 |
|---|---|---|
| partition key 안의 순서가 필요한 작업 | stream consumer(KCL, Lambda 등) | shard 순서를 지킨다. 대신 실패한 record 하나가 같은 shard의 뒤 record를 막을 수 있다 |
| record마다 독립적인 작업(주문 하나의 외부 API 호출 등) | queue consumer | 실패한 record만 다시 전달되고 나머지는 계속 처리된다. Worker 수만 늘려 처리량을 키운다 |
| 일괄 적재 | Firehose 등 | 기존 경로 그대로 |

Queue는 stream을 대체하지 않는다. 같은 stream의 다른 consumer와 다른 queue는 각자 record를 읽는다. Shard 안에서 record 단위 실패 격리가 필요해 Lambda의 bisect, 부분 배치 응답이나 별도 SQS 전달을 직접 엮던 경우가 검토 대상이다(AI 판단, [[Kinesis#Lambda로 소비할 때의 실패 격리|Lambda 소비의 실패 격리]]).

## 동작

1. Queue를 만들 때 starting position을 고른다. `LATEST`(기본), `TRIM_HORIZON`, `AT_TIMESTAMP`이며 만든 뒤에는 바꿀 수 없다. 이미 stream에 있는 record부터 처리하려면 `TRIM_HORIZON`을 고른다.
2. Consumer가 `ReceiveQueueRecords`로 한 번에 최대 10개를 받는다. Receive 대기 시간은 1~20초(기본 9초)다.
3. 받은 record는 visibility timeout 동안 다른 consumer에게 보이지 않는다. 기본 30초, 범위 0~43,200초(12시간)이며 `UpdateQueueRecordsVisibility`로 늘리거나 0으로 바로 돌려놓을 수 있다.
4. 처리를 마치면 `AcknowledgeQueueRecords`로 queue에서 뺀다. 시간 안에 확인하지 않으면 그 record만 다시 보이게 되어 재전달된다.
5. 확인은 queue 안의 전달 상태만 바꾼다. Record는 stream의 보존 기간 동안 그대로 남아 stream consumer와 다른 queue가 계속 읽을 수 있다.

Consumer를 여러 개 띄우면 record가 그 사이에 나뉜다. Shard를 나누거나 rebalancing하지 않아도 된다.

### Dead-letter record

확인되지 않은 채 정해진 횟수만큼 받은 record는 dead-letter record가 되어 `ReceiveQueueRecords`가 더 돌려주지 않는다. 기본은 6회이고 `TargetType`을 `BUILT_IN`으로 두면 `MaxReceiveCount`를 1~1,000에서 정한다. `NONE`이면 끈다.

Dead-letter record는 `ReceiveDeadLetterQueueRecords`, `AcknowledgeDeadLetterQueueRecords`, `UpdateDeadLetterQueueRecordsVisibility`, `RestoreDeadLetterQueueRecords`로 다루며 호출마다 최대 10개다. 이 가운데 acknowledge와 restore 호출은 `Successful`과 `Failed` 목록을 `ReceiptHandle`로 대응시켜 돌려주므로 HTTP 200이어도 `Failed` 목록을 확인한다. Queue에는 자체 보존 기간이 없어 dead-letter record도 그 record의 stream 보존 기간이 끝나면 사라진다. 보존 기간은 record가 stream에 들어온 시각(`ApproximateArrivalTimestamp`)부터 흐르므로, dead-letter가 된 뒤 원인을 보고 복구할 수 있는 시간은 보존 기간에서 도착부터 dead-letter까지 걸린 시간을 뺀 나머지다. 첫 수신 전 적체로 기다린 시간과 `TRIM_HORIZON`으로 읽은 오래된 record의 경과 시간도 여기에 들어간다(AI 판단).

## 설계할 때 지킬 계약

- **최소 한 번 전달:** 드물게 확인한 뒤에도 다시 전달될 수 있다. 주문 ID 같은 업무 식별자로 consumer를 멱등하게 만든다([[Idempotent-Consumer|멱등 소비자]]).
- **순서는 최선 노력:** Queue consumer는 producer가 쓴 순서대로 받는다고 보장되지 않는다. Partition key 안의 순서가 필요하면 stream을 직접 읽는다.
- **Visibility timeout은 처리 시간에 맞춘다:** 처리 시간보다 짧으면 처리 중인 record가 다른 consumer에게 다시 가서 중복 처리가 늘어난다. 긴 작업은 처리 중에 visibility를 연장한다.
- **재전달도 비용이다:** 요금은 queue consumer가 받은 데이터의 GB 단위이고, 재전달과 dead-letter 수신도 받을 때마다 과금된다. 빈 receive는 과금되지 않는다. FAQ 기준으로 1 KB 미만 record는 1 KB로 계산하고, GB당 단가는 capacity mode에 따라 다르다(On-demand Advantage가 더 낮다). 계속 실패하는 record를 오래 재시도하게 두면 비용이 쌓인다.

## 제약 (2026-11-30 기준)

| 항목 | 값 |
|---|---|
| 지원 capacity mode | On-demand Standard, On-demand Advantage. Provisioned는 미지원 |
| Stream당 queue 수 | On-demand Standard 20, On-demand Advantage 50. Enhanced fan-out consumer와 이 한도를 함께 쓴다 |
| Queue당 in-flight record | 120,000 |
| Record 크기 | stream에 쓴 record를 10 MiB까지 전달 |
| Receive 처리량 | 문서상 사실상 무제한 |
| 생성/삭제 중인 queue | 계정과 리전당 동시에 5개 |

Enhanced fan-out consumer를 이미 많이 쓰는 stream은 queue를 더할 자리가 부족할 수 있다. Provisioned stream이면 capacity mode 전환부터 검토해야 한다. 지원 리전은 developer guide의 표에서 확인한다.

## 모니터링

CloudWatch `AWS/Kinesis` namespace에 `QueueId`, `QueueName` 차원으로 지표가 나온다.

- Queue: `ReceivedQueueRecords`, `AcknowledgedQueueRecords`, `EmptyReceives`, `VisibleQueueRecords`, `InFlightQueueRecords`
- Dead-letter: `ReceivedDeadLetterQueueRecords`, `AcknowledgedDeadLetterQueueRecords`, `EmptyDeadLetterReceives`, `VisibleDeadLetterQueueRecords`, `RestoredDeadLetterQueueRecords`, `InFlightDeadLetterQueueRecords`

문서는 `VisibleDeadLetterQueueRecords`에 경보를 두라고 권한다. 첫 지표는 queue 생성 뒤 최대 3분 걸려 나오고, 보이는 record가 약 6시간 없으면 지표 발행이 멈추므로 경보의 누락 데이터 처리를 정해 둔다. 이 지표도 1,000,000에서 상한이 걸린다. 운영 점검으로는 `VisibleQueueRecords`가 계속 늘면 consumer가 부족하다는 신호이고(이 지표는 1,000,000에서 상한이 걸리므로 그 위의 적체는 보이지 않는다), `InFlightQueueRecords`가 120,000 한도에 가까우면 확인 누락이나 너무 긴 visibility timeout을 의심한다(AI 제안).

## SQS를 따로 두는 것과 비교

FAQ는 같은 데이터를 여러 consumer application이 쓰면 Kinesis queue를, producer가 queue에 메시지를 직접 보내고 다른 consumer application이 같은 데이터를 쓰지 않으면 SQS를 권한다. FIFO queue, 메시지 지연이나 SQS API가 필요해도 SQS를 쓰라고 안내한다.

Stream consumer가 record를 읽어 별도 SQS queue로 옮기는 구성도 같은 목적을 이룬다. Kinesis queue는 그 옮기는 consumer와 checkpoint 관리를 없애고, record 원본은 stream에 남아 다른 consumer가 그대로 읽는다는 점이 다르다. 반대로 queue에 들어오는 것은 stream의 record 그대로이므로 메시지 변환, 필터링이나 다른 출처의 메시지를 섞어야 하면 별도 SQS가 맞을 수 있다(AI 판단). AWS 발표는 KCL 대비 처리 비용을 최대 43% 줄일 수 있다고 하지만 벤더 주장이며 조건은 확인하지 않았다.

## 출처

- [Amazon Kinesis Data Streams announces queues to simplify and reduce costs of real-time processing — AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/kinesis-data-streams-queues/)
- [Amazon Kinesis Data Streams, Consume records from a stream with queues](https://docs.aws.amazon.com/streams/latest/dev/consuming-with-queues.html)
- [Amazon Kinesis Data Streams, How queues work](https://docs.aws.amazon.com/streams/latest/dev/queues-how-queues-work.html)
- [Amazon Kinesis Data Streams, Handle dead-letter records in a queue](https://docs.aws.amazon.com/streams/latest/dev/queues-dead-letter-records.html)
- [Amazon Kinesis Data Streams, Quotas and limits for queues](https://docs.aws.amazon.com/streams/latest/dev/queues-quotas.html)
- [Amazon Kinesis Data Streams, Monitor a queue](https://docs.aws.amazon.com/streams/latest/dev/queues-monitoring.html)
- [AWS, Amazon Kinesis Data Streams FAQs](https://aws.amazon.com/kinesis/data-streams/faqs/)
- [Introducing queues in Amazon Kinesis Data Streams — Amazon Web Services](https://www.youtube.com/watch?v=LgHdKKTivGI)

## 관련 문서

- [[Kinesis|Amazon Kinesis]]
- [[SQS|SQS]]
- [[Idempotent-Consumer|멱등 소비자]]
- [[Messaging-Broker-Comparison|브로커 비교]]
