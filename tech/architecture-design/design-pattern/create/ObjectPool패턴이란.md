---
tags: [architecture, design-pattern, creational, object-pool, game, unity, memory]
status: done
verified_at: 2026-11-30
category: "Architecture & Design"
aliases: ["Object Pool Pattern", "오브젝트 풀 패턴", "오브젝트 풀링", "Object Pooling", "Unity ObjectPool"]
---

# Object Pool 패턴이란?

Object Pool은 같은 역할의 객체를 쓸 때마다 새로 만들고 버리는 대신, 한 번 만든 인스턴스를 빌려주고 반납받아 다시 쓰는 생성 패턴이다. GoF 23개 패턴에는 들어 있지 않지만 DB 커넥션 풀, 버퍼 풀, 게임의 총알과 이펙트처럼 생성과 해제 비용이 반복되는 곳에서 널리 쓴다.

## 동작 원리

1. **Get**: 풀에 비활성 인스턴스가 있으면 꺼내고, 없으면 새로 만든다. 총 개수에 상한이 있는 풀(DB 커넥션 풀 등)은 상한에 닿으면 새로 만들지 않고 반납을 기다리거나 시간 초과로 실패한다.
2. **사용**: 꺼낸 쪽이 인스턴스를 독점해서 쓴다. 이 동안에는 가변 상태를 가져도 된다.
3. **Release**: 사용이 끝나면 상태를 정리해 풀에 돌려놓는다.
4. **보관 상한 초과**: 풀이 보관하는 유휴 인스턴스 수에 상한이 있으면 넘는 반납분은 보관하지 않고 폐기한다. 이 보관 상한은 빌려 나간 것까지 포함한 총 개수 상한과 다르다.

얻는 것은 반복 생성과 파괴의 CPU 비용, 그리고 관리형 런타임에서 할당과 해제가 쌓여 생기는 GC 부담의 감소다. 내는 대가는 대기 중인 인스턴스가 계속 차지하는 메모리와 반납 시 상태 정리 책임이다.

## 풀링 대상을 고르는 기준

기준은 객체의 종류가 아니라 같은 역할의 객체를 짧은 주기로 반복해서 만들고 없애는가다. 게임에서 총알만 대상이 되는 것이 아니다.

| 대상 | 재사용하는 것 | 꺼낼 때 바꾸는 것 |
| --- | --- | --- |
| 총알, 피격 이펙트 | 오브젝트와 컴포넌트 | 위치, 방향, 수명 |
| 데미지 숫자, 아이템 획득 알림 UI | 텍스트 오브젝트 | 표시 글자, 위치 |
| 인벤토리 슬롯 | 슬롯 UI | 보여줄 아이템 데이터 |
| 효과음 | AudioSource가 붙은 재생용 오브젝트 | 재생 위치, 클립 |
| 임시 계산용 리스트 | 컬렉션 인스턴스 | 담는 요소 |
| 서버의 DB 연결 | 연결과 세션 | 빌린 요청 |

효과음 풀링에서 재사용하는 것은 사운드 파일이 아니라 소리를 재생하는 오브젝트다. 클립 자산은 원래 공유되는 리소스이고, 매번 새로 만들던 것은 재생기 쪽이다. 서버의 커넥션 풀은 같은 구조에 네트워크 연결 수립 비용과 DB 연결 수 상한이 더해진 경우다([[Connection-Pool|DB 커넥션 풀]]).

## 반납 시 상태 정리

풀링 버그의 대부분은 이전 사용의 상태가 다음 사용으로 넘어가는 데서 생긴다. 다시 꺼냈을 때 처음 만든 것과 같은 상태에서 시작하도록 반납 시점에 되돌린다.

- **표시 상태**: UI의 투명도, 색, 크기, 효과음의 음량과 피치를 기본값으로 돌린다.
- **구독과 콜백**: 반납 전에 이벤트 구독을 해제한다. 남은 구독은 비활성 인스턴스가 이벤트를 계속 받게 하고, 다음 사용처에서 핸들러가 중복으로 붙는다.
- **진행 중인 작업**: 코루틴, 애니메이션, 파티클과 물리 속도를 멈추거나 초기화한다. Unity 매뉴얼은 반납 시 GameObject를 비활성화해 풀 안에서 `Update` 호출을 받지 않게 하라고 권한다.
- **반납 후 참조**: 반납한 인스턴스를 가리키는 필드를 오래 남기지 않는다. 같은 인스턴스가 다른 사용처에 다시 빌려진 뒤 옛 참조로 고치면 남의 객체를 건드리게 된다.
- **이중 반납**: 같은 인스턴스를 두 번 반납하면 두 사용처가 하나를 동시에 받는다.

