---
tags: [palantir, foundry, pyspark, transforms]
status: done
verified_at: 2026-12-01
category: "AI엔지니어링(AIEngineering)"
aliases: ["PySpark DataFrame과 실행의 경계"]
---

# PySpark DataFrame과 실행의 경계

PySpark DataFrame은 local Python list가 아니라 lazy query plan이다. Column expression으로 전체 데이터의 규칙을 만들고 action 때 cluster가 실행한다. Local Python 변수 변경이 executor의 공유 state를 자동 바꾸지 않으며 broadcast/accumulator도 별도 의미를 가진다.

## Column, schema와 행수

DataFrame은 row 위치로 수정하거나 삭제할 대상이 아니라 column 규칙을 적용해 새 DataFrame을 만드는 단위다. Build 결과는 SQL view가 아니라 실체화된 output dataset으로 쓰이고, 같은 output을 다시 build한 이전 결과는 version history로 남는다(retention 정책이 지우기 전까지). 이와 별개로 lineage는 input dataset과 그로부터 파생된 dataset을 parent-child로 잇는다. 정렬은 비싸므로 row 순서를 가정하지 않는다. 정렬 결과의 순서도 그 연산 직후에만 의미가 있고 이후 shuffle이나 dataset 재읽기에서는 보장되지 않는다.

PySpark는 type-safe하지 않다. 문서는 type 불일치가 runtime에 드러나며 충돌하는 type의 동작은 예측하기 어렵다고 경고한다. Spark의 ANSI 설정이 꺼져 있으면 잘못된 cast가 실패 대신 null을 돌려줄 수 있어 오류 없이 지나갈 수도 있다. 문자열이나 날짜에 산술, 숫자에 문자열 함수, 정수에 날짜 함수를 쓰지 말고 연산 전에 맞는 type으로 cast한다. Foundry dataset column 이름은 소문자와 숫자, 단어 구분 underscore를 쓴다. 공백은 허용되지 않고, camelCase는 관례상 피하며, `(`, `)`, `&` 같은 특수문자는 쓰지 말라고 안내한다. Aggregation 함수가 특수문자가 든 column 이름을 자동으로 만들 수 있으므로 반환 전에 alias나 rename으로 고친다.

F.col은 현재 연산의 column을 참조하고 df.column은 특정 DataFrame에 묶인다. Join처럼 이름이 겹칠 때는 alias로 구분하고 output 전 ambiguity를 없앤다. Select는 column subset/순서를 고정하고 alias/cast로 contract를 드러낸다. Literal은 F.lit, missing value는 typed F.lit(None)로 표현한다.

Python and/or는 Column을 single boolean으로 평가할 수 없어 &/|/~와 괄호를 쓴다. Filter의 True 여부, when의 first-match와 otherwise 없는 null, null과 NaN을 따로 고려한다. Between는 양끝 inclusive, substring은1-based, SQL LIKE의 %/_와 regex는 다른 matching 언어다.

Join key list는 공통 key column을 하나로 정리하지만 arbitrary predicate는 양쪽 key가 남을 수 있다. Right key가 유일하지 않으면 left row가 늘어나므로 row count/key uniqueness를 검증하고 distinct로 원인을 가리지 않는다. Cross join은 이 reference에서 CROSS_JOIN_ENABLED profile을 요구한다.

Aggregate는 group별 row로 축약하고 window는 원래 row를 보존한다. Window의 partition/order/frame과 tie를 지정하지 않으면 전체 group average와 running average를 혼동할 수 있다. Pivot의 category 수와 output schema도 확인한다. F.count(column)과 count(*)의 null 의미, first/last 대표 row의 순서를 구분한다.

## Driver와 UDF

Collect는 전체를 driver로 옮기므로 큰 dataset은 OOM 위험이 있다. Take/head/show도 action과 data movement 비용이 있으므로 디버깅에 필요한 양만 제한한다. Style guide의 무조건 avoid는 의견이며 작은 scalar/preview 검토까지 기술적으로 불가능하다는 뜻은 아니다.

Python UDF는 executor로 code와 값을 직렬화해 실행하므로 native expression보다 비용이 클 수 있다. Return Spark type과 null/error 입력을 명시한다. UDF 내부 log는 top-level driver log에 자동 포함되지 않아 제한된 debug column/지원 도구를 활용하되 원본 민감값을 불필요하게 저장하지 않는다. Plan의 explain과 row count는 실행/성능 조사 근거이지 전체 데이터 정확성 증명은 아니다.

