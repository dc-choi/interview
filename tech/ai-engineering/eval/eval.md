---
tags: [ai, index]
status: index
category: "AI엔지니어링(AIEngineering)"
aliases: ["LLM 평가, 신뢰성", "LLM Eval & Reliability"]
---

# AI 모델 평가, 신뢰성, 캘리브레이션

LLM 출력의 평가와 모른다고 말하는 능력, 비전 모델의 합성 데이터와 관측 피드백을 다룬다. 평가 철학에서 시작해 개발 프로세스(EDD), 채점 장치(루브릭과 게이트, LLM 판정기), 데이터셋과 배포 관문, 배포 뒤 서빙 모델 감시로 내려간다. 상위: [[AI엔지니어링(AIEngineering)|AI 시대 엔지니어링]].

## 목차

- [x] [[Route-Travel-Time-Prediction|경로 선택과 통행시간 예측 평가]] — 계산 지연, ETA 오차와 실제 주행, 추천 채택 뒤 경로 집중의 구분

- [x] [[ML-Proxy-Discrimination|대리변수와 모델 공정성]] — 민감 속성 제외의 한계, 집단별 평가 기준과 적용 순서
- [x] [[Credit-Decision-Model-Explanation|신용 심사 모델의 결정 설명과 재현성]] — 결정 경로 고정, 실제 요인에서 뽑는 거절 사유, 미국 ECOA와 Regulation B 통지 요건과 철회된 CFPB 지침, 승인 확대와 손실 비교의 조건, 트랜스포머 기반 심사 모델 사례
- [x] [[Crowdsourced-Human-Evaluation|크라우드소싱 사람 평가]] — 평가자 자격과 응답 검수, 주의력 검사와 Mechanical Turk 종료
- [x] [[AI-Consciousness-Evidence|AI 의식의 증거]] — 자기보고와 행동, 내부 구조 지표와 기능 검증의 구분, 계산적 기능주의에 대한 생물학적 자연주의의 반론
- [x] [[Benchmark-Coverage-and-Workplace-Performance|벤치마크 평가 범위와 업무 성과]] — 업무 과업 매핑, AAII v5 구성 변경과 비공개 평가, 날짜와 제공 상태의 비교, 새 버전의 제3자 점수 하락을 읽는 조건(SimpleBench의 9명 사람 기준선, 이름에 없는 추론 강도와 출력 토큰, 문항 수의 오차, Agent Duel 자료의 추론 토큰 감소), 변형 과제로 본 일반화와 숨은 테스트 추정, 느린 에이전트 실행의 단계당 시간과 단계 수 분해
- [x] [[LLM-Default-Answer-Convergence|LLM 기본 답 쏠림과 응답 다양성]] — 한 대화 안과 새 대화 사이의 다양성, 최빈 답 비율과 분모, 사후학습 첫 단계에서 좁아지는 분포, 지어낸 값의 확산, 모델이 쓴 난수와 비밀번호의 편향, 사용자 맥락으로 비키기와 조건 민감도 평가, 자기 묘사 질문의 계열별 기본 답과 맥락 의존
- [x] [[LLM-Perplexity-and-Benchmarks|perplexity와 객관식 벤치마크 채점]] — perplexity의 정의, 범위와 비교 조건, 교차 엔트로피의 하한, 사후학습 뒤의 보정 저하, MMLU 채점 구현에 따른 점수 차, n-gram 겹침과 순서 교환 오염 검사
- [x] [[Synthetic-Vision-Data-Evaluation|합성 비전 데이터 평가]] — 생성과 인식 모델의 분리, 라벨 검수와 실제 데이터 평가
- [x] [[Model-Feedback-Loop-and-Validation|모델 피드백 루프와 검증]] — 실험 결과 환류, shadow 비교와 실제 행동의 구분
- [x] [[LLM-Sycophancy-Evaluation|LLM 아첨 편향 평가]] — 정답 훼손, 정정 수용과 선호만 바꾼 쌍 비교
- [x] [[Review-Moderation-Pipeline|리뷰 검수 자동화]] — 정책별 판정, 정밀도와 재현율, 사람 재검토와 결과 버전
- [x] [[LLM-Eval-Strategy|LLM 평가 전략 (Pass@k, 성능 비고정성, Multi-gate 데이터 품질, CSAT vs 사실정확도, 에이전트 과업 완료)]]
- [x] [[LLM-Abstention|LLM Abstention (모른다고 말하는 능력, 정확도와 독립, AbstentionBench의 세 결과, 이진 채점이 추측을 보상, 확신 목표와 behavioral calibration, 과잉 거부, needs_review, alignment 재설계, 모호함을 알아채는 것과 묻는 것의 차이, Claude Code의 확인 요청 분석)]]
- [x] [[LLM-Hallucination-Verification|LLM 환각 유형과 검증 (사실성과 충실성 두 축, 사전학습과 채점의 원인, Chain-of-Verification 변형과 한계, 설명은 증거가 아니다, 행동 주장과 실행 기록, 규칙은 코드로, 인용의 존재와 적용과 지지 검사, 평가 사례)]]
- [x] [[LLM-Statistical-Citation-Verification|AI 인용과 통계의 원출처 검증]] — 숫자와 분모, 재인용 경로, 위키백과 정리와 탐지 한계
- [x] [[LLM-App-Three-Gulfs|LLM 애플리케이션의 세 간극]] — 이해, 명세, 일반화 간극, 명세 실패와 일반화 실패의 구분, 분석, 측정, 개선 루프, 분석을 시작하는 실무 기준(trace 수와 포화, 첫 실패 주석, 차원 조합 합성 입력, 코드 검사 우선, 전이 실패 행렬), 사용자가 간극을 메우는 정도
- [x] [[Evaluation-Driven-Development|평가 주도 개발 EDD (Generator와 Evaluator 두 축, Eval과 테스트의 차이, 성숙도 Lv.0에서 Lv.5, 하네스 부품의 승격, 회귀와 이행과 품질 순서, 실행 기록과 최종 결과 대조, GEPA 개선 후보 평가)]]
- [x] [[Eval-Rubric-and-Score-Gate|루브릭과 점수 게이트 (채점기 3종, 결정론과 LLM-as-Judge와 사람의 3층, 규칙의 결정론 번역, 거부권 배점, 미달 항목 루프와 3중 안전장치, 실행 불가 판정과 중단 출구, 완료 선언 차단과 fail-closed, 점수 의심 순서)]]
- [x] [[Eval-LLM-Judge|LLM 판정기 LLM-as-a-Judge (참조 기반 지표의 한계, 판정 입력과 출력, 판정 방식 넷, 위치와 장황함과 자기 선호 편향, 사람 라벨 교정과 kappa, 판정기 교체와 grader hacking)]]
- [x] [[Eval-Golden-Set-and-Deploy-Gates|골든셋과 배포 관문 (프롬프트와 Eval의 앞뒷면, 실패 20~50건으로 시작, 문항 구성과 홀드아웃, 베이스라인과 표류, 문항 수의 표본 오차와 부트스트랩, 슬라이스와 심슨의 역설, 배포 세 관문과 카나리, 가드레일 회귀, promptfoo, 안티패턴 5)]]
- [x] [[Reproducible-LLM-Eval-and-Micro-Patches|재현 가능한 LLM 평가와 작은 모델 패치]] — aleatoric과 epistemic 불확실성, 참조 답과 판정 점수의 표본 단위 캐시와 그 한계, 판정기를 바꿔도 유지되는 차이, 공유 adapter 위의 micro adapter 패치와 관문, 패치 결합, 재학습, 내리기와 재검증, 운영 경로 전체 테스트와 테스트 묶음 선택
- [x] [[Eval-Model-Drift-Monitoring|서빙 모델 드리프트 감시 (같은 이름 아래 바뀌는 네 층, 스냅샷 고정이 막는 것과 못 막는 것, 동결 기준점과 정답률, 토큰, 비용의 분리 판정, 반복과 연속 확인 경보, 공개 추적 보드 읽는 법, 경보 시 원인 분리 순서)]]
- [x] [[Operational-Agent-Replay-Evaluation|운영 에이전트의 피드백 기반 평가와 리플레이]] — 운영 댓글을 정답으로 쓰는 현황 집계, 사람이 확인한 원인으로 묶는 정확도, 알람 시점으로 되돌린 반복 재실행, 회귀, 개선, 진화의 구분, 그 시점에 적절했던 동작을 기준으로 한 판정, 원문의 대상, 피드백, 기준 분리
- [x] [[Responsible-AI-Lens|책임 있는 AI 설계 검토 (AWS Responsible AI Lens)]] — 열 가지 차원과 여덟 초점 영역, 좁은 사용 사례, 위험 매트릭스, 예/아니오 출시 기준과 결정의 신뢰도, 답변과 행동의 위험 차이, 실존 인물 이미지 생성과 안전 홍보에 대한 주 법무장관 소송 사례
- [x] [[Agent-Eval-Task-Design|에이전트 평가 과제 설계]] — Terminal-Bench와 Harbor의 과제 폴더(지시문, 환경, 참조 풀이, 검증기), 지시와 검증의 일대일 대응, 거짓 양성과 거짓 음성, 보상 해킹과 별도 검증 환경, oracle과 공개 전 품질 검사, 재채점과 재실행의 구분
- [x] [[Agent-Recovery-Evaluation|에이전트 복구 평가]] — 같은 상태에서 가른 복구와 무복구 갈래, 구제와 훼손 4분류, 순효과, 훼손 가중 개입 규칙
- [x] [[AI-Research-Innovation-Evaluation|AI 연구와 알고리듬 혁신 평가]] — InnovationEval의 기준선, 계산 예산과 연구 신규성, 연구 에이전트 산출물의 주장 원장, 단계별 재검증과 적대적 검토, 이론물리 미해결 문제 사례의 사람 역할, 선택 효과와 공개 범위, 1808년 스케치북 귀속 사례의 1차 사료 대조
- [x] [[Neural-Circuit-Interpretability|뉴런과 회로 해석]] — 원래 좌표 해석 가설, 관찰과 인과 개입의 구분
- [x] [[AI-Assisted-Mathematical-Research|AI 보조 수학 연구]] — 과업 분해, 형식 증명과 명제의 의미, 리만 가설 형식화의 재검사와 짧게 다시 쓴 판, 독립 사고와 공동체의 이해
- [x] [[AI-Alignment-and-Control|AI 목표 정렬과 행동 통제]] — 능력과 목표, 평가와 배포, 은밀한 저성능과 작업 용도 안내만 바꾼 예비 실험, 자기 개선의 연속선과 대기 기간 제안, 학습 보류, 차등적 기술 발전과 조건부 위험
- [x] [[Adversarial-Policies|적대적 정책]] — 바둑 AI 순환 공격, 평균 성능과 최악 성능, 새 공격자를 견디지 못한 세 방어
