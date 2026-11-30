---
tags: [palantir, foundry, python, transforms]
status: done
verified_at: 2026-12-01
category: "AI엔지니어링(AIEngineering)"
aliases: ["Python 환경 해석과 라이브러리 수명주기"]
---

# Python 환경 해석과 라이브러리 수명주기

Environment는 직접 package뿐 아니라 transitive dependency, channel과 platform 제약을 함께 푼 결과다. Checks에서 Hawk가 meta.yaml을 해석해 resolved environment를 Artifacts에 publish하고 build가 설치한다. 설치 실패 때 build-time resolution으로 fallback할 수 있어 같은 source commit만으로 모든 환경 조건이 고정된다고 보장하지 않는다.

## Solve와 install을 분리해 진단

Solve는 channel repodata download/parse, dependency graph pruning, SAT constraint 작성과 solving이다. Install은 package download/extract/verify/link다. 큰 channel, 많은 transitive dependency, 환경 크기와 큰 package는 서로 다른 병목이다. 작은 목적별 환경을 두고 불필요한 package를 줄인다.

2026-11-30 environment-creation-overview 문서 기준으로 병목별 대응을 나눈다.

- Hawk는 Palantir가 다시 구현한 Conda package manager이며, Code Repositories는 commit 뒤 Checks에서 Hawk로 의존성을 푼다. 문서는 Conda 성능 설명이 Mamba와 Hawk에도 비슷하게 적용된다고 본다.
- 상류 변화: index 처리 시간은 channel의 수와 index 크기에 따라, index 축소 시간은 transitive dependency 수에 따라 늘어난다. Channel이 커지거나 package 새 release가 의존성을 더 선언하면 환경 명세가 같아도 다음 재해석 때 초기화가 갑자기 느려질 수 있고(재해석 조건은 아래 lockfile 절과 첫 문단의 build 시점 fallback), 원인이 외부에 있어 근본 원인 분석이 어렵다.
- 환경 명세: solve는 환경 크기에 대해 초선형으로 늘어난다. 불필요한 package를 지우고, build가 많은 `python`이나 의존성 그래프가 복잡한 `scipy` 같은 package에 version 제약을 걸면 index를 더 줄여 SAT solve가 볼 version 수가 준다.
- Package 크기: download, 해제와 검증은 package 크기와 수에 선형으로 늘어난다. 문서 예시로 `pytorch`는 약 460MB이고 해제에 35초 넘게 걸릴 수 있다. 검증은 설정에 따라 checksum이나 file 크기 확인이다.

Missing package/channel/virtual package, direct version conflict, transitive conflict, artifact permission/download, Python ABI, Conda+JAR 쌍 누락을 구분한다. Can be installed라는 문구는 나머지 package와의 동시 설치 가능성을 보장하지 않는다. 느린 resolution과 container OOM을 같은 원인으로 단정하지 않는다.

GraphFrames/Spark NLP처럼 Python wrapper와 JVM JAR가 모두 필요한 library는 호환 Scala/Spark/library version 및 test-time sparkJars도 필요할 수 있다. 원문의 Scala2.12 예제를 Spark4/Scala2.13 환경에 그대로 적용하지 않는다.

### 실패 메시지로 충돌 위치 좁히기

2026-11-30 environment-troubleshooting 문서 기준이다. Checks 탭 log의 Mamba 메시지는 의존성 트리 형태로 충돌 경로를 보여 준다.