## Style 안내와 원문 오류

Column helper를 조합하고 input/output select를 명시하면 재사용과 schema 검토가 쉽다. 한 번의 select/list comprehension은 많은 withColumnRenamed chain으로 커진 plan을 줄일 수 있다. Python loop 자체가 모두 cluster의 순차 실행이라는 style-guide 설명은 일반 원리로 받아들이지 않는다.

Style guide는 Column 계산을 마지막 select에 붙이라는 조언과 새 column은 withColumn을 권한다는 조언을 함께 싣는다. 팀의 가독성과 plan 복잡도로 선택하고 이를 engine의 강제 제약으로 문서화하지 않는다. Empty array 예시에 F.array(F.lit(""))를 쓴 것은 실제로 empty-string element 하나이며, struct explode/없는 column drop 실패/잘못된 max/window code 등도 그대로 compile 보장이 아니다.

2026-12-01 확인한 style guide는 DataFrame 대신 Column 객체 중심으로 쓰라는 절을 둔다. Transform 시작에서 필요한 Column을 정의하고, helper는 DataFrame이 아니라 Column을 받아 Column을 돌려주며, 열 이름 문자열 대신 Column 객체를 넘긴다. 중간 열을 DataFrame에 계속 붙이지 않고 최종 이름은 가능한 한 늦게, 이상적으로는 output을 쓸 때 붙이며, 같은 이름의 기존 열을 덮어쓰지 않는다. 다만 같은 가이드의 good 예시도 select 안의 cast나 주석 예시의 withColumn으로 기존 열을 다시 정의하므로, 이 규칙도 절대 금지가 아니라 권고로 읽는다. DataFrame 단위 연산은 최상위에 두고 재사용 로직은 Column 함수로 조합하는 구조다. Join은 기본값 inner라도 `how`를 명시하고, right join 대신 순서를 바꾼 left join을 쓰며, 이름 충돌은 모든 열을 rename하는 대신 DataFrame alias로 고를 수 있다. 겹치는 열이 둘 다 필요 없으면 join 전에 하나를 drop하고, 둘 다 필요하면 join 전에 하나를 rename하는 편이 낫다고 덧붙인다. Chain은 3~5개, 파일 250줄과 함수 70줄은 가이드의 경험칙이다. `.otherwise(value)`를 일반 fallback으로 쓰면 예상하지 못한 key가 한 값으로 가려지고, filter 조건과 새 열 값의 literal은 의미를 담은 상수로 이름 붙인다. 주요 레포지토리마다 같은 Pylint 설정을 켜고 Palantir의 PySpark checker를 더할 수 있다고 안내하지만, 이 절의 규칙 전부를 checker가 잡는지는 확인하지 않았다.

Dates guide는 milliseconds를 seconds로 환산하는 예시 뒤 SQL이 subsecond를 저장하지 못한다고 주장하지만 같은 corpus의 timestamp/window 예시는 microsecond를 지원한다. 정밀도 제한은 해당 conversion/format 경로에 한정해 검증하고 Timestamp 전체의 제한으로 채택하지 않는다. Aggregation 예시의 input speed6→output7도 source 오기다.

## 부가 metadata, 모델과 connector

Output column_descriptions는 최대800자이고 실제 DataFrame column과 key의 교집합만 적용한다. Typeclass는 column→list of {name,kind}이며 각 typeclass dict는 `name`과 `kind` key만 쓴다. 설명과 함께 write_dataframe에 넘길 수 있다. Input의 `column_descriptions`와 `column_typeclasses` 속성으로 기존 값을 읽어 output에 그대로 넘기면 열 이름이 유지된 output(문서 예시는 행만 줄인 `limit(10)`)에 column metadata를 이어 붙일 수 있다. 설명은 남은 열 이름과의 교집합에만 붙고, typeclass의 교집합 처리는 문서에 없다. Repository YAML/CSV를 쓰려면 package_data로 artifact에 포함하고 resource_stream 등 package 경로로 읽는다.

Palantir model input은 AIP enablement와 palantir_models/language-model-service-api가 필요하다. Model-specific 또는 generic chat/embedding input을 transform에 선언하고 SDK request/response를 쓴다. 공통 model API로 텍스트 대화를 보내려면 `GenericChatCompletionLanguageModelInput`을 쓴다. Pandas apply 예시는 data를 driver memory에 모으는 경로이므로 distributed LLM throughput의 보장이 아니다. Ontology vector는 Float array cast를 명시한다.

