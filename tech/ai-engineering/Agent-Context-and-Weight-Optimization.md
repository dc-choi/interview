---
tags: [ai, agent, optimization, prompt-optimization, fine-tuning, reinforcement-learning]
status: done
verified_at: 2026-11-30
category: "AI엔지니어링(AIEngineering)"
aliases: ["Context and Weight Optimization", "Prompt vs Weight Optimization", "에이전트의 문맥 최적화와 가중치 최적화"]
---

# 에이전트의 문맥 최적화와 가중치 최적화

LLM 시스템을 데이터와 평가로 개선하는 방법은 두 갈래다. 문맥 최적화는 모델 가중치를 그대로 두고 지시문, few-shot 예시와 모듈별 프롬프트를 바꾼다. 가중치 최적화는 SFT, 강화학습과 증류로 모델 자체를 바꾼다. 어느 쪽이든 의도를 프롬프트 문장으로 다 적는 대신 데이터와 평가 지표로 지정한다는 점이 같다.

## 최적화의 전제

최적화하려면 세 가지가 함께 있어야 한다.

- **시스템**: 모델 호출 하나, 여러 호출을 잇는 워크플로우나 에이전트
- **데이터**: 학습 입력, rollout, 시연, 사람 피드백
- **지표**: 통과율, 정확 일치, LLM 판정, 비용과 지연

지표가 없으면 바꾼 결과가 나아졌는지 판정할 수 없다. 평가 설계는 [[Evaluation-Driven-Development|평가 주도 개발]]에서 다룬다.

### 언제 쓰는가

강의는 모델이 일반 과제를 계속 잘하게 되어도 특정 용도에 맞추는 마지막 단계의 적응(last mile adaptation)은 남는다고 설명한다. 예를 들어 메일에서 일정 날짜를 뽑는 프롬프트를 "날짜와 시각을 추출하라"로만 써도, 실제 의도에는 파싱 가능한 ISO 형식과 여러 일정의 처리 같은 조건이 숨어 있다. 평가 예시가 이 숨은 요구를 담고 있으면 최적화가 그것을 시스템에 넣는다. 수작업으로 조정하기 어려운 다단계 시스템, 큰 모델의 성능을 작은 모델로 옮겨 비용과 지연을 줄이려는 경우, 새 모델이 나올 때마다 같은 평가로 다시 맞추려는 경우도 해당한다.

## 문맥 최적화

### few-shot 부트스트랩

정답 라벨만 있고 추론 과정이 없는 예시에서도 추론이 담긴 시연을 만들 수 있다. DSPy의 `BootstrapFewShot`은 프로그램(또는 지정한 teacher)을 학습 예시에 실행하고 지표를 통과한 trace만 시연으로 남긴다. `BootstrapFewShotWithRandomSearch`는 이를 서로 다른 random seed로 여러 번 반복하고 검증 세트 점수가 가장 높은 후보를 고른다. 기본값에서는 섞어서 부트스트랩한 후보 16개에 zero-shot, 라벨만 쓴 시연, 섞지 않은 부트스트랩의 기준 후보 3개가 더해진다. 검증 세트를 주지 않으면 학습 세트를 검증에도 쓰므로, 선택 점수가 실제 성능보다 높게 나올 수 있다(적용 해석).

### 점수 이력으로 새 지시문 만들기: OPRO

OPRO(ICLR 2024)는 지금까지 시도한 지시문과 점수를 점수 오름차순으로 meta-prompt에 넣고, LLM에게 더 높은 점수를 낼 새 지시문을 쓰게 한다. GSM8K에서 PaLM 2-L을 채점 모델로 두고 PaLM 2-L-IT가 찾은 "Take a deep breath and work on this problem step-by-step."은 80.2%로, "Let's think step by step."의 71.8%보다 높았다. 논문은 사람이 설계한 프롬프트보다 GSM8K에서 최대 8%, Big-Bench Hard에서 최대 50% 높았다고 보고한다.

이 결과는 특정 문구가 일반적으로 좋다는 뜻이 아니다. 최적 프롬프트는 모델마다 다르고, 미리 알 수 없으니 평가로 찾아야 한다는 사례로 읽는다.

### 지시문과 시연을 함께 고르기: MIPROv2

MIPROv2는 EMNLP 2024 논문의 MIPRO를 DSPy에 구현한 최적화기다(논문은 MIPRO와 MIPRO++라는 이름을 쓴다). 세 단계로 동작한다.

