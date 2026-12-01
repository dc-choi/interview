---
tags: [reliability]
status: index
category: "안정성엔지니어링(Reliability)"
aliases: ["안정성엔지니어링(Reliability)", "Reliability Engineering"]
---

# 안정성엔지니어링(Reliability)

## 현장사례
- [x] [[Incident-Recovery-Prevention|장애 복구와 재발 방지 (P1~P4 등급, 포스트모템, 사전 예방)]]
- [[Large-Scale-Traffic-Experience#사례 (참고)|레거시 인프라 3종 장애]] — Fleet 오케스트레이션 붕괴, MongoDB 2.6 포화, Redis Codis BGSAVE 유실

## Checklist
- [x] [[Retry-Backoff-Jitter#재시도 예산과 최초 요청의 속도 제한|SDK 재시도 예산과 속도 제한]] — standard의 retry quota, adaptive의 client 공유 영향과 과부하 회복 시험
- [x] [[Trading-API-Execution-Safety|증권 API 주문 실행 경계]] — 주문 멱등성의 유효기간, 접수와 체결, 응답 유실과 대사
- [x] [[Cell-Based-Failure-Isolation|셀 기반 장애 격리]] — 데이터 지역성, 얇은 라우터, 외부 효과의 경계, 셀별 단계 배포와 제어 계층 장애 분리, 독성 요청과 셔플 샤딩
- [x] [[Load-Shedding|부하 차단(Load Shedding)]] — 확장과 대기열에 견준 선택, 처리량과 goodput, 싸고 이른 거절, 요청 우선순위와 중요도 등급, 버려질 일 줄이기, 자동 확장과의 간섭
- [x] [[Consensus-Liveness-and-Timeouts|합의의 진행 보장]] — 리더 장애와 오탐 선거, 타임아웃의 양쪽 비용, FLP와 부분 동기, QuePaxa의 우선순위 협력과 헤징 지연, 광역 제어 계층 사례
- [x] [[SRE|SRE (규모와 신뢰성의 난제, 비상 대응 체계, 위험 탐지 지표, 시간 압축, 도메인 전문성)]]
- [x] [[Failure-Evolution-Under-Load|부하에 따른 장애 진화 (단일 원인, 용량/런타임, 상호작용 3단계, 재시도 증폭기, Degradation 사다리, 돈으로 시간 사고 엔지니어링으로 회수)]]
- [x] [[N-1-Capacity-Headroom|N-1 가용량 헤드룸 (최대가용배수 vs 부하증가배수, 임계 상황 사전 경보, 상관 장애와 정적 안정성)]]
- [x] [[External-Integration|외부 연동 복원력 (Timeout/Bulkhead/Circuit, 복구 탐색과 트래픽 복귀, deadline과 작업 취소 전파, 재시도 백오프와 지터, 조회형과 거래형 패턴, 수집 파이프라인, 결제 5원칙)]]
- [x] [[Incident-Lifecycle|장애 대응 라이프사이클 폴더 인덱스 (SRE, 부하에 따른 장애 진화, N-1 헤드룸, 복구와 재발 방지, 핫픽스 판단, RCA / Postmortem, 근본 원인 조사 루프)]]
- [x] [[Graceful-Shutdown|Graceful shutdown]]
- [x] [[Idempotent-Consumer|Idempotent consumer (멱등성, dedup, effectively-once)]]
- [x] [[Backup-Restore|Backup / Restore + Data recovery (RTO/RPO, PITR, 복원 리허설)]]
- [x] [[DR-Strategy|DR strategy (4전략, RTO/RPO, multi-region)]]
- [x] [[DR-Tier-Classification|DR 등급 분류 (영향도 점수 산정, 등급별 RTO/RPO와 구축 방식, RTO 측정 시점, 등급별 훈련과 백업 기준, 2025년 국정자원 화재)]]
- [x] [[Failover-Readiness|페일오버 준비 상태 (웜 스탠바이의 잠복 결함, 액티브-액티브의 남은 용량, 배포 경로의 정기 전환, 계획된 전환과 장애 대응 시험의 구분)]]
- [x] [[RCA-Postmortem|RCA / Postmortem 문화 (blameless, 5 Whys, 액션 아이템, MTTR/MTTD)]]
- [x] [[Root-Cause-Investigation-Loop|근본 원인 조사 루프 (특이점 파악, 수직과 수평 구체화, 가설 검증, conntrack 표 포화 사례)]]

- [x] [[Payment-Domain-Engineering|결제와 POS의 기술 계약]] — EMV, 토큰화, 망취소, 할인 배분, 부분 환불, 오프라인 복구와 MPP 에이전트 결제
