---
tags: [palantir, foundry, python, transforms]
status: done
verified_at: 2026-12-01
category: "AI엔지니어링(AIEngineering)"
aliases: ["Python transform 정의, 등록과 compute 경계"]
---

# Python transform 정의, 등록과 compute 경계

Transform은 input/output 선언, 함수 signature, compute logic을 묶고 Pipeline이 이를 등록한다. JobSpec은 Checks 시점에 resource 관계를 고정하므로 실행 중 새 input/output 이름을 만들어 관계를 바꿀 수 없다. 선언과 다른 runtime 입력 목록도 실패할 수 있다.

## Decorator와 실행 위치

| 경로 | 계약 |
| --- | --- |
| @transform.using / @transform.lightweight | 기본 single node, LightweightContext/Input/Output |
| @lightweight + @transform | 계속 지원하는 legacy single-node 문법 |
| @transform.spark.using | Foundry Spark, distributed DataFrame |
| @transform_df / @transform_pandas | 반환 DataFrame을 자동 write, mode 세부 제어 제한 |
| @transform.databricks/bigquery/snowflake.using | source system compute를 orchestration하는 별도 경로 |

.using은 transforms≥3.68.0/plugin≥1.978.0, Spark .using은≥3.95.0/plugin≥1.1003.0이 필요하다. 같은 이름의 API가 설치된다는 가정 대신 repository template/library version을 함께 확인한다. API reference index는 연결된 모든 class 본문을 대신하지 않는다.

`Usage of transform.using() on outdated repository`나 `AttributeError: 'function' object has no attribute 'using'`은 새 문법을 지원하지 않는 오래된 transforms library를 쓰고 있다는 신호일 수 있다. 해결책은 repository upgrade로 library와 template을 올리거나, 또는 `@lightweight` + `@transform(...)` legacy 문법으로 바꾸는 것이다. `dataset.pandas()`와 `dataset.polars()`는 해당 library가 environment에 설치되어 있어야 동작한다.

원문이 `TransformContext`로 표기한 context 객체(위 표의 single-node 경로는 LightweightContext)를 받으려면 compute 함수에 `ctx`라는 parameter를 두므로 input이나 output 이름으로 `ctx`를 쓸 수 없다. DuckDB 경로도 이 `ctx`의 `duckdb().conn`을 쓴다. `.with_resources`는 single-node transform의 resource 지정이고, PySpark transform의 resource는 Spark profile로 정한다.

Polars/pandas/DuckDB는 single-node여도 lazy/streaming으로 memory보다 큰 input을 처리할 수 있다. 원문의 pandas<1GB, Polars/DuckDB1~50GB, Spark>50GB 안내는 workload 선택 출발점이며 강제 크기 한도가 아니다. Join/aggregation과 결과 materialization에 따라 peak memory가 달라진다.

## 지원 기능을 엔진별로 확인

비교표는 LLM의 snapshot 처리를 양쪽에서, incremental LLM 처리는 single node에서 지원한다고 구분한다. Media와 external system도 지원하되 media 세부 API 제한은 별도다. Output previous schema enforcement, run-as-user/allowed duration, unmark 방식, expectations, virtual table은 같은 기능이 아니다. Source unmark는 single node 미지원이며 output sever_permissions도 지원하지 않는다고 표기한다.

single-node virtual table의 일반 Polars/pandas 직접 처리는 미지원이고 pushdown orchestration은 지원한다. Model input 지원이 Spark model-output 지원까지 뜻하지 않는다. 일반 overview보다 기능별 문서와 실제 installed API를 우선 대조한다.

## Resource와 custom image

.with_resources의 cpu_cores 기본2는 fractional도 가능하고 memory_mb/memory_gb 중 하나만 쓴다. 기본 한도8cores/64GB의 상향은 지원 요청 대상이다. GPU type과 queue는 enrollment마다 가용성이 다르다. CPU spare capacity는 항상 보장되지 않으므로 observed utilization과 requested resources를 구분한다.

Lightweight BYOC는 linux/amd64, numeric user5001과 Artifacts image/import 설정을 요구한다. 실행 image tag latest는 허용하지 않으며 Python을 image 안에 설치할 필요는 없다. Base-image Dockerfile의 latest 예시는 실행 image tag 계약과 별개다. Custom-image transform은 preview 미지원이다. 예제의 누락 import/외부 compiler exit-status 처리를 완성된 실행 코드로 보장하지 않는다.

## 등록과 staleness

Automatic discover_transforms는 module을 재귀 import하므로 top-level code도 실행한다. Generator는 함수 안에서 transform을 만들고 source=source로 closure를 고정한 뒤 반환 list를 module 변수에 둔다. Manual registration은 중복 output을 검사하지만 Code Repositories Build 버튼이 발견하지 못하면 Data Lineage/Dataset Preview에서 build할 수 있다.

setup.py는 root라는 transforms.pipelines entry point로 Pipeline을 export하고 shebang을 보존한다. Repository upgrade는 src/conda_recipe와 build.gradle을 보존하되 properties는 template 우선 merge, 다른 template 파일은 overwrite할 수 있다.

TLLV는 module-level import와 다른 module object를 patch하지 않는 조건에서 logic staleness를 추적한다. 조건에 맞지 않으면 비활성화하며 외부 config 파일은 tllvFiles/package_data도 검토한다. **Logic version 변경으로 stale가 되는 것과 incremental semantic_version으로 과거 결과를 재계산하는 것은 별개다.**

