---
tags: [ai, llm, transformer, architecture, residual-connection, training-efficiency]
status: done
category: "AI엔지니어링(AIEngineering)"
aliases: ["Transformer Residual Connections", "트랜스포머 잔차 연결", "DeepCrossAttention", "DCA", "Attention Residuals", "Hyper-Connections", "mHC"]
---

# 트랜스포머 잔차 연결 — 고정 덧셈에서 층별 선택으로

잔차 연결(residual connection)은 층의 입력을 그 층의 출력에 더해 다음 층으로 넘기는 경로다. 수십에서 수백 개 층을 지나며 학습 신호가 약해지는 기울기 소실을 줄이고, 원래 정보가 지나갈 길을 남긴다. 트랜스포머는 attention과 FFN 블록마다 이 덧셈을 둔다([[LLM-Generation-Mechanics-Decoding|추론과 디코딩의 Transformer Block]]). 표준 잔차 연결은 앞선 층들의 출력을 같은 비중으로 계속 더한다. 이 문서는 그 고정 덧셈을 층과 토큰마다 고르는 방식으로 바꾸는 변형들과 그 대가를 다룬다. 상위: [[LLM-Generation-Mechanics|LLM 동작 원리]].

## 고정 덧셈이 남기는 문제

- **장점:** 원소별 덧셈은 싸고, 층을 지나도 입력을 그대로 넘기는 항등 사상(identity mapping)이 유지돼 깊은 학습이 안정적이다. 아래 변형은 이 안정성을 지키면서 선택성을 더하려는 시도다.
- **희석:** 잔차 흐름(residual stream)에 모든 앞 층의 출력이 같은 비중으로 쌓이면 초기 층의 세밀한 특징이 흐려져 뒤에서 골라 쓰기 어렵고, 필요한 특징을 다시 계산하느라 학습 효율도 떨어진다는 것이 DeepCrossAttention 연구의 진단이다.
- **크기 증가:** 균일한 누적이 깊이에 따라 은닉 상태를 통제 없이 키운다는 진단(PreNorm 희석)도 있다(Attention Residuals 연구).

## 변형은 무엇을 고르게 하나

| 방식 | 바꾸는 것 | 대가와 한계 |
|---|---|---|
| Hyper-Connections | 잔차 흐름을 여러 병렬 채널로 넓히고 연결을 다양하게 학습한다 | 제약 없는 혼합이 항등 사상을 깨 신호를 키우거나 줄이고, 큰 규모에서 학습이 불안정해질 수 있다. 메모리도 더 든다 |
| mHC (2025-12 arXiv) | Hyper-Connections의 연결 공간을 특정 다양체로 투영해 항등 사상을 되살린다. Google 블로그는 Sinkhorn-Knopp 알고리즘으로 혼합 행렬을 이중 확률 행렬로 제한한다고 설명한다 | 효율을 위한 인프라 최적화를 함께 요구한다 |
| Attention Residuals (Moonshot AI의 Kimi Team, 2026-03) | 앞 층 출력들에 softmax attention을 걸어 입력에 따라 다른 가중치로 섞는다. Block AttnRes는 층을 블록으로 묶어 블록 단위 표현에만 attention한다 | 전체 층을 보면 메모리와 통신이 커서 블록 변형으로 줄인다. 48B 전체(활성 3B) MoE에서 평가한 모든 과제가 나아졌다고 보고했다 |
| DeepCrossAttention (Google, 2025-02 공개) | 블록마다 입력에 따라 달라지는 층 혼합 세 개를 두어 attention 모듈의 Q, K, V 입력을 앞 층 출력들의 서로 다른 조합으로 만든다. attention 계산 자체는 바꾸지 않는다 | 추가 파라미터는 무시할 만하지만 논문 표 1에서 초당 처리하는 배치 수가 트랜스포머보다 적었다 |

### DeepCrossAttention의 구조

2025-02 arXiv 논문(2025-07 v2) 본문과 2026-11-23 Google Research 블로그 기준이다. 수치는 연구진의 보고다.

