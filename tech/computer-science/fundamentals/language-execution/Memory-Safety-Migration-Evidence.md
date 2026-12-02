---
tags: [cs, fundamentals, programming-language, memory-safety, rust, data-race, gc, incident]
status: done
verified_at: 2026-12-02
category: "CS - 기초"
aliases: ["Memory Safety Migration Evidence", "메모리 안전 언어 전환의 근거와 한계", "왜 Rust로 옮기는가", "Rust 도입 근거"]
---

# 메모리 안전 언어 전환의 근거와 한계

Rust 같은 메모리 안전 언어로 옮기는 이유는 실행 속도보다 결함이 발견되는 시점에 있다. 같은 부류의 결함을 사람의 주의나 실행 시험에 맡기면 배포 뒤에 드러나고, 컴파일러의 규칙으로 바꾸면 빌드 단계에서 거절된다. 언어별 메모리 관리 방식과 보안 기관의 권고는 [[Programming-Language-Landscape|프로그래밍 언어 지형과 구분 기준]]에, 소유권과 대여 규칙 자체는 [[Rust-Ownership-and-Borrowing|Rust 소유권과 대여]]에 있다. 이 문서는 전환을 판단할 때 쓰는 근거와 전환해도 남는 위험을 다룬다.

## 결함의 대부분이 같은 부류에서 나온다

| 출처 | 수치 | 범위 |
|---|---|---|
| Microsoft MSRC(2019-07) | Microsoft가 고치고 CVE를 부여한 보안 취약점의 근본 원인 중 약 70%가 메모리 안전 문제 | 해마다 비슷한 비율이 10년 넘게 이어졌다고 설명 |
| Chromium 보안 팀 | 높은 심각도 보안 버그의 약 70%가 메모리 안전 문제이고 그 절반이 use-after-free | 2015년 이후 Stable 채널에 영향을 준 high, critical 버그 912건 분석 |

두 조직 모두 숙련된 개발자와 리뷰, 퍼징을 갖춘 곳이다. 비율이 오래 유지됐다는 사실은 교육과 주의로 이 부류를 줄이는 데 한계가 있다는 근거로 쓰인다. 다만 이 수치는 C, C++ 중심 코드베이스의 취약점 구성이고, 메모리 안전 언어로 바꿔도 남는 70% 밖의 결함(논리, 인증, 주입)은 그대로다.

## 메모리를 관리하는 세 가지 방식

- **사람이 관리한다(C, C++):** 해제 시점을 코드가 정한다. 해제한 메모리를 옛 포인터로 다시 읽는 use-after-free는 컴파일 경고 없이 빌드되고, 실행하면 다음 할당이 그 자리에 쓴 값을 읽는 식으로 정의되지 않은 동작이 된다. 여러 번 실행해 같은 값이 나와도 동작이 보장된 것은 아니다.
- **런타임이 회수한다(Java, Go, Python 등):** 도달할 수 없는 객체를 GC가 찾아 회수하므로 해제 실수가 사라지는 대신, 회수 작업이 CPU를 쓰고 시점을 프로그램이 정하지 않는다.
- **컴파일러가 소유권을 검사한다(Rust):** 값의 소유자는 하나이고, 소유자가 스코프를 벗어나면 그 자리에서 해제된다. 참조는 소유자보다 오래 살 수 없다는 규칙을 컴파일러가 확인하므로 해제된 메모리를 가리키는 참조는 빌드되지 않는다. 이동한 값을 다시 쓰면 `E0382`로 거절된다.

### 사례: GC 주기가 꼬리 지연을 만든 경우

Discord의 Read States 서비스(사용자가 어떤 채널과 메시지를 읽었는지 추적하며 접속, 전송, 읽기마다 호출되는 핫 경로)는 Go로 구현했을 때 약 2분마다 지연이 튀었다(2020-02 공개 글, Go 1.9.2 그래프 기준이며 1.8, 1.10에서도 개선이 없었다고 함).

- 할당이 적어 GC가 자주 돌 이유는 없었지만, 당시 Go 런타임은 최소 2분마다 GC를 강제로 실행했고 그때마다 큰 LRU 캐시 전체를 스캔해야 했다.
- GC Percent 조정은 효과가 없었다. 캐시를 줄이고 나누면 튀는 폭은 줄었지만 DB 조회가 늘어 p99가 나빠졌다.
- Rust로 다시 쓴 뒤 튀는 지연이 사라졌고, 지연, CPU, 메모리 모두 나아졌다고 밝힌다. 다시 쓰면서 자료구조(`BTreeMap`)와 복사 횟수도 바꿨으므로 개선 전부를 언어 차이로 볼 수는 없다.

