---
tags: [kotlin, coroutines, concurrency, structured-concurrency, flow]
status: done
verified_at: 2026-12-01
category: "CS&프로그래밍(CS&Programming)"
aliases: ["Kotlin 코루틴 기초", "Kotlin Coroutines Fundamentals", "kotlinx.coroutines 실무 규칙"]
---

# Kotlin 코루틴의 실행, 취소와 오류 경계

Kotlin 코루틴은 중단(suspend)할 수 있는 계산이다. 컴파일러는 `suspend` 메커니즘만 제공하고 `launch`, `async`, dispatcher, `Flow` 같은 API 대부분은 `kotlinx.coroutines` 라이브러리가 그 위에 만든다. 코루틴은 thread 위의 가벼운 추상화이므로 thread에서 생기는 공유 상태와 blocking 문제는 그대로 남는다. 이 문서는 실무에서 자주 틀리는 지점(동시성의 위치, dispatcher, 구조적 동시성, 취소, 예외 전파, Flow 선택)을 정리한다. 다른 언어와의 비교는 [[Async-vs-Threads|async/await와 스레드]]에 있다.

## 동시성은 코루틴을 어디서 나누는지로 생긴다

한 코루틴 안의 코드는 순차 실행된다. 목록의 원소마다 원격 호출을 동시에 하려면 원소마다 `async`를 시작하고 결과를 모은다.

```kotlin
suspend fun loadArticles(infos: List<ArticleInfo>): List<Article> = coroutineScope {
    infos
        .map { info -> async { Article(info, getComments(info)) } }
        .awaitAll()
}
```

- `async` 하나로 `map` 전체를 감싸면 코루틴이 하나뿐이라 작업은 여전히 순차다. 반환 타입이 `Deferred<List<Article>>` 하나로 나오는 것이 신호다.
- `async { f() }.await()`처럼 시작하자마자 기다리면 그냥 `f()`를 호출한 것과 같다. 다음 줄이 바로 결과를 필요로 하면 suspend 함수 호출로 충분하다.
- 여러 `Deferred`는 반복문에서 하나씩 `await`하기보다 `awaitAll`로 기다린다. 순차 `await`는 실패한 `Deferred` 차례가 와야 실패하지만 `awaitAll`은 어느 하나가 실패하면 바로 끝난다. 위 예시처럼 `coroutineScope`의 자식이면 실패가 scope를 취소하므로 차이가 작고, supervisor 아래나 자식이 아닌 `Deferred`를 기다릴 때 차이가 커진다.

## Dispatcher와 main safety

Dispatcher는 코루틴이 어느 thread나 thread pool에서 돌지 정한다.

| Dispatcher | 쓰임 | 기본 크기(문서 기준) |
| --- | --- | --- |
| `Dispatchers.Default` | CPU 계산. 상속한 context에도 dispatcher가 없을 때의 기본값 | CPU 코어 수, 최소 2 |
| `Dispatchers.IO` | 코루틴을 모르는 blocking I/O | 64와 CPU 코어 수 중 큰 값(JVM은 `kotlinx.coroutines.io.parallelism`으로 설정), thread는 필요할 때 만들고 닫는다 |
| `Dispatchers.Main` | UI thread. framework가 제공 | 플랫폼별 |
| `limitedParallelism(n)` | 기존 dispatcher 위의 view로 병렬 thread 수 상한 | n |

`withContext(dispatcher)`는 블록을 다른 dispatcher에서 실행하고 결과를 돌려주는 suspend 함수다. `coroutineScope`처럼 자식 코루틴을 기다리며 context 요소를 바꿀 수 있다는 점이 다르다.

suspend 함수는 호출자를 막지 않아야 한다(Android에서 main safety라고 부르는 원칙의 일반형). `suspend`를 붙여도 내부에서 `File.readBytes()` 같은 blocking API를 부르면 그 thread는 막힌다. blocking 호출을 `withContext(Dispatchers.IO)`로 옮기고, 호출하는 라이브러리 함수가 이미 non-blocking이면 그 바깥은 옮기지 않는다.

### limitedParallelism은 mutex나 semaphore가 아니다

