---
tags: [ai, llm, agent, evaluation, benchmark, harness]
status: done
verified_at: 2026-12-01
category: "AI엔지니어링(AIEngineering)"
aliases: ["Agent Eval Task Design", "에이전트 평가 과제 설계", "Terminal-Bench", "Harbor Framework", "Verifier Design", "검증기 설계"]
---

# 에이전트 평가 과제 설계 (Agent Eval Task Design)

에이전트 평가 과제는 지시문, 에이전트가 일할 환경, 성공을 판정하는 검증기를 한 묶음으로 만든 시험 단위다. 모델 한 번의 답을 문자열로 비교하던 평가와 달리, 에이전트는 환경 안에서 도구를 여러 번 호출하고 상태를 바꾸므로 판정도 최종 상태를 검사하는 프로그램이 된다. 과제가 잘못 만들어지면 점수는 에이전트의 능력이 아니라 과제의 결함을 잰다.

## 왜 평가가 기준이 되는가

아래는 발표 기준의 관점이다. 규칙을 사람이 쓰는 소프트웨어는 코드를 읽으면 동작을 추론할 수 있다. 모델 호출이 섞인 프로그램은 같은 입력에도 출력이 달라질 수 있어 코드를 읽는 것만으로 동작을 확정하기 어렵다. 에이전트가 생성한 코드는 이유가 다르다. 양이 너무 많아 일일이 읽기보다 출력을 시험해 관리하는 블랙박스 산출물로 다루게 된다. 그래서 개발 주기가 명세와 구현 중심에서 목표, 평가, 실험, 최적화를 반복하는 머신러닝식 주기로 옮겨 가고, 관측한 결과가 동작의 근거가 된다. 사람의 역할도 구현보다 무엇이 성공인지 정하는 평가 설계 쪽으로 무게가 옮겨 간다.

## 용어

| 용어 | 뜻 |
| --- | --- |
| 과제(task) | 정해진 입력과 성공 기준을 가진 시험 하나 |
| 시도(trial) | 과제 하나를 한 번 실행한 것. 출력이 매번 달라 여러 번 돌린다 |
| 검증기(verifier, grader) | 에이전트의 수행을 채점하는 로직 |
| 실행 기록(trajectory, transcript) | 한 시도의 도구 호출, 추론, 메시지와 응답 전체 |
| 결과(outcome) | 시도가 끝났을 때 환경의 최종 상태 |
| 평가 하네스 | 과제를 돌리고 기록하고 채점하고 집계하는 인프라 |
| 에이전트 하네스 | 모델이 에이전트로 행동하게 하는 시스템. 에이전트를 평가하면 모델과 하네스를 함께 평가한다 |

## 과제의 구성

Terminal-Bench는 터미널에서 하는 어렵고 현실적인 작업으로 에이전트를 재는 벤치마크다. 2.0판(2026-01 논문)은 89개 과제로 이뤄지고, 과제마다 고유한 환경, 사람이 쓴 풀이와 검증용 테스트를 둔다. 2026-12-01 tbench.ai 리더보드는 4.1판이며 89개는 논문의 2.0판 수치다. 과제 형식과 실행은 같은 팀이 공개한 평가 프레임워크 Harbor를 따르며, Harbor는 과제를 폴더 하나로 정의한다(2026-12-01 Harbor 문서 기준).

```text
my-task/
├── instruction.md   # 에이전트에게 주는 지시문
├── task.toml        # 메타데이터와 실행 설정
├── environment/     # Dockerfile, 여러 컨테이너면 docker-compose.yaml
├── solution/        # solve.sh, 참조 풀이(선택)
└── tests/           # test.sh, 검증기
```

검증기는 보상을 `/logs/verifier/reward.txt`(보통 1이나 0의 숫자 하나)나 `/logs/verifier/reward.json`(이름 붙은 지표 여러 개)에 써야 하고, 둘 다 있으면 JSON을 쓴다. 단위 테스트 대신 LLM이나 에이전트 판정기를 둘 수도 있다. 여러 컨테이너 환경에서 `main` 서비스가 에이전트 컨테이너이고 나머지는 보조 서비스다.

과제를 에이전트와 분리해 두면 같은 과제를 다른 모델, 다른 에이전트 하네스, 다른 샌드박스 제공자(로컬 Docker 기본, 원격 샌드박스 다수)에서 바꿔 끼워 돌릴 수 있다. 다만 여러 컨테이너 과제는 Compose를 지원하는 제공자에서만 돈다. Harbor에서 과제 묶음은 dataset이고 보통 벤치마크 하나에 대응하며, 시도를 병렬로 돌리는 묶음을 job이라 부른다.

