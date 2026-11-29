---
tags: [cs, compile, runtime, jvm, rust, jit]
status: done
verified_at: 2026-10-27
category: "CS&프로그래밍(CS&Programming)"
aliases: ["컴파일과 런타임", "개발 반복용 JIT", "Relax Rust JIT"]
---

# 컴파일과런타임

프로그래밍 언어의 문법과 실행 구현을 분리해서 본다. 한 언어가 영원히 "컴파일 언어" 또는 "인터프리터 언어"인 것이 아니라, 구현체가 소스를 어떤 중간 표현으로 바꾸고 언제 기계어를 만드는지가 실행 특성을 결정한다.

## 프로그래밍을 절차로 풀어내기

문제를 입력, 상태, 출력과 부작용으로 나누고 실행 순서를 글로 적는 방식은 좋은 설계 도구다. 하지만 모든 프로그램이 순서만 기술하는 것은 아니다. SQL처럼 원하는 결과를 선언하거나, 규칙과 제약을 기술하는 패러다임도 있다.

1. 입력과 출력의 계약을 정한다.
2. 상태가 언제 바뀌는지 적는다.
3. 실패, 경계값과 부작용을 표시한다.
4. 순서가 필요한 부분과 순서에 독립적인 부분을 나눈다.
5. 구현 뒤 계약과 실제 동작을 비교한다.

### 의사코드와 알고리즘

의사코드는 특정 언어의 문법 없이 절차의 동작과 분기를 적은 글이며, 들여쓰기로 어떤 단계가 어느 조건이나 반복에 속하는지 드러낸다. 블록형 언어든 텍스트 언어든 절차는 대체로 다음 요소의 조합으로 정리된다. 불리언 식과 명제의 관계는 [[Math-Logic-For-Programming|프로그래밍에 필요한 수학과 논리]]에서 다룬다.

| 요소 | 역할 | 예 |
|---|---|---|
| 함수 | 이름 붙인 동작. 입력을 받아 결과나 부작용을 만든다 | `open(middle)`, `call(person)` |
| 조건문 | 여러 경로 중 하나를 고른다 | `if`, `else if`, `else` |
| 불리언 식 | 분기와 반복 여부를 정하는 참/거짓 질문 | `person is on page` |
| 반복문 | 종료 조건을 만족할 때까지 단계를 되풀이한다 | `go back to line 3`, `while pages remain` |
| 변수 | 단계 사이에 이어지는 상태를 저장한다 | `counter = counter + 1`, `muted = !muted` |

알고리즘은 이런 단계를 모호하지 않게 나열한 유한한 절차이고, 유효한 모든 입력에서 끝나며 올바른 출력을 낼 때 정확하다고 한다. 같은 문제도 규칙을 어떻게 배열하느냐에 따라 걸리는 시간이 달라지므로 정확성을 먼저 확인하고 효율을 비교한다. 이름순으로 정렬된 n쪽 전화번호부에서 이름을 찾을 때 한 쪽씩 넘기면 정확하지만 최대 n번 확인한다. 두 쪽씩 넘기면 빨라지지만 목표를 지나쳤을 때 한 쪽 되돌아가 확인하는 보완이 없으면 답을 놓칠 수 있다. 가운데를 펼쳐 절반을 버리는 방식은 쪽수가 두 배가 되어도 확인이 한 번만 늘어 약 log₂ n번에 끝나지만, 정렬이라는 입력 조건이 깨지면 정확성도 함께 깨진다 ([[Algorithm-Complexity|시간복잡도]], [[Algorithm-Searching|선형 검색과 이진 검색]], [[Binary-Search-and-LIS|이분탐색과 LIS]]).

반복문 안에서 일정 간격으로 입력 상태를 확인하는 폴링은 확인 간격보다 짧은 입력을 놓칠 수 있고, 간격보다 오래 유지된 입력을 여러 번 처리할 수 있다. 키를 누를 때마다 불리언 변수를 한 번씩 토글해야 한다면 입력이 생길 때 한 번 실행되는 이벤트 처리 방식을 먼저 검토한다. 다만 키를 누르고 있으면 시스템 설정에 따라 같은 키 이벤트가 반복되므로(브라우저는 `keydown`의 `repeat`로 표시한다) 반복 이벤트는 거른다.