1. 부트스트랩으로 시연 후보를 모은다.
2. 데이터셋의 패턴 요약, 프로그램 제어 흐름의 요약, 부트스트랩한 시연, 이전에 평가한 프롬프트와 점수를 근거로 지시문 후보를 만든다.
3. 지시문과 시연의 조합을 Bayesian surrogate 모델(Optuna의 Tree-structured Parzen Estimator)로 탐색한다. 매 반복은 학습 데이터의 mini-batch로 평가하고, 일정 간격으로 평균 점수가 가장 높은 조합을 전체 학습 세트로 다시 평가해 mini-batch의 잡음을 거른다.

Llama-3-8B로 실험한 다단계 프로그램 7개 중 5개에서 기준 최적화기보다 좋았고 정확도 차이는 최대 13%였다.

### 텍스트 피드백의 역전파: TextGrad

TextGrad는 LLM이 쓴 자연어 피드백을 계산 그래프를 따라 앞 단계로 전달해 각 구성요소를 고친다. API는 PyTorch의 문법과 추상화를 따르지만 실제로 미분을 계산하지는 않는다. "gradient"와 "loss"는 텍스트 피드백을 가리키는 비유다.

### 반성과 Pareto 선택: GEPA

GEPA(Genetic-Pareto, ICLR 2026)는 실행 결과를 보고 프롬프트를 고치는 반성형 최적화에 후보 선택 규칙을 더했다.

- **Pareto 선택**: 학습 데이터를 mini-batch용 D_feedback과 Pareto 판정용 D_pareto(DSPy에서는 valset)로 나눈다. D_pareto의 예시마다 모든 후보 중 최고 점수를 기록하고, 적어도 한 예시에서 최고 점수를 낸 후보만 부모 선택 대상으로 남기며 엄격히 지배되는 후보는 뺀다. 다음에 고칠 후보는 각 후보가 1위인 예시 수에 비례한 확률로 뽑는다. 평균 점수 1위 하나만 키우지 않으므로 서로 다른 예시에서 통한 전략이 함께 살아남는다.
- **반성형 변이**: 고른 후보로 D_feedback의 mini-batch를 실행하고, 지표 점수와 텍스트 피드백을 보고 LLM이 새 프롬프트를 제안한다. mini-batch에서 나아졌을 때만 D_pareto 평가를 거쳐 후보 풀에 넣는다.
- **System-aware merge**: 공통 조상에서 갈라진 두 계보에서 각 계보가 조상과 다르게 바꾼 모듈을 가져와 하나로 합친다. 두 계보가 같은 모듈을 바꿨을 때만 후보의 종합 점수로 어느 쪽을 쓸지 정한다.

논문 초록은 GRPO보다 평균 6%, 최대 20% 높으면서 rollout은 최대 35배 적게 썼고, MIPROv2보다 10% 넘게 높았다고 보고한다(AIME-2025에서 +12%). 본문 일부는 최대 19%로 적어 초록과 조금 다르다. 논문의 알고리즘에서 후보 풀 자체는 받아들인 후보를 계속 쌓으며, Pareto로 걸러지는 것은 부모 선택 대상이다. 그래서 선택 대상의 크기는 대개 D_pareto의 예시 수를 따라간다. 강의는 이를 큰 집단의 다양성을 따로 유지하는 일반 유전 알고리즘과의 차이로 설명한다. DSPy의 GEPA는 지표가 점수와 함께 텍스트 피드백을 돌려주면 그것을 쓰고, 피드백이 없으면 점수만 담은 피드백을 쓴다.

## 가중치 최적화

### SFT 증류

강한 교사 모델을 에이전트 과제에 실행해 얻은 trajectory로 학생 모델을 SFT한다. 손실은 다음 토큰 교차 엔트로피다. 교사의 행동을 그대로 따라 하는 off-policy 학습이라, 학생이 실제로 저지를 실수와 그 뒤의 상황은 학습 데이터에 거의 나오지 않는다. 손실과 데이터의 세부는 [[LLM-Post-Training|LLM 사후학습]]에 있다.

### 강화학습: PPO와 GRPO

학생 자신이 과제를 풀게 하고 결과에 보상을 준다. 단위 테스트처럼 검증 가능한 보상이 있으면 유리하고, 그렇지 않으면 학습한 보상 모델이나 LLM 판정기 같은 보상이 필요하다. DeepSeekMath의 GRPO도 학습한 보상 모델을 썼다.