`limitedParallelism(n)`은 동시에 쓰는 carrier thread 수만 제한한다. 동시에 시작된 코루틴 수는 제한하지 않고, 코루틴은 suspension point마다 서로 끼어든다. 그래서 suspension point를 사이에 둔 임계 구역은 `limitedParallelism(1)`이 보장하지 않는다. 다만 suspension 사이의 코드는 순차 실행과 happens-before가 보장되므로, suspend 없이 끝나는 상태 갱신을 한 view에 가두는(confinement) 용도로는 쓸 수 있다. 동시 실행 개수 상한은 `Semaphore`, suspend를 포함한 임계 구역은 `Mutex.withLock`, 단일 변수는 atomic 타입으로 지킨다. `Dispatchers.IO`의 view는 탄력적이라 IO의 병렬 상한에 묶이지 않는다. 문서의 예시대로 IO 위에 100과 60짜리 view를 만들면 최대 부하에서 64 + 100 + 60개 thread가 blocking 작업을 할 수 있고, 평소에는 적은 thread를 함께 쓴다.

여러 코루틴이 하나의 가변 변수를 고치면 thread와 같은 lost update가 생긴다. 다중 thread dispatcher에서 요청 handler를 돌리는 서버의 전역 카운터도 같다. 한 코루틴 안에서만 쓰는 가변 객체는 문제가 없고, 두 코루틴 이상이 접근할 때 동기화가 필요하다. 가능하면 공유 가변 상태 자체를 없앤다.

## 구조적 동시성과 scope의 출처

코루틴은 부모 Job 아래 자식으로 매달리고, 부모는 자식이 모두 끝날 때까지 완료되지 않는다. 이 계층이 취소 전파, 예외 전파와 누수 방지의 기반이다. scope는 다음 경로로 얻는다.

- **`coroutineScope { }` builder:** 작업을 동시에 나눠 계산하고 결과를 돌려주는 suspend 함수를 만든다. 반환되면 안의 코루틴이 모두 끝났다는 뜻이라 가장 추론하기 쉽다. 같은 이름의 `CoroutineScope` 인터페이스와 헷갈리지 않게 구분한다.
- **`CoroutineScope` 매개변수나 receiver:** 호출자의 계층에 새 코루틴을 붙이는 함수다. 코루틴을 시작만 하고 바로 돌아오므로 suspend 함수가 아니다. 그 코루틴의 취소와 예외 책임은 호출자에게 간다.
- **`CoroutineScope(Job())` 생성자:** 수명이 외부에서 관리되는 컴포넌트에 붙인다. 부모가 없는 root scope가 되므로 컴포넌트가 닫힐 때 `scope.cancel()`을 직접 불러야 한다. Android의 `viewModelScope`처럼 framework가 수명을 관리하는 경우가 있다. 가능하면 부모 scope의 Job에 연결해 계층 하나로 묶는다.
- **`GlobalScope`:** 계층 밖에서 코루틴을 시작해 취소, 누수 방지와 수명 연결을 모두 잃는다. 라이브러리가 delicate API로 표시하며, 애플리케이션 수명 전체를 사는 코루틴이 필요해도 root scope를 직접 만드는 편이 낫다.

## 취소는 협조적이다

취소 요청은 suspension point에서 `CancellationException`으로 나타난다. `delay` 같은 라이브러리 함수는 취소에 응하지만, `suspend`를 붙였다고 직접 짠 CPU 계산까지 취소되지는 않는다.

| 방법 | 동작 |
| --- | --- |
| `isActive` | 취소 여부를 Boolean으로 확인하고 정리 뒤 돌아간다 |
| `ensureActive()` | 취소됐으면 즉시 `CancellationException`을 던진다 |
| `yield()` | 취소를 확인하면서 thread를 양보해 같은 dispatcher의 다른 코루틴도 진행하게 한다 |

긴 CPU 작업에는 `yield()`가 취소 지점과 공정한 실행을 함께 준다. 정리는 `finally`와 `use`로 하고, 취소된 뒤 정리 과정에서 suspend 함수를 불러야 하면 `withContext(NonCancellable) { }`를 쓴다. `NonCancellable`을 `launch`나 `async`에 넣으면 부모와 자식 관계가 끊겨 부모가 기다리지도, 자식 실패에 반응하지도 않는다. 취소는 되돌릴 수 없으므로 더 할 일이 있으면 새 코루틴을 시작한다.

### CancellationException을 삼키지 않는다

`catch (e: Exception)`으로 모두 잡고 로그만 남기면 취소 신호가 사라진다. 반복문 안의 `delay`는 취소된 뒤 기다리지 않고 바로 예외를 다시 던지므로, 폴링 루프가 끝나지 않고 최대 속도로 도는 장애가 된다. JVM에서 `CancellationException`은 `IllegalStateException`의 하위 타입이라 `RuntimeException`, `Exception`, `Throwable`을 잡는 곳은 모두 해당한다.

