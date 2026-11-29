---
tags: [database, redis, secondary-index, search, query-engine, sorted-set]
status: done
verified_at: 2026-11-30
category: "Data & Storage - Cache & KV"
aliases: ["Redis Secondary Index", "Redis Query Engine", "Redis Search", "Redis 보조 인덱스", "FT.CREATE"]
---

# Redis 보조 인덱스와 Query Engine — 조건 검색을 누가 책임지는가

기본 Redis 명령은 키를 알아야 값을 읽는다. SQL의 `WHERE rating > 9`처럼 값의 조건으로 키를 찾는 명령은 없다. 그래서 관계형 데이터베이스는 저장한 뒤 질문을 정해도 되지만, 기본 Redis는 질문을 먼저 정하고 그 질문에 답하는 모양으로 한 번 더 저장해야 한다. 그 추가 저장이 보조 인덱스다. 이 문서는 애플리케이션이 직접 관리하는 Sorted Set 인덱스와, 인덱스 갱신을 서버에 맡기는 Query Engine(`FT.*` 명령)을 비교한다. 현재 공식 문서는 이 기능을 Redis Search로 부르며, 이전 명칭은 Redis Query Engine과 RediSearch다.

## 직접 만드는 인덱스 — Sorted Set

- 숫자 필드 하나로 범위 조회를 하려면 Sorted Set의 score에 그 필드를, member에 원본 키나 ID를 넣는다. `ZADD movie.rating.index 9.3 movie:1`로 넣고 `ZRANGE movie.rating.index 9 +inf BYSCORE`로 9점 이상을 찾는다. 내림차순은 `ZRANGE key +inf 9 BYSCORE REV`다. `ZRANGE`의 `BYSCORE`와 `REV`는 6.2부터이고 그 전 엔진은 `ZRANGEBYSCORE`, `ZREVRANGEBYSCORE`를 쓴다.
- 원본이 바뀌면 인덱스도 바꿔야 한다. 공식 패턴 문서도 나이를 고칠 때 `HSET user:1 age 39`와 `ZADD user.age.index 39 1` 두 명령을 함께 실행하는 예를 든다. 원본과 인덱스를 두 번 쓰는 일은 애플리케이션 책임이며, 하나를 빠뜨리면 검색 결과와 실제 데이터가 오류 없이 어긋난다. 두 쓰기를 묶는 방법은 [[Redis-Atomic-Operations-Lua|Lua 스크립트]]나 `MULTI/EXEC`다.
- 인덱스 하나는 질문 하나에 답한다. 평점 인덱스로 9점 이상을 뽑으면 투표가 몇 건뿐인 항목이 상위에 오를 수 있다. 평점과 투표 수를 함께 거르려면 인덱스를 하나 더 만들고 교집합을 계산하거나 복합 점수를 설계해야 하며, 갱신할 인덱스도 그만큼 는다. 동점과 복합 점수의 정밀도는 [[Redis-Sorted-Set-Ranking|Sorted Set 랭킹 설계]]를 따른다.

### 기존 데이터로 인덱스를 처음 채울 때

- 이미 쌓인 키로 인덱스를 처음 만들 때 스크립트 안에서 `KEYS movie:*`를 돌리기 쉽다. `KEYS`는 공식 문서가 운영 환경에서 극도로 주의하고 일반 애플리케이션 코드에서 쓰지 말라고 경고하는 명령이다.
- `EVAL` 스크립트는 원자적으로 실행되고, 실행 중에는 서버의 다른 활동이 모두 막힌다. 키가 많은 운영 서버에서 `KEYS`를 도는 스크립트는 그 시간 동안 모든 클라이언트를 기다리게 한다. 또 스크립트는 `KEYS` 인자로 넘긴 키만 다뤄야 하고 코드로 만든 키 이름에 접근하지 않아야 하므로, 키를 스스로 찾는 스크립트는 Cluster에서도 깨진다.
- 운영에서는 `SCAN`으로 커서를 넘기며 조금씩 읽어 나눠 넣는다. `SCAN`은 같은 키를 여러 번 돌려줄 수 있고 순회 중 추가, 삭제된 키는 빠뜨릴 수 있으므로 백필 쓰기는 반복해도 안전해야 한다(`ZADD`는 그렇다). 백필 뒤에는 새 쓰기 경로가 인덱스를 함께 갱신하는지부터 맞춘다.