| 항목 | PPO | GRPO |
| --- | --- | --- |
| 메모리에 둘 모델 | 정책, 참조, 보상, 가치(critic) | 정책, 참조, 보상(검증 함수면 모델이 아님) |
| 학습하는 모델 | 정책과 가치 모델 | 정책만 |
| advantage | 토큰별 가치 추정으로 계산(GAE) | 결과 보상(outcome supervision)이면 같은 프롬프트에서 뽑은 출력 묶음(group)의 보상을 평균과 표준편차로 정규화한다. 단계별 보상(process supervision) 변형은 각 토큰의 advantage를 그 토큰 뒤에 끝나는 단계들의 정규화된 보상 합으로 둔다 |
| KL 제약 | 보상에 섞는 구성이 일반적 | 참조 정책과의 KL을 손실에 직접 더함 |

DeepSeekMath 논문은 GRPO가 critic을 없애고 group 점수에서 baseline을 추정해 학습 자원을 크게 줄인다고 설명한다. 예를 들어 코딩 과제를 열두 번 풀어 통과한 테스트 비율이 평균 40%였다면, 70%를 통과한 출력은 평균보다 몇 표준편차 위인지만큼 강화된다. 결과 보상은 출력 전체에 하나만 붙으므로 신호가 희소하다.

### On-policy distillation

학생이 직접 만든 trajectory를 교사가 토큰마다 채점한다. 손실은 학생과 교사의 토큰별 log-probability 차이인 reverse KL이다. 학생의 실제 분포에서 표본을 얻는 점은 강화학습과 같고, 토큰마다 신호가 있다는 점은 SFT와 같다.

| 방식 | 표본의 출처 | 신호 밀도 |
| --- | --- | --- |
| SFT | 교사(off-policy) | 토큰마다 |
| 강화학습 | 학생(on-policy) | 출력마다 하나 |
| On-policy distillation | 학생(on-policy) | 토큰마다 |

Thinking Machines의 설명은 체스에 빗댄다. SFT는 고수의 대국을 구경하는 것, 강화학습은 코치 없이 두는 것, on-policy distillation은 내 수 하나하나를 코치가 평가하는 것이다. 교사의 log-probability를 계산할 수 있어야 하므로 출력 텍스트만 주는 API 모델은 이 방식의 교사로 쓸 수 없다.

