---
tags: [messaging, redis]
status: index
category: "메시징&파이프라인(Messaging&Pipeline)"
aliases: ["메시징&파이프라인(Messaging&Pipeline)", "Messaging & Data Pipeline"]
---

# 메시징&파이프라인(Messaging&Pipeline)

## 큰 그림 (먼저 보기)

- [[Data-Infrastructure-Workloads|분석과 머신러닝의 데이터 인프라]] — BI와 운영용 데이터 활용, 학습과 서빙, 특징 저장소, 추천시스템 피드백 흐름

- [[Data-Lake-Table-Formats|데이터 레이크의 파일, 테이블과 카탈로그]] — Parquet, ORC와 Avro, Iceberg와 Delta Lake, 카탈로그와 DuckLake, 타임 트래블, 스키마와 파티션 진화, 컴팩션과 레이크하우스




- [[Event-Driven-Architecture|Event-Driven Architecture (EDA) — 결정 프레임워크]] (아키텍처 카테고리) — 신뢰성, 결합도, 일관성 3축 트레이드오프 + **8개 결정 층** + 패턴 매핑 그림

- [[Data-Infrastructure-Layers|데이터 인프라의 계층과 계약]] — 저장과 계산, 웨어하우스와 레이크, 객체 저장소의 경계, Snowflake, BigQuery와 Redshift 비교, 파일과 테이블, 카탈로그, BI 지표와 AI 데이터 권한
- [[Semantic-Layer|시맨틱 레이어]] — 업무 용어, 지표 산식, 조인과 권한을 한 번 정의해 BI와 에이전트의 질의 경로에서 강제, 흔한 오해 네 가지, 원시 스키마 질의의 다섯 문제, SQL 생성을 시맨틱 엔진에 맡기는 방식(dbt MetricFlow), BI 제품의 모델(LookML, Power BI 시맨틱 모델)과 도구 밖 계층, 대화형 집합 분석, 운영 관측, 공급사 벤치마크의 조건
- [[BI-Output-Layer|BI와 분석 결과의 활용]] — 사내 대시보드, 고객용 분석, 분석 앱과 자연어 질문의 구분, Tableau, Power BI, Looker 등의 초점, Import와 DirectQuery의 최신성과 부하, signed embedding과 고객별 행 권한, Streamlit과 Dash, AI가 만든 대시보드의 경계

## 목차 (메시징 인프라 — 어떻게 안전하게 전송)

- [[tech/messaging-data-pipeline/brokers/브로커(Brokers)|브로커 (Brokers)]] — SQS, SNS, EventBridge, Kafka, RabbitMQ, Redis
- [[tech/messaging-data-pipeline/delivery-guarantees/배달보장(DeliveryGuarantees)|배달 보장 (Delivery Guarantees)]] — Delivery semantics, At-Least-Once, Idempotency, Consumer Group
- [[tech/messaging-data-pipeline/patterns/패턴(MessagingPatterns)|메시징 패턴 (Patterns)]] — Pub/Sub, Fan-out, 경쟁 소비자, 적체와 순서 및 복제의 보장 경계, 백필 자원 격리, 분산 배치 실행, 지속 실행 워크플로(pg_durable 시작과 완료 경계), Claim Check
- [[tech/messaging-data-pipeline/cdc-outbox/CDC&Outbox|CDC, Outbox]] — Debezium, Transactional Outbox

## 파이프라인 실전 (설계와 오케스트레이션 — 어떻게 설계하고 돌리나)