판단에 쓸 점은 GC 정지가 평균보다 꼬리 지연에 드러난다는 것과, 언어를 바꾸기 전에 GC 기록과 지연 그래프의 시간축을 맞춰 원인을 확인해야 한다는 것이다. GC를 조절해 지연을 줄이는 방법은 [[AI-Infrastructure-Language-Layers#요청 처리 경로의 꼬리 지연과 GC|요청 처리 경로의 꼬리 지연과 GC]]와 [[JVM-GC|JVM GC]]에 있다. 특정 런타임 버전의 동작이므로 현재 버전의 GC 설정과 대조한다.

## 시험은 결함이 있다는 것만 보여 준다

두 스레드가 같은 카운터에 각각 100만 번 1을 더하면 답은 200만이어야 하지만, 동기화 없이 실행하면 그보다 작게 나온다. 한 번 더하기가 읽기, 더하기, 쓰기 세 동작이라 두 스레드가 같은 값을 읽고 같은 값을 쓰면 한 번이 사라진다(lost update).

```text
스레드 A: 읽기(41) ─ 더하기 ─ 쓰기(42)
스레드 B:     읽기(41) ─ 더하기 ─ 쓰기(42)   → 두 번 더했는데 1만 증가
```

- 두 스레드의 세 동작이 섞이는 순서는 C(6,3) = 20가지이고, 결과가 맞는 순서는 한 스레드의 세 동작이 통째로 먼저 끝나는 2가지뿐이다. 반복 횟수가 줄면 충돌 확률이 낮아져 대부분의 실행이 맞고 가끔만 틀리므로, 시험 환경에서는 통과하고 운영 부하에서 틀리는 형태가 된다.
- 실행 순서를 모두 돌려 볼 수 없으므로 100번 실행해 100번 맞아도 경쟁이 없다는 증명이 되지 않는다. 실행 경로만 보는 도구(Go race detector, ThreadSanitizer)도 실행한 경로에서만 찾는다([[Go-Concurrency-Patterns-and-Pitfalls#공유 상태: data race와 Mutex|Go race detector의 범위]]).
- Rust의 참조 규칙(공유 참조는 여럿, 가변 참조는 한 번에 하나)을 스레드 경계에 적용하면, 같은 변수를 두 스레드가 가변으로 빌리는 코드는 빌드되지 않는다. `AtomicU64`나 `Mutex`처럼 동시 접근을 허용하는 타입으로 바꿔야 빌드된다. 이 보장은 data race에 한정되고 일반 경쟁 상태와 데드락은 막지 않는다([[AI-Infrastructure-Language-Layers#메모리 안전과 data race를 컴파일 시점에 검사한다|안전한 Rust의 보장 범위]]).

컴파일 시점 검사로 옮긴다는 것은 기다리는 쪽을 바꾼다는 뜻이다. 사용자가 겪던 실패를 작성자가 빌드 단계에서 겪는다. 모든 검사가 컴파일 시점으로 가지는 않는다. 배열 범위를 벗어난 인덱스는 빌드되지만 실행 중 그 자리에서 panic으로 멈추고, 값이 없을 수 있는 `Option`은 꺼내기 전에 없을 때의 처리를 코드에 적어야 빌드된다.

## 전환 전략: 새 코드부터 바꾼다

Android는 기존 C, C++ 코드를 다시 쓰는 대신 새로 쓰고 활발히 개발하는 코드를 메모리 안전 언어로 옮기는 전략을 택했다(2024-09 글에서 설명한 방향을 2025-11 글이 이어받음).

- 2025년 데이터에서 메모리 안전 취약점이 전체 취약점의 20% 아래로 처음 내려갔다(연말 두 달 전 집계라 거의 확정치라고 밝힘).
- Android 플랫폼의 Rust 약 500만 줄에서 메모리 안전 취약점 후보는 출시 전에 고친 1건(CVE-2025-48530)이었고, 이를 백만 줄당 0.2건으로 환산했다. C, C++는 백만 줄당 1,000건에 가깝다고 보고 1000배 넘게 줄었다고 표현한다. 후보 한 건에 기댄 보수적 추정이라는 단서를 저자가 붙였다.
- 같은 크기의 변경에서 Rust 변경의 롤백률이 C++보다 약 4배 낮고 코드 리뷰 시간이 25% 적었다고 밝힌다. 안전성과 개발 속도가 반대로 움직이지 않는다는 근거로 든 수치다.
- 메모리 안전 언어는 전략의 일부이며 하드닝된 할당자(Scudo), unsafe Rust 교육 같은 다층 방어를 함께 둔다.

새 코드부터 바꾸는 이유는 두 가지로 정리된다. 다시 쓰기는 기존 동작 보존과 회귀 위험이 크고, 결함은 새로 쓰거나 고친 코드에 몰리기 때문이다. 기존 언어와 섞여 쓰이는 동안 경계를 넘는 값에는 새 언어의 보장이 약해진다. 점진 교체 일반론은 [[Legacy-Modernization-Strategies|레거시 현대화 전략]], 설치 기반이 실제로 바뀐 Linux Binder 사례는 [[Language-Adoption-Signals#설치 기반과 신규 채택은 다른 질문이다|언어 채택 지표]]에 있다.

## AI가 쓴 코드와 컴파일러 피드백

AI 에이전트는 코드를 빠르게 대량으로 만들지만 틀린 코드도 같은 속도로 만든다. 사람이 모두 읽을 수 없을 때, 규칙을 어긴 코드를 기계적으로 거절하고 오류 위치와 이유를 돌려주는 검사기는 에이전트의 수정 루프를 닫는 피드백이 된다. 엄격한 컴파일러는 이 검사기의 일부를 맡는다(해석).

- Anthropic은 Claude 16개를 병렬로 돌려 Rust로 C 컴파일러(약 10만 줄, Rust 표준 라이브러리만 의존)를 만들었다(2026-02 공개). 약 2,000개 세션과 2만 달러 조금 안 되는 API 비용이 들었고, x86, ARM, RISC-V에서 Linux 6.9를 빌드한다.
- 이 사례에서 정확성을 맡은 것은 Rust 컴파일러가 아니라 고품질 컴파일러 테스트 묶음과, 커널 빌드를 GCC와 나눠 비교하는 known-good oracle이었다. 저자는 검증기가 거의 완벽해야 에이전트가 엉뚱한 문제를 풀지 않는다고 강조한다.
- 한계도 함께 밝힌다. x86 16비트 실모드 코드 생성은 GCC를 호출하고, 자체 어셈블러와 링커가 없으며, 생성 코드는 최적화를 끈 GCC보다 비효율적이다. 테스트 통과를 완료로 착각하기 쉽다는 경고도 있다.

정리하면 컴파일러는 메모리와 타입 규칙을 어긴 코드를 거르지만, 의도한 동작인지는 테스트와 비교 기준이 판단한다. 에이전트가 쓴 Rust를 받을 때의 lint와 unsafe 점검은 [[Rust-Style-Guide|Rust 스타일 가이드]], 대규모 이식 사례는 [[Agent-Language-Port|에이전트 언어 이식]]에 있다.

## 전환해도 막지 못하는 것

### 사례: Cloudflare 2025-11-18 장애

2025-11-18 11:20 UTC부터 Cloudflare 네트워크의 핵심 트래픽 전달이 실패했고, 주요 영향은 14:30에, 전체 정상화는 17:06에 끝났다.

1. ClickHouse 권한 변경으로 Bot Management의 feature 파일을 만드는 질의가 다른 스키마(`r0`)의 컬럼까지 중복으로 반환했다. 질의가 데이터베이스 이름으로 거르지 않았기 때문이다.
2. feature 파일의 크기가 두 배가 됐다. 런타임은 메모리를 미리 할당하려고 feature 수를 200개로 제한하고 있었다(평소 사용량은 약 60개).
3. 새 프록시 FL2의 Rust 코드가 이 한도 초과를 `Result`의 `Err`로 받았고, 그 값을 `unwrap()`해 `called Result::unwrap() on an Err value`로 panic했다.

Rust는 실패할 수 있는 연산을 `Result`로 돌려주고 처리 방식을 코드에 적게 하지만, `unwrap()`은 실패하면 멈추겠다는 선택을 적은 것이다. 컴파일러는 처리가 적혀 있는지만 보고 그 처리가 운영에서 적절한지는 보지 않는다. Cloudflare가 내놓은 후속 조치도 언어가 아니라 운영 설계에 있다. 자사가 생성한 설정 파일도 사용자 입력처럼 검증하고, 기능별 전역 kill switch를 늘리고, 코어 덤프와 오류 보고가 자원을 고갈시키지 않게 하고, 모든 핵심 프록시 모듈의 오류 상황 실패 방식을 검토한다는 것이다.

### 보장 범위 밖

- **논리와 설정 오류:** 위 사례처럼 빌드를 통과한 코드도 잘못된 입력을 만나면 의도대로 실패한다. 실패가 메모리 오염 대신 명확한 panic이 된다는 점은 나아진 것이지만 가용성 문제는 남는다.
- **`unsafe`와 외부 함수 경계:** 컴파일러 검사를 끄고 작성자가 불변조건을 책임지는 영역이다. 범위를 좁히고 이유를 남겨 리뷰한다([[Rust-Soundness-and-Lifetime-Boundaries|Rust 건전성과 수명 계약]]).
- **메모리 누수, 일반 경쟁 상태, 데드락:** 소유권과 data race 보장의 범위가 아니다.

## 도입 비용

- 규칙에 맞게 구조를 다시 짜는 학습 비용이 크다. 소유권을 따르지 않는 구조(부모와 자식이 서로 가리키는 그래프 등)는 `Weak`나 아레나 같은 우회가 필요하다([[Rust-Abstraction-Choices|Rust의 추상화 선택]]).
- Rust 프로젝트의 2025 State of Rust Survey(완료 응답 7,156건, 2026-03 결과 공개)에서도 언어가 점점 복잡해진다는 우려와 느린 컴파일, 저장 공간 사용이 생산성 제약으로 계속 꼽혔다. 문항별 비율은 차트로만 공개돼 이 문서에서는 옮기지 않았고, 결과 글 스스로 응답 7천 건으로 과하게 일반화하지 말라고 한다. 응답자는 대부분 Rust를 계속 쓰는 사람이다.
- 언어 간 순수 계산 속도는 C++와 비슷한 수준이라 속도만으로는 전환을 정당화하기 어렵다. 언어 교체로 얻는 속도의 상한은 [[Programming-Language-Landscape#언어 교체로 얻는 속도의 상한|언어 지형]]을 따른다.

## 판단 질문

- 이 구성요소의 결함 이력에서 메모리 안전 부류의 비중은 얼마인가? 네트워크 입력 파싱처럼 뚫리면 피해가 큰 자리인가?
- 지연 문제가 GC 때문이라는 근거가 있는가? GC 기록과 p99 그래프의 시간축을 맞춰 봤고, 런타임 설정으로 먼저 줄여 봤는가?
- 기존 코드를 다시 쓰려는가, 새 코드부터 바꾸려는가? 두 언어의 경계에서 어떤 보장이 약해지는가?
- 에이전트가 쓴 코드라면 컴파일 통과 외에 동작을 판정하는 테스트와 비교 기준이 있는가?
- `unwrap`, `expect`, panic이 운영 경로에 남아 있는가? 설정과 내부 생성 데이터도 외부 입력처럼 검증하는가?

## 면접 체크포인트

- 빅테크가 Rust로 옮기는 이유를 속도가 아닌 근거로 설명할 수 있는가? (메모리 안전 결함 비중, 발견 시점의 이동, Android의 새 코드 전략)
- 테스트를 많이 돌려도 data race가 없다고 말할 수 없는 이유는 무엇인가?
- Rust로 쓴 Cloudflare 프록시가 멈춘 이유는 무엇이고, 언어가 막아 주지 않은 부분은 무엇인가?
- GC 언어의 지연 문제를 언어 교체 없이 줄이는 방법과, 교체를 정당화하는 측정은 무엇인가?

## 출처

- [We need a safer systems programming language — Microsoft MSRC, Ryan Levick, Sebastian Fernandez](https://www.microsoft.com/en-us/msrc/blog/2019/07/we-need-a-safer-systems-programming-language) — 2019-07-18 게시. 2026-12-02 약 70% 문장과 기간 표현 대조
- [Chromium, Memory safety](https://www.chromium.org/Home/chromium-security/memory-safety/) — 2026-12-02 약 70%, use-after-free 절반, 912건 분석 기준 대조
- [Rust in Android: move fast and fix things — Google, Jeff Vander Stoep](https://blog.google/security/rust-in-android-move-fast-fix-things/) — 2025-11-13 게시. 2026-12-02 20% 미만, 백만 줄당 밀도와 근거, 롤백률과 리뷰 시간, 새 코드 중심 전략 대조
- [Eliminating Memory Safety Vulnerabilities at the Source — Google Security Blog](https://security.googleblog.com/2024/09/eliminating-memory-safety-vulnerabilities-Android.html) — 2024-09-25 게시. 2026-12-02 본문을 가져오지 못해 수치는 쓰지 않았고, 새 코드 중심 전략의 출발점이라는 사실만 2025-11 글로 확인했다
- [Why Discord is switching from Go to Rust — Discord Blog, Jesse Howarth](https://discord.com/blog/why-discord-is-switching-from-go-to-rust) — 2020-02-04 게시. 2026-12-02 서비스 역할, 2분 강제 GC, 시도한 조정, Go 버전과 Rust 재작성 결과 대조. 결과 수치는 그래프로만 있어 옮기지 않았다
- [18 November 2025 outage — Cloudflare Blog](https://blog.cloudflare.com/18-november-2025-outage/) — 2025-11-18 게시, 2026-07-17 수정. 2026-12-02 시간대, 원인 연쇄, 200개 한도, panic 메시지와 후속 조치 대조
- [Building a C compiler with a team of parallel Claudes — Anthropic Engineering, Nicholas Carlini](https://www.anthropic.com/engineering/building-c-compiler) — 2026-02-05 게시. 2026-12-02 에이전트 수, 규모, 비용, 빌드 대상, GCC oracle과 한계 대조
- [2025 State of Rust Survey Results — Rust Blog](https://blog.rust-lang.org/2026/03/02/2025-State-Of-Rust-Survey-results/) — 2026-03-02 게시. 2026-12-02 응답 수, 복잡성 우려와 컴파일 시간 언급 대조. 차트 속 비율은 확인하지 못해 쓰지 않았다
- [10 Years of Stable Rust: An Infrastructure Story — Rust Foundation, Graydon Hoare](https://rustfoundation.org/media/10-years-of-stable-rust-an-infrastructure-story/) — 2025-05-15 게시. 2009년 Mozilla 투자와 1.0 이후 10년 연혁 대조
- [클로드가 왜 자꾸 Rust로 만들까? 빅테크가 갈아타는 이유를 숫자로 뜯어봄 — YouTube, Number Theater](https://www.youtube.com/watch?v=QC2bL8W5KVE) — 2026-11-30 업로드, 2026-12-02 사람이 단 자막 전체 확인. 결함 비중, Android, Discord, Cloudflare, 컴파일러를 채점기로 보는 관점의 계기이며 사실은 위 1차 출처로 대조했다. 영상의 자체 측정(노트북 한 대의 게임 계산 시간, 실수 다섯 판, 카운터 실험 결과)과 설문 차트 수치는 재현하거나 원문과 대조하지 않아 옮기지 않았다

## 관련 문서

- [[Programming-Language-Landscape|프로그래밍 언어 지형과 구분 기준]] — 메모리 관리 방식 비교와 메모리 안전성 권고
- [[Rust-Ownership-and-Borrowing|Rust 소유권과 대여]] — 소유권 세 규칙, 참조 규칙, Option과 Result
- [[Rust-Soundness-and-Lifetime-Boundaries|Rust 건전성과 수명 계약]] — unsafe 계약
- [[Language-Adoption-Signals|프로그래밍 언어 채택 지표 읽는 법]] — 설문 수치와 설치 기반 교체 사례
- [[AI-Infrastructure-Language-Layers|AI 서비스 스택의 언어 계층]] — 꼬리 지연과 GC, data race 보장 범위
- [[Rust-Style-Guide|Rust 스타일 가이드]] — unwrap 규칙과 에이전트가 쓴 Rust 점검
- [[Agent-Language-Port|에이전트 언어 이식]] — 에이전트로 대규모 코드를 Rust로 옮긴 사례
