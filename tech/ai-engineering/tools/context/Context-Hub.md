---
tags: [ai, context, index]
status: index
category: "AI엔지니어링(AIEngineering)"
aliases: ["컨텍스트", "Context Engineering Hub", "컨텍스트 허브"]
---

# 컨텍스트 (Context)

모델이 무엇을 보게 할지 설계하는 층 — 수요 측(윈도우에 무엇을 넣을지), 공급 측(조직 자산을 어떻게 모아 공급할지), 그리고 컨텍스트를 실제로 채우는 도구 출력의 통제. 상위: [[tools|AI 엔지니어링 실천 도구]].

## 목차
- [[Palantir-Foundry|Palantir 운영 온톨로지]] — 데이터, 로직, 행동과 보안의 결합, 개인 지식 온톨로지와 적용 경계
- [x] [[LLMs-Txt|llms.txt 웹 문서 안내]] — v2 형식, 경로와 발견, 생성 도구, 검색 노출과 운영 검증
- [x] [[GitHub-Repository-Context-Tools|GitHub 저장소를 LLM 컨텍스트로 여는 도구]] — Gitingest 전체 텍스트화, GitMCP 문서 조회 MCP, GitDiagram 구조도, github.dev, 비공개 코드의 토큰 경계
- [x] [[Strands-Conversation-State|Strands 대화와 세션 상태]] — 메시지 축약, 영속 저장과 동시 쓰기 제어의 구분
- [x] [[Long-Context-Evaluation|긴 문맥 평가]] — 길이와 위치 민감도, RULER의 한계, RAG와 전체 투입 비교
- [x] [[Agent-Memory-Retain-Recall-Reflect|에이전트 기억의 저장, 검색과 추론]] — 사실과 믿음의 분리, 검색과 종합 평가, 기억 공유와 실행 권한, 기억의 층과 세션 밖 정리
- [x] [[Agent-Memory-Write-and-Consolidation-Failures|에이전트 기억의 쓰기와 정리 실패]] — 추출과 갱신 연산, 단계별 기억 환각, 반복 정리와 맥락 붕괴, 원본 보존과 대체 기반 정정
- [x] [[Ontology-Knowledge-Graph|온톨로지와 지식 그래프]] — 일반 개념, 허용 관계와 식별자, 반영 전 검사, Palantir Foundry Ontology
- [x] [[Tacit-Knowledge-Judgment-Agent|암묵지와 판단 에이전트]] — 기억, 판단 사례와 원칙의 층, 피드백 흡수와 시점 보존, 목적별 분할과 개인 적합성의 한계
- [x] [[Development-Ontology|개인 지식을 개발 판단에 연결하는 온톨로지 (파일 기반 지도, 적용 조건과 첫 파일럿)]]
- [x] [[Context-Engineering|컨텍스트 엔지니어링 (수요 측 — Context Rot, Write/Select/Compress/Isolate, CLAUDE.md 200줄, Hook vs Advisory, 모델 세대와 지시 밀도)]]
- [x] [[Context-Collection-and-Interpretation|컨텍스트 증강의 수집과 해석 분리]] — 자기 교정의 한계, 라우팅, 절차 템플릿과 관점 확장의 계보, Dual RAG와 수집기, 절차, 작성기 구조
- [x] [[Tool-Output-Filtering|도구 출력 필터링 (토큰을 먹는 건 프롬프트가 아니라 도구 출력, 사전 필터링 > 사후 요약, 상태 기반 컨텍스트, 탐색 범위 제한)]]
- [x] [[Agentic-Context-Platform|에이전트 컨텍스트 플랫폼 (출처별 의미 단위, provenance, typed evidence, 충돌과 불확실성 상태)]]
- [x] [[AI-Workflow-Knowledge-Loop|AI 업무와 지식 환류 (멀티레포 분석, 이슈와 PR 추적, 운영 표준과 경험 분리, 현재 환경 대조)]]
- [x] [[Team-Shared-Knowledge-Layer|팀 공유 지식층]] — 담을 것과 링크할 것, 확인한 것만 남기는 기준, Diátaxis 문서 틀, Git 위키와 grep 검색, 세션 시작 훅의 진입 스킬과 red flags, 초안 diff 승인과 worktree 격리, 스킬 자동 호출의 요소별 측정
- [x] [[Ontology-Context-Platform-Implementation|Markdown Vault 온톨로지와 파생 색인 구축 (최소 schema, 수집, 평가와 확장 기준)]]
- [x] [[Ontology-Context-Platform-AI-Runtime|AI가 Vault를 읽는 런타임 (context_lookup, Context Pack, MCP, 검증과 학습 순서)]]
- [x] [[Context-Development-Lifecycle|컨텍스트 개발 수명주기]] — 생성, 평가, 배포와 관찰, 출처와 버전 및 운영 환류, 조직 맥락 문서(회사 두뇌)와 정정 기록
