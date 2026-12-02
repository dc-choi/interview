---
tags: [ai, llm, index]
status: index
category: "AI엔지니어링(AIEngineering)"
aliases: ["LLM 원리와 운영", "LLM 운영", "LLM Fundamentals and Operations", "LLM Operations"]
---

# LLM 원리와 운영

모델의 학습과 생성 원리부터 추론 병목, 선택, 호출 계층과 운영, 제공자 이용 정책의 준수 설계까지 연결한다. 상위: [[tools|AI 엔지니어링 실천 도구]].

## 목차
- [x] [[Task-Specific-Small-Models|작은 특화 모델]] — 증류, 특화와 서빙, LFM3 로컬 실행 예산과 little-lm 사전학습의 평가 조건
- [x] [[LLM-Steganography|생성 이미지의 스테가노그래피]] — 은닉 메시지 복원 실험과 모델 사이의 통신 채널 점검
- [x] [[Bedrock-Model-Inference|Bedrock 모델 호출]] — Invoke와 Converse 계약, 모델별 스키마, 대화 상태와 코드 검증
- [x] [[Bedrock-Knowledge-Base-Retrieval|Bedrock 지식 베이스 조회]] — Retrieve와 RetrieveAndGenerate 계약, 검색 유형과 저장소 조건, 결과 수와 재순위, 질의 분해와 에이전틱 검색, 프롬프트 템플릿과 가드레일 범위
- [x] [[Apple-Foundation-Models-Framework|Apple Foundation Models 프레임워크]] — 기기, PCC와 외부 모델의 실행 위치, Dynamic Profiles와 transcript 공유, PCC 비용 조건과 하루 한도, 외부 모델 자격 증명
- [x] [[LLM-Generation-Mechanics|LLM 동작 원리 (generation-mechanics/ 서브폴더) — AI 전체 지도, Training/Inference와 역전파, BPE 토크나이저 구성과 토크나이저 차이, 이미지와 사고 토큰 과금, Transformer QKV Attention과 Decoding, Weight/Context/RAG 구분, 프롬프트와 RAG와 파인튜닝 선택, Context Window와 대화 누적, 긴 컨텍스트 단가 구간, 환각과 Agent 연결, 비개발자 설명용 비유와 한계, 확산 언어 모델과 선형 어텐션의 하이브리드 배치, 사전학습 데이터 파이프라인, 스케일링 법칙과 연산 최적 배분, SFT와 RLHF와 DPO의 사후학습, 학습 처리량(MFU, 혼합 정밀도, 커널 융합), 자원 기여형 분산 학습(델타 검증과 평균), 상호작용 영상 생성의 지연 예산]]
- [x] [[LLM-Prompt-Engineering|프롬프트 엔지니어링]] — 성공 기준과 시험 입력, 기법별 현재 계약, 개발자 지시와 사용자 입력의 역할 분리(Responses API), 프리필 대체와 Bedrock 구조화 출력, 내장 사고와 수동 CoT, 체이닝의 쓰임, Bedrock 프롬프트 최적화와 홀드아웃, 가중치를 직접 서빙할 때의 채팅 템플릿과 특수 토큰
- [x] [[LLM-Workflow-Patterns|LLM 워크플로우 패턴 (workflow/ 서브폴더) — 체인 vs 에이전트 선택과 절충, Plan-and-Execute, 콘텐츠 초안과 승인 대기열, n8n 오류 처리, Function Calling과 스킬 시스템, Text-to-SQL 맥락 구성과 생성/실행 권한 분리, 데이터 vs 모델과 환각 통제, 워크플로 표현식과 실행 경계, 평가기 주도 프로그램 탐색(비트 일치 관문의 FPGA 추론 가속기 포함), 자기 일관성과 샘플 투표]]
- [x] [[LLM-Operations|LLM 선택, 서빙과 운영 (operations/ 서브폴더) — 모델 티어 선택과 라우팅, 모델 발표 수치 읽기, 결정 모델, 추론 병목, 가중치 양자화와 품질 평가, 프롬프트 캐싱, 게이트웨이, 실패 처리]]
- [x] [[Event-Log-Highlight-Generation|이벤트 로그 기반 하이라이트]] — 로그 정규화, SQL 템플릿, 사실 검증과 검토 처리량
- [x] [[LLM-Product-Attribute-Extraction|상품 이미지의 속성 추출]] — OCR 후보 선별, 형식과 의미 검증, 보류 비율과 정확도
- [x] [[LLM-Search-Query-Understanding|LLM 검색 쿼리 이해]] — 카테고리 후보 재순위와 유사도 guardrail, 목적별 쿼리 재작성, 오프라인 teacher와 캐시, LoRA student의 지연 예산
- [x] [[LLM-Search-Relevance-Distillation|LLM 검색 관련성 판정과 증류]] — 5등급 관련성 지침, 이미지 콘텐츠의 텍스트 입력, cross-encoder 교사와 확률 라벨 증류, 학생 입력과 라벨 규모, 사람 평가와 A/B 지표 구분
- [x] [[LLM-Provider-Usage-Policy|LLM 제공자 이용 정책과 제품 설계]] — Anthropic Usage Policy 2026 개정, 챗봇 AI 고지, 에이전트 준수 책임, 높은 위험 권고의 사람 검토, 물리 행동 요건, 제품 개발 체크포인트