## 소스에서 실행까지

일반적인 구현은 다음 단계 일부를 조합한다.

`source -> token/AST -> IR 또는 bytecode -> machine code -> execution`

- **프런트엔드**는 문법과 의미를 분석해 AST나 중간 표현을 만든다.
- **컴파일러**는 한 표현을 다른 표현으로 번역한다. 목적물이 곧바로 기계어일 필요는 없다.
- **어셈블러**는 어셈블리 코드를 object file의 기계 명령과 메타데이터로 바꾼다.
- **링커**는 여러 object와 library의 symbol을 연결해 실행 파일이나 library를 만든다.
- **로더와 런타임**은 파일을 주소 공간에 배치하고 필요한 실행 환경을 준비한다.

GCC driver의 전형적인 native build는 preprocessing, compilation proper, assembly, linking 순서다. `-E`, `-S`, `-c`로 각 단계 뒤에 멈출 수 있다. 이것은 대표적인 파이프라인이지 모든 언어 구현의 보편 규칙은 아니다.

### 컴파일러 구성 요소를 교체하는 방식: rustc 사례

문법은 그대로 두고 컴파일러의 핵심 구성 요소를 다시 구현하기도 한다. 2026년 rustc는 여러 구성 요소를 동시에 바꾸고 있어 단계를 나눠 보기 좋다. 아래 상태는 2026-10-27 확인 기준이다.

| 구성 요소 | 역할 | 상태 |
|---|---|---|
| 차세대 trait solver | trait bound가 성립하는지 판정하는 타입 시스템의 핵심 | 2026-08부터 nightly 기본값. 수개월 안 안정화 계획. 발표는 Rust 컴파일러의 첫 릴리스 이후 가장 큰 단일 변경이라 부르고 200개 넘는 이슈를 고친다고 밝혔다 |
| Polonius alpha | 대여(borrow)의 유효성을 검사하는 borrow checker | 2026-08부터 nightly 기본값. 연내 안정화 목표 |
| 병렬 front-end | 파싱, 매크로 확장, 타입 검사 같은 front-end 작업을 여러 코어로 나눈다 | 2026 project goal로 안정화 보고서를 준비 중. 2026-09-30 maintainer 보고는 10월 nightly 기본 적용을 목표로 적었다 |
| LLVM 백엔드 | 최적화와 기계어 생성 | compiler 성능 분류에 참여하는 기여자가 LLVM 23 갱신이 뚜렷한 컴파일 시간 개선을 냈다고 보고했다. 적용 Rust 버전과 개선 폭은 1차 출처로 확인하지 못했다 |

교체는 실험 flag로 시작해 nightly 기본값으로 바꾸고, 사용자 보고와 성능 측정으로 문제를 줄인 뒤 안정판에 넣는 순서를 따른다. 사용자 쪽에서 보이는 영향은 세 가지다.

- **nightly 우연 의존**: nightly에서만 기본값인 새 구현이 받아들이는 코드를 쓰면 안정판에서 컴파일되지 않을 수 있다. trait solver 발표가 이 위험을 직접 경고한다.
- **이전 동작으로 돌리는 flag**: trait solver는 `-Znext-solver=coherence`, Polonius는 `-Zpolonius=off`로 이전 동작을 쓸 수 있다고 안내됐다. nightly 전용 flag라 영구 설정이 아니라 문제 보고와 임시 우회에 쓴다.
- **컴파일 시간의 분포**: 상위 crate 대부분은 이전과 비슷했지만 일부는 빨라지거나 느려졌다. trait solver 발표는 datafusion이 8배 넘게 빨라졌다고 했고, Polonius 발표는 대여가 많은 crate에서 최악 2~3배 느려진 사례를 밝혔다. 평균이 아니라 자기 crate를 측정해 판단한다.

