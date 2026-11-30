---
tags: [infrastructure, foundation]
status: index
category: "Infrastructure - 클라우드 기초"
aliases: ["Cloud Foundation"]
---

# 클라우드 기초(Foundation)

IaaS/PaaS/FaaS 구분, IaC, 클라우드 전환 전략 — 클라우드 추상화 계층, 선언적 인프라와 workload 이전 범위.

## 목차
- [x] [[Virtual-Machines-and-Hypervisors|가상 머신과 하이퍼바이저]] — 자원 공유, Type 1/2, 라이브 마이그레이션과 장애 조치, VMware 스냅샷의 백업 경계
- [x] [[Databricks-Compute-Planes|Databricks 제어와 연산 영역]] — classic과 serverless의 계정 경계, 저장 위치와 접근 권한, serverless 선택 전 제약과 네트워크 연결, 비용
- [x] [[Cloudflare-Durable-Objects|Durable Objects]] — 객체별 상태와 실행, hibernation과 영속 저장, 트랜잭션과 셀프호스팅의 경계
- [x] [[Internal-Developer-Platform|내부 개발자 플랫폼]] — 셀프서비스 범위, API 접수와 준비 완료, 부분 실패와 운영 책임
- [x] [[SaaS-Regional-Data-Isolation|SaaS 리전별 데이터 격리 (control/application plane, pool/silo/bridge, 복제와 복구, 파티션과 운영 주권, 데이터 위치와 CLOUD Act 제출 명령)]]
- [x] [[Public-Sector-AI-Infrastructure-Placement|공공 AI 인프라의 배치 판단]] — N2SF 업무정보 등급과 처리 영역, 결합 데이터의 등급 상향, 현장 처리와 재학습 루프, 국정원 단일 검증 전환, 국정자원 화재 뒤 DR 용어와 등급별 DR 방식, 국가 연산자원, 풀스택과 계층별 분리
- [x] [[Cloud-Foundry|Cloud Foundry]] — `cf push` 스테이징과 droplet, buildpack, Service Broker와 `cf cups`, org와 space 역할, cf-deployment, Korifi 보관과 kind 로컬 설치
- [x] [[Cloud-Definition-and-Deployment-Models|클라우드 컴퓨팅의 정의와 배포 모델]] — NIST 다섯 가지 특징, 가상화와의 차이, private/community/public/hybrid, AZ에 속한 자원의 분산은 사용자 설계, 사는 것과 빌리는 것
- [x] [[Cloud-Service-Models|IaaS/PaaS/FaaS/SaaS (추상화 계층, 책임 공유 모델, 서버리스 범위)]]
- [x] [[Cloud-Shared-Responsibility-Model|클라우드 공동 책임 모델]] — AWS, Azure, Google의 경계 표현, 모델과 관계없이 남는 고객 몫, 설정 오류 위험과 이전 전 위험 평가, SLA 제외, 모델별 이식성, 무엇을 맡길지 고르는 질문
- [x] [[Cloud-Migration-Strategies|클라우드 전환 전략 (AWS 7 Rs와 Microsoft CAF 용어 차이, 12 Factor, AI 계획과 cutover 검증, 가상화 플랫폼 유지와 DR 복구 조건)]]
- [x] [[Platform-Exit-Design|플랫폼 종속과 이탈 설계]] — 런타임, 배포, 트리거, 데이터의 네 층과 이전 난이도, 종속 인벤토리, 얇은 어댑터와 데이터 출구, 복원까지 확인하는 백업, 암묵적 기능, 종료 공지 뒤의 순서와 컷오버 점검, 허용할 종속과 피할 종속
- [x] [[Cloud-Migration-People-Change|클라우드 전환의 사람 측면]] — AWS CAF People perspective 일곱 역량, 동의의 세 요소와 세 집단, 역할 기준과 반대자의 일, 교육 시점과 사내 강사, 역량을 키운 뒤의 유지
- [x] [[IaC|IaC (선언형 vs 명령형, 프로비저닝과 구성 관리, 검증 단계와 생략 결과, 드리프트/불변 인프라, GitOps)]]
- [x] [[CDK-vs-Terraform|CDK vs Terraform (CloudFormation 경유 diff 신뢰성, 드리프트 대응, 투명성, 도구 선택 기준)]]
- [x] [[IaC-Tooling-Evolution|IaC 도구 선택 사다리 (Terragrunt DRY, Terratest 테스트, Atlantis 협업, Pulumi 범용 언어와 ComponentResource, BUSL)]]
- [x] [[Cloudflare-vs-Vercel-Hosting|Vercel과 Cloudflare 호스팅 선택 (무료 플랜 상업 이용 조건, Hobby cron 한도, DNS와 CDN 통합, 이메일 수신 전달, R2와 S3 egress, 플랫폼 종료와 이전 경로)]]
- [x] [[Cloudflare-CF-CLI|Cloudflare cf CLI (API 명령 발견, JSON 출력, 인증과 계정, 타입 구성과 빌드, Wrangler 이전 경계)]]
- [x] [[Cloudflare-Artifacts|Cloudflare Artifacts (Git 호환 버전 저장소, 작업별 fork, 저장소 권한, 빌드 연결과 보존 비용)]]