- **층 혼합(GRN):** 앞선 층 출력의 스택을 학습한 가중치로 합친다. 논문은 모든 차원에 같은 가중치를 쓰는 GRN-v1(DenseFormer가 다룬 설정), 차원마다 가중치를 두는 GRN-v2, 그 가중치에 입력에 따라 달라지는 항을 더한 GRN-v3으로 단계를 나누고, DCA는 GRN-v3을 쓴다. 블로그는 이를 학습되는 고정 기본값과 입력에 따른 투영을 합친 토큰별 혼합으로 설명하고, 토큰 문맥에 따라 층을 순서대로만 쓰는 처리부터 완전 병렬 처리까지 옮겨 갈 수 있다고 적는다.
- **Q, K, V를 따로 섞는다(깊이 방향 교차 어텐션):** 각 디코더 블록에 독립된 GRN 세 개를 두고, 같은 층 출력 스택에서 attention 모듈의 query, key, value 입력을 각각 만든다. 논문은 DCA가 attention 계산 자체는 바꾸지 않는다고 적으므로 attention은 보통처럼 토큰 위치 사이에서 계산된다고 읽는다. 블로그는 표준 attention이 토큰 사이에서, DCA는 층의 깊이 방향으로 작동한다고 대비해 표현이 다르다. 이 문서는 Q, K, V가 서로 다른 깊이의 조합에서 온다는 뜻으로 읽고 논문의 정의를 따른다(이 문서의 판단).
- **k-DCA:** 깊은 모델에서는 층 출력 스택이 메모리와 연산을 크게 늘릴 수 있어, 첫 층과 마지막 k개 층의 출력만 스택에 따로 두고 사이 층은 보통의 잔차 덧셈으로 합친다.

### 보고한 결과

- **같은 품질에 드는 시간과 스텝:** 논문 표 1(LM1B, 24층)에서 표준 트랜스포머의 최종 perplexity(15.14)에 닿는 시간은 1-DCA와 2-DCA가 트랜스포머의 0.33배로 가장 짧았고(초록의 최대 3배 빠름), 4~24-DCA는 0.37~0.47배였다. 같은 표의 처리량은 트랜스포머가 초당 8.14배치, 2-DCA가 5.39배치라 스텝 하나가 더 오래 걸린다. 두 값으로 계산하면 2-DCA가 그 perplexity에 닿기까지 쓴 스텝은 트랜스포머의 약 22%다(0.33 × 5.39 / 8.14, 이 문서의 계산). 블로그는 C4와 LM1B에서 최대 5분의 1의 스텝으로 같은 성능에 닿았다고 적고, 합성 실험과 이미지 분류도 평가했다고 적지만 이미지 결과는 싣지 않았다.
- **같은 예산의 비교:** 파라미터와 학습 예산을 맞추면 LAUREL-PA, 1x1-DenseFormer와 Hyper-Connections보다 perplexity가 낮았다.
- **k와 깊이:** 표 1의 최종 perplexity는 DCA가 14.35~14.50으로 트랜스포머(15.14)보다 낮았고, 16-DCA와 24-DCA가 14.35로 가장 낮았지만 처리량도 초당 3.86, 3.72배치로 가장 낮았다. 논문은 30층 DCA가 42층 트랜스포머보다 perplexity가 낮았다고 적고, 블로그는 이를 perplexity 14 미만 기준의 깊이와 파라미터 29% 감소로 설명한다.
- **비용:** 추가 파라미터는 무시할 만하다(논문 표 5의 예는 49.65M 대 49.73M, 블로그는 전체의 0.2% 미만). 블로그는 층별 표현을 섞지 않고 그대로 넘겨 메모리 대역폭 요구가 는다고 적는다. 블로그의 다른 문장은 원 논문이 같거나 나은 학습 성능에서 필요한 파라미터를 최대 30~40% 줄인다고 적어, 0.2%(추가분)와 29%(깊이 감소)와는 다른 기준의 수치다.
- **이미 학습한 모델에 붙이기:** 블로그는 표준 잔차 네트워크와 똑같이 동작하도록 초기화할 수 있어 처음부터 다시 학습하지 않아도 된다고 적는다. 논문 표 4(LM1B, 6층)에서 50만 스텝 학습한 트랜스포머에 DCA를 붙여 6만 스텝을 더 학습하자 perplexity가 0.19 내려갔고, 기존 구조로 계속 학습한 경우는 0.02였다.

## 읽을 때의 경계

