---
tags: [palantir, foundry, python, transforms]
status: done
verified_at: 2026-12-01
category: "AI엔지니어링(AIEngineering)"
aliases: ["Python 증분 상태, 삭제와 역사 보존"]
---

# Python 증분 상태, 삭제와 역사 보존

@incremental은 이전 provenance와 input 변경을 검사해 실제 실행 mode를 정한다. Decorator가 있어도 매번 증분이라는 뜻은 아니며 함수는 snapshot과 incremental 양쪽에서 올바르게 동작해야 한다. Input과 output에 같은 dataset을 두면 cycle이다.

## Read/write mode

| Mode | Incremental | Snapshot 실행 |
| --- | --- | --- |
| input added(기본) | 이전 실행 뒤 새 rows/files | 전체 input |
| input previous | 이전 실행이 본 view | empty |
| input current | 이번 실행 view | 전체 input |
| output write 기본 | modify(append) | replace |

Previous output은 마지막 build까지 누적된 output이지 마지막 invocation이 쓴 delta만을 뜻하지 않는다. 그 delta가 필요하면 별도 auxiliary replace output에 저장한다. Output previous는 write mode와 무관하게 build 시작 때의 상태이며 snapshot 실행에서는 empty다. Current/added output read는 write 후 검증 등에 사용하고 이전 결과 조회는 previous로 의도를 명시한다.