## Query Engine — 인덱스 갱신을 Redis에 맡기기

`FT.CREATE`로 어떤 키를 지켜볼지와 어떤 필드를 어떤 방식으로 색인할지를 한 번 선언한다.

```text
FT.CREATE idx:movie ON HASH PREFIX 1 movie: SCHEMA
  title TEXT SORTABLE
  genre TAG
  rating NUMERIC SORTABLE
  votes NUMERIC SORTABLE
```

| 필드 타입 | 용도 | 조회 예 |
|---|---|---|
| `TEXT` | 전문 검색 | `@title:star*` (접두어는 2자 이상), `%interstelar%` (Levenshtein 거리 1, `%`를 겹칠수록 거리 2, 3) |
| `TAG` | 카테고리, 기본키 같은 정확히 일치 | `@genre:{Action}` (중괄호 필수) |
| `NUMERIC` | 범위 조회 | `@rating:[9 +inf] @votes:[100000 +inf]` (양끝 포함, `(`로 제외) |

- 조건을 섞어 `FT.SEARCH idx:movie "@genre:{Action} @rating:[8 +inf]" SORTBY votes DESC`처럼 묻는다. 분류별 개수는 `FT.AGGREGATE idx:movie "*" GROUPBY 1 @genre REDUCE COUNT 0 AS n`으로 SQL의 `GROUP BY`와 비슷하게 계산한다.
- 인덱스를 만들면 접두어가 맞는 기존 키를 백그라운드에서 비동기로 색인하므로(`SKIPINITIALSCAN`으로 끌 수 있다) 생성 직후 모든 데이터가 바로 검색되지는 않으며 진행은 `FT.INFO`로 본다. 인덱스를 만든 뒤 추가, 수정된 문서는 즉시(동기적으로) 색인된다. 그래서 평범한 `HSET`으로 넣은 새 키가 별도 인덱스 갱신 코드 없이 검색 대상이 된다.
- 비용은 사라지지 않고 서버로 옮겨 간다. 인덱스는 메모리를 쓰고 속성이 많을수록 커진다. `SORTABLE`은 정렬 지연을 줄이는 대신 메모리를 더 쓰므로 큰 `TEXT` 필드에는 피하라는 안내가 있다. 실제로 조건을 거는 필드만 색인하고, 저장만 할 hash 필드는 schema에서 뺀다(빼도 저장과 반환은 된다). `NOINDEX`는 정렬에만 쓰고 조건으로 거르지 않는 필드에 `SORTABLE NOINDEX`로 붙이는 옵션이며, `SORTABLE` 없이 쓰면 인덱스가 그 속성을 무시할 뿐이다.
- 제공 형태는 버전과 빌드에 따라 다르다. 이전에는 RediSearch 모듈이나 Redis Stack으로 따로 받았고, Redis 8은 Stack과 커뮤니티 배포를 하나의 Redis Open Source로 합쳐 공식 패키지에 모듈을 포함한다. 소스에서 기본 `make`로 빌드하면 핵심 자료구조만 들어가고 검색 기능은 `BUILD_WITH_MODULES=yes`가 필요하므로, 실제 인스턴스에서 `MODULE LIST`나 `INFO modules`로 확인한다. 관리형 서비스나 Valkey로 옮길 때도 `FT.*` 지원 여부를 따로 확인한다([[Redis-Valkey-Migration|Valkey 마이그레이션]]).

## 적재 검증 — 보낸 수와 들어간 수를 비교한다

- 명령이 한 줄씩 적힌 파일은 `redis-cli`에 그대로 흘려 넣을 수 있다. 대량 적재용 `--pipe` 모드는 끝에 `errors`와 `replies` 수를 출력하므로 errors가 0인지와 replies가 보낸 명령 수와 같은지를 본다.
- 공개 튜토리얼 데이터에도 따옴표가 깨진 줄, 오타 난 필드명, 비어 있는 필드가 섞여 있을 수 있다. 같은 파일도 적재 방식에 따라 문제 줄을 건너뛰거나 그 지점에서 멈춰 들어간 수가 달라질 수 있으므로, 적재 뒤에는 `DBSIZE`나 접두어별 `SCAN` 개수를 원본 줄 수와 대조한다.
- 연습용으로 쓰는 `FLUSHALL`은 인증 없이 접속할 수 있는 인스턴스라면 누구나 실행할 수 있다. 운영 인스턴스는 ACL로 위험 명령을 막는다.

