---
tags: [finops]
status: index
category: "비용&운영(FinOps)"
aliases: ["비용&운영(FinOps)", "Cost & Operations", "FinOps"]
---

# 비용&운영(FinOps)

## 현장사례
- [[TS-Backend-Meetup-1#로그 적재 비용 개선기|로그 적재 비용 개선기]] — CloudWatch->FluentBit+Firehose+S3로 300$->2$ 절감
- [[Large-Scale-Traffic-Experience#사례 (참고)|Redshift → ElasticSearch 전환]] — 월 3천만 원 Redshift 로그 검색을 ES로 이전, 연 3억 절감 + 검색 시간 90%+ 단축

## Checklist
- [x] [[VPS-Hosting-Cost-and-Service-Boundaries|VPS 호스팅 비용과 운영 조건]] — 공유 자원, 트래픽 정책, 백업과 복원, 동일 조건의 비용 비교, GPU 임대 단가의 변형, 연결, SLA와 확보 가능성
- [x] [[AWS-Sustainability-Measurement|AWS 환경 영향 측정]] — 탄소와 취수량의 단위, 갱신 주기, 계산 방법 버전과 내보내기 범위
- [x] [[AI-Inference-Energy-and-Water|AI 추론의 전력과 물 사용 추정]] — 측정 경계와 중앙값의 정의, Gemini 자체 보고의 범위, 이미지, 영상, 추론 모드와 긴 입력의 배수, 비용 레버와 같은 방향의 절감
- [x] [[SaaS-Usage-Metering|SaaS 사용량 미터링]] — API 로그 집계, 청구 단위와 고객 귀속, 지연과 누락, 업무 완료 기록의 대사
- [x] [[Cloud-Unit-Cost|클라우드 단위 비용 (총비용과 처리 효율, 분모와 비용 범위, 완료 결과와 품질의 동시 측정)]]
- [x] [[AWS-Cost-Allocation-Tags|AWS 비용 할당 태그 (활성화와 backfill, EKS 귀속, Cost Categories와 공유 비용 배분 결과의 범위)]]
- [x] [[AWS-Cost-Optimization|AWS 비용 최적화 종합 (Frugal Architect, FinOps 라이프사이클, Showback/Chargeback, Spot, RI/SP, Managed→Self-Hosted, 적정 기술 선택)]]
- [x] [[AWS-Pricing|AWS 요금 구조 (종량+약정, 서비스별 과금 차원, Calculator, 계정 폐쇄 후 청구와 구독 정리)]]
- [x] [[AWS-Pricing-Estimation|AWS 비용 추정 (가격 페이지 직접 계산, 공개와 콘솔 Pricing Calculator, Pricing MCP Server, 반복과 일회성 비용을 나눈 S3 계산 예)]]
- [x] [[AWS-Cost-Levers|AWS 비용 절감 레버 문서 묶음 (적정화, 오토스케일링, RI/SP, 스토리지 티어링, 데이터 전송, ECR)]]
- [x] [[Cost-Anomaly|비용 이상 탐지 (ML 베이스라인, Monitor, 예산과 보완, EC2-Other의 사용 유형 분해, 에이전트 조사의 근거와 변경 승인 분리)]]
- [x] [[Budget-Alert|예산 알람 (Actual/Forecasted, Budget Actions, 층 구성)]]
- [x] [[LLM-Cost-Optimization|LLM 비용 최적화 (API별 토큰 가시성, Bedrock 역할별 비용 귀속과 application inference profile, 사용량 관측, 예산 알림의 경계, 파레토 분석, AI 비용 시뮬레이션과 결정론 산술 분리, 캐싱/다운사이즈/Batch, 모델 라우팅과 캐스케이드 손익분기)]]