정확성 개선과 성능 비용이 함께 바뀌는 교체라 받아들이는 프로그램의 범위와 비용(컴파일 시간, 메모리)을 따로 본다. Polonius alpha는 위치를 구분하는(location-sensitive) 분석으로 NLL이 거부하던 일부 조건부 대여 반환(`get_mut_or_default` 같은 형태)을 받아들이지만, 2026-08 발표 기준 분석 작업량은 NLL과 같거나 더 많고 받아들이는 프로그램의 범위도 이전 Polonius 실험 구현과 일부 다르다. 같은 언어를 다른 구현 언어로 옮기는 사례는 [[TS-Native-Compilers|TypeScript 네이티브 컴파일러]]에 정리한다.

## AOT, interpreter와 JIT

| 방식 | 번역 시점과 실행 | 주의점 |
|---|---|---|
| AOT | 배포 또는 실행 전에 target code 생성 | target ABI와 CPU, 배포 단위를 확인 |
| interpreter | 중간 표현의 연산을 runtime이 해석 | 반드시 소스 한 줄씩 실행하는 것은 아님 |
| bytecode VM | source를 portable instruction으로 바꾼 뒤 VM에서 실행 | VM 구현이 해석, JIT 또는 둘 다 선택 가능 |
| JIT | 실행 중 관측한 정보를 이용해 일부 코드를 target code로 최적화 | warm-up, compile cost와 deoptimization 고려 |

Java compiler는 JVM class file을 만들 수 있고 JVM 구현은 이를 해석하거나 native code로 컴파일할 수 있다. V8은 Ignition이 생성한 bytecode를 실행하고, 충분한 실행 정보가 쌓이면 TurboFan이 최적화된 machine code를 만든다. 가정이 깨지면 덜 최적화된 코드로 돌아갈 수 있다.

따라서 다음 단정은 피한다.

- native code가 모든 workload에서 언제나 가장 빠른 것은 아니다.
- interpreter가 언제나 source text를 한 줄씩 읽는 것은 아니다.
- VM을 쓴다고 반드시 느리거나, 한 번 만든 산출물이 모든 환경에서 그대로 실행되는 것은 아니다.
- startup, steady-state throughput, latency, memory, binary size와 배포 편의는 서로 다른 평가 축이다.

### 개발 반복용 JIT: AOT 언어를 실행하면서 컴파일하기

AOT 언어도 구현을 바꾸면 번역 시점을 실행 중으로 옮길 수 있다. Relax(Makepad 프로젝트, MIT)는 Cargo 패키지를 rustc, LLVM과 링커 없이 소스에서 바로 실행하는 실험적 Rust 라이브 컴파일러이자 JIT 런타임이다. 아래는 2026-11-29 확인한 저장소 README 기준이며 직접 실행하지 않았다.