- 첫 문장은 보통 `The following packages are incompatible`(version 충돌 쪽)이나 `The following package could not be installed`(설치 자체의 문제 쪽)다. 큰 갈래일 뿐이며 문서의 오타 예시도 `incompatible` 아래에 `does not exist`가 나오므로, 실제 원인은 그 아래 줄의 문구로 정한다.
- `can be installed`는 그 version을 설치한다고 가정했다는 뜻이고, 그 아래 충돌은 모두 이 가정 위에서 나온다. `conflicts with any installable versions previously reported`는 앞에서 이미 다른 version을 가정해 이 version을 만족할 수 없다는 뜻이라 같은 package를 직접 또는 transitive로 두 version 요청하지 않았는지 본다.
- `no viable options`는 설치 가능한 version이 있지만 다른 제약 때문에 하나도 고를 수 없다는 뜻이다. 문서 예시로 `numpy 1.22.0`은 Python 3.8 이상만 받으므로 `python 3.7.*`와 함께 요청하면 실패하고, 둘 중 한쪽 제약을 풀면 풀린다. `python_abi`는 직접 지정하지 않고 `python` version으로 맞춘다.
- `does not exist (perhaps a typo or a missing channel)`은 오타나 설정한 channel에 package가 없는 경우다. `is missing on the system`은 `__cuda` 같은 virtual package, 즉 실행 환경의 시스템 기능이 없다는 뜻이다.
- 직접 요청하지 않은 package가 충돌의 원인일 수 있다. 문서 예시에서 `huggingface-adapter`는 `palantir_models`를 거쳐 `pyspark-src` 범위를 요구하고, `transforms`는 다른 `pyspark-src` version을 직접 요구해 충돌한다.

원인을 좁히는 절차는 다음과 같다.

1. 실패하는 최소 예를 만든다. Package를 빼서 해석이 성공할 때까지 줄인 뒤 다시 더해 막는 package를 찾는다. 여러 branch나 repository에서 제약을 절반씩 지우는 이분 탐색이 빠르다.
2. Pin을 다 풀어도 실패하면 package가 enrollment에 없거나, 정의상 서로 맞지 않거나, meta.yaml의 Python version과 맞지 않는 경우일 수 있다. 성공한 Checks와 실패한 Checks의 lockfile(`transforms-python/conda-versions.run.linux-64.lock`, 숨김 파일 표시 필요)을 비교해 바뀐 library를 다른 version(예: 성공한 실행의 version)으로 pin한다.
3. 요청 package를 바꾸지 않았는데 실패하면 외부 channel의 상류 변화나 upgrade PR의 재해석을 의심한다. Upgrade PR을 적용한 commit을 되돌려 Checks가 통과하는지 확인한다.
4. 더 깊은 transitive 경로가 필요하면 실패한 task(예: `condaPackRun`)에 `additionalArguments "-vvv"`를 `transforms-python/build.gradle`에서 준다. Checks가 느려진다.

Build 단계의 `CondaEnvironmentSetupError`는 driver log를 먼저 보고, 코드나 meta.yaml을 바꿨다면 되돌려 보고, 바꾸지 않았다면 성공 build와 실패 build의 Infra details에 있는 `SparkModuleVersion`을 비교하고, 다르면 Palantir 담당자에게 그 version으로 되돌리는 일을 문의한다. `RuntimeError: Multi-download failed`는 artifacts channel 접근 권한이 없거나 artifact가 enrollment에 없는 경우이며, repository를 template으로 만들려는 경우에는 Conda channel 목록에서 경고가 붙은 channel을 지운 뒤 Checks와 build를 다시 돌린다. `EntryPointError`는 meta.yaml이나 setup.py에 build에 필요한 항목이 빠진 경우라 Dataset Preview가 돼도 build는 실패하며, 새 Python repository의 두 파일과 비교한다.

같은 문서의 Python version 안내(3.9에서 3.11 사용 가능, 3.8은 2025년 1월 뒤 미지원)는 아래 version 문서보다 오래된 내용이므로 지원 범위 판단에 쓰지 않는다.

## Lockfile, pin과 갱신

Package UI는 backing artifact repository와 권한을 함께 연결하므로 권장 경로다. Task Runner는 현재 run environment를 변경하며 test-only dependency는 지원하지 않는다. 특정 version pin 뒤에는 Checks와 Code Assist 재시작이 필요할 수 있다. Uninstall은 의존하는 package도 함께 제거한다.