## 트레이드오프

| 기준 | Sorted Set 직접 인덱스 | Query Engine |
|---|---|---|
| 갱신 책임 | 애플리케이션이 원본과 인덱스를 함께 쓴다 | 서버가 쓰기 때 색인한다 |
| 질문 유연성 | 인덱스 하나에 질문 하나 | 필드 조합, 전문 검색, 집계 |
| 의존성 | 핵심 Sorted Set 명령만 써서 호환 엔진 대부분(`BYSCORE`, `REV`는 6.2 이상) | 모듈 또는 모듈을 포함한 Redis 8 빌드, 관리형 지원 확인 필요 |
| 비용 | 인덱스 키 메모리와 이중 쓰기 | 인덱스 메모리와 쓰기마다의 색인 작업 |

질문이 한두 개로 고정되고 엔진 이식성이 중요하면 Sorted Set으로 충분하다. 조건 조합이 늘거나 이중 쓰기 누락이 반복되면 Query Engine이나 별도 검색 엔진을 검토한다. 원본 정본을 Redis에만 둘지는 영속성과 보안 설정까지 함께 판단한다.

## 면접 체크포인트

- 기본 Redis에 `WHERE`가 없는 이유와 질문 우선 모델링
- Sorted Set 인덱스의 이중 쓰기 책임과 누락 시 조용한 불일치
- `EVAL` 안의 `KEYS`가 서버 전체를 막는 이유와 `SCAN` 백필
- `TEXT`, `TAG`, `NUMERIC` 필드 타입의 차이와 `SORTABLE` 메모리 비용
- 대량 적재 뒤 보낸 수와 들어간 수를 대조하는 습관

## 출처

- [Redis Documentation, Secondary indexing](https://redis.io/docs/latest/develop/clients/patterns/indexes/)
- [Redis Documentation, FT.CREATE](https://redis.io/docs/latest/commands/ft.create/)
- [Redis Documentation, FT.AGGREGATE](https://redis.io/docs/latest/commands/ft.aggregate/)
- [Redis Documentation, Redis Search](https://redis.io/docs/latest/develop/ai/search-and-query/)
- [Redis Documentation, Indexing](https://redis.io/docs/latest/develop/ai/search-and-query/indexing/)
- [Redis Documentation, Search tutorial: Indexing](https://redis.io/docs/latest/develop/get-started/search-tutorial/indexing)
- [Redis Documentation, Build flags](https://redis.io/docs/latest/operate/oss_and_stack/install/build-stack/build-flags/)
- [Redis Documentation, ZRANGE](https://redis.io/docs/latest/commands/zrange/)
- [Redis Documentation, Range queries](https://redis.io/docs/latest/develop/ai/search-and-query/query/range)
- [Redis Documentation, Exact match queries](https://redis.io/docs/latest/develop/ai/search-and-query/query/exact-match)
- [Redis Documentation, Full-text search](https://redis.io/docs/latest/develop/ai/search-and-query/query/full-text)
- [Redis Documentation, KEYS](https://redis.io/docs/latest/commands/keys/)
- [Redis Documentation, SCAN](https://redis.io/docs/latest/commands/scan/)
- [Redis Documentation, Scripting with Lua](https://redis.io/docs/latest/develop/programmability/eval-intro)
- [Redis Documentation, Bulk loading](https://redis.io/docs/latest/develop/clients/patterns/bulk-loading)
- [Redis 8 is now GA — Redis](https://redis.io/blog/redis-8-ga/)

## 관련 문서

- [[Redis-Sorted-Set-Ranking|Sorted Set 랭킹 설계]]
- [[Inverted-Index-and-TF-IDF|Set과 Sorted Set으로 구현하는 역색인]]
- [[Redis-Atomic-Operations-Lua|Redis Lua 스크립트와 Functions]]
- [[Redis-Object-Mapping-Cost|Redis 객체 매핑 추상화 비용]]
- [[Redis-Valkey-Migration|Redis에서 Valkey로 마이그레이션]]
- [[Redis-Data-Structures|Redis 자료구조]]
