---
tags: [ai, index]
status: index
category: "AI엔지니어링(AIEngineering)"
aliases: ["AI 엔지니어링 실천 도구", "AI Engineering Tools"]
---

# AI 엔지니어링 실천 도구

하네스 시스템, 컨텍스트, 에이전트, 사용량 관측, RAG, MCP, 음성 인식 — AI를 프로덕션에서 쓰고 제어하는 도구. 상위: [[AI엔지니어링(AIEngineering)|AI 시대 엔지니어링]].

## 목차
- [x] [[Hugging-Face-Hub|Hugging Face 모델 허브와 버전 고정]] — 카드와 파일, 접근 조건과 라이선스, 커밋 고정과 실행 환경의 구분
- [x] [[Realtime-Vision-Agent-Pipeline|실시간 영상 에이전트]] — 전송, 프레임 처리와 추론 분리, Vision Agents 구성과 지연 검증
- [x] [[Generative-3D-Asset-Workflow|생성형 3D 자산 제작]] — 노드 연결, 메시와 재질의 분리, 리깅 변형과 애니메이션 호환성 검수
- [x] [[MCP-Tasks|MCP 비동기 작업]] — 현재 확장과 이전 명세, 결과 조회, 서버 수명과 취소 확인
- [x] [[Document-Parsing-Context|페이지 간 문서 파싱]] — SR-SWA 참조 예산과 전역 구조 손실, 표와 문단의 연결 검수
- [x] [[Multimodal-Video-Retrieval|멀티모달 영상 검색]] — 영상 ID와 시간 구간, 비동기 색인과 모델 버전 호환성
- [x] [[Java-AI-Integration-Boundaries|Java AI 통합의 실행 경계]] — HTTP 호출, ONNX 로컬 추론, FFM과 Babylon/HAT의 역할 및 실행 전제
- [x] [[AI-Work-Tool-Selection|업무 병목에 맞는 AI와 협업 도구 선택]] — 검색, 생성과 관리의 역할 구분, 제품과 공개 저장소의 기능 및 검수 기준, 모델과 데이터 API를 포함한 전체 비용 측정
- [x] [[GraphRAG-Retrieval|GraphRAG 검색]] — 관계 확장, 홉별 후보 제한, Cypher 실행 비용과 관리형 구성의 경계
- [x] [[A2A-Kafka-Transport|A2A와 Kafka 전송]] — 사용자 정의 바인딩, 작업 상태, 재전달과 권한 경계
- [x] [[A2A-CLI|A2A CLI]] — 카드 조회, 메시지와 작업 명령, 종료 코드와 작업 결과의 분리, `--exec` 테스트 서버, 코딩 에이전트 스킬
- [x] [[Generative-Product-Image-Workflow|생성형 상품 이미지 워크플로우]] — 마스크와 상품 정합성, GPU 배치 실행과 비동기 추론
- [x] [[Generative-Video-Editing|생성형 영상 편집과 결과 검증]] — 변경 범위, 원본 보존, 장면 연장과 생성 기능의 한계, 세로 숏폼 자동 리프레이밍의 검출과 평활화, Gemini Omni 1.2 Flash의 다중 턴 편집과 해상도별 요금
- [x] [[Talking-Head-Video-Auto-Editing|녹화 영상의 자동 컷 편집과 자막]] — 무음 탐지와 다시 말한 구간 판별, 단어 단위 전사, 한국어 자막 규칙, 렌더러와 소재 라이선스
- [x] [[Agent-Client-Protocol|ACP]] — 에디터와 코딩 에이전트의 메시지, capability와 승인 경계
- [x] [[LLM-Wiki-Knowledge-Compilation|LLM 위키와 지식 합성의 영속화]] — 원문, 위키와 규칙 분리, 판단을 규칙으로 옮겨 생산을 맡기는 1인 기관과 거짓 완료 보고, 자동 갱신의 검증과 보류, 위키와 검색을 함께 쓴 효과의 질문 유형별 차이
- [x] [[Agent-Memory-Retain-Recall-Reflect|에이전트 기억의 저장, 검색과 추론]] — 사실과 믿음의 분리, 검색과 종합 비용, 기억의 층과 세션 밖 정리(dreaming)
- [x] [[Harness-Systems|하네스 시스템 (harness/ 서브폴더) — 하네스 5원칙, 구성요소 비교 실험, 하네스 설계 비교(문맥, 세션, 기억), 런타임 구성도, 게이트 배치, 도입 계단, AI 네이티브 시스템과 조직(ai-native/), 프로덕션 에이전트 아키텍처와 AgentCore 운영, 군집 격리(production/)]]
- [x] [[claude-code|Claude Code 가이드 (claude-code/ 서브폴더) — 학습 트랙(기초, 개발, 비즈니스/도메인, 커스터마이즈) + 레퍼런스(설정/권한, CLAUDE.md와 AGENTS.md 지침 호환, 확장, 운영, 클라우드/보안, 내부 구조)]]
- [x] [[agent|에이전트 심화 (agent/ 서브폴더) — 실행 구조(execution/: 도구 호출 루프, 컨텍스트 예산, 루프 엔지니어링, 그래프 엔지니어링, 선언형 런타임), 업무 시스템 연결(integration/: 친화 API 설계, 데이터 준비, 이메일 인터페이스, 데이터 분석), 코딩 에이전트 도구(coding-tools/: 코드 검색, 스킬, 터미널 작업 공간), 지시 설계(instruction-design/: 스펙 작성, 과잉설계 방지, 코딩 가드레일, 검증 행동, 출력 문체 제약)]]
- [x] [[Context-Hub|컨텍스트 (context/ 서브폴더) — 수요 측 컨텍스트 엔지니어링, 도구 출력 필터링, 공급 측 Context Provider 플랫폼]]
- [x] [[AI-Coding-Agent-Usage-Telemetry|AI 코딩 에이전트 사용량 텔레메트리 (공급자별 transcript 정규화, replay-safe 집계, 활동량과 비용/품질 분리, 개인정보와 보존 경계)]] — 공급자별 기록 정규화, 보조 호출 누락과 agent_summary 추정 비용의 분모, 공급자가 바꾸는 구독 한도 차감률(GPT-6.2 과금 정정과 적립형 초기화)
- [x] [[RAG-Retrieval-Engineering|RAG 검색 엔지니어링 (전체 투입과 검색 선택, 청킹과 청크별 맥락 보강, 하이브리드 검색, 계층적 RAG, 검색 권한, 데이터 수명과 교차 유출 검증)]]
- [x] [[Codex-CLI|Codex CLI (슬래시 명령 카탈로그 — 작업평가 /plan, /review, /diff, 스킬 시스템/시스템 스킬/추천 스킬, AGENTS.md 계층, codex exec 비대화형, 구독 요금과 속도 모드별 사용량, App vs CLI와 휴대폰 원격 연결)]] — 클라우드 비동기 작업의 마찰, Rust 엔진 분리와 데스크톱 제품 형태의 변화
- [x] [[Codex-Agent-Execution-Model|Codex 동작 원리 (Context → Tokenizer → Model → Tool → Verification, ChatGPT 채팅과 문서 수정 비교)]]
- [x] [[MCP|MCP (Model Context Protocol — Host/Client/Server, Tools/Resources/Prompts, RAG와 에이전트 및 Function Calling의 경계, OAuth 권한, annotations와 토큰 및 로컬 실행 경계, A2A)]]
- [x] [[MCP-Security-Boundaries|MCP 보안 경계 (서버 자격 증명과 네 경계, 2026년 MCP 서버 권고, 게이트웨이와 자격 증명 주입, URL 모드 elicitation)]]
- [x] [[MCP-TypeScript-SDK-Upgrade|MCP TypeScript SDK 업그레이드 점검]] — 스키마 식별자 URI 검증, `x-mcp-header` number 인자, `$ref` 루트 출력 위치, Skills 확장
- [x] [[Local-Speech-to-Text|로컬 음성 인식으로 영상 전사하기 (자막 종류와 한계, Whisper와 VAD와 어휘 힌트, Apple Silicon 엔진 비교, 한국어 실측 CER, 클라우드 요금)]]
- [x] [[Realtime-Voice-Architecture|실시간 음성 에이전트 (VAD와 턴 종료 판단, 전이중 대화와 백엔드 위임, 중단과 작업 취소, 응답 지연과 업무 결과 검증)]]
- [x] [[Outbound-Voice-Agent-Scenario-Design|아웃바운드 음성 에이전트의 시나리오 설계]] — 분기 분류와 노드 그래프, 전역 분기, 엔진의 수집 완료 판정, 번복과 끼어들기 처리
- [x] [[Korean-TTS-Training-and-Evaluation|한국어 TTS 학습과 평가]] — 음성 표현과 생성 모델의 병목, LoRA와 전체 미세조정 비교, 내용과 자연스러움 평가
- [x] [[Video-Transcript-Pipeline|영상 전사 파이프라인 구현 (memo 스킬 yt_transcript.py, 자막 우선과 whisper.cpp 폴백, 캐시 키와 안전장치, 설계 결정과 검증 교훈)]]
- [x] [[llm|LLM 원리와 운영 (llm/ 서브폴더) — 학습과 생성(generation-mechanics/: 학습과 조정, 추론과 디코딩, Context와 환각과 에이전트, 설명용 비유와 한계), 워크플로우 패턴(workflow/: 체인과 에이전트, Function Calling, Text-to-SQL, 데이터와 환각 통제, 워크플로 표현식), 선택과 서빙 운영(operations/: 모델 티어 선택/라우팅, 결정 모델, 추론 병목, 프롬프트 캐싱, 게이트웨이, 실패 처리)]]
- [x] [[MCP-Gateway-Architecture|MCP 게이트웨이 설계]] — Registry와 Proxy, 자동 발견과 소유 팀 활성화, 호출자 권한과 응답 필터
- [x] [[Generative-Artifact-Contracts|생성형 시각 산출물의 계약]] — AesCode의 내용과 스타일 분리, Krea 3의 부분 편집과 원본 검수, Anatomy 기계 설명도, 생성형 UI의 렌더러 선택과 샌드박스, A2UI 1.0의 카탈로그 계약과 Express 토큰, GPT Image 2.6의 markup 편집과 SVG, GIF 출력 계약
- [x] [[Generative-Video-Production-Workflow|생성형 영상 제작 워크플로]] — 창작 의도, 후보와 자산 이력, 개인화와 출처 표시
- [x] [[Figma-Design-Agent|Figma 디자인 에이전트와 스킬]] — 파일 안 편집 범위, seat과 대화 공개 범위, 상태 확장, 리뷰와 핸드오프 스킬의 검수