Output transaction은 job 성공 때 commit한다. Write error를 삼키거나 output을 쓰지 않으면 성공한 empty snapshot이 생길 수 있다. 예제의 import 누락이나 engine에 맞지 않는 API 호출까지 실행 보장으로 받아들이지 않는다(아래 getting-started 사례). 실제 build는 수행하지 않았다.

## Getting started 예제를 옮길 때

2026-12-01 수집본 기준으로 getting-started 튜토리얼은 compute engine 선택지에 pandas, Polars, Spark와 함께 DuckDB를 든다. DuckDB 예제는 첫 정제와 filter 단계까지만 있고, 평균 집계, join과 generator 단계는 Polars, pandas, PySpark 예제만 보인다. DuckDB 경로는 함수가 `ctx`를 받아 `ctx.duckdb().conn`으로 input dataset을 SQL에서 조회하고 결과 relation을 `write_table`로 쓴다. DuckDB 문서는 input을 input 이름의 unmaterialized table로 등록한다고 설명한다.

pandas join 예제의 decorator는 2026-10-26 수집본에서 `@transform.spark.using`이었고 2026-12-01 수집본에서 `@transform.using`으로 바로잡혔다. 남은 결함도 있다. PySpark 평균 집계 예제는 `F.mean`을 쓰지만 `pyspark.sql.functions`를 import하지 않는다. PySpark generator 예제는 다른 PySpark 예제의 `write_dataframe` 대신 `write_table`을 호출하고, filter 조건에 DataFrame column 대신 `my_input["class"]`처럼 TransformInput을 index한다. TransformInput API reference는 `dataframe()`, `pandas()`, `filesystem()` 같은 method를 문서화하며 index 접근은 보이지 않는다. 이 예제들을 그대로 복사하지 말고 engine별 Input/Output API와 import를 대조한다.

기존 로컬 Python 저장소를 Code Repositories로 옮기는 절차는 새 Python 저장소를 만든 뒤 로컬의 기존 origin을 지우고, Code Repositories 화면의 Clone 버튼에서 복사한 Git remote URL을 origin으로 등록한 다음 Code Repositories의 `master`(또는 다른 branch)를 로컬 branch에 merge하는 순서다. 이 merge가 Code Repositories에 commit하고 변경하는 데 필요한 필수 파일을 가져온다. 문서의 명령은 `git merge master`이지만 Git에서 `master`는 로컬 branch로 해석되므로, origin을 바꾼 뒤에는 `git fetch origin`으로 원격 branch를 받고 `origin/master`를 merge해야 의도한 원격 내용이 들어온다. `refusing to merge unrelated histories`가 나면 `--allow-unrelated-histories`로 merge하며, 문서는 이때 이전 GitHub remote와 연결된 Git history가 없어진다고 안내한다. Git 문서상 이 option은 공통 조상이 없는 두 history의 merge를 허용할 뿐 기존 commit을 지우는 동작이 아니다. merge commit은 두 history를 모두 부모로 가지므로 이전 GitHub commit도 push와 함께 Code Repositories로 올라간다. 올리면 안 되는 commit이 있으면 push 전에 `git log`로 확인한다. 그 뒤 새 branch에 commit하고 push해 Code Repositories에 branch가 보이고 Checks가 통과하는지 확인한다.

## 출처

- [Palantir Python transforms, transforms-python](https://www.palantir.com/docs/foundry/transforms-python)
- [Palantir Python transforms, bring-container](https://www.palantir.com/docs/foundry/transforms-python/bring-container)
- [Palantir Python transforms, compute-engines](https://www.palantir.com/docs/foundry/transforms-python/compute-engines)
- [Palantir Python transforms, configure-resources](https://www.palantir.com/docs/foundry/transforms-python/configure-resources)
- [Palantir Python transforms, duckdb](https://www.palantir.com/docs/foundry/transforms-python/duckdb)
- [Palantir Python transforms, getting-started](https://www.palantir.com/docs/foundry/transforms-python/getting-started)
- [Palantir Python transforms, lightweight-api](https://www.palantir.com/docs/foundry/transforms-python/lightweight-api)
- [Palantir Python transforms, lightweight-api-evolution](https://www.palantir.com/docs/foundry/transforms-python/lightweight-api-evolution)
- [Palantir Python transforms, lightweight-overview](https://www.palantir.com/docs/foundry/transforms-python/lightweight-overview)
- [Palantir Python transforms, overview](https://www.palantir.com/docs/foundry/transforms-python/overview)
- [Palantir Python transforms, pipelines](https://www.palantir.com/docs/foundry/transforms-python/pipelines)
- [Palantir Python transforms, project-structure](https://www.palantir.com/docs/foundry/transforms-python/project-structure)
- [Palantir Python transforms, transforms](https://www.palantir.com/docs/foundry/transforms-python/transforms)
- [Palantir Python transforms, transforms-pipelines](https://www.palantir.com/docs/foundry/transforms-python/transforms-pipelines)
- [Palantir Python transforms, transforms-python-api](https://www.palantir.com/docs/foundry/transforms-python/transforms-python-api)
- [Palantir Python transforms, transforms-python-api-classes](https://www.palantir.com/docs/foundry/transforms-python/transforms-python-api-classes)
- [Palantir transforms Python library, TransformInput](https://www.palantir.com/docs/foundry/api-reference/transforms-python-library/api-transforminput)
- [Git, git-merge](https://git-scm.com/docs/git-merge)
- [Git, gitrevisions](https://git-scm.com/docs/gitrevisions)

## 관련 문서

- [[Palantir-Python-Transforms]]
- [[Palantir-Code-Transforms]]
- [[Palantir-Python-Spark-Incremental-Batches]]
- [[Palantir-Python-Incremental-Media-Contracts]]
- [[GitHub-Repository-Operations]]