- 처리할 수 있는 구체 예외만 잡는다.
- 넓게 잡아야 하면 `CancellationException`은 다시 던지거나 `ensureActive()`를 부른다. 후자는 자기 코루틴의 취소가 아닌 `CancellationException`을 받았을 때도 실제 상태로 판단한다.
- `runCatching`은 모든 `Throwable`을 감싸므로 코루틴 코드에서 취소 신호도 삼킨다.

## 예외 전파와 오류 경계

먼저 한 코루틴 안에서 `try/catch`로 처리해 예외가 코루틴 경계를 넘지 않게 한다. `launch`나 `async` 호출을 `try`로 감싸는 것은 효과가 없다. builder는 코루틴을 시작하고 바로 돌아오므로 나중의 실패를 잡지 못한다.

잡히지 않은 예외는 기본 Job에서 부모로 올라간다. 부모는 다른 자식을 취소하고 자신도 취소되며 예외를 더 위로 전파한다. 함께 일하는 코루틴 하나가 실패하면 나머지 결과도 쓸 수 없다는 가정이다. 서로 독립적인 작업이면 `SupervisorJob`이나 `supervisorScope`로 경계를 둔다. supervisor는 자식 실패로 형제와 부모를 취소하지 않는다. 예를 들어 요청 handler마다 실패를 격리하는 서버, 화면이나 애플리케이션 수명의 컴포넌트 scope에 둔다. supervisor는 `try/catch`의 대체가 아니라 계층의 경계다.

- **`async`:** 예외는 `Deferred`에 저장되고 `await`를 부를 때마다 다시 던져진다. 동시에 부모로도 전파되므로 supervisor 아래가 아니면 형제가 취소된다. supervisor 아래에서 `await`를 `try/catch`로 감싸면 일부 실패에도 기본값으로 결과를 만들 수 있다. 실패할 계산 안에서 바로 잡아 기본값을 반환하면 더 단순하다.
- **`CoroutineExceptionHandler`:** 전파 경로가 없는 예외(supervisor의 직계 자식인 `launch`, root 코루틴)의 마지막 처리다. 로깅, 오류 표시, 프로그램 재시작 같은 마지막 처리에 쓰며 실패한 코루틴을 되살리지는 못한다. 전파 경로가 있는 자식에 단 handler는 쓰이지 않고 경로가 끝나는 root 코루틴의 handler가 쓰인다. 경로가 `coroutineScope`나 `withContext`처럼 호출자에게 예외를 다시 던지는 곳에서 끝나면 어떤 handler도 쓰이지 않으며, `async`에 단 handler도 호출되지 않는다. handler는 context 요소라 자식에게 상속되므로 `withContext(handler) { supervisorScope { launch { } } }`처럼 supervisor 바깥에 두면 그 아래 `launch`가 물려받는다. 반대로 `supervisorScope` 안에서 `withContext(handler)`를 열고 `launch`하면 그 사이에 일반 Job이 끼어 handler가 쓰이지 않는다.
- handler가 없을 때의 마지막 처리는 플랫폼마다 다르다. JVM은 `ServiceLoader`로 찾은 handler와 현재 thread의 uncaught exception handler를 부르고, Native는 애플리케이션 전체를 종료한다.

## Flow 선택

| 종류 | 성질 | 고를 때 |
| --- | --- | --- |
| `flow { }` | cold, 순차, collector마다 새로 실행, 끝날 수 있음 | 기본값 |
| `channelFlow { }` | cold, 안에서 `launch`로 코루틴을 시작하고 `send`로 내보냄 | flow 안에 동시성이 필요할 때만 |
| `SharedFlow` | hot, collector 없이도 방출, 구독 시점부터 받음, 끝나지 않음 | 여러 구독자에게 이벤트 방송 |
| `StateFlow` | `SharedFlow`의 특수형, 항상 값이 있고 같은 값은 방출하지 않음 | 최신 상태만 필요할 때 |