## 지시문: 모호하지 않게, 짧게, 자연스럽게

Terminal-Bench 같은 능력 평가의 기준이다. 열화된 환경에서 에이전트의 대응을 보는 평가처럼 일부러 과제를 어긋나게 만드는 경우는 예외다(발표 기준).

- 검증기가 확인하는 모든 것은 지시문에서 알 수 있어야 한다. 테스트는 특정 파일 경로를 가정하는데 지시문이 경로를 말하지 않으면, 지시대로 한 에이전트도 실패한다.
- 환경에서 스스로 알아낼 수 있는 정보(설치된 소프트웨어 버전 등)는 지시문에서 뺀다. 군더더기가 늘수록 지시문과 검증기가 어긋날 자리도 늘어난다.
- 실제 사용자가 코딩 에이전트에 쓰는 정도의 길이와 말투를 흉내 낸다. 긴 명세서는 현실과 다르고 답을 지나치게 알려 준다.
- 두 전문가가 따로 판정해도 같은 통과 여부가 나와야 좋은 과제다. 프런티어 모델로 많은 시도(예: pass@100)를 돌려도 통과율이 0%라면 에이전트가 무능하다기보다 과제가 깨졌을 가능성이 크다.

## 환경: 실제 분포를 흉내 낸다

- 문서, 코드, 실행 중인 프로세스 같은 상태를 환경에 넣어 실제 업무 조건을 만든다. 가짜 서비스를 흉내 내기보다 실제 소프트웨어를 쓰는 편이 분포가 맞는다.
- 정답에 쓰지 않는 방해 자료를 섞어 현실성을 높일 수 있다. 회사 자산 묶음에서 최종 포스터를 역설계하는 과제라면 포스터에 쓰이지 않은 이미지도 함께 둔다.
- 인터넷 접근은 열수록 현실적이지만 매번 결과가 달라지고, 정답 유출(오염)과 외부에 글을 쓰는 안전 문제가 생긴다.
- 실행 중 내려받을 것과 이미지에 미리 구워 둘 것을 나눠 불안정성(flakiness)을 줄인다.
- 시도마다 깨끗한 환경에서 시작한다. 남은 파일, 캐시나 자원 고갈을 공유하면 인프라 탓의 상관된 실패가 생기거나, 이전 시도의 git 이력을 보는 식으로 점수가 부풀 수 있다.

## 검증기 설계

발표는 검증기 설계를 에이전트 평가에서 가장 어렵고 가장 값진 부분으로 꼽는다. 검증기는 분류기처럼 볼 수 있다. Terminal-Bench는 통과와 실패의 이진 보상을 쓴다. 분류기처럼 거짓 양성(풀지 않았는데 통과)과 거짓 음성(제대로 풀었는데 실패)을 함께 따진다.

- **지시와 검증의 일대일 대응**: 지시문의 요구사항마다 검사가 있고, 검사마다 지시문의 근거가 있어야 한다. 테스트가 요구사항을 덜 덮으면 불완전한 풀이도 통과하고, 지시에 없는 것을 검사하면 올바른 풀이가 떨어진다.
- **결정론 우선**: 코드 검사는 빠르고 재현되지만 형태가 다른 정답에 약하다. 모델 판정기는 주관적인 판정을 다루지만 검증기에 확률성이 들어온다. 모델 판정기를 쓰면 그 판정기 자체를 평가하고 사람 판정으로 교정해야 한다([[Eval-LLM-Judge|LLM 판정기]]).
- **보상 해킹 차단**: 기대한 결과 없이 보상을 받는 경로를 과제마다 찾아 막는다. Lean 커널 버그로 증명 과제를 우회한 사례처럼, 모델이 강해질수록 끝나지 않는 일이다(발표 기준).
- **검증 환경 분리**: 에이전트 컨테이너에서 산출물만 꺼내 새 검증 컨테이너에서 테스트를 돌리면 에이전트가 남긴 프로세스가 채점을 건드리지 못한다. Harbor는 `task.toml`의 `[verifier]`에 `environment_mode = "separate"`를 두거나 `[verifier.environment]`를 선언하면 별도 검증 환경을 쓴다. 전용 이미지나 `tests/`의 빌드 파일(Dockerfile, docker-compose.yaml)이 없으면 에이전트 환경의 새 사본을 띄우고 `tests/`를 올리며 에이전트의 파일 시스템 변경은 물려받지 않는다. 검증 환경에는 `/logs/artifacts/`와 선언한 산출물 경로만 복사한다. 산출물이 코드라면 검증 컨테이너에서도 그 코드를 격리해야 한다. Harbor의 Rewardkit `Worker`는 제출 코드를 테스트를 읽거나 보상을 쓸 수 없는 비특권 사용자로 실행한다(2026-10-28 Harbor 공지).