- **계층형 컴파일:** 함수는 처음 호출될 때 인터프리터나 O1로 컴파일되고, 자주 실행되면 백그라운드에서 O3로 다시 컴파일돼 교체된다. 캐시는 모든 결과를 입력의 해시로 찾으므로 적중한 결과가 새로 컴파일한 결과와 같다는 설계다.
- **상태를 유지한 교체:** 저장하면 바뀐 함수만 다시 검사하고 컴파일해 실행 중인 프로세스에 끼워 넣는다. 교체되는 것은 함수 본문이고, 구조체 배치, import, trait와 impl 헤더, 매크로가 바뀌면 재시작해야 한다. 스택에 남아 있을 수 있는 기계어는 해제하거나 고쳐 쓰지 않아 교체가 안전한 대신 코드는 계속 쌓인다. `hello` 패키지의 코드 캐시만 120~190MB다.
- **검사를 실행 옆으로 미룬다:** 함수마다 실행 전에 타입을 검사하고 대여 검사는 백그라운드에서 돌린다(`--check-first`면 기다린다). 첫 실행이 빨라지는 대신 대여 오류가 실행이 시작된 뒤에 드러날 수 있다(해석).
- **제작자 측정:** 대형 3D 게임을 클린 체크아웃에서 첫 화면까지 M4 MacBook으로 11초에 띄웠고(비교 대상인 rustc 빌드의 약 3분은 측정 조건이 README에 없다), 컴파일 결과가 남은 두 번째 실행은 1.15초였다. 저장 뒤 92개 테스트 결과가 돌아오기까지는 2.2초였다. 이 수치의 기기는 밝히지 않았고, README의 다른 표는 같은 수치를 devhub가 warm 상태의 머신에서 테스트 실행을 살려 둔 조건으로 적는다. `relax test --live`는 테스트를 warm 상태로 두고 바뀐 함수에 들어간 테스트만 다시 돌린다. 대신 최적화된 코드는 rustc `--release`보다 느렸다. 21개 작업의 기하평균은 일반 CPU 대상 `cargo build --release` 대비 x64 1.12배, arm64 1.24배의 시간이고, `-C target-cpu=native` 빌드 대비 각각 1.22배, 1.25배다(2026-11-12, rustc 1.99.1, 3회 중앙값, 티어 상승 뒤 정상 상태). Relax는 늘 실행 중인 CPU에 맞춰 컴파일하므로 README는 native 쪽을 같은 조건의 비교로 보며, x64에서 일반 CPU 대비로 크게 앞선 두 작업(강체 물리, 게임 시뮬레이션 틱)도 native 대비에서는 뒤진다.
- **한계:** AI가 생성한 Rust 재구현이라 Rust 프로젝트와 무관하고 rustc의 안전 보장을 자동으로 물려받지 않는다. 아직 실행되지 않는 crate가 있고, Makepad 바깥 프로젝트에서는 가볍게만 시험했으며 Windows는 시험하지 않았다. `relax check`는 아직 `cargo check`보다 빠르지 않다.

개발 루프의 JIT는 위 표의 warm-up과 컴파일 비용에 구현 정확성이라는 축을 더한다. README도 배포물은 `cargo build --release`로 만들라고 하므로, 개발 중 실행 결과를 배포 빌드의 검증으로 대신하지 않고 CI와 배포는 공식 컴파일러 산출물로 확인한다(적용 제안).

### 인터프리터를 이루는 부품: 손으로 쓴 BASIC

BASIC 인터프리터는 몇 개의 고정 부품과 명령마다의 루틴으로 나눌 수 있다. 줄 편집기, 키워드를 짧은 토큰으로 줄여 저장하는 토큰화기, 토큰을 하나씩 꺼내 해당 루틴을 부르는 인출과 실행 루프, 수식 평가기, 변수 접근, 오류 출력, 처음 시작(cold boot)과 복구용 재시작(warm boot)이 고정 부품이고, 명령 이름과 진입점을 잇는 표와 오류 메시지 표가 둘을 연결한다. 부품마다 크기가 작아 따로 작성할 수 있다. 토큰화한 프로그램을 실행하므로 이 경우도 소스 글자를 한 줄씩 읽는 방식이 아니다.

Apple-1용 BASIC(뒤의 Integer BASIC)이 이 분해를 종이 위에서 한 사례다. 스티브 워즈니악은 1986년 연설에서, 어셈블러를 쓰려면 수천 달러의 시분할 사용료를 내야 해서 명령을 페이지 오른쪽에, 주소를 왼쪽에 적고 명령마다 16진 값을 찾아 손으로 어셈블했으며 작은 ALGOL 시뮬레이터로 BASIC 처리기를 시뮬레이션해 보았다고 회고했다. 첫 Apple II와 함께 낸 BASIC은 어셈블러를 거친 적이 없는 손으로 쓴 사본 하나뿐이었고, Apple에는 이 BASIC의 어셈블리 소스 목록이 없었다. 원본 소스가 없으면 나중에 기능을 덧붙이는 비용이 커진다(해석). 6502는 명령과 주소 지정 방식의 조합마다 opcode가 하나로 정해져 손 변환이 쉬운 편이라는 설명, Integer BASIC이 약 6KiB에 약 2,000개 명령이고 Apple-1판이 약 4KiB라는 수치는 Stack Exchange 답변자의 설명과 디스어셈블리 기반 추정이다.