- 일반 `flow { }` 안에서 다른 코루틴이 `emit`하면 flow invariant 위반으로 `IllegalStateException`이 난다. `channelFlow`는 기본 크기의 buffer를 쓰는 channel로 동작하고(`Channel.BUFFERED`의 기본 용량은 `BufferOverflow.SUSPEND`일 때 64, JVM에서 system property로 변경 가능), buffer가 차면 `send`가 suspend하며, `buffer` 연산자로 조절한다.
- cold flow 하나를 `map`으로 파생한 두 flow를 따로 수집하면 원천이 두 번 실행된다(같은 네트워크 요청이 두 번). `shareIn`이나 `stateIn`으로 한 번만 실행하고 공유한다. 실행할 scope와 `SharingStarted`(`Eagerly`, `Lazily`, 마지막 구독자가 사라지면 멈추는 `WhileSubscribed`)를 준다.
- `SharedFlow`의 `replay`는 새 구독자에게 직전 값 몇 개를 준다. `SharedFlow`의 `collect`는 정상 종료하지 않는다. 생산 코루틴을 취소하면 방출만 멈추고 구독자는 계속 기다린다. 구독자에게 끝을 알리려면 sealed 타입의 종료 표지를 보내고 구독자가 `takeWhile` 등으로 수집을 끝내게 하거나, 구독자 쪽 scope를 취소한다.
- `StateFlow`는 `equals`로 같은 값을 합치고, 값 갱신 자체도 항상 합쳐진다. 느린 collector는 중간 값을 건너뛰고 최신 값만 받으므로 모든 이벤트가 필요하면 `SharedFlow`를 쓴다. 여러 코루틴이 고치면 `update { }`로 바꾼다. 중간 값 손실이 괜찮은 방송 문제를 상태 문제로 바꿔 쓸 수 있으면(메시지 방송 대신 메시지 목록 상태) `StateFlow`가 추론하기 쉽다.

## 점검 체크포인트

- 동시 실행하려는 단위마다 코루틴을 나눴는가, 시작 직후 `await`하는 `async`는 없는가
- suspend 함수 안의 blocking 호출을 `Dispatchers.IO`로 옮겼는가
- 동시 실행 개수 제한이나 suspension point를 포함한 임계 구역을 `limitedParallelism`으로 대신하지 않았는가
- `GlobalScope`나 끊긴 root scope 없이 계층이 하나로 연결되는가
- `catch (e: Exception)`과 `runCatching`이 `CancellationException`을 삼키지 않는가
- supervisor의 위치가 실제로 독립적인 작업의 경계와 맞는가

## 출처

- [YouTube, Kotlin by JetBrains, Kotlin Coroutines: Full 4-Hour Course](https://www.youtube.com/watch?v=2kkvXR-J45E) — 2026-11-18 공개, 학습 계기. 로컬 음성 전사 기준으로 3시간 37분까지(기초, dispatcher, 구조적 동시성, 취소, 예외, cold와 hot flow)를 읽었고 Flow 연산자 절 이후는 반영하지 않았다. 화면의 코드는 확인하지 않았다.
- [kotlinx.coroutines API, Dispatchers.Default](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-dispatchers/-default.html)
- [kotlinx.coroutines API, Dispatchers.IO](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-dispatchers/-i-o.html)
- [kotlinx.coroutines API, limitedParallelism](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-coroutine-dispatcher/limited-parallelism.html)
- [kotlinx.coroutines API, NonCancellable](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-non-cancellable/)
- [kotlinx.coroutines API, CoroutineExceptionHandler](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-coroutine-exception-handler/)
- [kotlinx.coroutines API, Channel.BUFFERED](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.channels/-channel/-factory/-b-u-f-f-e-r-e-d.html)
- [kotlinx.coroutines API, SharedFlow](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-shared-flow/)
- [kotlinx.coroutines API, StateFlow](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-state-flow/)
- [kotlinx.coroutines API, SharingStarted.WhileSubscribed](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-sharing-started/-companion/-while-subscribed.html)
- [Java SE API, CancellationException](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CancellationException.html)
- [kotlinx.coroutines API, awaitAll](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/await-all.html)
- [kotlinx.coroutines API, channelFlow](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/channel-flow.html)
- [Provide a runCatching that does not handle a CancellationException but re-throws it instead — kotlinx.coroutines issue 1814](https://github.com/Kotlin/kotlinx.coroutines/issues/1814) — 2026-12-01 확인 기준 열린 issue

## 관련 문서

- [[Async-vs-Threads|async/await와 스레드]]
- [[Java-Structured-Concurrency|Java 구조적 동시성]]
- [[Spring-WebFlux-Kotlin-Coroutines|Spring WebFlux와 Kotlin 코루틴]]
- [[Kotlin-JS-Suspend-Lambda-Export|Kotlin/JS suspending 람다 내보내기]]
- [[Concurrency-vs-Parallelism|동시성과 병렬성]]