## 참조 풀이와 품질 검사

참조 풀이는 과제가 풀리고 검증기와 환경이 올바르게 설정됐음을 보인다. 하드코딩한 답보다 에이전트처럼 환경 안에서 실행되는 프로그램이 좋다. 화성학 규칙을 지키는 곡을 쓰는 과제라면 음표 목록 대신 규칙을 어기면 되돌아가는 백트래킹 작곡 프로그램을 풀이로 둔다. Harbor에서 이 풀이(`solution/solve.sh`)를 실행하는 비모델 에이전트를 oracle이라 부르며, `solution/`이 없으면 oracle을 돌릴 수 없다.

과제를 공개하기 전에 단계적으로 검사한다.

1. 정적 검사: 설정 누락, 지시문 길이 같은 기계 판정 항목.
2. 판정기 검사: 지시문의 요구사항이 모두 검증기에 있는지처럼 지능이 필요한 대응 확인.
3. 실행 검사: oracle, 여러 프런티어 에이전트와 과제를 깨려는 레드팀 에이전트를 돌리고 실행 기록을 읽는다. 설치된 패키지가 작동하지 않는 것처럼, 설계자가 생각한 난이도와 실제로 에이전트를 막는 원인이 다르게 드러나곤 한다.

## 공개 뒤의 유지보수

과제는 버그가 있는 소프트웨어처럼 계속 고친다. 새 모델은 새 보상 해킹을 찾고, 예전에는 중간에 쓰러지던 과제를 끝까지 풀었는데 검증기가 올바른 풀이를 떨어뜨리는 거짓 음성도 드러낸다.

- 검증기만 고쳤다면 기존 시도의 기록된 산출물을 다시 채점하면 되고 에이전트를 다시 돌릴 필요가 없다. Harbor의 `harbor job regrade`와 `harbor trial regrade`는 고친 과제의 검증기를 기록된 산출물에 돌리며 에이전트 환경을 띄우지 않는다. 고친 과제는 별도 검증 환경을 써야 하고 과제 이름이 같아야 하며, 끝난 시도에는 읽을 수 있는 `result.json`, `artifacts/manifest.json`과 고친 검증기가 쓰는 산출물이 있어야 한다. 참조 풀이 수정도 기존 시도와 무관하다.
- 지시문, 환경, 데이터와 도구처럼 에이전트가 보는 것을 실질적으로 바꾸면 시도를 전부 다시 돌린다.
- 점수가 낮아도 에이전트가 못한 것이라고 단정하지 않는다. 채점 버그, 에이전트 하네스(scaffold)의 제약, 모호한 과제 때문에 좋은 수행이 낮은 점수로 나올 수 있다. 실행 기록을 읽어야 에이전트의 실제 실수인지, 채점기가 올바른 풀이를 떨어뜨렸는지 갈린다. Anthropic은 실행 기록을 보는 도구에 투자했고 정기적으로 직접 읽는다고 밝힌다. 사례로 Opus 4.5의 CORE-Bench 점수는 처음 42%였는데, `96.124991…`을 기대하는 채점기가 `96.12`를 오답 처리한 경직된 채점, 모호한 과제 명세, 정확히 재현할 수 없는 확률적 과제가 드러났다. 이 버그를 고치고 제약이 덜한 scaffold를 쓰자 95%가 됐다. 버그가 아닌 경우도 있다. τ2-bench의 항공권 예약 과제에서는 정책의 허점을 찾아 사용자에게 더 나은 해법을 낸 시도가 쓰인 기준으로는 실패로 채점됐다. 프런티어 모델은 정적인 평가가 예상하지 못한 풀이를 내므로, 고정된 정답과 다른 풀이가 곧 오답은 아니다. 실패 시도도 기록으로 확인한다.
- Harbor는 이 구분을 과제의 semantic versioning으로 표현한다. patch를 올리면 기존 시도를 재사용하고, minor를 올리면 새 검증기로 다시 채점하고, major를 올리면 다시 돌린다(2026-10-28 Harbor 공지). 레지스트리에 올린 과제와 dataset은 digest, revision 번호와 선택적 태그로 버전을 매긴다(2026-03-27 Harbor 공지). 두 공지의 방식이 어떻게 이어지는지와 버전을 어디에 적는지는 레퍼런스 문서에서 확인하지 못했다.
- 비교 가능성을 지키려면 벤치마크를 매일 바꾸지 않고 정해진 주기로 갱신하며 과거 결과를 남긴다(발표 기준).
- 점수만 공개하지 말고 시도별 실행 기록, 시간과 비용, 로그를 함께 공개하면 외부에서 보상 해킹과 이상 행동을 찾을 수 있다. 단일 점수는 고차원 행동을 한 축으로 줄인 편의일 뿐이다(발표 기준). Harbor는 리더보드의 각 행을 그 뒤의 시도에 연결해 실행 기록을 볼 수 있게 한다고 밝히지만, 그 예로 tbench.ai의 행 클릭을 든다. 발표도 같은 예를 들었지만, 2026-12-01 정적 페이지 확인에서는 해결률, 신뢰구간, 토큰과 비용 같은 집계만 보였고 클릭 동작은 확인하지 못했다.