## Unity의 UnityEngine.Pool

Unity는 `UnityEngine.Pool` 네임스페이스에 GameObject와 여러 컬렉션용 풀을 제공한다. 아래는 Unity 6000.6 문서 기준이다(2026-11-30 확인).

`ObjectPool<T>`(`where T : class`)는 스택 기반 풀이며 생성자는 다음과 같다.

```csharp
public ObjectPool(
    Func<T> createFunc,
    Action<T> actionOnGet = null,
    Action<T> actionOnRelease = null,
    Action<T> actionOnDestroy = null,
    bool collectionCheck = true,
    int defaultCapacity = 10,
    int maxSize = 10000)
```

| 인자 | 의미 |
| --- | --- |
| `createFunc` | 풀이 비었을 때 새 인스턴스를 만드는 함수. 유일한 필수 인자다 |
| `actionOnGet` | 꺼낼 때 호출. 설정과 활성화를 둔다 |
| `actionOnRelease` | 반납할 때 호출. 정리와 비활성화를 둔다 |
| `actionOnDestroy` | 풀이 최대 크기라 반납분을 보관하지 못할 때 호출. `Clear()`와 `Dispose()`도 보관 중인 항목마다 이 콜백을 부른다 |
| `collectionCheck` | 이미 풀에 있는 인스턴스를 다시 반납하면 예외를 던진다. Editor에서만 동작하고 Player 빌드에서는 검사하지 않는다 |
| `defaultCapacity` | 생성 시 풀의 기본 용량(인스턴스 수)이다. 이 수만큼 인스턴스를 미리 만들지 않으며 인스턴스는 `Get` 때 하나씩 생긴다 |
| `maxSize` | 풀이 보관하는 최대 인스턴스 수. 넘는 반납분은 `actionOnDestroy`를 거친 뒤 풀에 남지 않는다. 관리형 객체는 GC 대상이 될 수 있지만 GameObject는 GC가 지우지 않으므로 이 콜백에서 `Destroy`해야 씬에서 사라진다 |

- `CountActive`는 빌려 나가 아직 반납되지 않은 수, `CountInactive`는 풀에서 바로 꺼낼 수 있는 수, `CountAll`은 둘의 합이다.
- `Get(out T v)` 오버로드는 꺼낸 인스턴스를 `out` 인자로 주고 `PooledObject<T>`를 반환한다. 이 반환값을 `using`으로 감싸면 블록이 끝나 Dispose될 때 반납된다(`using (pool.Get(out var item)) { ... }`).
- `ListPool<T>`는 `List<T>`용 컬렉션 풀로, 문서 예제는 `using`과 `Get(out List<T>)`를 함께 쓰는 형태가 임시 리스트에 적합하다고 설명한다. 반납 시 리스트를 비우는지는 이 문서에 적혀 있지 않으므로 사용하는 버전의 동작을 확인한다.
- `UnityEngine.Pool` API는 스레드 안전하지 않으며 메인 스레드에서만 안전하게 호출할 수 있다.
- GameObject를 담는 풀은 기본적으로 생성된 씬에 묶인다. 씬을 넘어 유지하려면 풀을 관리하는 객체를 `DontDestroyOnLoad`에 넘긴 루트 아래에 두고, 반납할 때 `transform.SetParent`로 항목도 그 루트 아래로 되돌린다. 씬을 내릴 때 빌려 나가 있는 항목은 따로 회수해야 풀은 살아 있는데 항목만 파괴되는 상태를 피한다.

```csharp
using UnityEngine;
using UnityEngine.Pool;

public class DamageTextSpawner : MonoBehaviour
{
    [SerializeField] DamageText prefab;
    ObjectPool<DamageText> pool;

    void Awake()
    {
        pool = new ObjectPool<DamageText>(
            createFunc: () => Instantiate(prefab),
            actionOnGet: t => t.gameObject.SetActive(true),
            actionOnRelease: t => { t.ResetState(); t.gameObject.SetActive(false); },
            actionOnDestroy: t => Destroy(t.gameObject),
            maxSize: 64);
    }

    public void Show(int amount, Vector3 position)
    {
        var text = pool.Get();
        text.Play(amount, position, onFinished: () => pool.Release(text));
    }
}
```

