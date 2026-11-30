---
tags: [palantir, foundry, python, transforms]
status: done
verified_at: 2026-12-01
category: "AI엔지니어링(AIEngineering)"
aliases: ["Python 진단, metrics와 test의 증거 범위"]
---

# Python 진단, metrics와 test의 증거 범위

Build 실패는 Python traceback, environment setup, engine query와 resource failure를 구분한다. Traceback은 맨 아래가 가장 최근 호출/exception이고 logging은 INFO 이상 저장한다. Print는 lightweight에서 지원하지만 Spark transform의 driver logging 대체로 일반화하지 않는다. UDF log는 driver log에 자동 포함되지 않는다.

## Log와 debugger를 보는 곳

2026-11-30 debugging 문서 기준이다. Log 수단은 둘이다. `print`는 lightweight transform에서만 지원하고 Spark transform에서는 지원하지 않는다. 표준 `logging` module은 모든 transform 유형에서 쓸 수 있지만 `INFO` 이상만 저장되므로 `DEBUG` log에 기대어 원인을 찾지 않는다. 저장된 log는 VS Code의 **Output**과 Builds application의 **Actions > View logs**에서 본다. Spark에서 log를 다루는 방법은 별도 Spark logging 문서가 맡는다.

Traceback은 아래에서 위로 읽는다. 맨 아래 줄의 exception 이름과 message가 가장 직접적인 단서이고, 그 위의 `File ..., line ..., in ...` 줄이 예외까지 이른 호출 순서다. 문서의 예제는 정의한 class `Stats` 대신 없는 이름 `Statistics`를 불러 `NameError`가 난 경우로, message가 이름 오타를 바로 가리킨다.

Log로 좁혀지지 않으면 VS Code나 Code Repositories의 debugger로 breakpoint를 걸고 실행을 멈춰 변수와 DataFrame을 확인한다. 두 IDE의 debugger 사용법은 각 IDE 문서가 따로 설명한다.

Memory나 CPU 같은 resource 문제(OOM, 느린 build)는 build report에서 job을 고른 뒤 **Telemetry > Metrics** 탭으로 본다. Build report는 Dataset Preview, Data Lineage나 Builds application에서 연다. 이 탭은 transform이 memory-bound인지, CPU-bound인지, 할당보다 적게 쓰는지를 graph로 보여 주며 lightweight compute engine에서만 쓸 수 있고 Spark transform에서는 쓸 수 없다.

## Resource telemetry

Lightweight Metrics는 emit한 job에서만 표시되고 memory request/usage와 CPU request/usage를 구분한다. Memory limit을 넘는 container OOM은 allocation과 peak materialization을 조사한다. Scheduler는 requested CPU가 가능한 host를 기다리고 남는 CPU를 추가로 줄 수 있지만 spare capacity는 보장되지 않는다. 작은 request는 startup이 빠를 수 있고 runtime variance가 커질 수 있다. 이 Metrics view를 Spark 전용 telemetry와 혼동하지 않는다.

## Local 개발과 preview

Palantir VS Code extension은 administrator enablement와 local preview 허용이 필요할 수 있으며 VS Code workspace에는 기본 enable이라고 안내한다. Sample-less full dataset preview는 local memory/credential과 데이터 취급 경계를 고려한다. Clone한 source의 변경만으로 JobSpec/artifact가 publish되지는 않아 Foundry push/Checks가 필요하다.

Extension의 .maestro environment와 맞는 interpreter를 사용한다. Local test executable은 .maestro/bin/pytest이고 test discovery는 pytest convention을 따른다. Broken import 같은 language server 오류는 interpreter 자동 설정이 실패했다는 신호일 수 있다. Command Palette의 `Python: Select interpreter`에서 `.maestro/bin/python` 경로의 interpreter를 고른다. `.maestro` 폴더는 extension의 `Palantir: Install Python environment` 명령이 성공했다면 있어야 한다. 그래서 폴더가 없으면 interpreter 선택보다 environment 설치 여부를 먼저 보는 편이 낫다는 것은 이 문서의 추론이다.

Extension 없이 repository를 clone하는 경로는 전제가 따로 있다. Repository를 최신 template으로 upgrade하고, `CI`, `JEMMA`, `CA` 환경변수가 설정되지 않은 상태여야 하며, Apple silicon Mac에는 Rosetta 2가 필요하다. Clone URL은 repository 메뉴의 **Work locally** dialog에서 복사한다. Clone에 쓰는 token은 수명이 짧아 7일마다 갱신해야 한다. 2026-12-01 local-development 문서 기준이다. 실제 이 환경을 설치하거나 preview를 실행하지 않았다.

## Test 적용 범위와 isolation

공식 Python repository unit-test 안내는 **batch 전용이며 streaming pipeline에는 미지원**이다. Pytest Gradle plugin을 enable해야 Checks에서 test task가 실행된다. Runtime dependency와 test-only dependency를 구분하고 PEP8/Pylint의 모든 설정이 지원된다고 가정하지 않는다.

Spark fixture는 test별 새 session이 아니라 session scope로 공유된다. Timezone 같은 설정을 바꾼 test는 복구해야 뒤 test가 영향을 받지 않는다. xdist는 pending test를 worker에 보내며 순서를 보장하지 않아 앞 test가 만든 global state에 의존하면 안 된다.

Mock output 검증은 외부 write 없이 전달할 DataFrame을 확인하는 단위 증거다. Schema/row count와 양방향 exceptAll 또는 engine별 frame equality를 비교하되 ordering/duplicate/null semantics를 의도에 맞게 확인한다. Coverage percentage는 실행 경로 수치이고 business correctness/Foundry runtime 호환성 증명은 아니다.

## 원문 예제의 한계

원문의 일부 Polars/pandas test는 transform이 write_table을 호출하는데 write_polars/write_pandas를 읽거나 다른 input/output parameter name으로 호출한다. Spark filter에 여분 괄호가 있는 예제도 있다. 예제를 복사해 test 통과를 기대하지 말고 실제 compute signature와 호출한 method를 대조한다. Mock 통과가 job transactionality나 permission을 검증했다고 보고하지 않는다.

## 출처

- [Palantir Python transforms, debugging](https://www.palantir.com/docs/foundry/transforms-python/debugging)
- [Palantir Python transforms, local-development](https://www.palantir.com/docs/foundry/transforms-python/local-development)
- [Palantir Python transforms, metrics](https://www.palantir.com/docs/foundry/transforms-python/metrics)
- [Palantir Python transforms, unit-tests](https://www.palantir.com/docs/foundry/transforms-python/unit-tests)

## 관련 문서

- [[Palantir-Python-Transforms]]
- [[Palantir-Code-Transforms]]
- [[Palantir-Python-Spark-Incremental-Batches]]
- [[Palantir-Python-Incremental-Media-Contracts]]
