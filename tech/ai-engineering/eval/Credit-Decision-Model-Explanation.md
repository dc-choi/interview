---
tags: [machine-learning, credit, explainability, evaluation, regulation]
status: done
verified_at: 2026-12-01
category: "AI엔지니어링(AIEngineering)"
aliases: ["신용 심사 모델의 결정 설명과 재현성", "Credit Decision Model Explanation", "Adverse Action Reasons"]
---

# 신용 심사 모델의 결정 설명과 재현성

대출 승인이나 한도처럼 사람에게 기회를 주거나 거절하는 결정에 모델을 쓰면, 예측 성능만으로는 배포 조건을 채우지 못한다. 거절한 사람에게 실제로 결정에 작용한 주된 사유를 말할 수 있어야 하고, 감사와 이의 제기를 처리하려면 기록한 입력 스냅샷으로 다시 실행했을 때 같은 결정이 나오는 편이 좋다(평가 설계 제안이며, 아래 미국 규정은 사유의 구체성과 정확성을 요구할 뿐 재실행 일치를 직접 요구하지는 않는다). 같은 사람이 나중에 다시 신청하면 신용 기록이 바뀌어 결정이 달라질 수 있으므로, 여기서 말하는 재현성은 당시 입력으로 다시 실행하는 경우를 뜻한다. 모델 구조가 복잡해질수록 이 두 요구가 설계의 제약이 된다.

## 결정 시스템과 생성 시스템의 차이

생성형 언어 모델은 같은 질문에도 샘플링 설정에 따라 다른 답을 낼 수 있고, 그럴듯하지만 틀린 내용을 만들 수 있다. 신용 결정에서는 이런 변동이 곧 같은 입력에 다른 결과를 주는 문제가 된다. 언어 모델과 비슷한 트랜스포머 구조를 신용 심사에 쓰는 사례도 있지만(아래 사례), 구조가 비슷하다는 사실보다 결정 경로를 고정하는 방식이 중요하다. 다음은 평가 설계 제안이다.

- 결정마다 모델 버전, 입력 특성의 스냅샷, 판정 임계값과 정책 규칙의 버전을 함께 기록해 같은 입력으로 다시 실행할 수 있게 한다.
- 추론 경로에 무작위성이 남아 있으면 결정 단계에서 제거하고, 재실행 결과가 기록과 다르면 배포 결함으로 다룬다.
- 무작위성을 없애도 프레임워크 버전과 하드웨어가 바뀌면 수치 결과가 완전히 같지 않을 수 있다. 재실행 환경도 기록하고, 점수 차의 허용 범위와 임계값 근처 결정의 처리 기준을 정한다.
- 거절 사유는 모델이 실제로 점수에 반영한 요인에서 뽑는다. 사후에 고른 일반 문구로 채우지 않는다.

## 미국의 거절 사유 통지 요건

미국에서는 ECOA(Equal Credit Opportunity Act, 15 U.S.C. 1691(d))와 그 시행 규정인 Regulation B(12 CFR 1002.9)가 신용을 거절하는 등 불리한 조치(adverse action)를 할 때 신청자에게 구체적인 주된 사유를 알리거나, 사유를 요청할 수 있는 권리를 알리도록 한다(권리를 알린 경우 신청자가 통지 후 60일 안에 요청하면 요청을 받은 날부터 30일 안에 사유를 준다). 사유는 구체적이고 주된 사유를 나타내야 하며(1002.9(b)(2)), Regulation B 공식 해석 comment 9(b)(2)-2는 사유가 대출기관이 실제로 고려하거나 점수에 반영한 요인과 관련되고 그 요인을 정확히 설명해야 한다고 적는다.

CFPB는 이 요건을 복잡한 모델에 적용하는 정책 성명(Circular) 두 건을 냈다.

| 문서 | 발행일 | 요지 |
| --- | --- | --- |
| Circular 2022-03 | 2022-05-26 | 심사 기술이 너무 복잡하거나 불투명해 이해할 수 없다는 사실은 요건을 지키지 않을 근거가 되지 않는다 |
| Circular 2023-03 | 2023-09-19 | AI나 복잡한 신용 모델을 쓰는 대출기관은 표본 양식의 체크리스트 사유가 실제 주된 사유를 구체적이고 정확하게 나타내지 않으면 그 목록에 기댈 수 없고, 일반적으로 구체적이고 정확한 사유를 가리는 한 지나치게 넓거나 모호한 사유도 쓸 수 없다 |

