---
tags: [security, crypto, post-quantum, pqc, lattice, lwe, ml-kem, ml-dsa, cryptanalysis]
status: done
verified_at: 2026-12-01
category: "Security - 암호"
aliases: ["Lattice-Based Cryptography", "격자 기반 암호", "격자 암호", "Learning With Errors", "LWE", "Module-LWE", "MLWE", "Ring-LWE", "구조화 격자", "비구조화 격자", "CIRG"]
---

# 격자 기반 암호: LWE의 구조, ML-KEM과 ML-DSA의 매개변수, 새 공격을 읽는 법

격자 기반 암호는 잡음이 섞인 선형 방정식에서 비밀을 찾는 문제(LWE), 짧은 해를 찾는 문제(SIS), NTRU 같은 격자 문제의 어려움에 기대는 공개키 암호다. ML-KEM은 Module-LWE에, ML-DSA는 Module-LWE와 Module-SIS 변형에 기댄다. NIST의 ML-KEM(FIPS 203)과 ML-DSA(FIPS 204)가 여기에 속하고, 두 표준은 양자 컴퓨터를 가진 공격자에게도 안전하다고 현재 믿어진다고 적는다. 같은 격자 문제라도 어떤 대수 구조를 얹었는지에 따라 효율과 공격 경로가 달라지므로, 새 공격 소식은 그 공격이 어느 구조의 어느 매개변수에 작용하는지부터 읽는다. 전환 일정과 실행은 [[PQC-Migration|PQC 전환]]에 있다.

## LWE에서 Module-LWE까지

| 문제 | 비밀이 놓인 곳 | 특징 |
|---|---|---|
| LWE | ℤq 위의 n차원 벡터 | 무작위 잡음이 섞인 선형 방정식 묶음에서 비밀 벡터를 찾는다. 잡음이 없으면 가우스 소거로 풀리지만, 적절한 매개변수에서는 알려진 최선의 기법으로도 어렵다 |
| Ring-LWE | 다항식 환 하나 | 벡터 대신 다항식 환의 원소를 쓴다. 랭크 1인 Module-LWE에 해당한다 |
| Module-LWE(MLWE) | 다항식 환 Rq를 k번 곱한 모듈 Rq^k | LWE의 ℤq^n 자리를 환 위의 모듈로 바꾼다. 랭크 k로 크기를 조절한다 |

FIPS 203과 204의 환은 `Rq = ℤq[X]/(X^256 + 1)`로, 차수 n = 256인 2의 거듭제곱 원분환이다. ML-KEM의 보안은 MLWE에, ML-DSA의 보안은 MLWE와 MSIS의 비표준 변형(SelfTargetMSIS)에 기댄다. 환 구조를 쓰는 격자를 구조화 격자, 구조 없는 LWE를 쓰는 쪽을 비구조화 격자라 부른다. CIRG는 비구조화 격자 기반 암호가 효율이 낮지만 공격 경로가 더 적을 수 있다고 평가했다. FrodoKEM이 비구조화 LWE의 예로, NIST 표준으로는 채택되지 않았고 ISO/IEC 18033-2:2006/Amd 2:2026에 들어갔다.

## 표준은 n을 고정하고 k로 보안 수준을 올린다

| 매개변수 세트 | n | q | 모듈 크기 | 주장하는 NIST 보안 범주 |
|---|---|---|---|---|
| ML-KEM-512 | 256 | 3329 | k = 2 | 1 |
| ML-KEM-768 | 256 | 3329 | k = 3 | 3 |
| ML-KEM-1024 | 256 | 3329 | k = 4 | 5 |
| ML-DSA-44 | 256 | 8380417 | (k, ℓ) = (4, 4) | 2 |
| ML-DSA-65 | 256 | 8380417 | (k, ℓ) = (6, 5) | 3 |
| ML-DSA-87 | 256 | 8380417 | (k, ℓ) = (8, 7) | 5 |