`DamageText`는 사용자가 정의한 Component이고, `Play`는 표시가 끝나면 `onFinished`를 부른다고 가정한다. `ResetState`는 투명도, 크기, 남은 콜백처럼 앞 절의 정리 항목을 한곳에 모은 메서드다. `Show`마다 넘기는 람다는 클로저를 할당하므로, 할당까지 줄이려면 `DamageText`가 생성 시 풀 참조를 받아 스스로 `Release`하게 바꾼다.

## 트레이드오프

- **메모리**: 비활성 인스턴스도 메모리를 차지한다. 매뉴얼은 레벨 사이처럼 쓰지 않는 구간에 `Clear`로 비활성 인스턴스를 없애는 방법을 든다. 모든 객체를 풀링하기보다 프로파일러에서 생성과 GC가 실제로 몰리는 지점부터 적용한다.
- **상한 크기**: `maxSize`가 동시 사용량보다 작으면 넘친 반납분이 매번 폐기되고 다시 생성되어 풀링 효과가 줄어든다. 너무 크면 순간 최대치만큼의 메모리를 계속 쥔다.
- **복잡도**: 생성자와 소멸자에 있던 로직이 `actionOnGet`과 `actionOnRelease`로 옮겨 가고, 정리 누락이 조용한 버그가 된다.
- **이중 반납 탐지의 범위**: `collectionCheck`는 Editor에서만 돌므로 Player 빌드에서 이중 반납은 예외 없이 상태 오염으로 나타날 수 있다. 개발 중에는 켜 두고 테스트를 Editor에서 충분히 돌린다.

## 비슷한 패턴과의 구분

- **[[Flyweight패턴이란|Flyweight]]**: 여러 사용처가 불변 공유 객체를 동시에 참조하며 반납 절차가 없다. Object Pool은 한 시점에 한 사용처가 인스턴스를 독점하고 반납한다.
- **[[Singleton패턴이란|Singleton]]**: 인스턴스 수를 하나로 제한한다. 풀 관리자 자체를 Singleton으로 두는 경우는 있지만 풀은 여러 인스턴스를 관리한다.
- **[[Prototype패턴이란|Prototype]]**: 원형을 복제해 새 객체를 만든다. Unity의 `Instantiate(prefab)`처럼 풀의 `createFunc`가 내부에서 복제를 쓸 수는 있다.

## 점검 체크포인트

- 이 객체를 같은 역할로 반복 생성하고 파괴하는지, 그 비용이 프로파일러에서 실제로 보이는지
- 반납 시 표시 상태, 이벤트 구독, 진행 중인 작업을 모두 되돌리는지
- 반납 후 옛 참조를 쓰는 코드가 없는지, 이중 반납을 Editor에서 잡고 있는지
- `maxSize`가 평소 동시 사용량을 덮는지, 쓰지 않는 구간에 비활성 인스턴스를 정리하는지
- 백그라운드 스레드에서 풀을 호출하지 않는지

## 출처

- [Unity Scripting API, ObjectPool](https://docs.unity3d.com/ScriptReference/Pool.ObjectPool_1.html)
- [Unity Scripting API, ObjectPool constructor](https://docs.unity3d.com/ScriptReference/Pool.ObjectPool_1-ctor.html)
- [Unity Scripting API, ListPool](https://docs.unity3d.com/ScriptReference/Pool.ListPool_1.html)
- [Unity Manual, Pooling and reusing objects](https://docs.unity3d.com/Manual/performance-reusable-code.html)
- [오브젝트 풀링, 총알에만 쓰세요? — Todaycoding](https://www.youtube.com/watch?v=dn5mS5ocZ5Y)

## 관련 문서

- [[create|생성 패턴]]
- [[Flyweight패턴이란|Flyweight 패턴]]
- [[Singleton패턴이란|Singleton 패턴]]
- [[Connection-Pool|DB 커넥션 풀]]
- [[Unity-UI-Canvas-Batching|Unity UI Canvas 배칭]]