두 Circular는 2025-05-12 Federal Register 공고(90 FR 20084)로 철회됐고, 공고는 이 철회가 반드시 최종은 아니며 검토를 이어 간다고 적었다. 철회된 것은 CFPB의 정책 성명이다. 2026-12-01 CFPB의 Regulation B 현행본(2026-07-21 시행)에서 1002.9(a)(2), (b)(2)와 comment 9(b)(2)-2는 그대로 남아 있다. 2026-04-22 게재된 ECOA 최종 규칙(91 FR 21620, 2026-07-21 시행)은 1002.4(b), 1002.6(a), 1002.8, 1002.15 등을 고쳤고 1002.9는 바꾸지 않았다. 같은 규칙은 1002.6(a)에 ECOA가 effects test(차별적 영향)의 적용을 규정하지 않는다는 문장을 넣었다. 따라서 복잡한 모델이라는 이유로 사유 통지 의무가 사라졌다고 볼 근거는 없지만, 아래의 집단별 점검은 연방 ECOA 의무가 아니라 평가 설계 제안이다. 실제 적용은 시점과 관할의 법률 검토로 판단한다. 국내에서 대출 심사는 AI 기본법의 고영향 AI 영역의 하나다([[AI-Basic-Act-Scope-and-Obligations|AI 기본법의 적용 범위와 사업자 의무]]). 신용정보법의 거절 근거 고지와 자동화평가 설명 조항은 원문을 대조하지 않아 여기에 쓰지 않았다.

## 승인 확대를 평가하는 조건

새 모델로 손실을 늘리지 않고 승인을 늘렸다는 주장은 비교 조건을 확인해야 의미가 있다. 다음은 평가 설계 제안이다.

- 손실률과 손실 금액을 구분한다. 승인이 늘면 손실률이 같아도 손실 금액은 늘 수 있고, 손실 금액이 같으면 손실률은 내려간다.
- 연체와 손실은 상환 기간에 걸쳐 시차를 두고 드러난다. 새로 승인한 사람의 손실은 같은 경과 기간 기준으로 기존 승인군과 비교한다.
- 기존 모델이 거절한 사람의 상환 결과는 자사 데이터로는 관찰되지 않고, 다른 곳에서 받은 대출의 외부 신용 기록으로 일부만 볼 수 있다. 이 공백이 남으므로 제한된 비율의 시험 승인이나 단계별 확대로 실제 결과를 모은다.
- 전체 손실이 같아도 새로 승인한 집단의 손실이 높고 기존 집단이 낮아져 상쇄됐을 수 있다. 집단별로 나눠 본다.
- 승인 확대가 특정 집단에 몰리거나 빠지는지는 [[ML-Proxy-Discrimination|대리변수와 모델 공정성]]의 집단별 평가로 따로 확인한다.

## 사례: 트랜스포머 기반 신용 심사 모델

Affirm의 2027 회계연도 1분기(2026-09-30 종료) 주주서한(2026-11-05 SEC 8-K 첨부) 기준이다. 오늘날 널리 쓰이는 대형 언어 모델의 구조에서 직접 영감을 받았고 그와 꽤 비슷한 트랜스포머 기반 심사 시스템을 도입했으며, 첫 버전이 신용 손실을 평탄하게 유지하면서 승인을 크게 늘려 end-to-end 전환율을 3.4% 추가로 높였다고 밝혔다(퍼센트포인트인지 상대 증가인지와 전환율의 정의는 서한에 없다). 같은 서한은 모든 결정이 결정적(deterministic)이고 투명하며 소비자에게 설명 가능하도록 계속 보장하고 있다고 밝혔다.

