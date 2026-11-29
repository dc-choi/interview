---
tags: [cs, fundamentals, math, number-theory, prime, riemann-hypothesis]
status: done
verified_at: 2026-11-29
category: "CS - 기초"
aliases: ["Riemann Hypothesis", "리만 가설", "소수 계수 함수", "Prime Counting Function", "소수 정리", "Prime Number Theorem", "로그 적분", "임계선", "Critical Line"]
---

# 리만 가설: 소수 개수 추정의 오차와 제타 함수의 영점

리만 가설은 어떤 수까지 소수가 몇 개인지를 매끄러운 식으로 추정할 때, 그 오차가 얼마나 커질 수 있는지에 관한 명제다. 형식적으로는 리만 제타 함수의 비자명한 영점이 모두 실수부가 1/2인 직선 위에 있다는 주장이다. AI를 많이 쓴 Lean 형식 증명이 2026-11-21 Lean 공식 조직의 인증을 받았다. 사람이 읽을 증명은 2026-11-25 확인 범위에서 찾지 못했고 2026-11-29 발표자 사이트의 논문 목록에도 없었으며, 2026-11-25 공개된 재작성판도 함께 낸 논문이 없다고 적는다. 동료 심사를 마쳤다는 근거도 찾지 못했다. 그 검증 상태는 [[AI-Assisted-Mathematical-Research#사례: 리만 가설과 유체 방정식 특이점의 형식화 주장|리만 가설 형식화 주장]]에서 다루고, 이 문서는 명제의 뜻과 함의를 다룬다.

## 소수 계수 함수와 매끄러운 추정

- **계단**: π(x)는 x 이하의 소수 개수다. 소수를 만날 때마다 한 칸씩 오르는 계단 그래프가 된다. 소수는 갈수록 드물어지지만 간격은 불규칙하다.
- **매끄러운 추정**: 가우스가 제안한 로그 적분 Li(x)는 1/ln t를 적분한 곡선이다. x 근처에서 소수가 나올 확률이 대략 1/ln x라는 직관을 누적한 것이다.
- **소수 정리(1896, Hadamard와 de la Vallée Poussin)**: π(x)와 Li(x)의 비가 1로 간다. 상대 오차가 0으로 간다는 뜻이고, 두 값의 차이인 절대 오차가 얼마나 커질 수 있는지는 말하지 않는다.
- **수치 예**: 10¹² 이하의 소수는 37,607,912,018개이고 Li(10¹²)와의 차이는 38,263이다(가장 가까운 정수 기준). 상대 오차로는 약 0.0001%다.

## 리만 가설이 말하는 것

제타 함수 ζ(s)는 −2, −4, −6, …에서 0이 된다. 이를 자명한 영점이라 하고, 나머지 영점은 실수부가 0과 1 사이인 임계대(critical strip)에 있다. 리만 가설(1859)은 이 비자명한 영점이 모두 임계선 Re s = 1/2 위에 있다는 주장이다.

영점과 오차의 관계는 다음과 같다. 비자명 영점 실수부의 상한을 Θ라 하면 π(x) − Li(x)는 x^Θ log x 정도로 묶인다. 리만 가설은 Θ = 1/2라는 주장이므로, 참이면 오차는 제곱근 규모에 로그 인자를 곱한 정도로 제한된다(von Koch의 결과). Schoenfeld(1976)의 명시적 판에 따르면 리만 가설이 참이면 x ≥ 2657인 모든 x에서 |π(x) − Li(x)| < √x ln x / (8π)이다.

- 10¹²에서 이 상한은 10⁶ × 27.63 / 25.13 ≈ 110만이고, 실제 차이 38,263은 그 안에 있다(직접 계산).
- 임계선 밖에 실수부 3/4인 영점 ρ = β + iγ(β = 3/4)가 하나라도 있으면 그 영점이 만드는 오차 항은 x^(3/4)에 비례해 자란다. 높이 γ가 같은 두 영점이라면 10¹²에서 x^β 인자만으로 임계선 위 영점보다 (10¹²)^(1/4) = 1,000배 크다(직접 계산). 다만 항의 진폭은 x^β/|ρ|여서 높은 영점일수록 작은 x에서는 드러나지 않는다. 다음 수치는 x 이하의 소수 거듭제곱 p^k마다 ln p를 더한 가중 계수 ψ(x)(두 번째 체비쇼프 함수, 소수 정리에 따르면 x에 가깝다)의 명시적 공식 기준이다. 높이 3×10¹²까지의 영점이 모두 임계선 위라는 검증(아래)을 따르면 임계선 밖 영점은 |ρ| > 3×10¹²이므로, x = 10¹²에서 그 항(켤레 쌍 기준)은 많아야 약 2×10⁹/(3×10¹²) ≈ 0.0007로, 첫 영점(높이 약 14.13)의 항 약 2×10⁶/14.13 ≈ 14만보다 훨씬 작다. 그런 영점의 항이 첫 영점의 항을 넘어서려면 x가 약 2×10⁴⁵를 넘어야 한다(직접 계산). π(x) 척도로 옮기면 각 항이 대략 ln x(10¹²에서 약 27.6)로 나뉘어 약 2.4×10⁻⁵와 약 5,100이 되고, 둘의 비율과 교차 지점은 그대로다.
- 동전 던지기의 누적 편차가 던진 횟수의 제곱근 규모로 움직이는 것처럼, 리만 가설은 소수 분포의 오차가 그 정도로 고르게 흩어진다는 뜻이라는 비유가 쓰인다. 직관을 돕는 비유이며 증명의 내용은 아니다.

## 영점이 계단을 만든다

명시적 공식은 소수 계수를 매끄러운 주항에서 영점마다 하나씩 붙는 진동 항을 빼는 식으로 정확히 쓴다. 리만(1859)이 제시한 공식은 소수 거듭제곱 p^k를 1/k로 센 계수 Π(x)를 Li(x)에서 영점마다 Li(x^ρ)를 빼는 꼴로 쓰고, 이 공식은 von Mangoldt(1895)가 처음 엄밀하게 증명했다. 그가 증명한 ψ(x)의 공식은 x에서 영점마다 x^ρ/ρ를 빼는 꼴이다. 영점 ρ = β + iγ의 항은 γ에 따라 진동 주기가 정해지고, ψ(x) 공식에서 진폭은 x^β/|ρ|다. Li(x^ρ)는 대략 x^ρ/(ρ ln x)라서 리만의 공식에서는 같은 항이 ln x만큼 작다. 60까지의 계단에 영점 항을 더해 보면 10개에서 매끄러운 곡선이 계단 쪽으로 흔들리기 시작하고, 100개에서는 계단에 훨씬 가까워진다(시각화 예시). 모든 진폭의 x에 대한 증가율이 x^(1/2)여야 오차가 제곱근 규모에 머문다는 것이 앞 절의 내용을 영점 쪽에서 본 모습이다.

## 확인된 범위: 수치 검증과 비율 하한

- **유한한 검증**: Platt와 Trudgian(2021)은 엄밀한 구간 연산으로 허수부가 0과 3×10¹² 사이인 비자명 영점이 모두 임계선 위에 있음을 확인했다. 그 높이까지의 영점은 약 12조 개다(개수 공식 N(T) ≈ (T/2π) ln(T/2πe)로 어림한 직접 계산). 그만큼 확인해도 무한히 많은 영점 전체의 증명은 아니다.
- **비율 하한**: 1914년 Hardy가 임계선 위 영점이 무한히 많음을 보인 뒤, 영점 가운데 임계선 위에 있는 비율의 하한을 올리는 연구가 이어졌다. Selberg(1942)가 양의 비율을, Levinson(1974)이 1/3을, Conrey(1989)가 2/5를 보였고, 2020년 Pratt, Robles, Zaharescu, Zeindler가 5/12(약 41.7%. Wikipedia와 Anthropic 발표는 41.6%로 적는다)로 올렸다. Anthropic은 2026-08-10 미공개 연구용 Claude가 이 무조건 하한을 41.6%에서 67.2%로 올렸다고 발표했다. Anthropic 수학자 두 명이 확인했고 외부 전문가 두 명이 짧은 기간 검토했으며, Lean 형식화가 comparator를 통과했다고 적는다. 같은 발표는 이 기법이 리만 가설 증명으로 이어지리라 기대하지 않는다고 밝혔다.

## 증명되면 바뀌는 것과 바뀌지 않는 것

- **조건부 결과**: 리만 가설을 가정하고 증명된 결과가 많다. 어느 결과가 실제로 무조건부가 되는지는 그 결과가 제타 함수의 가설, Dirichlet L-함수의 일반화 리만 가설, 더 넓은 L-함수의 가설 가운데 무엇에 기댔는지에 달려 있다([[AI-Intellectual-Community#증명 소식을 받아들이는 방식: 주체성과 상실감|조건부 결과에 거는 기대]]).
- **소수 판정**: Miller의 결정론적 다항 시간 판정은 일반화 리만 가설에 기댄다. 다만 가정 없이 결정론적 다항 시간에 소수를 판정하는 알고리즘은 AKS(Annals of Mathematics, 2004)가 이미 보였으므로, 판정 가능성 자체가 새로 열리는 것은 아니다.
- **암호**: RSA는 큰 수의 소인수분해가 어렵다는 가정에 기댄다. 소수 분포에 관한 명제의 증명은 인수분해 알고리즘을 주지 않는다. 암호 공격에는 오래된 추측의 확인이 아니라 새 공격 아이디어가 필요하다는 지적도 있다(John D. Cook, 2026-11-28). AI 수학 능력이 암호에 주는 위험 판단은 [[PQC-Migration#무엇이 언제 위험한가|양자내성암호 전환의 위협 모델]]에 둔다.
- **다음 소수**: 오차의 크기를 제한할 뿐 다음 소수의 위치를 계산하는 공식을 주지 않는다.

## 해결 판정은 따로 진행된다

Clay 수학연구소는 리만 가설을 밀레니엄 문제로 두고 2026-11-29 조회 때 문제 페이지를 Active로 표시한다. 상금 규정(2018-09-26 개정)은 해법이 정해진 매체(Qualifying Outlet)에 출판되고, 출판 뒤 최소 2년이 지나고, 세계 수학 공동체에서 널리 받아들여질 것을 모두 요구한다. 따라서 형식 검증의 인증과 상금 판정은 시점과 절차가 다르다. 형식 검증, 사람이 읽을 증명과 공동체 검토가 어디까지 왔는지는 [[AI-Intellectual-Community#검증 단계가 다른 증명 주장|검증 단계가 다른 증명 주장]]에 있다.

## 확인할 질문

1. 소수 정리가 참인데도 리만 가설이 따로 필요한 이유를 상대 오차와 절대 오차로 설명할 수 있는가?
2. 임계선 밖의 영점 하나가 오차 항의 증가 속도를 어떻게 바꾸고, 그 영점의 높이는 영향이 드러나는 x의 크기에 어떻게 작용하는가?
3. 영점 약 12조 개를 확인한 계산이 증명이 아닌 이유는 무엇인가?
4. 리만 가설의 증명이 RSA의 안전성을 바로 바꾸지 않는 이유는 무엇인가?

## 출처

- [What Is the Riemann Hypothesis? Explained Visually — KIRUPA, Kirupa Chinnathambi](https://www.kirupa.com/ai_fundamentals/riemann_hypothesis.htm) — 2026-11-23 게시, 11-27 수정. 2026-11-29 계단과 영점 비유, 10개와 100개 영점의 근사, 동전 던지기 비유, 수치와 2026 증명 소식 대조. 수치는 아래 1차 자료로 다시 확인했다
- [OEIS, A006880: Number of primes < 10^n](https://oeis.org/A006880) — 2026-11-29 10¹² 이하 소수 개수 확인
- [OEIS, A057752: Difference between nearest integer to Li(10^n) and pi(10^n)](https://oeis.org/A057752) — 2026-11-29 n = 12의 38,263 확인
- [Riemann hypothesis — Wikipedia](https://en.wikipedia.org/wiki/Riemann_hypothesis) — 2026-11-29 자명한 영점과 임계대 정의, von Koch의 오차 형태, Schoenfeld(1976) 명시적 상한, Hardy(1914)부터 Pratt 외(2020)까지의 비율 하한 확인. Schoenfeld와 각 원논문은 열지 않음
- [Explicit formulae for L-functions — Wikipedia](https://en.wikipedia.org/wiki/Explicit_formulae_for_L-functions) — 2026-11-29 리만(1859)의 공식 제시와 von Mangoldt(1895)의 첫 엄밀한 증명, ψ(x)의 공식 꼴 확인
- [Prime-counting function — Wikipedia](https://en.wikipedia.org/wiki/Prime-counting_function) — 2026-11-29 소수 거듭제곱 계수 Π(x)의 정의(소수 거듭제곱 p^n에서 1/n씩 뜀)와 Li(x^ρ) 꼴의 명시적 공식 확인
- [Chebyshev function — Wikipedia](https://en.wikipedia.org/wiki/Chebyshev_function) — 2026-11-29 ψ(x)의 정의와 x에 점근한다는 것이 소수 정리와 동치라는 서술 확인
- [The Riemann hypothesis is true up to 3×10¹² — arXiv, Dave Platt, Tim Trudgian](https://arxiv.org/abs/2004.09765) — 2020-04 제출(DOI 10.1112/blms.12460). 2026-11-29 초록의 검증 높이와 방법 확인
- [Claude has improved on a longstanding lower bound for the fraction of zeros of the Riemann zeta function — Anthropic](https://www.anthropic.com/research/riemann-zeta) — 2026-08-10, 08-13 갱신. 2026-11-29 41.6%와 67.2%, 확인자, Lean 형식화와 기대하지 않는다는 문장 확인
- [Lean verification of the Riemann Hypothesis — Lean Community Blog, Lean FRO와 Mathlib Initiative](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) — 2026-11-21 게시 공동 성명. 인증 범위와 날짜는 연결 문서의 2026-11-25 대조 기록을 따름
- [grh-lean — GitHub, lsernau](https://github.com/lsernau/grh-lean) — 2026-11-25 공개한 재작성 저장소. 2026-11-29 상태 문장(기계 검사만 통과, 수학자가 끝까지 읽지 않음, 함께 낸 논문 없음) 확인
- [Levent Alpöge — 개인 사이트](https://alpo.ge/) — 2026-11-29 논문 목록에 리만 가설의 서술 증명이 없음을 확인
- [PRIMES is in P — Annals of Mathematics, Manindra Agrawal, Neeraj Kayal, Nitin Saxena](https://annals.math.princeton.edu/2004/160-2/p12) — 2004, 160(2). 2026-11-29 무조건 결정론적 다항 시간 판정이라는 초록 확인
- [Cryptography in the Age of AI — John D. Cook](https://www.johndcook.com/blog/2026/11/28/cryptography-and-ai/) — 2026-11-28. 2026-11-29 추측의 확인과 새 공격 아이디어의 구분 확인
- [Clay Mathematics Institute, The Riemann Hypothesis](https://www.claymath.org/millennium/riemann-hypothesis/) — 2026-11-29 문제 설명과 Active 표시 확인
- [Clay Mathematics Institute, Rules for the Millennium Prize Problems](https://www.claymath.org/millennium-problems/rules/) — 2018-09-26 개정 규정. 2026-11-29 출판, 2년 경과와 일반적 수용의 세 조건 확인
- [리만 가설이란 무엇인가? 시각적으로 이해하기 — GeekNews](https://news.hada.io/topic?id=37931) — 학습 계기. 발췌의 로그 요인과 제곱근 규모 서술은 Schoenfeld 상한으로 구체화했다

## 관련 문서

- [[AI-Assisted-Mathematical-Research|AI 보조 수학 연구]] — 리만 가설 Lean 형식화의 검사 기록
- [[AI-Intellectual-Community|AI와 지적 공동체]] — 검증 단계가 다른 증명 주장과 조건부 결과
- [[Number-Theory-Basics|코딩 테스트 정수론 기초]] — 소수 판정과 에라토스테네스의 체
- [[RSA-Encryption|RSA 암호화]] — 소인수분해의 어려움에 기대는 암호
- [[Calculus-Integrals-and-Fundamental-Theorem|적분]] — 로그 적분을 읽는 바탕
- [[기초(Fundamentals)|컴퓨터기초 인덱스]]
