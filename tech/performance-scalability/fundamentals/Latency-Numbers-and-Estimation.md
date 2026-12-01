---
tags: [performance, latency, estimation, architecture]
status: done
verified_at: 2026-12-01
category: "성능&확장성(Performance&Scalability)"
aliases: ["Latency Numbers Every Programmer Should Know", "Numbers Everyone Should Know", "Back of the Envelope Calculation", "지연 시간 숫자표", "봉투 뒷면 계산"]
---

# 지연 시간 숫자표와 봉투 뒷면 계산

지연 시간 숫자표는 캐시, 메모리, 디스크와 네트워크 연산이 대략 몇 ns 걸리는지 자릿수로 모은 표다. 봉투 뒷면 계산(back-of-the-envelope calculation)은 이 숫자와 요청량으로 설계 후보의 성능을 만들기 전에 어림하는 방법이다. 목적은 정확한 예측이 아니라 후보 사이의 자릿수 차이를 드러내 가장 유망한 설계를 고르고, 판단 근거를 다른 사람이 검산할 수 있게 하는 것이다.

## 표의 출처와 시점

| 연산 | 값 (Dean, 2009) |
|---|---|
| L1 cache reference | 0.5 ns |
| Branch mispredict | 5 ns |
| L2 cache reference | 7 ns |
| Mutex lock/unlock | 25 ns |
| Main memory reference | 100 ns |
| Compress 1K bytes (Zippy) | 3,000 ns |
| Send 2K bytes over 1 Gbps network | 20,000 ns |
| Read 1 MB sequentially from memory | 250,000 ns |
| Round trip within same datacenter | 500,000 ns |
| Disk seek | 10,000,000 ns |
| Read 1 MB sequentially from disk | 20,000,000 ns |
| Send packet CA->Netherlands->CA | 150,000,000 ns |

- 위 표는 Jeff Dean의 LADIS 2009 기조연설 슬라이드 Numbers Everyone Should Know의 값이다. 이 슬라이드에는 SSD 행이 없다.
- Peter Norvig의 Teach Yourself Programming in Ten Years는 일반 PC의 대략적인 시간으로 거의 같은 값을 적는다(디스크 seek 8 ms, 미국과 유럽 왕복 150 ms 등). 표 자체에는 날짜가 없고 글의 저작권 표기는 2001~2014년이며, 아래 연도별 페이지는 이 값을 2002년 기준으로 본다.
- 흔히 인용하는 SSD 행(4K 랜덤 읽기 150 μs, 1 MB 순차 읽기 1 ms)은 Dean과 Norvig의 1차 표에는 없고, 두 사람의 숫자를 모은 커뮤니티 gist에만 출처 표기 없이 들어 있다. gist의 표 머리는 대부분 약 2012년 기준이라고 적지만 2026년으로 표기한 LLM 추정 행도 섞여 있어 표 전체가 한 시점의 측정은 아니다.
- 연도별로 숫자를 보여 주는 인터랙티브 페이지는 2000~2012년의 기준값에 가정한 배증 주기를 지수 함수로 외삽한 모형이며 실측이 아니다. 여러 행은 특정 연도 이후 고정된다(메인 메모리 100 ns, 대륙 간 왕복 150 ms, 같은 데이터센터 왕복 500 μs). 이 모형의 SSD 랜덤 읽기는 2015년부터 16 μs로, gist의 150 μs와 자릿수가 다르다. 출처마다 같은 행의 자릿수가 달라질 수 있다.

따라서 표는 하드웨어 세대와 환경에 따라 달라지는 자릿수 감각으로만 쓰고, 실제 판단에 쓰는 값은 대상 환경에서 다시 잰다.

## 사람 시간으로 환산한 자릿수

CPU 한 사이클을 약 0.3 ns(약 3.3 GHz)로 잡고 이를 1초로 늘리면 자릿수 차이가 체감된다(이 문서의 계산).

| 연산 | 원래 값 | 환산 |
|---|---|---|
| CPU 사이클 | 약 0.3 ns | 1초 |
| 메인 메모리 참조 | 100 ns | 약 5분 30초 |
| SSD 4K 랜덤 읽기(gist 값) | 150 μs | 약 5.8일 |
| 같은 데이터센터 왕복 | 500 μs | 약 19일 |
| 대륙 간 패킷 왕복 | 150 ms | 약 16년 |

사람에게는 모두 순간이지만 메모리와 네트워크 왕복 사이에 네 자릿수 가까운 차이가 있다. 설계 판단에서 중요한 것은 개별 값보다 이 비율이다.

## 봉투 뒷면 계산의 절차

Dean의 슬라이드는 30장의 썸네일로 이미지 결과 페이지를 만드는 시간을 두 설계로 비교한다.

- 설계 1, 순차로 읽고 256 KB 이미지를 즉석에서 축소: 30 seek × 10 ms + 30 × 256 KB ÷ 30 MB/s = 560 ms
- 설계 2, 읽기를 병렬로 발행: 10 ms + 256 KB ÷ 30 MB/s = 18 ms. 분산을 무시한 값이라 실제로는 30~60 ms 정도일 것이라고 덧붙인다.