## 고급어와 저급어

기계어는 ISA가 정의한 bit pattern이고, assembly language는 그 명령과 데이터를 사람이 다루기 위한 표기다. 고급 언어는 자료형, 함수, 객체, module 같은 추상화를 제공한다. 경계는 교육적 분류이며, inline assembly, intrinsic, FFI처럼 한 프로그램 안에서 층이 섞일 수 있다.

## API와 SDK

| 개념 | 핵심 | 형태 |
|---|---|---|
| API | 두 구성요소가 상호작용하는 계약 | 함수와 타입, protocol, endpoint, file format 등 |
| SDK | 특정 platform이나 product 개발을 돕는 배포 묶음 | API binding, library, build/debug tool, 문서와 sample 등 |

API는 함수 하나에 한정되지 않고 SDK도 단순히 API 여러 개의 합이라고 정의할 수 없다. SDK의 실제 구성은 제공자가 정한다. Android SDK도 platform tool, build tool, command-line tool과 platform package처럼 여러 구성요소를 배포한다.

## 판단 질문

- source가 어떤 중간 표현과 target으로 변환되는가
- 번역은 build time, load time, runtime 중 언제 일어나는가
- optimization은 정적 정보와 runtime profile 중 무엇을 쓰는가
- 산출물이 의존하는 ISA, ABI, OS와 runtime version은 무엇인가
- API compatibility와 SDK toolchain version을 어떻게 관리하는가

네이티브 배포에서 패키징, 바이트코드와 AOT를 구분하는 사례는 [[Native-Compilation-Compatibility|네이티브 컴파일과 호환성]]에 정리한다.

## 관련 문서

- [[CPU-Datapath-Control-and-Instruction-Cycle|CPU 데이터패스와 명령어 사이클]]
- [[Process-Lifecycle|프로세스 생명주기]]
- [[Digital-Fundamentals|디지털 기초]]
- [[Algorithm-Practice|알고리즘 문제를 절차로 바꾸는 법]]
- [[Math-Logic-For-Programming|프로그래밍에 필요한 수학과 논리]]
- [[Programming-Language-Landscape|프로그래밍 언어 지형과 구분 기준]]

## 실행 관리, 메모리 회수와 VM의 범위

Managed code는 runtime이 실행과 memory/type safety 같은 서비스를 관리한다는 뜻이며 .NET에서는 CLR의 계약을 가리킨다. 이를 GC 유무, native 기계어 유무와 하나의 축으로 묶지 않는다. 실행 모델, 메모리 회수, 안전성, 배포 단위는 별개다. GC가 있어도 도달 가능한 참조를 계속 보유하면 memory leak이 생기며 native interop 경계에서는 별도 lifetime과 platform 계약을 확인한다.

Bytecode와 source의 이식성은 runtime 자체가 모든 OS에서 같은 바이너리라는 뜻이 아니다. ISA/ABI별 runtime과 native library가 필요하다. 언어의 process VM은 한 프로그램에 실행 추상화와 서비스를 제공하고 system VM은 guest OS에 하드웨어 환경을 제공한다. Container는 host kernel을 공유하는 OS 격리이므로 두 VM과 구분한다.

## 출처