회사가 밝힌 성과이며 독립 검증 결과가 아니다. 서한은 손실률이 아니라 신용 손실이 평탄하다고 적었고, 승인률 변화폭, 손실을 측정한 집단과 관찰 기간이 없다. 영상 인터뷰에서 CEO는 범용 언어 생성 모델이 아니라 신용 데이터의 패턴을 찾는 특수 목적 모델이며 같은 손실률로 더 빌려준다고 말했지만, 이는 기계 전사로만 확인한 발언이라 서한의 범위를 넘는 근거로 쓰지 않는다. 모델 출시일, 학습 데이터 기간과 승인률 증가폭에 대한 보도는 1차 출처로 확인하지 못해 쓰지 않았다.

## 적용 체크포인트

- 결정마다 모델, 특성, 임계값과 정책 버전을 기록해 재실행할 수 있는가.
- 거절 사유가 그 결정에서 실제로 작용한 요인에서 나오며, 일반 체크리스트 문구로 대체되지 않는가.
- 승인 확대의 손실 비교가 손실률과 손실 금액을 나누고, 같은 경과 기간과 집단 구분에서 이루어졌는가.
- 거절된 집단의 결과가 관찰되지 않는 공백을 어떻게 메웠는지 기록했는가.
- 해당 관할의 사유 통지 의무를 현재 시점의 법률과 규정으로 확인했는가(한국은 고영향 AI에 해당하면 [[AI-Basic-Act-Scope-and-Obligations|AI 기본법]]의 설명 방안 등 책무 포함).

## 출처

- [Fiscal Q1 2027 Shareholder Letter (Form 8-K Exhibit 99.1) — Affirm](https://www.sec.gov/Archives/edgar/data/1820953/000162828026071005/affirmfq127shareholderle.htm) — 트랜스포머 기반 심사 시스템, 3.4% 전환율 증가, 손실 평탄 유지, 결정적이고 설명 가능한 결정
- [Cornell LII, 15 U.S.C. 1691](https://www.law.cornell.edu/uscode/text/15/1691)
- [CFPB, Regulation B 1002.9 Notifications](https://www.consumerfinance.gov/rules-policy/regulations/1002/9/) — 2026-07-21 시행 현행본
- [CFPB, Regulation B Official Interpretation of 1002.9](https://www.consumerfinance.gov/rules-policy/regulations/1002/interp-9/) — comment 9(b)(2)-2
- [CFPB, Circular 2022-03: Adverse action notification requirements in connection with credit decisions based on complex algorithms](https://www.consumerfinance.gov/compliance/circulars/circular-2022-03-adverse-action-notification-requirements-in-connection-with-credit-decisions-based-on-complex-algorithms/)
- [CFPB, Circular 2023-03: Adverse action notification requirements and the proper use of the CFPB's sample forms provided in Regulation B](https://files.consumerfinance.gov/f/documents/cfpb_adverse_action_notice_circular_2023-09.pdf)
- [Federal Register, Interpretive Rules, Policy Statements, and Advisory Opinions; Withdrawal (90 FR 20084, 2025-05-12)](https://www.govinfo.gov/content/pkg/FR-2025-05-12/html/2025-08286.htm) — 두 Circular의 철회
- [Federal Register, Equal Credit Opportunity Act (Regulation B) final rule (91 FR 21620, FR Doc. 2026-07804)](https://www.govinfo.gov/content/pkg/FR-2026-04-22/html/2026-07804.htm) — 2026-04-22 게재, 개정 조항 범위, effects test 문장
- [PyTorch, Reproducibility](https://docs.pytorch.org/docs/2.15/notes/randomness.html) — 릴리스와 플랫폼 사이의 완전한 재현은 보장되지 않음
- ["자체 AI 모델로 같은 손실률에 더 빌려줍니다" 어펌 CEO 맥스 레브친 — YouTube, 묘수의 관점](https://www.youtube.com/watch?v=jIiyUq3utpI) — 학습 계기. 기계 전사만 확인했다.

## 관련 문서

- [[ML-Proxy-Discrimination|대리변수와 모델 공정성]]
- [[AI-Basic-Act-Scope-and-Obligations|AI 기본법의 적용 범위와 사업자 의무]]
- [[AI-Hiring-Discrimination-Liability|채용 AI의 차별 책임]]
- [[Responsible-AI-Lens|책임 있는 AI 설계 검토]]
- [[LLM-Hallucination-Verification|LLM 환각 유형과 검증]]