- [[Customer-Data-Activation-Pipeline|고객 데이터 통합과 활성화]] — 고객 식별, 프로필과 세그먼트 갱신, 시간 조건과 큐 재시도, 발송 결과의 경계
- [[Realtime-Tracking-Analytics|실시간 추적 데이터 파이프라인]] — 센서 수집, Kafka 처리 단계, 원본과 파생 통계 저장, 대시보드와 외부 API의 완료 조건
- [[Realtime-Analytics-Pipeline|실시간 분석 파이프라인]] — 전달, 상태 계산과 빠른 조회의 역할과 완료 시각, Kinesis 과금 항목, 워터마크와 늦은 결과 갱신, Flink 체크포인트와 정확히 한 번(Kafka sink 트랜잭션 조건), ksqlDB와 관리형 Flink, 신선도와 조회 지연, ClickHouse 증분과 새로 고침 뷰, 분석 DB와 공급사의 구분, 대시보드 지연 진단
- [[MSK-Streaming-Tables|MSK Streaming Tables]] — Express에서 Iceberg 적재, 백필과 스키마 변경 제약, DLQ 원문 미보존
- [[Kinesis#KDS에서 S3 Tables로 직접 적재|Kinesis Streaming tables]] — Iceberg 직접 적재, 스키마, 암호화 키 제약과 DLQ의 원문 보존 경계
- [[Stream-and-Batch-Processing|스트림과 배치 처리]] — bounded/unbounded 입력, event time/window, 실시간 표시와 확정 결과, AppSync 알림 조건, Spark JDBC 병렬 추출과 source 부하, Spark executor 할당과 실사용 비교(dynamic allocation 제거 예외)
- [[Airflow-DAG-Parsing|Airflow DAG 파싱 최적화]] — dag-processor 재파싱 비용, 메트릭 기반 진단, 인프라 튜닝, top-level 안티패턴, 2.x→3.x 변경점
- [[Airflow-Task-Process-Model|Airflow 태스크 프로세스 모델]] — Python start method, COW, supervisor와 task runner, 메모리 측정
- [[Airflow-MWAA-Stuck-Running-Tasks|MWAA에서 running에 멈춘 태스크]] — 워커 자원과 동시 실행, DB 연결, 스케줄러와 직렬화 설정, 환경 클래스, MWAA와 업스트림 기본값 차이
- [[ELT-Platform|ELT 플랫폼 (셀프서비스 데이터 파이프라인)]] — 정의와 실행을 DSL로 분리, 동적 DAG 생성, DB→DWH 대량 복제(JDBC 파티셔닝), 재실행과 데이터 품질 검사, 실행 기록에 업무 맥락을 묶어 게시하는 절차와 권한 분리, Build vs Buy, 결과 계약을 선언하는 자기 조직화 스택 제안
- [[Incremental-Data-Pipeline|증분 파이프라인]] — 원본에서 레이크, 레이크에서 파생 테이블로 이어지는 두 구간, CDC와 CDF의 구분, dbt 증분 모델, 자산 갱신 기반 실행과 데이터 준비 상태, 재시도와 백필, 관리형 서비스에 맡기는 범위
- [[Inventory-Data-Pipeline|재고 데이터 파이프라인]] — 옴니채널 재고 병목 3종, 기초재고 배치 파티셔닝, 임계 경로 최소화 + Kafka 팬아웃, Push/Pull 하이브리드 전달
- [[Ad-Bid-Log-Pipeline|광고 입찰 로그 파이프라인]] — 입찰 응답과 로그 분석 경로 분리, OpenRTB 요청과 통지의 연결 키, 수집 방식과 리전 간 복제 비교, Parquet 전환과 공유 카탈로그, IA 전환과 쿼리 결과 재사용 조건

## 관련 (아키텍처 카테고리 — 어떻게 설계)

> 메시징 = 인프라 도구 / 아키텍처 = 설계, 모델링 결정. EDA Overview, Saga, Event Sourcing은 모두 아키텍처 카테고리.

- [[Event-Driven-Architecture|EDA 결정 프레임워크]] — 전체 그림 (위 큰 그림 참조)
- [[Saga-Pattern|Saga Pattern]] — 분산 트랜잭션, 보상 (Choreography vs Orchestration)
- [[Event-Sourcing|Event Sourcing]] — 상태 자체를 이벤트 스트림으로 (CQRS와 짝)
- [[DDD&Hexagonal|DDD, Hexagonal]] — Aggregate, 경계 모델링 (이벤트 발행 단위)

## 추가 학습 체크리스트
- [x] [[CDC-Debezium-Setup#슬롯 지연과 장애 전환의 경계|PostgreSQL 논리 슬롯 운영]] — LSN과 시간의 구분, 슬롯 폐기 판단, WAL 보존 한도와 failover 슬롯 준비 확인
- [x] [[Distributed-Batch-Execution#CronJob의 겹침 방지와 실행 시간 제한|CronJob 실행 제한]] — Forbid의 적용 범위, 실행과 시작 기한, 회차 멱등과 누락 복구
- [x] [[RabbitMQ-Exchange-Routing|RabbitMQ (AMQP 모델, Exchange 라우팅, DLX 조건)]] — 운영 부담과 선택 기준은 [[Messaging-Broker-Comparison|브로커 비교]], NestJS 전송 계약은 [[NestJS-Microservices|수동 ACK, prefetch, durable queue]]
- [x] [[NestJS-Queues|BullMQ (잡 옵션, 재시도와 백오프, WorkerHost, 분리 프로세스)]]
- [x] [[Delivery-Semantics|At-Most-Once (유실 가능, 중복 없음, 적용 범위)]]
- [x] [[Idempotent-Consumer|Exactly-once와 effectively-once (브로커 경계, 외부 부수효과, Inbox)]]
- [x] [[Idempotent-Consumer|Deduplication (자연 멱등, 원자적 중복 제거, 상태 머신)]]
- [x] [[MQ-Kafka-Event-Ordering|Ordering Guarantee (Kafka 순서 보장, 소비자 체이닝)]]
- [x] [[Event-Driven-Patterns|DLQ (오류 분류, 격리, 알람, 플랫폼별 구현)]] — Kafka 구현은 [[MQ-Kafka-Retry-DLT|재시도와 DLT]]
- [x] [[Event-Driven-Patterns|Retry / Backoff (재시도 지연, 일시 오류와 영구 오류 분류)]] — 공식과 jitter 변형 비교는 [[Retry-Backoff-Jitter|지수 백오프와 지터]]
- [x] [[Backfill-Resource-Isolation|Replay / Backfill (전용 토픽과 워커, 청크 처리, 자원 격리)]]
- [x] [[MQ-Kafka-Retention|Kafka 보존 정책과 재생 가능 기간]] — 파티션별 크기 한도, 세그먼트 삭제, compaction
- [x] [[Backpressure|Backpressure 제어 (pull, feedback, buffer, drop, BullMQ concurrency 경계)]]
- [x] [[Shadow-Traffic|Shadow Traffic]] — 기존 보강: [[Blue-Green#관련 무중단 배포 전략|Blue-Green과 Shadow/Dark Launch]]

## 현장사례
- [[SSG-Ecommerce-Seminar#메시지브로커|SSG 메시지 브로커]] — Kafka 중심, 이벤트 드리븐, 트랜잭션 고려 필수
- [[Elegant-OOP-Design#방법2:도메인이벤트|우아한 객체지향: 도메인 이벤트]] — 객체 참조를 이벤트로 느슨하게 연결