ML-DSA 이름의 숫자는 행렬 A의 크기 k × ℓ이다. 보안 범주는 비트 수 하나가 아니라, 정해진 키 길이의 블록 암호나 출력 길이의 해시를 깨는 데 드는 자원 이상이 든다는 주장이며 SP 800-57 Part 1이 범주를 설명한다. FIPS 203은 데이터 보호를 처음 설계할 때 가능한 가장 강한 세트를 쓰라고 하면서, 성능 부담과의 균형으로 ML-KEM-768을 기본 권장으로 둔다. 키와 암호문 크기는 [[PQC-Migration#바꿀 알고리즘과 크기 변화|PQC 전환]]에 있다.

## 사례: 2026-11 모듈 격자 양자 알고리즘과 CIRG 평가

2026-11-30 Cryptography Incident Review Group(CIRG)의 초기 평가와 Anthropic의 결과 저장소 README를 2026-12-01 대조했다. Anthropic은 11월 16일 격자 암호에 관한 수학 결과 모음을 CIRG 구성원 일부에게 공유했다. 저장소에는 논문 4편과 Lean 4 형식화가 있고, README는 결과를 내부 연구용 Claude 모델이 발견했고 형식화도 AI 모델이 작성했으며, 진술이 논문 내용과 같은지는 독립적으로 검증되지 않았다고 적는다.

- **주장:** 일부 Ring-LWE와 Module-LWE를 포함한 모듈 격자 문제를 푸는 양자 준다항 시간 알고리즘이다. 차수 n인 2의 거듭제곱 원분환 위 랭크 k 모듈에서 점근 실행 시간은 n^(poly(k) × log n)이고, 랭크를 고정하면 n^O(log n)이다. OpenAI의 지수 시간 가설(ETH) 반증을 이용한 최근의 고전적이고 약간 준지수적인 구조화 격자 공격과는 별개의 결과다(그 고전 공격이 표준 매개변수에 미치는 영향은 CIRG 평가에 없어 확인하지 못했다, [[AI-Assisted-Mathematical-Research#사례: ETH 반증 주장과 Lean 형식화|ETH 반증 주장]]).
- **표준에 미치는 영향:** 가속은 각 구조 요소의 차수 n이 커질 때 나타나는데, ML-KEM과 ML-DSA는 n = 256을 고정하고 k를 키운다. CIRG는 AI 모델로 공격을 최적화하고 비용을 추정했으며, 공격자에게 유리한 가정에서도 가장 작은 세트인 ML-KEM-512와 ML-DSA-44의 비용이 양자 연산 2^1000회보다 훨씬 크다고 봤다. 이미 실용 범위 밖인 기존 최선 공격보다도 비싸고, 대규모 양자 연산은 같은 규모의 고전 연산보다 실행 비용도 훨씬 크다. 저장소 README도 결과가 점근적이며 ML-KEM과 ML-DSA의 매개변수에는 실용적이지 않다고 적는다.
- **나오지 않은 것:** Anthropic의 결과에는 주요 격자 암호에 대한 고전 공격의 개선과 비구조화 격자에 대한 양자 공격의 개선은 보고되지 않았다. 다른 결과는 비구조화 격자 암호의 이론적 기반을 강화한다고 CIRG는 평가했다.
- **남은 쟁점:** 공격이 가까운 시일 안에 개선될 것으로 예상하는 것은 합리적이며, 핵심은 그 개선이 NIST 표준이나 다른 실용적인 구조화 격자 체계의 공격 비용을 실제로 줄이는가다.

읽는 기준(해석): 점근 가속은 어떤 매개변수가 커질 때의 성장률이고, 고정된 표준 매개변수에서의 실제 비용과 다르다. 새 공격 소식에서는 다음을 차례로 확인한다.

1. 대상 문제: 구조화인지 비구조화인지, 어떤 환인지
2. 가속이 걸리는 매개변수와, 표준이 그 매개변수를 키우는지
3. 표준 세트에서 추정한 구체 비용과 그 가정
4. 고전 공격인지 양자 공격인지
5. 독립 검증과 재현이 있었는지

## 권고: 전환을 멈추지 않고 교체 가능성을 키운다

CIRG의 권고는 다음과 같다.

- PQC 전환을 계속한다. 미루면 이번 공격에 필요한 것보다 훨씬 적은 양자 자원으로 깨지는 기존 체계에 더 오래 기대게 된다.
- 현행 NIST 표준을 쓰면 애플리케이션이 지원하는 가장 높은 보안 수준을 고른다. FIPS 203의 가장 강한 세트 권고와 같은 방향이다.
- 서로 다른 수학적 기반을 결합한 하이브리드를 쓰고, 개별 방식을 빠르게 바꿀 수 있게 설계한다([[PQC-Migration#지속적인 암호 민첩성|암호 민첩성]]).
- NIST와 다른 기관은 효율을 일부 희생하더라도 설계 기반이 다양한 공개키 암호의 추가 표준화를 우선한다. NIST가 2025-03 예비 KEM으로 고른 부호 기반 HQC도 같은 방향이다(해석).
- 선도 AI 연구소는 암호학계와 협력해 시도한 공격, 견딘 체계와 투입한 노력까지 공유한다.

## 확인 질문

- 우리가 쓰는 ML-KEM과 ML-DSA 세트는 무엇이고, 더 높은 세트로 올릴 때 크기와 성능 부담은 얼마인가?
- 키 수립이 하이브리드인가, PQC 단독인가? 한쪽이 깨져도 보호가 유지되는 구성인가?
- 새 공격 발표를 받았을 때 위 다섯 항목을 확인할 담당과 절차가 있는가?

## 출처

- [Initial Assessment of Anthropic's Findings on Lattice Cryptography — Cryptography Incident Review Group](https://cirg.org/statements/1/) — 2026-11-30 게시. 2026-12-01 공유 날짜, 실행 시간, 비용 추정, 개선이 없던 범위와 권고 대조. 비용 각주의 지수가 페이지에서 21000으로 보여 2^1000으로 읽었다
- [formal-math lattices README — GitHub, Anthropic](https://github.com/anthropics/formal-math/tree/main/lattices) — 2026-12-01 논문 4편, Lean 4 형식화, 실용성 단서와 독립 검증 부재 문구 확인. 빌드는 실행하지 않음
- [NIST, FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://csrc.nist.gov/pubs/fips/203/final) — 2026-12-01 표 2의 n, q, k, 보안 범주, 가장 강한 세트와 ML-KEM-768 기본 권장, MLWE 정의 대조
- [NIST, FIPS 204: Module-Lattice-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/204/final) — 2026-12-01 표 1의 q, (k, ℓ), 보안 범주, 환 정의와 MLWE, SelfTargetMSIS 가정 대조
- [FrodoKEM — frodokem.org](https://frodokem.org/) — 2026-12-01 비구조화 LWE 기반, NIST 미채택, ISO/IEC 18033-2 개정 표준화 확인
- [Anthropic의 격자 암호 연구 결과에 대한 CIRG의 초기 평가 — GeekNews](https://news.hada.io/topic?id=38160)

## 관련 문서

- [[PQC-Migration|양자내성암호(PQC) 전환 (일정, 크기, 하이브리드, 암호 민첩성)]]
- [[Public-Key-Cryptography|공개키 암호 (양자 위협을 구분하는 기준)]]
- [[PQC-Discovery-and-Execution|PQC 전환 실행 (파라미터 세트까지 내려간 인벤토리)]]
- [[AI-Assisted-Mathematical-Research|AI 보조 수학 연구 (형식화가 확인하는 범위)]]
- [[Quantum-Key-Distribution|양자키분배 QKD]]
