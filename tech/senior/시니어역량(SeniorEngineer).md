---
tags: [senior, leadership]
status: index
category: "시니어역량(SeniorEngineer)"
aliases: ["시니어역량(SeniorEngineer)", "Senior Engineer Capabilities"]
---

# 시니어역량(SeniorEngineer)

## 목차

- [[tech/senior/outcomes/성과(Outcomes)|성과 정의와 측정 (Outcomes)]] — 비즈니스 임팩트, 안정성, 생산성, 트레이드오프, 토스 평가 기준, OKR
- [[tech/senior/decision-making/의사결정(DecisionMaking)|의사결정과 리더십 (Decision Making)]] — 기술 의사결정, 데이터 기반, RFC, One-Way Door, 아키텍처 결정
- [[tech/senior/communication/커뮤니케이션(Communication)|커뮤니케이션 (Communication)]] — 멘토링, 채용, Competent 판별, 기여 문화, 메일 접수와 처리 순서
- [[tech/senior/code-review/코드리뷰(CodeReview)|코드 리뷰 (Code Review)]] — 주 목적(유지보수성 검증), 리뷰 문화, 리뷰어 자세, Pn룰, 불변조건과 실패 경로의 추론, Linus의 법칙과 리뷰 훈련
- [[tech/senior/design/설계(SeniorDesign)|설계 (Design)]] — 시스템 설계 인터뷰, 포용 디자인

## 추가 학습 체크리스트
- [x] [[Technical-Terminology|기술 용어 설명]] — 의미를 보존하는 쉬운 표현, 원어 검색과 적용 범위
- [x] [[Product-Design-Workflow-and-Handoff-Organization#직군 통합은 인계 대기를 줄이는 작은 실험으로 시작한다|직군 통합의 지원 조건과 평가]] — 작은 제품 과제, 동료 검토, 운영 문서, 완료량과 계획 신뢰도 구분, 구현이 빨라진 뒤의 왕복 대기와 프로덕트 빌더
- [x] [[Product-Design-Workflow-and-Handoff-Organization#디자인 엔지니어: 디자인과 구현 사이의 문제를 소유한다|디자인 엔지니어의 역할과 책임]] — 경험 기준, 구현, 재사용 패턴과 채택 지원, 결과물별 결정권
- [x] [[Failure-Tolerant-Culture#침묵을 해석하고 발언을 요청하는 방법|심리적 안전과 발언 요청]] — 침묵과 동의 구분, 리더의 오류 가능성 인정, 품질 책임과 안전감의 병행
- [x] [[Senior-Retention-Signals|시니어 유지와 조직 상태 점검]] — 행동 지표의 해석 한계, 피드백 공유 범위, 기술 부채 개선 예산과 효과 확인
- [x] [[RFC-Writing#작성 범위는 오판 비용으로 정한다|설계 문서의 작성 범위]] — 되돌리기 어려운 결정에 검토 집중, 미해결 쟁점의 다음 행동과 결정 근거 보존
- [x] [[Debugging-Principles#다른 사람이 재현할 수 있는 버그 보고|재현 가능한 버그 보고]] — 재현 절차, 기대 결과와 실제 결과 분리, 관측과 추측 구분
- [x] [[Debugging-Principles#설명하지 못한 해결을 끝으로 보지 않는다|설명하지 못한 해결을 끝으로 보지 않기]] — 예상 밖 동작을 단서로 보기, AI가 준 수정의 이유와 다시 실패할 조건 기록, 깊게 추적한 경험이 직관이 되는 사례
- [x] [[Software-Productivity-Measurement#토큰 사용량과 성과를 분리한다|토큰 사용량과 성과 평가]] — 사용 사례별 관측, 채택된 변경당 비용과 검토 부담, 활동 지표를 생산성 척도로 쓰는 일의 경고
- [x] [[Code-Review-AI-Agent-Operations#사람 리뷰 없이 병합하면 사고를 리뷰어의 검사 항목으로 되돌린다|사람 리뷰 없는 병합과 사고 반영]] — 자동 리뷰만으로 병합하는 조건, 실패 유형의 리뷰어 반영, 되돌리기 어려운 경로의 예외
- [x] [[Leadership-Inversion#감당하기 어려운 자리에 오른 리더가 지키려는 것|피터의 법칙 이후의 리더]] — 궂은일과 상급자 축출, 모호함과 분주함, 돌아갈 길의 설계
- [x] [[Tech-Decision#에이전트가 제안한 의존성도 기술 결정이다|에이전트의 기술 선택 검토]] — 기존 스택 대안, 운영과 제거 비용, 결정 간 충돌과 요금제 한도 대조, 선택 빈도 실험의 한계
- [x] [[Tech-Decision#에이전트가 직접 쓸 코드를 줄이는 쪽으로 스택을 고른다|에이전트가 쓸 코드를 줄이는 스택 선택]] — 정해 둔 부품과 관리형 서비스, 지시 파일의 강제력 한계, AI 코드 품질 자료의 경계
- [x] [[Software-Productivity-Measurement#AI 도구 설문을 생산성 근거로 읽는 법|AI 도구 설문 해석]] — 사용과 사용 계획, 신뢰, 자기보고 생산성과 실측 결과 구분
- [x] [[Business-Impact#결정 전에 선택지를 금액으로 환산한다|결정 전 선택지의 금액 환산]] — 다툴 만한 차이 확인, 두 선택지의 최선과 최악, 설명할 수 있는 추정치, 큰 고객 전용 기능의 반복 유지보수 비용
- [x] [[Incident-Commander|장애 대응 리딩 (Incident Commander)]] — 기존 보강: [[Incident-Runbook|장애 절차와 에스컬레이션]], [[Incident-Recovery-Prevention|복구와 포스트모템]]
- [x] [[People-Leadership|멘토링 (1:1, 질문형 코칭, 위임과 안전망, 성장 과제, 온보딩)]] — 기술적 조언과 자율성, 갈등의 사실 확인과 문제 제기 경로
- [x] [[Cross-Team-Communication|Cross-Team Communication]] — 기존 보강: [[Cross-Functional-Product-Collaboration|직군 간 프로덕트 협업]], [[Tech-Spec-Writing-Review-Process|의존 팀 테크스펙 리뷰]]

## 현장사례
- [[Why-Architecture-Matters|아키텍처의 중요성]] — 경제적 관점, Design Stamina Hypothesis
- [[Tidy-First|Tidy First: 코드 정리]] — B/S 구분, 기술 부채 청산
- [[Growth-Principles|성장의 7가지 원칙]] — 반복, 실전, 회고, 실험, 습관화, 소셜화
- [[Karrot-Realestate-Seminar|당근 부동산 팀 문화]] — 가설→실행→분석→레슨런 사이클
- [[TS-Backend-Meetup-1#스타트업 주니어 개발자의 생존기|스타트업 생존기]] — 사수 없이 성장, AI 시대 생존 전략
- [[Large-Scale-Traffic-Experience|'대규모 트래픽 경험'이라는 환상]] — 체계 없는 환경에서 인프라 떠맡은 주니어의 성장 궤적
- [[Death-Of-Agile|애자일의 죽음]] — 빅테크의 스크럼 폐기, 팀 성숙도별 방법론 선택