여기서 캐싱(이미지 단위인가 썸네일 묶음인가)과 썸네일 사전 계산 같은 변형을 다시 어림해 가장 유망한 후보를 고른다. 같은 발표는 마이크로벤치마크가 이런 계산의 직관을 키우고, 라이브러리와 저장소의 인터페이스뿐 아니라 구현을 대략이라도 알아야 제대로 된 어림이 가능하다고 강조한다.

1. 요청 경로를 단계로 나눈다(네트워크 왕복, 대기, 저장 매체 접근, 계산).
2. 단계마다 횟수와 표의 자릿수를 곱하고, 순차인지 병렬인지에 따라 더하거나 최댓값을 취한다.
3. 요청량과 곱해 필요한 처리량을 구하고 현재 용량과 비교한다.
4. 분산과 꼬리 지연은 평균 계산에 빠져 있으므로 여유를 두고, 결론은 측정으로 확인한다.

## 적용 예: 조회 앞에 캐시를 둘 것인가

사용자 1,000명이 0.5초마다 새로고침하고 페이지마다 조회 API가 5개라면 요청량은 1,000 ÷ 0.5 × 5 = 초당 10,000건이다. 이 숫자는 현재 DB와 애플리케이션이 버티는 측정 처리량과 비교한다.

캐시 효과를 메인 메모리 참조(100 ns)와 SSD 랜덤 읽기(150 μs)의 비율 1,500배로 설명하면 경로를 잘못 짚는다. 원격 캐시와 DB는 모두 네트워크 왕복을 거치고, 버퍼 풀에 올라간 행을 읽는 DB 조회는 SSD를 읽지 않는다. 이때 두 요청의 차이는 저장 매체가 아니라 서버 측 처리(파싱, 실행 계획, 잠금, 정렬과 집계)와 대기에서 나온다. 원격 캐시가 자릿수 차이를 만드는 대표적인 경우는 DB 조회가 실제로 디스크를 읽거나 무거운 계산을 하는 경우, 여러 조회(N+1 조회나 여러 테이블을 조합한 응답)를 한 번의 캐시 조회로 대체해 왕복 횟수 자체가 줄어드는 경우, 요청량이 DB 용량을 넘어 대기가 커지는 경우다. 네트워크 왕복까지 없애야 하면 프로세스 내부 캐시를 검토한다(이 문서의 해석).

같은 방식으로 외부 API나 LLM 호출을 요청 경로에 동기로 둘지 정할 때도 호출 지연에 요청량을 곱해 동시에 묶이는 연결과 스레드 수를 어림한다([[Throughput-vs-Latency|Little's Law]]). 그 수가 풀 크기를 넘으면 비동기 처리나 큐를 검토한다.

## 한계

- 숫자는 2000년대 하드웨어 기준이다. 저장 장치, 네트워크와 클라우드 환경에 따라 자릿수 자체가 바뀔 수 있다.
- 평균값 계산은 꼬리 지연을 숨긴다. 팬아웃이 큰 요청은 가장 느린 하위 요청이 전체를 정한다([[Latency-Optimization|레이턴시 최적화]]).
- 지연 시간은 설계 판단의 한 축이다. 확장성, 가용성, 비용과 팀이 감당할 학습 비용도 함께 저울질한다.
- 숫자가 정밀하다고 근거가 맞는 것은 아니다. 가정(경로, 적중률, 요청량)을 함께 적어야 다른 사람이 검산할 수 있다.

## 점검 질문

- 이 비교는 같은 경로의 두 후보를 비교하는가, 아니면 경로의 일부만 떼어 비교하는가?
- 요청 경로에서 가장 큰 자릿수를 차지하는 단계는 무엇이고, 후보가 그 단계를 실제로 없애는가?
- 어림에 쓴 값은 언제, 어떤 환경의 값이며 대상 환경에서 측정했는가?

## 출처

- [Designs, Lessons and Advice from Building Large Distributed Systems — LADIS 2009, Jeff Dean](https://www.cs.cornell.edu/projects/ladis2009/talks/dean-keynote-ladis2009.pdf) — 2026-12-01 Numbers Everyone Should Know, Back of the Envelope Calculations, Write Microbenchmarks, Know Your Basic Building Blocks 슬라이드 대조
- [Teach Yourself Programming in Ten Years — Peter Norvig](https://norvig.com/21-days.html#answers) — 2026-12-01 시간표 대조
- [Latency Numbers Every Programmer Should Know — GitHub Gist, Jonas Bonér](https://gist.github.com/jboner/2841832) — 커뮤니티 정리본. SSD 행(출처 미표기), 표 머리의 기준 연도(약 2012)와 2026년 LLM 추정 행 확인
- [Numbers Every Programmer Should Know By Year — Colin Scott](https://colin-scott.github.io/personal_website/research/interactive_latency.html) — 연도별 값을 지수 모형으로 외삽하고 일부 행을 고정하는 방식 확인
- [10분 테코톡, 타스의 숫자에 근거한 아키텍처 의사결정 — 우아한테크](https://www.youtube.com/watch?v=tZ0A8MoW440)

## 관련 문서

- [[Throughput-vs-Latency|처리량과 지연시간]]
- [[Latency-Optimization|레이턴시 최적화]]
- [[Capacity-Planning|캐퍼시티 플래닝]]
- [[Cache-Strategies|캐시 전략]]
- [[CPU-Bound-Vs-IO-Bound|CPU-Bound vs I/O-Bound]]