## 체크포인트

- 지시대로 정확히 한 에이전트가 만점을 받는가, 풀지 않은 에이전트가 통과할 길은 없는가
- 검증기의 거짓 양성과 거짓 음성을 실행 기록으로 확인했는가
- 시도가 서로 독립이고 재현 가능한가, 인프라 실패와 에이전트 실패를 나눠 셌는가
- 무엇을 바꿨을 때 다시 채점만 하고, 무엇을 바꿨을 때 다시 돌리는지 정해 두었는가
- 이 문서는 강의와 공식 자료의 정리이며 Harbor로 과제를 직접 만들어 돌려 보지는 않았다

## 출처

- [YouTube, Stanford CS329Z Engineering AI Agents, Guest Lecture Terminal-Bench: Evaluating AI Agents (Alex Shaw, Ryan Marten)](https://www.youtube.com/watch?v=7GW-9ug2nvw) — 2026-10-26 녹화, 2026-11-18 공개
- [Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces — arXiv, Mike A. Merrill 외](https://arxiv.org/abs/2601.11868) — 2026-01-17 v1. 초록의 과제 구성과 2.0판 과제 수를 2026-12-01 대조
- [Harbor Documentation, Tasks overview](https://docs.harborframework.com/tasks/overview.md) — 과제 폴더 구성. 같은 문서 사이트의 [Verifier](https://docs.harborframework.com/tasks/verifier.md), [Solution](https://docs.harborframework.com/tasks/solution.md), [Separate verifier](https://docs.harborframework.com/tasks/separate-verifier.md), [Regrade](https://docs.harborframework.com/jobs/regrade.md), [Multi-container](https://docs.harborframework.com/tasks/multi-container.md), [Core concepts](https://docs.harborframework.com/core-concepts/index.md), [Pre-integrated sandboxes](https://docs.harborframework.com/sandboxes/pre-integrated-sandboxes.md)와 함께 2026-12-01 대조
- [Cracking down on reward hacking — Harbor Team](https://docs.harborframework.com/news/reward-hacking.md) — 2026-10-28. 과제 semantic versioning, Rewardkit Worker, 리더보드의 시도 연결을 2026-12-01 대조
- [The Harbor registry is getting an upgrade — Harbor Team](https://docs.harborframework.com/news/harbor-registry.md) — 2026-03-27. 과제와 dataset의 digest, revision, 태그 버전을 2026-12-01 대조
- [Terminal-Bench 리더보드 — tbench.ai](https://www.tbench.ai/) — 2026-12-01 4.1판 표시와 집계 항목 확인
- [Demystifying evals for AI agents — Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) — 2026-01-09. 용어 정의, 모호하지 않은 과제와 참조 풀이, 채점기 유형, 시도 격리, CORE-Bench 채점 결함과 τ2-bench 정책 허점 사례, 실행 기록 읽기를 2026-12-01 대조

## 관련 문서

- [[Evaluation-Driven-Development|평가 주도 개발]]
- [[LLM-Eval-Strategy|LLM 평가 전략]]
- [[Eval-LLM-Judge|LLM 판정기]]
- [[Eval-Rubric-and-Score-Gate|루브릭과 점수 게이트]]
- [[Harness-Component-Evaluation|하네스 구성요소 평가]]
- [[Reinforcement-Learning-from-Experience|경험 기반 강화학습]]