2026-12-01 use-python-libraries 문서 기준으로 Task Runner는 template version이 일정 이상인 repository에서만 쓸 수 있다. 숨김 파일 `templateConfig.json`의 `parentTemplateId`가 `transforms`이면 `parentTemplateVersion` 8.220.0 이상과 Python child template 1.484.0 이상, `python-library`이면 `parentTemplateVersion` 1.497.0 이상이어야 하며, 낮으면 repository upgrade로 켠다. 켜져 있으면 Libraries 탭에서 package를 더할 때 새 Code Assist workspace를 띄우지 않고 현재 환경 위에 설치하며 성공하면 lockfile을 갱신한다. 하단 Task Runner 탭에서 명령을 직접 줄 수도 있다.

- `install --packageSpecs=pandas`: package 설치.
- `uninstall --packageSpecs=<package>`: Conda package를 run 환경에서 제거하며 그 package에 의존하는 package도 함께 지운다. `transforms`는 Python child template, `python-library`는 `parentTemplateVersion`이 1.525.0 이상이어야 한다.
- `whoneeds --packageSpec=<package>`: 현재 run 환경에서 그 package를 필요로 하는 package 트리를 보여 준다. 같은 기준으로 1.522.0 이상이 필요하다. 문서의 Usage 표기상 install과 uninstall의 `--packageSpecs`와 달리 `--packageSpec`(단수)이며 실행해 확인하지는 않았다.
- `formatCode`: Black으로 repository 파일을 formatting하고 설정은 `pyproject.toml`에서 읽는다.
- `tasks`: 실행할 수 있는 task 목록.

Library 추가와 제거도 일반 코드 변경처럼 commit하고 보호 branch로 merge하며, PR에는 `meta.yaml` 변경으로 보인다. 작업 중 다른 갱신이 들어와 `.lock` 파일에 merge conflict가 나면 문서는 양쪽 변경을 모두 받아들이고 PR을 진행하라고 안내한다. 공유 channel(root가 아닌 Python transforms 하위 프로젝트의 숨김 파일 `build.gradle` 끝에 `transformsPython { sharedChannels "libs" }`를 더한다)로 library를 쓰는 방식은 deprecated라 환경에 따라 없을 수 있다.

Lockfile은 Checks의 resolved environment다. meta.yaml 변경, template upgrade, recalled package, lockfile 삭제/수정 때 재해석한다. 재해석해 lockfile을 새로 쓰면 첫 commit hash가 `SUPERSEDED`로 표시되고 lockfile을 다시 쓰는 다른 commit hash가 뒤따르며, 이때 Checks가 더 오래 걸릴 수 있다. Unit-test 문서의 7일 cache 설명과 lockfile 재해석 조건을 구분한다. 변경 전후 lockfile로 실제 version 변화와 upstream 변화를 비교한다. 충돌 시 양쪽 lockfile을 무조건 합치는 안내를 모든 lock 형식의 일반 해법으로 취급하지 않는다.

문서는 resolution을 줄이기 위한 주요 package pin과 dependency conflict를 줄이기 위한 unpin을 모두 권한다. 필요한 호환 범위만 제한하고 security/compatibility update가 막히는지 검토한다. Python build/run version은 같게 맞춘다. 일반 Conda/pip 범위 문법과 Foundry Python version pin 제약은 다르므로 원문 일부의 >= 미지원 표현을 모든 package에 일반화하지 않는다.

## 2026-12-01 기준 version 문서

