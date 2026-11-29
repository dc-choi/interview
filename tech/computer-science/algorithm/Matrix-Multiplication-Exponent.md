---
tags: [cs, algorithm, complexity, matrix-multiplication, lower-bound, fft, algebraic-complexity]
status: done
verified_at: 2026-11-29
category: "CS - 알고리즘"
aliases: ["Matrix Multiplication Exponent", "행렬 곱셈 지수", "omega", "Strassen 알고리즘", "대수 회로 하한", "FFT의 하한", "VP와 VNP"]
---

# 행렬 곱셈 지수 ω: 상한, 하한과 계산 모델

행렬 곱셈 지수 ω는 두 n×n 행렬을 곱하는 데 드는 산술 연산 수가 n의 몇 제곱으로 자라는지를 나타내는 수다. 더 빠른 알고리즘은 상한을 내리고, 하한은 정한 계산 모델의 어떤 알고리즘도 그보다 빠를 수 없다는 증명이 있어야 생긴다. 2026-11-29 확인 범위에서 상한 9/4는 다른 저자들의 프리프린트 증명이 여럿 나왔고(심사 상태 미확인), ω가 정확히 9/4라는 하한 주장은 OpenAI 원고와 Lean 형식화로만 나와 있다. 정수 곱셈에서 같은 구분은 [[Algorithm-Complexity#정수 곱셈으로 보는 상한과 문제의 하한|정수 곱셈으로 보는 상한과 문제의 하한]]이 다룬다.

## 정의와 자명한 경계

- **정의**: 체 F 위에서 두 n×n 행렬을 O(n^s)번의 스칼라 연산으로 곱할 수 있는 실수 s의 하한(infimum)을 ω_F라 한다.
- **경계**: 출력 원소가 n²개이므로 ω ≥ 2이고, 원소마다 내적을 따로 구하는 학교식이 n³이므로 ω ≤ 3이다.
- **Strassen(1969)**: 2×2 행렬 곱을 곱셈 8번 대신 7번으로 한다. 블록에 재귀로 적용하면 지수가 log₂ 7 ≈ 2.807이 된다. 한 크기에서 줄인 곱셈 수가 모든 크기로 옮겨 가는 이유는 행렬 곱 텐서 T_n의 j제곱 텐서가 T_(n^j)와 같기 때문이다.
- **rank와 border rank**: 곱한 값을 선형 결합으로만 쓰는 쌍선형 알고리즘의 최소 곱셈 수가 텐서의 rank다. border rank는 근사 계산의 극한까지 허용한 값이고, 큰 텐서 제곱에서 rank의 증가율을 본 것이 asymptotic rank다.

## 상한: 지수가 내려온 길

| 시기 | 결과 | 상한 | 출처 형태 |
|---|---|---|---|
| 1969 | Strassen | 2.8074 | 학술지(Numerische Mathematik) |
| 1990 | Coppersmith, Winograd | 2.3755 | 학술지(Journal of Symbolic Computation) |
| 2023 | Vassilevska Williams, Xu, Xu, Zhou | 2.371552 | 학회 논문(SODA 2024) |
| 2024 | Alman, Duan, Vassilevska Williams, Xu, Xu, Zhou | 2.371339 | 학회 논문(SODA 2025) |
| 2026-08 | Dupont 외, 레이저 방법의 최적화 문제를 새 알고리즘과 AlphaEvolve로 풀이 | 2.371177 | arXiv 프리프린트 |
| 2026-09-24 | OpenAI, 복소수체 | 2.258 미만 | 회사 저장소 원고 |
| 2026-10-02 | OpenAI, 복소수체 | 9/4 = 2.25 | 회사 저장소 원고 |

2023년과 2024년 행의 시기는 arXiv 공개 연도이고 괄호 안이 게재 학회다. 2026년 행은 학술지나 학회 게재 기록을 확인하지 못한 원고다.

1990년 이후 30여 년의 개선은 Coppersmith–Winograd 텐서에 레이저 방법을 다듬는 같은 계열에서 나왔고, 모두 합쳐 지수를 약 0.004 낮췄다. 9/4는 다른 길에서 왔다. OpenAI 원고는 다항식 곱셈 텐서와 Strassen의 asymptotic spectrum을 써서 비구성적으로 상한을 얻었다.

이 상한은 공개 뒤 다른 저자들의 증명이 프리프린트로 나왔다(모두 심사 상태 미확인). Rafael Pass는 Strassen식 항등식과 블록 재귀만으로 정수 행렬을 O(n^(9/4+γ))번의 정수 연산으로 곱하는 구성적 증명을 냈고(2026-10-20 arXiv, 초록 확인, OpenAI 구성의 일부를 일반화했다고 밝힘), Doğan, Lysikov, Sakabe, Walter는 모든 체에서 성립하는 해설 증명을 냈다(2026-11-06 arXiv, 초록 확인). OpenAI의 11월 원고는 참고문헌에서 모든 체로의 확장(Amanov, van den Berg, Zuiddam, arXiv 2610.30054), 임의 표수로의 분리 단계 확장(Lü, arXiv 2610.18914)과 명시적 알고리즘 해설(Shpilka, ECCC TR26-281)도 든다(세 문헌은 이 문서에서 열지 않았다).

## 하한: 오랫동안 2에서 움직이지 않았다

기존 하한은 모두 n²의 상수배였다. 모든 체에서 rank ≥ (5/2)n² − 3n(Bläser), 복소수체에서 rank ≥ 3n² − o(n²)(Landsberg), border rank ≥ 2n² − ⌈log₂ n⌉ − 1(Landsberg, Michałek)이 알려졌지만, 지수는 n^j 크기에서 j제곱근을 취해 정하므로 상수배는 사라지고 ω의 하한은 2에 머문다. 계수 크기를 제한한 회로에서는 Raz의 Ω(n² log n)이 있지만 일반 모델의 지수를 올리지는 못한다.

하한 증명은 지금까지 나온 알고리즘이 아니라 모델 안의 모든 알고리즘을 배제해야 한다. 그래서 하한은 언제나 어떤 계산 모델의 하한이다. Scott Aaronson은 ω > 2 꼴의 하한이 P ≠ NP보다 그리 쉬울 것으로 예상하지 않았다고 적었다(2026-11-25 블로그).

### 2026-11-24 하한 주장: ω = 9/4

- **주장**: 모든 체 F에서 ω_F = 9/4다. n ≥ 2인 모든 크기에서 선형 연산을 공짜로 쳐도 곱셈이나 나눗셈 게이트가 ⌈n^(9/4)/2⌉개 이상 필요하고, T_n의 geometric border rank는 n^(9/4) 이상, asymptotic rank는 정확히 n^(9/4)다.
- **모델**: 형식 산술 회로다. 입력은 독립 변수, 상수는 F의 원소이고 게이트는 더하기, 빼기, 곱하기와 0이 아닌 유리함수로 나누기를 한다. 출력은 유리함수의 항등식으로 곱과 같아야 하며 유한체에서도 같은 약속을 쓴다.
- **형식화 범위**: Lean 개발은 나눗셈 없는 프로그램(덧셈, 뺄셈, 곱셈)이 형식 다항식 항등식을 계산하는 모델에서 정사각 지수 9/4를 증명한다. 원고는 곱셈이나 나눗셈 게이트 하나가 선형 형식의 곱을 많아야 둘 늘린다는 보조정리로 나눗셈을 허용한 회로를 쌍선형 곱의 수로 옮기고(⌈n^(9/4)/2⌉의 2가 여기서 나온다), 정확한 쌍선형 알고리즘은 곱을 ⌈n^(9/4)⌉개 이상 쓴다고 적는다. 형식화 범위 문서는 나눗셈 없는 모델만 적으므로, 나눗셈 게이트까지 덮는 진술은 원고의 이 보조정리에 기댄다고 읽는다(이 문서의 해석, [[AI-Assisted-Mathematical-Research#Lean이 확인하는 것과 확인하지 않는 것|Lean이 확인하는 것과 확인하지 않는 것]]).
- **검토 상태**: 2026-11-29 조회한 Wikipedia 해당 항목은 이 주장이 아직 주요 수학자의 검토를 거치지 않았다고 적는다. 상한과 달리 하한을 다시 증명한 독립 원고는 이번 확인 범위에서 찾지 못했다.

맞다면 ω = 2라는 오랜 추측은 거짓이고 답은 유리수 9/4다. 그래도 실제 행렬 곱이 n^2.25에 돈다는 뜻은 아니다. Strassen 알고리즘은 일부 라이브러리에 쓰이지만, 그보다 지수가 낮은 알고리즘들은 숨은 상수가 너무 커서 쓰이지 않는 galactic algorithm의 대표 예로 꼽힌다(Wikipedia 정리). LLM 추론처럼 실제 행렬 곱의 시간은 연산 수보다 메모리 이동이 정하는 경우가 많다([[LLM-Inference-Bottlenecks|LLM 추론 병목]]). 비트 단위 복잡도는 산술 연산 수와 별개의 질문이다.

## FFT도 같은 구조다: 모델이 하한을 정한다

- **고전 결과**: Cooley–Tukey FFT는 길이 N의 이산 푸리에 변환을 O(N log N)에 계산한다. Morgenstern의 하한 (1/2)N log₂ N(덧셈 수)은 곱하는 스칼라의 크기를 1 이하로 제한한 회로에서 증명됐다.
- **2026-11-24 주장**: 크기 N인 유한 아벨 군의 푸리에 변환에 필요한 이항 선형 게이트(두 값 u, v에서 임의의 계수로 au + bv를 만드는 게이트)의 최소 개수가 N(log N)^(1/2+o(1))이라는 OpenAI 원고다. 체에 필요한 단위근이 있고 N이 그 체에서 가역이어야 한다. 표본당 √(log N) 정도의 하한과 임의의 ε에 대한 (log N)^(1/2+ε)의 상한이며, 독립 신호 여러 개를 한 회로로 처리해도 표본당 같은 지수가 나온다고 적는다. README는 Lean 개발이 두 방향을 모두 포함한다고 적는다.
- **읽는 법**: 이 결과는 Morgenstern과 충돌하지 않는다. 원고 스스로 임의의 스칼라 계수와 중간값 재사용을 허용한다고 밝히므로, FFT가 최적이라는 통념은 계수를 제한한 모델의 결론이었다고 읽는다.
- **같은 묶음의 정수 곱셈**: 결정론적 multitape Turing machine에서 n비트 곱셈을 n(1 + log n)^(1/2+o(1)) 시간에 하는 상한과, variable-count Weak ETH를 가정한 Ω(n√(log n)) 하한을 함께 주장한다. 이 가정은 0 < δ < 1인 어떤 고정된 δ를 골라도 변수 v개의 3-SAT을 2^O(v^(1−δ)) 곱하기 입력 길이의 다항식 시간에 푸는 결정론적 알고리즘이 없다는 것이다. 원고는 같은 저장소와 Anthropic의 ETH 반증 주장(부분지수 3-SAT 알고리즘)이 원래 ETH만 반증하고 이 약한 가정과는 양립한다고 적는다(2^O(v/log v)도 이 가정과 양립하는 예로 든다). README는 Lean 개발이 상한 알고리즘, Weak ETH 아래의 하한과 그 결과인 최적 지수까지 증명한다고 적는다. 하한은 조건부다.

## 같은 주의 대수 회로 분리 주장: VP ≠ VNP

VP와 VNP는 Valiant가 정의한 다항식 계열의 대수 복잡도 클래스다. VP는 다항 개의 변수와 다항 차수를 갖고 다항 크기 산술 회로로 계산되는 계열이고, VNP는 여기에 다항 개의 보조 입력을 0과 1로 둔 모든 경우의 합을 더 허용한다(OpenAI 원고 서론의 정의). 둘의 분리는 P 대 NP의 대수 회로판으로 불린다. 두 회사가 몇 시간 차이로 분리 증명을 저장소에 올렸다(Anthropic 2026-11-23 21:43 UTC, OpenAI 11-24 01:30 UTC).

- **Anthropic**: 내부 연구용 Claude 모델이 찾았다고 밝힌다. 모든 체에서 Hamilton 순환 다항식(표수 2가 아니면 퍼머넌트도)의 회로가 충분히 큰 m에서 m^(c(log m)^(1/3))개보다 많은 게이트를 요구하고 근사 회로도 같다는 진술이다. 논문과 Lean 형식화를 모두 AI가 썼고 사람 수학자가 확인하지 않았으며, 이 결과가 P 대 NP를 해결하지 않는다고 README에 적었다.
- **OpenAI**: 2026-11-06 얻은 결과로 명시적 VNP 계열의 border 산술 회로 크기 하한 exp(Ω((log n)^(5/4)))를 주장한다. README가 연결한 Lean 파일은 이항 게이트 모델에서 각 체마다 두 클래스가 다르다는 정리를 담고, 그 근거로 쓰인 Lean 정리는 정확한(exact) 회로의 크기가 어떤 다항식보다도 결국 커진다는 초다항 형태다. 원고의 border 회로 하한 수치가 그대로 형식화됐는지는 이 파일들로 확인하지 못했다. 2026-11-24 나온 텐서 기하 묶음 원고가 이 결과를 포함한다고 적는다.

두 주장이 같은 방법인지는 확인하지 못했다. 불 회로의 P 대 NP는 여전히 미해결이다([[P-vs-NP-Implications|P 대 NP의 함의]]).

## 결과를 읽는 순서

1. 무엇의 지수인가: 정사각인지 직사각인지, 어느 체인지, 산술 연산 수인지 비트 연산 수인지.
2. 상한인가 하한인가. 하한이면 계산 모델(나눗셈 허용, 계수 크기 제한, 게이트의 형태)이 무엇인가.
3. Lean 형식화의 모델과 진술이 원고와 같은가.
4. 저자와 독립된 재증명이나 검토가 있는가. 이번 묶음에서 상한 9/4는 다른 저자의 프리프린트 재증명이 있고(심사 상태 미확인), 하한은 찾지 못했다.
5. 실무에 오는 변화가 상수, 비트 복잡도와 메모리 계층을 거쳐도 남는가.

### 사례: 발표의 규모를 바라보는 연구자의 반응

Aaronson은 2026-11-25 블로그에서 ω = 9/4와 푸리에 변환 결과를 소개하며 리만 가설 증명 발표가 벌써 지난주 소식처럼 느껴진다고 적었다. OpenAI나 Anthropic이 직접 낸 증명은 반대 정보가 없는 한 맞다고 보겠다는 자기 기준도 밝혔지만, 회사들이 Lean 인증서로 주장을 뒷받침해 왔다는 경험에 기댄 개인 기준이다. 연구소들이 현재 배포된 암호를 깰 알고리즘 쪽에서 큰 결과를 쥐고 있다고 여러 믿을 만한 경로로 거의 확신한다고도 적었다. 그러나 세부를 보거나 연구소 사람에게 직접 듣기 전에는 그 구체적 성격을 훨씬 덜 확신하며 검증되지 않은 소문을 퍼뜨리고 싶지 않다고 덧붙였으므로, 이 문서는 그 말을 사실로 쓰지 않는다. 암호 쪽의 위험 판단은 [[PQC-Migration#무엇이 언제 위험한가|양자내성암호 전환의 위협 모델]]에 둔다.

## 확인할 질문

1. Strassen의 2×2 개선이 모든 크기의 지수를 낮추는 이유를 텐서 제곱으로 설명할 수 있는가?
2. rank 하한 3n² − o(n²)이 ω의 하한을 2보다 올리지 못하는 이유는 무엇인가?
3. FFT의 N log N 하한과 N(log N)^(1/2+o(1)) 주장이 동시에 맞을 수 있는 조건은 무엇인가?
4. ω = 9/4가 맞아도 BLAS의 행렬 곱 구현이 바뀌지 않을 이유를 둘 이상 들 수 있는가?

## 출처

- [The matrix multiplication exponent is nine fourths — GitHub, OpenAI](https://github.com/openai/math/tree/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026) — 2026-11-24판. 2026-11-29 README, 서론(정리, 회로 모델, 하한 게이트 수, 나눗셈 게이트를 쌍선형 곱으로 옮기는 보조정리의 서술, 상한의 출처), 이전 결과 절(기존 rank와 border rank 하한)과 참고문헌(표의 게재처, 후속 문헌) 대조. 증명은 검증하지 않음
- [Lean formalization scope 107 — GitHub, OpenAI](https://github.com/openai/math/blob/main/lean/docs/107.md) — 2026-11-29 나눗셈 없는 프로그램 모델과 정사각, 쌍대 지수의 형식화 범위 확인. 빌드는 실행하지 않음
- [Complex Matrix Multiplication Below 2.258 and Rectangular Bounds — GitHub, OpenAI](https://github.com/openai/math/tree/main/preprints/Complex-Matrix-Multiplication-Below-2.258-and-Rectangular-Bounds-September-24-2026) — 2026-09-24자 원고. 제목과 날짜만 저장소 목록과 형식화 범위 문서로 확인
- [An Upper Bound of 9/4 for the Matrix Multiplication Exponent — GitHub, OpenAI](https://github.com/openai/math/tree/main/preprints/Matrix-Multiplication-Nine-Fourths-October-2-2026) — 2026-10-02자 원고. 제목과 날짜만 확인했고, 복소수체 한정은 11월 원고 서론의 서술로 확인
- [New Bounds for Matrix Multiplication: from Alpha to Omega — arXiv, Virginia Vassilevska Williams 외](https://arxiv.org/abs/2307.07970) — 2023-07 v1. 2026-11-29 초록의 2.371552와 SODA 2024 표기 확인
- [math history — GitHub, OpenAI](https://github.com/openai/math/blob/main/history.md) — 2026-11-29 11월 23일과 24일 항목(결과군 379와 380, VP와 VNP 원고 포함 관계) 확인
- [The logarithmic exponent of finite Fourier transforms — GitHub, OpenAI](https://github.com/openai/math/tree/main/preprints/The-logarithmic-exponent-of-finite-Fourier-transforms-November-24-2026) — 2026-11-24판. 2026-11-29 README, 서론의 게이트 정의와 정리, 이전 결과 절의 Morgenstern 조건 대조
- [The logarithmic exponent of integer multiplication on tapes — GitHub, OpenAI](https://github.com/openai/math/tree/main/preprints/The-logarithmic-exponent-of-integer-multiplication-on-tapes-November-24-2026) — 2026-11-24판. 2026-11-29 README의 상한, 조건부 하한과 형식화 범위, 서론의 variable-count Weak ETH 정의, 이전 결과 절의 ETH 반증 주장과의 관계 확인
- [VP and VNP are different — GitHub, OpenAI](https://github.com/openai/math/tree/main/preprints/VP-and-VNP-are-different-November-23-2026) — 2026-11-23판. 2026-11-29 README의 하한 진술과 포함 관계, 원고 서론의 VP와 VNP 정의, README가 연결한 Lean 파일(`ClassSeparation.lean`)과 그 근거 정리(`Separation.lean`, 정확한 회로의 초다항 하한)의 진술, 형식화 범위 문서 379, 추가 기록(PR #5 병합, 2026-11-24 01:30 UTC) 확인. 사본은 작업 폴더에 저장
- [vp-vnp README — GitHub, Anthropic](https://github.com/anthropics/formal-math/blob/main/vp-vnp/README.md) — 2026-11-29 진술, 작성 주체, 사람 검토 없음과 P 대 NP 비해결 문장, 검사 절차, 병합 기록(PR #51, 2026-11-23 21:43 UTC) 확인. 빌드는 실행하지 않음
- [Matrix Multiplication from Polynomial Packings: A Constructive and Elementary Proof of ω ≤ 9/4 — arXiv, Rafael Pass](https://arxiv.org/abs/2610.28627) — 2026-10-20 v1, 10-30 v2. 2026-11-29 초록 확인
- [Tensor value and the 9/4 bound for matrix multiplication — arXiv, Mahmut Levent Doğan 외](https://arxiv.org/abs/2611.09716) — 2026-11-06. 2026-11-29 초록의 해설 성격과 모든 체 성립 확인
- [More Asymmetry Yields Faster Matrix Multiplication — arXiv, Josh Alman 외](https://arxiv.org/abs/2404.16349) — 2024-04 v1. 2026-11-29 저자, 레이저 방법 개선과 SODA 2025 표기 확인. 표의 2.371339는 v1 기준 수치(Wikipedia 표)이고 2026-08 v3 초록은 2.371177을 적는다
- [Improving the matrix multiplication exponent with modern optimization and AlphaEvolve — arXiv, Emilien Dupont 외](https://arxiv.org/abs/2608.16884) — 2026-08-17. 2026-11-29 초록의 상한 2.371177과 AlphaEvolve 사용 확인
- [Computational complexity of matrix multiplication — Wikipedia](https://en.wikipedia.org/wiki/Computational_complexity_of_matrix_multiplication) — 2026-11-29 정의, 연도별 상한 표, Raz 하한, galactic algorithm과 실사용 서술, 2026 주장의 검토 상태 문장 확인
- [HOLY SHIT HOLY SHIT HOLY SHIT HOLY SHIT — Shtetl-Optimized, Scott Aaronson](https://scottaaronson.blog/?p=10379) — 2026-11-25, 11-26 갱신. 2026-11-29 본문 HTML을 내려받아 결과 소개, 하한에 대한 예상, 신뢰 기준, 암호 소문에 대한 태도의 문장 확인. 댓글은 일부만 읽음
- [세상에, 세상에, 세상에, 세상에: 지금 벌어지는 일의 엄청난 규모 — GeekNews](https://news.hada.io/topic?id=37850) — 학습 계기. 발췌의 정확히 9/4와 하한은 원고 기준으로 모델 조건을 붙였다

## 관련 문서

- [[Algorithm-Complexity|시간복잡도와 Big O, P-NP]] — 상한과 하한, 정수 곱셈의 사례
- [[P-vs-NP-Implications|P 대 NP의 함의]] — 증명 장벽과 대수 회로판 분리 주장
- [[AI-Assisted-Mathematical-Research|AI 보조 수학 연구]] — Lean 형식 진술의 대조
- [[LLM-Inference-Bottlenecks|LLM 추론 병목]] — 행렬 곱의 실제 시간을 정하는 메모리 이동
- [[알고리즘(Algorithm)|알고리즘 인덱스]]