같은 글이 인용한 Qwen3 기술 보고서 수치(AIME'24)는 off-policy 증류 55.0%, 여기에 강화학습 67.6%(17,920 GPU 시간), 대신 on-policy distillation 74.4%(1,800 GPU 시간)였다. 글의 자체 실험(학생 Qwen3-8B-Base)에서는 SFT-400K 초기화 60%에서 on-policy distillation으로 70%에 이르렀다. 본문은 교사를 Qwen3-32B로 적지만 각주는 실제로는 조금 더 나은 Qwen3-8B를 교사로 썼고 비용은 32B 교사 기준으로 셌다고 밝힌다. 비용 비교의 기준은 SFT 데이터를 2M까지 늘려 같은 점수에 간다고 외삽한 경우이며, SFT 데이터가 이미 있다고 보면 약 9배, 교사의 표본 생성 비용까지 포함하면 약 30배 저렴했다고 추정한다. 2025-10-27 글이며 2026년 6월 갱신에서 두 Qwen3 모델은 해당 학습 서비스에서 내려갔다고 적혀 있다.

## 함께 쓰기와 선택

BetterTogether(EMNLP 2024)는 프롬프트 최적화와 가중치 미세조정을 번갈아 적용하면 가중치만 최적화한 경우보다 최대 60%, 프롬프트만 최적화한 경우보다 최대 6% 높았다고 보고한다(언어 모델과 과제 평균). 프롬프트, 가중치, 다시 프롬프트 순서를 기본 알고리즘으로 두지만 다른 순서도 시험했고, 모든 설정에서 이기는 단일 순서는 없었다.

강의가 제시하는 선택 기준은 다음과 같다.

| 문맥 최적화를 고르는 경우 | 가중치 최적화를 고르는 경우 |
| --- | --- |
| 쓰려는 강한 모델이 API로만 제공되고 미세조정을 지원하지 않는다 | 작은 모델이 프롬프트 변화에 잘 반응하지 않아 문맥 최적화가 통하지 않는다 |
| 시스템이 자주 바뀌어 매일처럼 다시 최적화해야 한다 | 강한 교사가 있고 더 싸고 빠른 학생 모델이 필요하다 |
| rollout 한 번의 환경 비용이 커서 표본 효율이 중요하다 | 최적화를 거듭할수록 프롬프트가 길어져 문맥 비용이 커진다 |

가중치 최적화는 데이터를 많이 요구하지만 많은 예시를 흡수할 수 있고, 문맥 최적화는 적은 rollout으로 빨리 개선된다. 이 비교는 GEPA 논문의 rollout 대비 점수 곡선과 강의의 정리를 묶은 것이며, 특정 과제에서 어느 쪽이 나은지는 같은 평가로 둘 다 시험해 정한다(적용 해석).

에이전트가 자기 하네스 코드를 고쳐 점수를 올리는 방식(Darwin Gödel Machine 등)도 최적화의 한 형태다. 이 경우 문제 해결 능력의 개선과 채점 과정의 변경을 구분해야 하며, 자세한 내용은 [[Harness-Component-Evaluation|하네스 구성요소 평가]]에 있다.

## 운영 체크포인트

- 최적화 전에 시스템, 데이터, 지표 세 가지가 모두 있는지 확인한다. 검증 세트를 학습 세트와 분리한다.
- 지표가 의도를 충분히 담는지 본다. 최종 답만 채점하면 틀린 추론으로 맞힌 시연도 남을 수 있다. 추론의 타당성이 중요하면 그것을 지표에 넣는다.
- API 모델의 비결정성 때문에 같은 프롬프트도 점수가 흔들린다. 후보를 비교할 때 여러 번 실행해 분산을 본다.
- 모델을 바꾸면 이전에 최적화한 프롬프트를 그대로 믿지 않고 같은 평가로 다시 최적화하거나 확인한다.
- On-policy distillation을 검토할 때는 교사의 log-probability 접근 가능 여부를 먼저 확인한다.

## 출처

- [Stanford Online, CS329Z Engineering AI Agents, Lecture 9 Optimizing AI Agents: Prompts vs. Weights](https://www.youtube.com/watch?v=e_m99aR7_3Q)
- [Large Language Models as Optimizers — arXiv](https://arxiv.org/abs/2309.03409) — 2026-11-30 표 1의 채점과 최적화 모델, 80.2%와 71.8%, meta-prompt의 오름차순 정렬 대조
- [Optimizing Instructions and Demonstrations for Multi-Stage Language Model Programs — arXiv](https://arxiv.org/abs/2406.11695) — 2026-11-30 세 단계, 근거 네 가지, TPE와 mini-batch 평가, 7개 중 5개와 최대 13% 대조
- [TextGrad: Automatic Differentiation via Text — arXiv](https://arxiv.org/abs/2406.07496) — 2026-11-30 초록의 텍스트 피드백 역전파와 PyTorch 문법 대조
- [GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning — arXiv](https://arxiv.org/abs/2507.19457) — 2026-11-30 초록 수치, 3.1절 Pareto 선택, ICLR 2026 표기 대조. merge 세부는 부록 요약으로만 확인
- [DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models — arXiv](https://arxiv.org/abs/2402.03300) — 2026-11-30 critic 제거와 group baseline 대조. advantage 정규화와 KL 위치는 4.1절 요약으로 확인
- [On-Policy Distillation — Thinking Machines](https://thinkingmachines.ai/blog/on-policy-distillation/) — 2026-11-30 reverse KL 정의, 비용 비교, Qwen3 인용 수치와 2026년 6월 갱신 대조
- [Fine-Tuning and Prompt Optimization: Two Great Steps that Work Better Together — arXiv](https://arxiv.org/abs/2407.10930) — 2026-11-30 최대 60%와 6%, 순서별 비교 대조
- [DSPy, Choosing an optimizer](https://dspy.ai/current/diving-deeper/choosing-an-optimizer/)
- [DSPy, BootstrapFewShotWithRandomSearch](https://dspy.ai/current/api/optimizers/BootstrapFewShotWithRandomSearch/)
- [DSPy, GEPA](https://dspy.ai/current/api/optimizers/GEPA/overview/)

## 관련 문서

- [[Evaluation-Driven-Development|평가 주도 개발]]
- [[LLM-Post-Training|LLM 사후학습]]
- [[Reasoning-Model-Test-Time-Compute|추론 모델의 사고 길이]]
- [[Task-Specific-Small-Models|작은 특화 모델]]
- [[Harness-Component-Evaluation|하네스 구성요소 평가]]
- [[Agent-in-the-Loop-Optimizer|학습 중 옵티마이저를 고치는 에이전트]]