전용 Python-version 표는 3.9를 2026-01-31부터 미지원, 3.10을 2026-10-31부터 미지원, 3.11/3.12 지원, 3.13 coming soon, 3.14 planning으로 표기한다. 2026-11-30 확인 뒤 바뀌어 2026-12-01 확인 시점에는 3.10 행의 지원 여부가 Yes에서 EOL 표시가 붙은 No로 바뀌었고, deprecation 안내도 예정 문구에서 2026-10-31부터 더는 지원하지 않는다는 완료 문구로 바뀌었다. 표에서 EOL에 이른 version은 지원하지 않으며 기능과 호환성을 보장하지 않고, Palantir는 EOL이 지난 version으로 도는 workflow를 지원하지 않는다. 과거 troubleshooting/template의 3.9 예시는 현재 지원 version 추천이 아니다. 지원 종료 전 campaign과 실제 repository runtime을 확인하며 이 날짜표를 영구 현재 사실로 사용하지 않는다.

## Library publish와 consumer

공유 library는 Conda package로 publish한다. Repository 이름에서 유도한 package 이름은 lowercase ASCII/숫자/hyphen이고 import package name과 다를 수 있다. 기본은 SLS-compatible tag의 Checks 성공 후 publish하며 consumer는 새 version으로 자동 upgrade하지 않는다. Consumer에게 Viewer와 artifact reference가 필요하다.

2026-12-01 share-python-libraries 문서 기준 세부는 다음과 같다.

- Library publish는 Python transforms repository version 1.23.1 이상에서 지원한다.
- 이름은 숨김 파일 `gradle.properties`의 `condaPackageName`으로 바꾼다. 영문 소문자, 숫자와 hyphen만 쓸 수 있고, 영숫자도 hyphen도 아닌 문자가 이어진 구간은 hyphen 하나로 바뀐다. 문서 예시상 대문자는 소문자가 되며, `my_library repo`는 `my-library-repo`, `Foobar _baz$$$`는 `foobar-baz-`로 publish된다.
- `__init__.py`가 있는 폴더마다 package로 publish된다.
- Tag를 단 commit만 publish하는 기본 동작은 `build.gradle`에서 바꾼다.
- 어느 repository가 library를 쓰는지는 Artifact Repositories의 Search 탭에서 library를 찾고, version의 Downloads 열을 펼친 Consumers 절에서 본다.

Foundry에서 publish한 library를 Foundry 밖에서 받을 때는 user token을 Bearer header로 붙여 `https://<stack>/artifacts/api/repositories/<repository rid>/contents/release/conda/<platform>/repodata.json`으로 package 목록을 받고, 같은 경로의 `<name>-<version>-<build-string>.tar.bz2`를 받는다. Platform은 `noarch`나 `linux-64` 같은 값이고 repository rid는 Code Repository URL의 `ri.stemma.main.repository.` 식별자다. 이 token은 사용자를 사칭하는 데 쓰일 수 있어 공유하지 않는다.

pip dependency는 Conda 환경 위에 설치하며 Python transform repo에서 지원하지만 library repo의 pip section에는 미지원이다. Secret/user token은 package artifact나 문서에 저장하지 않는다. Local clone token의 7일 갱신과 package cache 7일은 별도 수명주기다. 실제 dependency install은 실행하지 않았다.

## 출처

- [Palantir Python transforms, environment-creation-overview](https://www.palantir.com/docs/foundry/transforms-python/environment-creation-overview)
- [Palantir Python transforms, environment-overview](https://www.palantir.com/docs/foundry/transforms-python/environment-overview)
- [Palantir Python transforms, environment-troubleshooting](https://www.palantir.com/docs/foundry/transforms-python/environment-troubleshooting)
- [Palantir Python transforms, python-versions](https://www.palantir.com/docs/foundry/transforms-python/python-versions)
- [Palantir Python transforms, share-python-libraries](https://www.palantir.com/docs/foundry/transforms-python/share-python-libraries)
- [Palantir Python transforms, use-python-libraries](https://www.palantir.com/docs/foundry/transforms-python/use-python-libraries)

## 관련 문서

- [[Palantir-Python-Transforms]]
- [[Palantir-Code-Transforms]]
- [[Palantir-Python-Spark-Incremental-Batches]]
- [[Palantir-Python-Incremental-Media-Contracts]]
