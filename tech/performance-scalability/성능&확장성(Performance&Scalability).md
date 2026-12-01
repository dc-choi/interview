---
tags: [performance]
status: index
category: "성능&확장성(Performance&Scalability)"
aliases: ["성능&확장성(Performance&Scalability)", "Performance & Scalability"]
---

# 성능&확장성(Performance&Scalability)

## 현장사례
- [[Zigzag-Fashion-Seminar#구간별핵심기술|지그재그 커머스 구간별 핵심기술]] — 앞단(캐시,ES)/중단(동시성,큐)/뒷단(PG,TX)
- [[Fintech-Seminar#트래픽처리방식|핀테크 트래픽 처리]] — 대기표 발급 방식, 외부 금융기관 연동 제약
- [[Sorting-Operations|정렬이 발생하는 5가지 연산]] — ORDER BY, DISTINCT, UNION, JOIN, GROUP BY의 정렬 비용과 회피법
- [x] [[Transaction-Lock-Contention|트랜잭션 경합과 Lock 문제]]

## Checklist
- [x] [[Agent-Assisted-Performance-Analysis|에이전트 성능 분석과 검증]] — 프로파일 근거, 변경 계약, 카나리 대조군과 공개 사례의 확인 범위, 느린 함수만 Rust로 옮기는 부분 이식과 기록 호출 재생 검증, 언어 경계 비용
- [x] [[Performance-Fundamentals|성능 기초 개념 폴더 인덱스 (CPU vs I/O, 처리량과 지연시간, 확장 방향, 캐시와 큐)]]
- [x] [[Performance-Optimization|성능 최적화 전략 폴더 인덱스 (레이턴시, 읽기와 쓰기, 커넥션 풀, 락 경합, 이미지 전송, 증설 없는 스케일링)]]
- [x] [[Traffic-Workload-Patterns|대규모 트래픽 워크로드 패턴 폴더 인덱스 (선착순, 대기열, 알림 팬아웃, 위치 매칭)]]
- [x] [[Capacity-and-Load-Testing|캐퍼시티와 부하 검증 폴더 인덱스 (캐퍼시티 플래닝, 예측 불가 폭증, 성능 테스트 도구)]]
- [x] [[Latency-Optimization|레이턴시 최적화 개관 (캐싱, DB, 비동기, 네트워크, 계산과 데이터의 지역 배치, P99/SLO 측정, wall-clock 프로파일링)]]
- [x] [[Latency-Numbers-and-Estimation|지연 시간 숫자표와 봉투 뒷면 계산 (Dean과 Norvig 표의 시점, 자릿수 환산, 설계 후보 어림, 캐시 판단의 경로 비교)]]
- [x] [[Throughput-vs-Latency|처리량과 지연시간 (부하 곡선, knee point, Little's Law, SLO 기준 처리량)]]
- [x] [[Read-Write-Performance-Strategies|읽기와 쓰기 성능 전략 (계층별 병목, 상충 관계, 측정과 검증)]]
- [x] [[Cache-vs-Queue|캐시와 큐 (값 재사용 vs 작업 전달, 접수와 완료, 선택 기준, burst 흡수와 backlog 소진 시간)]]
- [x] [[CPU-Bound-Vs-IO-Bound|CPU-Bound vs I/O-Bound (병목 구분, 언어 선택, 혼합 AI 성능 수치, 배치 작업별 자원과 캐시 재사용)]]
- [x] [[Portable-SIMD|이식성 있는 SIMD (벡터 폭 독립 설계, Go simd와 archsimd, tail 처리, dispatch와 측정)]]
- [x] [[First-Come-Coupon-Patterns|선착순 이벤트(쿠폰, 재고, 티켓) 패턴 (Redis INCR 원자성 + Kafka 비동기 저장)]]
- [x] [[First-Come-Coupon-Patterns-Failure-and-Verification|선착순 이벤트 경계 실패, 복구와 검증 (승인 뒤 consumer 실패와 재발급, 총량과 1인 1회 검증)]]
- [x] [[Virtual-Waiting-Room-Architecture|가상 대기열 아키텍처 폴더 인덱스 (문제 정의와 대기 등록, 입장 제어와 예매 처리, 대기 상태 통신과 운영)]]
- [x] Query optimization — [[tech/database/rdbms/index-query/index-query|인덱스와 쿼리 (실행 계획, 페이징, 정렬, Prepared Statement)]]와 [[MySQL-Slow-Query-Diagnosis|Slow Query 진단]]
- [x] [[Index|Index tuning (B+Tree, 복합 인덱스, 선택도, 커버링, 운영 DDL 리스크)]]
- [x] [[Connection-Pool|Connection Pool 사이징 (HikariCP 공식, Little's Law, 과대 풀의 역설, pool 시작과 설정값 실패 경로)]]
- [x] [[Thread-Pool-Sizing|Thread pool sizing]] — 기존 보강: [[External-Service-Resilience|Bulkhead와 자원 격리]], [[OpenSearch-Performance-Troubleshooting|Thread pool과 429 진단]]
- [x] [[Cache-Strategies|Cache strategy (읽기와 쓰기 5전략, 선택 매트릭스, TTL, 무효화, stampede)]]
- [x] [[Transaction-Lock-Contention|Lock contention 분석]] — [[Lock-Wait-Convoy|락 대기 큐와 convoy]], [[MySQL-Slow-Query-Diagnosis|Slow Query 진단 (현재 blocker와 lock wait 특정)]]
- [x] [[Debugging-Profiling|CPU / Memory profiling (도구 선택, V8/Perf, Heap Snapshot, GC, Flame Graph)]]
- [x] Bottleneck tracing — [[Application-Performance-Monitoring|APM (RED/USE, P95/P99, slow request, trace ID)]]와 [[OpenTelemetry|분산 트레이싱]]
- [x] 성능 테스트 — [[performance|유형과 시나리오 (종료 조건, open/closed 부하 모델, 스파이크 설계, 종단 간 유실 측정)]]와 [[Load-Test-K6|도구 (k6, JMeter, Keploy, 실행 설정, 전용 환경)]]
- [x] Autoscaling — [[Auto-Scaling|EC2 ASG (target tracking, step, scheduled, warmup)]]와 [[ECS-Service-AutoScaling|ECS 서비스 오토스케일링]]
- [x] [[Scale-Up-vs-Out|Scale Up vs Scale Out (수직, 수평 확장 비교, 무상태 프로세스와 상태 소유, 혼합 패턴, Scale Cube, 단계적 확장 경로)]]
- [x] [[Traffic-Scaling-Playbook|트래픽 스케일링 실전 (서버 증설 없는 최적화, 모니터링→식별→카나리)]]
- [x] [[Notification-Broadcast-System|대규모 알림 시스템 (계층적 팬아웃, SQS in-flight, 전용 인프라 격리)]]
- [x] [[Image-Delivery-Optimization|이미지 전송 최적화 (Lambda@Edge 리사이즈, WebP/AVIF, GIF→MP4, LCP/egress)]]
- [x] [[Performance-Budget-and-Design-Decisions|웹 페이지 성능 예산과 디자인 결정 (속도를 정하는 다섯 층, LCP 이미지 우선순위, 예산표와 제한한 첫 로드 측정)]]
- [x] [[Video-Compression-H264|H.264 영상 압축 원리와 인코딩 설정 (예측, 정수 변환, QP와 양자화, CABAC, GOP와 HLS 세그먼트, x264 CRF와 preset, 프로파일과 faststart)]]
- [x] [[Geospatial-Matching|실시간 위치 기반 매칭 (H3 육각형 격자, k-ring, 공간+시간 분할, 핫 파티션, 위치 갱신 수집과 질의 형태별 저장, ETA 순위와 배차 확정, GPS 보정과 맵 매칭)]]
- [x] [[Capacity-Planning|캐퍼시티 플래닝 (스파이크 대비 사이클, 램프업 vs 스텝 BMT, Redis 가용량 확보 3옵션)]]
- [x] [[Traffic-Spike-Query-Types|예측 불가 트래픽 폭증 (Repetitive vs Unique Query, 계층별 차등 캐퍼시티)]]
- [x] [[ECS-Service-AutoScaling|Queue depth 기반 scaling (backlog per task, target 계산, cooldown, scale-to-zero 함정)]]
- [x] [[Hot-Partition|Hot partition 대응]] — 기존 보강: [[Geospatial-Matching|H3와 Kafka 파티션 hotspot]], [[Consistent-Hashing|Hot Spot 대응]], [[OpenSearch-Performance-Troubleshooting|hot shard 진단]]