새 거래만 출력하는 증분 처리도 특징 계산에 전체 거래 이력을 사용할 수 있다. 공식 Lightweight 전환 시연의 코드는 같은 input을 기본 added와 `mode="current"`로 각각 lazy read해 새 거래와 전체 이력을 함께 넘긴다. 엔진을 바꿀 때는 delta/history의 읽기 의미를 보존하고 최초 snapshot과 후속 증분 결과를 각각 비교한다. (2026-10-18 [시연 코드 12분 30초](https://www.youtube.com/watch?v=MITSJDI08R4&t=750s) 확인)

Spark previous read의 supplied schema는 없을 때 empty를 만드는 데 쓰이며 증분 때 type/nullability/order와 비교한다. 저장 column은 모두 nullable이므로 non-nullable field를 넣으면 mismatch다. Single-node의 previous schema enforcement는 comparison표에서 미지원이라고 하므로 Spark 예제를 일반화하지 않는다.

## 증분 자격과 과거 결과

Append-only는 transaction 이름보다 file 변화가 중요하다. UPDATE라도 file 추가만이면 허용될 수 있고 overwrite/전체 SNAPSHOT은 보통 snapshot을 유발한다. snapshot_inputs는 해당 input 전체를 매번 읽고 이전 row를 다시 계산하지 않는다. 참조표가 바뀌어도 과거 enrichment를 보존하는 것이 의도인지 판단해야 한다. Cipher encrypter/decrypter/hasher도 snapshot input 선언이 필요하다고 안내한다.

require_incremental=True도 첫 output build와 semantic_version 변경에는 snapshot을 허용한다. Semantic version은 달라지면 다음 실행을 snapshot으로 만들며 단순 code 변경이나 output column 추가가 과거 row를 자동 보강하지 않는다. 새 input 추가/제거 자체는 증분성을 유지할 수 있어 semantics가 바뀌면 명시적으로 version을 바꾼다. 최소 한 input이 필요하다.

Multi-output의 기존 output 마지막 transaction은 같은 transform에서 생성되어야 한다. 새 output의 미구축 history는 이 검사에서 제외한다. Dataset 새 branch는 원 branch previous를 이어갈 수 있지만 media set fallback 조건은 다르다. HEAD가 이전 처리 range를 벗어나거나 뒤로 이동하면 Catalog transaction consistency error가 생기며 새 snapshot으로 provenance를 재정렬할 수 있다. 예를 들어 처리한 범위가 (1)부터 (3)인데 HEAD가 (7)로 옮겨져 현재 view가 (1), (2), (6), (7)이면 마지막 처리 transaction (3)이 HEAD의 upstream에 없어 `Catalog:TransactionsNotInView`가 난다.

## 삭제 허용은 삭제 전파가 아니다

allow_retention은 retention-origin removed files만 증분 검사에서 무시한다. allow_user_deletes는 그 외 user delete를 무시한다. Spark transform은 v2_semantics=True가 필요하다. Lightweight는 v2_semantics 없이 쓸 수 있지만 Python transforms `3.355.0` 이상이 필요하다(2026-12-01 incremental-reference 기준, 이전 개정은 lightweight 미지원으로 적었다). 양쪽 삭제를 허용하려면 둘 다 켠다. 어느 옵션도 과거 output 삭제나 invalidated aggregate의 자동 복구를 보장하지 않는다.

strict_append는 실제 증분 때 APPEND transaction으로 기존 file overwrite를 fail시킨다. Parquet metadata/SUCCESS 같은 보조 file도 충돌하면 안 된다. Snapshot fallback에서는 overwrite가 가능하므로 require_incremental 예외까지 고려한다. V2는 non-Catalog resource 증분에 필요하며 이전/신규 semantics 전환의 snapshot 여부를 별도 점검한다.

## Abort와 replay

ctx.abort_job은 전체 job을 성공적으로 종료하면서 output commit을 막는다. 다음 증분 build에서 미처리 input을 다시 본다. 개별 Spark output만 abort하면 output provenance가 달라져 다음 실행이 snapshot이 되거나 require_incremental로 fail할 수 있다. V2에서 전체 job abort와 부분 output abort를 같게 취급하지 않는다.

2026-11-30 Abort transactions 문서 기준으로 정리한 세부 계약이다.

- Abort는 build 실패의 대안이다. Output이 갱신되면 downstream이 stale이 되어 다음 build에서 다시 계산되므로, 바뀐 것이 없는 실행을 실패가 아닌 성공으로 끝내 downstream 갱신과 compute를 아낀다. 실제 실패와도 구분된다.
- 쓰임새는 input 내용에 따른 사용자 정의 갱신 조건, input dataset 대신 API를 호출해 stale이 되지 않아 강제 build하는 dataset, schedule마다 늘 갱신되는 writeback dataset이다. 문서는 writeback 예제를 뒤에서 보인다고 하지만 2026-11-30 본문에는 그 예제가 없다.
- Abort한 job은 dataset transaction history에서 회색의 성공 job으로 보인다. 성공한 build가 transaction을 commit했는지 이것으로 구분한다.
- Ignored job과 다르다. Ignored는 Foundry가 output이 stale이 아니라고 판단해 계산 자체를 돌리지 않은 것이고, abort는 job이 실제로 돌아 성공했지만 output을 바꾸지 않고 transaction을 commit하지 않은 것이다.
- 증분 transform은 input과 output의 view를 commit된 transaction으로만 읽으므로 abort한 transaction을 무시한다. Job 전체를 abort하면 다음 build는 그 transaction이 없었던 것처럼 input을 다시 읽어 증분을 이어 간다.
- Multi-output 증분 transform에서 일부 output만 abort하면 다음 build는 `Provenance records for the previous build are inconsistent` 검사 실패로 snapshot이 되고, `require_incremental=True`면 `InconsistentProvenanceRecords` 오류로 실패한다. `v2_semantics`에서는 `ctx.abort_job()`만이 다음 build의 증분을 유지하는 abort 방법이다.
- 행이 없는지만 볼 때는 전체 `count()`보다 `head(1)`의 길이를 보는 편이 대개 빠르다고 문서가 권한다.

문서의 DuckDB 예제는 `fetchdf()` 결과에 `.height`를 확인한다. DuckDB의 `fetchdf()`는 `df()`의 옛 이름으로 pandas DataFrame을 돌려주고 `height`는 Polars DataFrame의 속성이므로, 그대로 쓰면 행 수 확인에서 속성 오류가 날 것으로 보인다(실행하지 않은 문서 대조 판단). pandas 결과라면 `len(df)`나 `shape[0]`으로 확인한다. 예제는 `date.today()`만 문자열 format으로 SQL에 끼우지만, 그 값이 외부 입력에서 오는 코드로 옮길 때는 parameter binding을 검토한다(적용 제안).

## History를 쌓을 때

가능하면 ingest 단계의 APPEND와 ingestion date로 history를 보존한다. snapshot_inputs를 full로 읽고 append하는 pattern은 build가 관찰한 snapshot만 쌓는다. 사이에 지나간 모든 source snapshot, deletion, schema/identity 변경을 자동 복구하는 이력 저장소가 아니다. Semantic-version snapshot이 기존 history를 지울 수도 있고 작은 file 누적으로 후속 비용이 커진다.

Distinct는 delta 내부 dedup+previous 비교, 누적 aggregate는 previous+delta 재집계와 replace가 필요하다. 두 incremental input의 join은 한쪽 delta가 비어도 새 match를 놓칠 수 있다. 원문 Orders/Deliveries max-ID left-join 예시는 미도착 delivery를 먼저 output에 넣어 낮은 ID의 뒤늦은 delivery를 놓칠 조건부 결함이 있다. 전용 batch-limit과 media 계약은 연결 문서를 따른다.

Code Repositories preview는 require_incremental=True도 snapshot으로 실행한다. VS Code preview는 증분 semantics를 존중하므로 history 확인에 더 맞다. 본 문서는 원문 계약과 예제 분석이며 runtime 검증은 수행하지 않았다.

### 누적 확인과 깨지는 조건

2026-11-30 create-historical-dataset 문서 기준이다. 예제는 `@incremental(snapshot_inputs=['input_data'])`로 입력 전체를 current로 읽고, 날짜 column을 붙여 기본 modify(append) mode로 output에 쓴다. 입력이 하루에 여러 번 바뀔 수 있으면 날짜 대신 timestamp를 붙인다.

- 누적은 한 build 안이 아니라 build 사이에서 일어난다. 한 번도 build하지 않은 output은 replace로 실행되므로 첫 build 뒤 snapshot 하나만 보이는 것이 정상이다. 입력에 새 SNAPSHOT transaction이 없는 build는 이력을 더하지 않는다.
- 증분 실행 여부는 job의 incremental report에서 본다. Build report에서 job을 골라 Spark details의 Snapshot/Incremental 탭을 열면 input별로 읽은 transaction 범위가 나온다. 비증분 실행이면 driver log에 `transforms.api._incremental: Not running incrementally` 경고가 남는다.
- 서로 다른 입력 transaction으로 두 번 build해도 최신 snapshot만 남으면 두 번째 build가 비증분으로 replace한 것이다. 흔한 원인은 `semantic_version` 변경, 전체를 다시 쓰는 입력을 snapshot input으로 선언하지 않은 것, output의 마지막 transaction을 다른 transform이 만든 것이다.
- 입력에 column이 추가되거나, 기존 table의 column 수가 입력 schema와 맞지 않거나, column type이 바뀌면(예: integer에서 decimal) 이 방식은 실패한다. 입력 dataset 자체를 바꾸면 schema가 같아도 append가 아니라 output 전체를 입력으로 교체한다.
- Build 실패 등으로 놓친 snapshot은 되살릴 수 없다. 누락이 문제라면 입력 소유자와 APPEND dataset으로 바꾸는 방안을 협의한다.

작은 file 누적은 file마다 읽기 overhead가 생기고 압축이 file 단위라 build 시간, downstream compute와 disk 사용을 늘린다. 문서의 대응 예제는 `output.filesystem(mode='previous').ls()`로 file 수를 세어 한도(예제는 100)를 넘으면 previous output을 schema와 함께 읽어 새 delta와 합친 뒤 `set_mode('replace')`로 다시 쓰고, 넘지 않으면 modify로 append한다. PySpark 예제는 `coalesce(1)`로 한 file에 모은다. 이 예제의 입력은 snapshot input이 아니라 기본 added로 읽는 append 입력이다.

## 출처

- [Palantir Python transforms, abort-transactions](https://www.palantir.com/docs/foundry/transforms-python/abort-transactions)
- [Palantir Python transforms, create-historical-dataset](https://www.palantir.com/docs/foundry/transforms-python/create-historical-dataset)
- [Palantir Python transforms, incremental-examples](https://www.palantir.com/docs/foundry/transforms-python/incremental-examples)
- [Palantir Python transforms, incremental-overview](https://www.palantir.com/docs/foundry/transforms-python/incremental-overview)
- [Palantir Python transforms, incremental-reference](https://www.palantir.com/docs/foundry/transforms-python/incremental-reference)
- [Palantir Python transforms, incremental-usage](https://www.palantir.com/docs/foundry/transforms-python/incremental-usage)
- [DuckDB, Conversion between DuckDB and Python](https://duckdb.org/docs/stable/clients/python/conversion)
- [Polars, DataFrame.height](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.DataFrame.height.html)

## 관련 문서

- [[Palantir-Python-Transforms]]
- [[Palantir-Code-Transforms]]
- [[Palantir-Python-Spark-Incremental-Batches]]
- [[Palantir-Python-Incremental-Media-Contracts]]