Lightweight에서도 model input을 지원한다. Spark 없이 single node에서 돌며 `@transform.using(...)`에 model input과 Output을 선언하고 pandas DataFrame을 `output.write_table`로 쓴다. 2026-12-01 확인한 문서는 OpenAI GPT, generic chat completion, generic embedding과 Anthropic Claude input을 예로 들며 모든 language model input type을 지원한다고 적는다. Spark 분산 처리가 필요 없을 때 더 빠르고 저렴하다는 설명은 그 조건에서의 문서 주장이며 workload별 측정을 대신하지 않는다. PDF를 vision language model로 추출하는 작업은 transform을 직접 쓰기보다 Document Intelligence에서 추출 전략을 비교한 뒤 배포하도록 권한다. Python transforms로 배포하면 선택한 추출 방법, model과 prompt가 설정된 repository가 생성되지만 output dataset 지정과 build 실행은 남는다([[Palantir-Document-Extraction-Deployment|Document Intelligence 추출 배포]]).

FoundryConnector는 service config/auth header와 alias resolver/fallback으로 input/output을 구성한다. Alias 또는 RID 중 하나를 지정하고 input branch 미지정은 Catalog에 존재하는 첫 fallback, output은 첫 fallback을 선택한다고 구분한다. End transaction/schema 미지정은 latest이므로 반복 run의 고정 snapshot을 보장하지 않는다. Output의 `filesystem_id`는 dataset이 아직 없을 때 만들 filesystem을 정하고, `run(transform)`은 Transform을 그 시점의 latest input/output으로 실행하며, connector는 사용 중인 `spark_session`을 노출한다. Credential을 보호하고 실제 target/range를 확인한다.

Velox는 backend=VELOX와 off-heap profile을 쓰며 fractional profile에는 executor-memory profile도 필요하다. HIGH로 시작하라는 안내는 실험 출발점이고 모든 workload의 성능 향상 보장이 아니다. 상세 API index는 class/decorator 링크 목록이며 연결 API 전부를 이28페이지 범위에서 새로 읽은 것으로 세지 않는다. 실제 Spark job/model 호출은 실행하지 않았다.

## 출처