- **규모:** 결과는 C4와 LM1B 언어 모델링 실험에서 나왔다. 수천억 파라미터 규모의 학습에서 같은 배율이 나는지는 이 자료로 알 수 없다. 스케일링 곡선을 바꾸는 주장은 [[LLM-Scaling-Laws#읽을 때의 경계|스케일링 법칙의 경계]]처럼 측정한 범위 안에서 읽는다.
- **스텝과 시간:** DCA는 초당 처리하는 스텝 수가 적어(스텝 하나가 더 오래 걸려) 시간 절감이 스텝 절감보다 작다. 표 1에서 2-DCA의 처리량은 트랜스포머의 약 66%였다. 관련 설명으로 논문은 층 출력 스택이 깊은 모델에서 메모리와 연산 부담을 크게 늘릴 수 있다고 적고(k-DCA를 둔 이유), 블로그는 메모리 대역폭 요구가 는다고 적는다. 표 1의 처리량 차이를 어느 쪽이 얼마나 만드는지는 나눠 재지 않았다. 블로그의 최대 5분의 1(스텝)과 초록의 최대 3배(시간)는 실험과 기준이 다를 수 있는 최댓값이므로 서로 나눠 스텝당 비용을 계산하지 않고, 같은 표의 시간과 처리량으로 비교한다. 학습 시간 비교는 같은 하드웨어의 MFU와 함께 본다([[LLM-Training-Throughput|LLM 학습 처리량]]).
- **채택 주장:** Google 블로그는 Thinking Machines의 Inkling 2가 Attention Residuals와 DCA의 Q/K/V 분리를 함께 채택했다고 적는다. vLLM의 실행 안내는 Inkling 2 Small이 하위 층마다 학습된 질의 하나로 토큰 임베딩과 앞선 6층 블록들의 출력을 섞는 블록 attention residual을 쓴다고 설명해 블록 단위 선택은 확인되지만, DCA식 Q/K/V 분리는 확인한 자료에 없었다. 층을 반복하는 같은 계열 모델의 게이트는 [[Latent-Reasoning#다른 경로: 층을 반복해 토큰당 계산을 늘린다|잠재 추론]]에 있다.
- **발표 주체:** DCA 수치는 연구를 낸 Google의 보고이고, 비교 방식들도 각자 자기 실험으로 우위를 보고했다. 같은 설정에서 모두를 다시 비교한 독립 결과는 확인하지 못했다.

## 이해 점검

1. 표준 잔차 연결이 깊은 학습을 안정시키는 이유와, 같은 비중으로 더하는 구조가 남기는 문제는 무엇인가?
2. Hyper-Connections가 불안정해지는 이유와 mHC가 그것을 되돌리는 방법은 무엇인가?
3. 같은 perplexity에 닿는 데 2-DCA의 학습 시간은 0.33배인데 쓴 스텝은 그보다 더 적은 이유를 표 1의 처리량으로 설명할 수 있는가?
4. 이미 학습한 모델에 구조를 바꿔 붙일 때 표준 잔차와 같게 초기화하는 일이 왜 중요한가?

## 출처

- [Supercharging transformer residual connections — Google Research, Kyriakos Axiotis, Thomas Fu](https://research.google/blog/supercharging-transformer-residual-connections/) — 2026-11-23 게시, 2026-11-29 두 장치, 스텝과 깊이 결과, 비교 대상, 파라미터와 대역폭 비용, 사전학습 모델 적용, 관련 연구 서술 대조. attention을 층의 깊이 방향으로 건다는 설명은 논문 정의와 표현이 달라 논문을 따랐다
- [DeepCrossAttention: Supercharging Transformer Residual Connections — arXiv, Mike Heddes 외](https://arxiv.org/abs/2502.06785) — 2025-02-10 v1, 2025-07-23 v2. 2026-11-29 초록의 같은 품질 최대 3배 빠름, HTML 본문의 GRN 단계와 DCA 정의(Q, K, V 입력용 GRN 세 개, attention 계산 불변), k-DCA, 표 1(시간, 처리량, perplexity), 표 4, 표 5의 파라미터 수와 30층 대 42층 문장 대조. 부록 G의 C4 스텝 곡선은 읽지 않았고 학회 게재 여부는 페이지에서 확인하지 못함
- [mHC: Manifold-Constrained Hyper-Connections — arXiv, Zhenda Xie 외](https://arxiv.org/abs/2512.24880) — 2025-12-31 v1. 2026-11-29 초록의 항등 사상 문제와 다양체 투영 대조. Sinkhorn-Knopp 설명은 초록에 없고 Google 블로그의 서술이다
- [Attention Residuals — arXiv, Kimi Team](https://arxiv.org/abs/2603.15031) — 2026-03-16 제출. 2026-11-29 초록의 softmax attention 대체, Block AttnRes, Kimi Linear 48B(활성 3B) 적용 결과 대조
- [Inkling-2-Small — vLLM Recipes](https://recipes.vllm.ai/thinkingmachines/Inkling-2-Small) — 2026-11-29 블록 attention residual과 6층 블록, 48층 구성 확인. 제3자 실행 안내다
- [Google DeepCrossAttention, 같은 모델 품질에 필요한 학습 시간을 최대 3분의 1로 단축 — GeekNews](https://news.hada.io/topic?id=37987) — 2026-11-28 게시, 학습 계기

## 관련 문서

- [[LLM-Generation-Mechanics-Decoding|추론과 디코딩 (Transformer Block)]]
- [[Linear-Attention|선형 어텐션]]
- [[Latent-Reasoning|잠재 추론 (층을 반복하는 트랜스포머)]]
- [[LLM-Training-Throughput|LLM 학습 처리량]]
- [[LLM-Scaling-Laws|LLM 스케일링 법칙]]
- [[Deep-Learning-Foundations-and-Practice|딥러닝 기초와 실습]]