- 인프런 보충 강의: [이제 무엇을 배워야 할까요?](https://www.inflearn.com/courses/lecture?courseId=336749&unitId=281082)
- 인프런 보충 강의: [User mode와 Kernel mode 그리고 가상화까지!](https://www.inflearn.com/courses/lecture?courseId=329605&unitId=128256), [가상 메모리 소개](https://www.inflearn.com/courses/lecture?courseId=329605&unitId=128257)

- [Microsoft Learn, What is managed code?](https://learn.microsoft.com/en-us/dotnet/standard/managed-code)

- 인프런, 널널한 개발자 강사, [프로그래밍의 다른 이름 절차적 글쓰기](https://www.inflearn.com/courses/lecture?courseId=329605&unitId=128259), [컴파일과 고급어 저급어](https://www.inflearn.com/courses/lecture?courseId=329605&unitId=128264), [인터프리터](https://www.inflearn.com/courses/lecture?courseId=329605&unitId=128265), [API와 SDK](https://www.inflearn.com/courses/lecture?courseId=329605&unitId=128266)
- 부스트코스, 모두를 위한 컴퓨터 과학 (CS50 2019), [알고리즘](https://www.boostcourse.org/cs112/lecture/118999), [스크래치: 기초](https://www.boostcourse.org/cs112/lecture/119000), [스크래치: 심화](https://www.boostcourse.org/cs112/lecture/119001)
- [GCC, Options Controlling the Kind of Output](https://gcc.gnu.org/onlinedocs/gcc/Overall-Options.html)
- [Java SE 26, Java Virtual Machine Specification](https://docs.oracle.com/en/java/javase/26/docs/specs/jvms/index.html)
- [V8, Ignition interpreter](https://v8.dev/docs/ignition)
- [V8, Launching Ignition and TurboFan](https://v8.dev/blog/launching-ignition-and-turbofan)
- [Rust Blog, Enabling the next-generation trait solver on nightly](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/)
- [Rust Blog, Enabling the next iteration of the borrow checker on nightly](https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly/)
- [Rust Project Goals 2026, Polonius Alpha](https://goals.rust-lang.org/2026/polonius.html)
- [Rust Project Goals 2026, Parallel Front End](https://goals.rust-lang.org/2026/parallel-front-end.html)
- [rust-lang/rust #160895, Next-generation trait solver enabled on nightly](https://github.com/rust-lang/rust/issues/160895)
- [Kobzol, Upstream Rust maintenance report (August-September 2026)](https://kobzol.github.io/rust/2026/09/30/stf-august-september-2026.html)
- [Yoyo Code, 2026 is an exciting year for the Rust compiler (and me)](https://yoyo-code.com/2026-is-exciting-year-for-rust-compiler-and-me/)
- [GeekNews, 2026년은 Rust 컴파일러에게도, 나에게도 흥미진진한 해](https://news.hada.io/topic?id=35739)
- [Android Developers, SDK packages](https://developer.android.com/studio/intro/update)
- [W3C, UI Events](https://www.w3.org/TR/uievents/#dom-keyboardevent-repeat)
- [Retrocomputing Stack Exchange, How did Woz write the Apple 1 BASIC before building the computer?](https://retrocomputing.stackexchange.com/questions/17957) — 2021-02 질문과 채택 답변. 인터프리터 부품 분해, 6502 손 변환의 쉬움과 크기 수치는 답변자 설명
- [Apple II History, And Then There Was Apple](https://apple2history.org/museum-a-l/articles/ca8610/) — Call-A.P.P.L.E. 1986년 10월호에 실린 워즈니악의 Apple World 연설 전사. 2026-11-16 BASIC 절의 손 어셈블, 시분할 비용, ALGOL 시뮬레이터, 손으로 쓴 사본 하나 발언 대조
- [Apple II History, 3. The Apple II](https://apple2history.org/history/ah03/) — Integer BASIC의 어셈블리 소스 목록이 Apple에 없었다는 서술
- [GeekNews, Woz는 컴퓨터를 만들기도 전에 어떻게 Apple 1 BASIC을 작성했을까?](https://news.hada.io/topic?id=37196)
- [makepad/relax, README](https://github.com/makepad/relax) — 2026-11-29 계층형 컴파일, 라이브 교체와 재시작 조건, 메모리, stock과 native 두 기준선의 측정 조건과 한계 대조. 실행해 보지 않았고 rustc 약 3분의 측정 조건은 확인하지 못했다
- [GeekNews, Relax - Rust 코드를 바로 실행하고 수정 사항을 반영하는 JIT 컴파일러](https://news.hada.io/topic?id=37860)