- [Palantir Python Spark, transforms-python-spark](https://www.palantir.com/docs/foundry/transforms-python-spark)
- [Palantir Python Spark, output-column-metadata](https://www.palantir.com/docs/foundry/transforms-python-spark/output-column-metadata)
- [Palantir Python Spark, overview](https://www.palantir.com/docs/foundry/transforms-python-spark/overview)
- [Palantir Python Spark, palantir-provided-models](https://www.palantir.com/docs/foundry/transforms-python-spark/palantir-provided-models)
- [Palantir Python Spark, pyspark-aggregation](https://www.palantir.com/docs/foundry/transforms-python-spark/pyspark-aggregation)
- [Palantir Python Spark, pyspark-columns](https://www.palantir.com/docs/foundry/transforms-python-spark/pyspark-columns)
- [Palantir Python Spark, pyspark-coming-from-python](https://www.palantir.com/docs/foundry/transforms-python-spark/pyspark-coming-from-python)
- [Palantir Python Spark, pyspark-dates](https://www.palantir.com/docs/foundry/transforms-python-spark/pyspark-dates)
- [Palantir Python Spark, pyspark-filtering](https://www.palantir.com/docs/foundry/transforms-python-spark/pyspark-filtering)
- [Palantir Python Spark, pyspark-joins](https://www.palantir.com/docs/foundry/transforms-python-spark/pyspark-joins)
- [Palantir Python Spark, pyspark-logging](https://www.palantir.com/docs/foundry/transforms-python-spark/pyspark-logging)
- [Palantir Python Spark, pyspark-math](https://www.palantir.com/docs/foundry/transforms-python-spark/pyspark-math)
- [Palantir Python Spark, pyspark-other](https://www.palantir.com/docs/foundry/transforms-python-spark/pyspark-other)
- [Palantir Python Spark, pyspark-overview](https://www.palantir.com/docs/foundry/transforms-python-spark/pyspark-overview)
- [Palantir Python Spark, pyspark-queries](https://www.palantir.com/docs/foundry/transforms-python-spark/pyspark-queries)
- [Palantir Python Spark, pyspark-strings](https://www.palantir.com/docs/foundry/transforms-python-spark/pyspark-strings)
- [Palantir Python Spark, pyspark-style-guide](https://www.palantir.com/docs/foundry/transforms-python-spark/pyspark-style-guide)
- [Palantir Python Spark, pyspark-syntax-cheat-sheet](https://www.palantir.com/docs/foundry/transforms-python-spark/pyspark-syntax-cheat-sheet)
- [Palantir Python Spark, pyspark-udfs](https://www.palantir.com/docs/foundry/transforms-python-spark/pyspark-udfs)
- [Palantir Python Spark, pyspark-window](https://www.palantir.com/docs/foundry/transforms-python-spark/pyspark-window)
- [Palantir Python Spark, read-files-repository](https://www.palantir.com/docs/foundry/transforms-python-spark/read-files-repository)
- [Palantir Python Spark, transforms-python-api](https://www.palantir.com/docs/foundry/transforms-python-spark/transforms-python-api)
- [Palantir Python Spark, transforms-python-api-classes](https://www.palantir.com/docs/foundry/transforms-python-spark/transforms-python-api-classes)
- [Palantir Python Spark, transforms-python-foundry-connectors](https://www.palantir.com/docs/foundry/transforms-python-spark/transforms-python-foundry-connectors)
- [Palantir Python Spark, velox-overview](https://www.palantir.com/docs/foundry/transforms-python-spark/velox-overview)

- [Palantir Python transforms, output-column-metadata](https://www.palantir.com/docs/foundry/transforms-python/output-column-metadata)

- [Palantir Python transforms, palantir-provided-models](https://www.palantir.com/docs/foundry/transforms-python/palantir-provided-models)

- [Palantir Python transforms, pyspark-aggregation](https://www.palantir.com/docs/foundry/transforms-python/pyspark-aggregation)

- [Palantir Python transforms, pyspark-columns](https://www.palantir.com/docs/foundry/transforms-python/pyspark-columns)

- [Palantir Python transforms, pyspark-coming-from-python](https://www.palantir.com/docs/foundry/transforms-python/pyspark-coming-from-python)

- [Palantir Python transforms, pyspark-dates](https://www.palantir.com/docs/foundry/transforms-python/pyspark-dates)

- [Palantir Python transforms, pyspark-filtering](https://www.palantir.com/docs/foundry/transforms-python/pyspark-filtering)

- [Palantir Python transforms, pyspark-joins](https://www.palantir.com/docs/foundry/transforms-python/pyspark-joins)

- [Palantir Python transforms, pyspark-logging](https://www.palantir.com/docs/foundry/transforms-python/pyspark-logging)

- [Palantir Python transforms, pyspark-math](https://www.palantir.com/docs/foundry/transforms-python/pyspark-math)

- [Palantir Python transforms, pyspark-other](https://www.palantir.com/docs/foundry/transforms-python/pyspark-other)

- [Palantir Python transforms, pyspark-overview](https://www.palantir.com/docs/foundry/transforms-python/pyspark-overview)

- [Palantir Python transforms, pyspark-queries](https://www.palantir.com/docs/foundry/transforms-python/pyspark-queries)

- [Palantir Python transforms, pyspark-strings](https://www.palantir.com/docs/foundry/transforms-python/pyspark-strings)

- [Palantir Python transforms, pyspark-style-guide](https://www.palantir.com/docs/foundry/transforms-python/pyspark-style-guide)

- [Palantir Python transforms, pyspark-syntax-cheat-sheet](https://www.palantir.com/docs/foundry/transforms-python/pyspark-syntax-cheat-sheet)

- [Palantir Python transforms, pyspark-udfs](https://www.palantir.com/docs/foundry/transforms-python/pyspark-udfs)

- [Palantir Python transforms, pyspark-window](https://www.palantir.com/docs/foundry/transforms-python/pyspark-window)

- [Palantir Python transforms, read-files-repository](https://www.palantir.com/docs/foundry/transforms-python/read-files-repository)

- [Palantir Python transforms, transforms-python-foundry-connectors](https://www.palantir.com/docs/foundry/transforms-python/transforms-python-foundry-connectors)

- [Palantir Python transforms, velox-overview](https://www.palantir.com/docs/foundry/transforms-python/velox-overview)

- [Palantir Foundry, retention overview](https://www.palantir.com/docs/foundry/retention/overview/)

- [Apache Spark, ANSI Compliance](https://spark.apache.org/docs/latest/sql-ref-ansi-compliance.html)

## 관련 문서

- [[Palantir-Code-Transforms]]
- [[Palantir-Pipeline-Execution-and-Replay]]
