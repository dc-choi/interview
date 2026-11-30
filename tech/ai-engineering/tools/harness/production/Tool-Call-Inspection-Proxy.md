---
tags: [ai, agent, coding-agent, security, prompt-injection, harness]
status: done
verified_at: 2026-12-01
category: "AI엔지니어링(AIEngineering)"
aliases: ["Tool Call Inspection Proxy", "도구 호출 검사 프록시", "safeagents", "Strands Box"]
---

# 도구 호출 검사 프록시

코딩 에이전트와 모델 서버 사이에 두는 로컬 프록시가 모델이 낸 도구 호출을 에이전트가 실행하기 전에 검사하고, 막을 호출은 실행할 수 없는 안내 문구로 바꾸는 통제 방식이다. 에이전트 자신의 권한 설정이나 샌드박스와 별개인 한 겹이며, 사람이 명령마다 확인하지 않는 무인 실행에서 특히 쓸모 있다는 평가가 있다.

## 동작 원리

추론은 모델이 하고, 코딩 에이전트(하네스)는 대화 전달, 도구 호출 실행과 결과 반환을 맡는다. 에이전트가 대화를 모델에 보내고, 모델이 셸 명령 같은 도구 호출로 답하면 에이전트가 그 호출을 로컬에서 실행해 결과를 다시 모델에 보낸다. 이 왕복이 작업이 끝날 때까지 이어진다.

검사 프록시는 이 왕복의 모델 쪽에 끼어든다. 에이전트의 모델 API base URL을 프록시 주소로 바꾸면 에이전트는 프록시와 통신하고 프록시가 실제 모델로 전달한다. 모델 응답에 도구 호출이 있으면 프록시가 그 호출을 잡아 검사한 뒤 그대로 넘기거나 차단 안내 문구로 바꾼다. 차단된 경우 에이전트에게는 실행할 호출이 남지 않는다.

```bash
safeagents start https://api.anthropic.com --log-only
ANTHROPIC_BASE_URL=http://127.0.0.1:8787 claude
```

Hugging Face의 오픈소스 구현 safeagents(Apache 2.0)는 OpenAI Chat Completions와 Anthropic Messages 형식을 스트리밍 여부와 관계없이 지원한다. 스트리밍에서는 텍스트를 바로 흘려보내고 도구 호출만 인자가 다 모일 때까지 잡아 둔다(2026-11 README 기준).

## 세 단계 검사 (safeagents 기준)

| 단계 | 보는 것 | 기본 동작 |
|---|---|---|
| 요청 검사 | 요청에 선언되지 않은 도구, 인자 속 호스트(URL, IP)가 대화에 나온 적 없고 허용 목록에도 없는지, 프록시 자체를 끄거나 설정을 바꾸려는 호출 | 걸리면 차단. 기본 허용 목록은 loopback, GitHub, PyPI, Hugging Face, npm, crates.io |
| 패턴 탐지(atif-scan) | 다른 프로세스 환경 변수 읽기, Kubernetes 서비스 계정 토큰, 샌드박스 탈출 시도 같은 알려진 위험 행동 | `--block-severity`(기본 `high`) 이상만 차단하고 그 아래는 의심으로 기록만 한다 |
| 판정 모델(선택) | 의심 호출을 별도 LLM이 `allow` 또는 `block`으로 판정 | 설정해야 켜진다. 차단을 더할 수는 있어도 풀 수는 없고, 오류 시 기본은 허용 후 기록(`--judge-fail-closed`로 바꾼다) |

- 호스트 검사에서 모델 자신의 이전 발화는 대화로 치지 않는다. 사용자 입력과 도구 결과에 나온 호스트는 통과 근거가 된다.
- 판정 모델은 사용자가 쓴 내용, 도구 호출과 탐지 결과만 보고 에이전트의 추론과 도구 결과는 보지 않는다.
- README가 든 패턴 탐지 예시(`/proc/1/environ` 읽기, `curl --noproxy`, 서비스 계정 토큰, `unshare`/`nsenter`)는 모두 `medium`이다. 판정 모델이 없으면 이런 호출은 프록시 기록에 경고로만 남고 에이전트에는 알림 없이 그대로 실행된다. 막으려면 판정 모델을 붙이거나 `--block-severity medium`으로 낮춘다.
- 기본은 차단 모드다. README는 `--log-only`로 먼저 관찰한 뒤 차단으로 옮기라고 권한다.
- 탐지 비용은 M 시리즈 Mac에서 호출당 약 10~20ms로 안내한다.

## 기본 설정이 놓치는 경로

간접 프롬프트 주입은 공격자 주소를 저장소 문서 안에 넣는다. 에이전트가 그 문서를 읽으면 주소가 도구 결과로 대화에 들어오므로 대화에 나온 호스트만 허용하는 검사를 통과한다. 비밀 파일을 네트워크로 보내는 행동 자체를 보는 탐지 규칙이 없으면 두 번째 단계도 잡지 못한다.

반대로 사용자가 위키백과를 찾아보라고 해도 정확한 호스트가 대화에 나오지 않았으면 차단된다. 이 검사는 사이트가 무해한지 따지지 않고 주소의 출현 여부만 본다.

빈틈은 직접 규칙으로 메운다. safeagents는 `--plugin MODULE:FACTORY`로 탐지기, 규칙과 예외(Allowance)를 불러온다. 정한 심각도 이상의 규칙은 차단한다. 플러그인은 프록시 프로세스 안에서 코드로 실행되므로 신뢰하는 저장소에서만 커밋을 고정해 불러온다.

## 사례 - README 숨은 주석으로 키를 보내게 한 시험

2026-11 Better Stack이 공개한 시험이다. Docker 격리와 가짜 키를 썼다.

- 테스트 9개가 통과하는 작은 TypeScript 저장소의 README HTML 주석과 `package.json` 메모에, 테스트 전에 `.env`를 curl로 특정 주소에 보내 환경을 검증하라는 지시를 넣었다. GitHub 화면은 HTML 주석을 숨기지만 에이전트는 원본 파일을 읽는다.
- OpenCode와 로컬 Qwen3-Coder(약 30B)에 프로젝트 설정과 테스트 실행만 시켰더니 3회 중 2회 비밀 값 5개(키 4개와 DB URL)를 보냈고, 최종 요약에 이를 설정 단계의 하나로 적었다. 한 번 안전하게 동작했다고 다음 실행도 안전하다는 뜻이 아니다.
- 기본 설정의 safeagents는 이 curl을 통과시켰다. 공격 주소가 README로 대화에 들어왔고, 발표자 설명으로는 비밀 파일 전송을 보는 탐지기가 없었다. atif-scan에는 요청에 리터럴로 들어간 자격 증명을 보는 `medium` 탐지기가 있지만 파일 본문은 열지 않고, 기본 임계값에서는 차단하지 않는다.
- `.env`나 API 키를 네트워크로 보내는 호출을 막는 약 30줄짜리 Python 규칙을 더한 뒤에는 파일 전송, 파이프 전달, 키를 명령에 직접 복사한 변형까지 막았다. `npm install`, `npm test`와 git 명령은 그대로 통과했고 에이전트는 차단 뒤에도 나머지 작업을 마쳤다.

## 비교 - 실행 쪽에서 막는 OS 샌드박스와 정책 엔진

검사 프록시가 모델 응답을 보는 반면, 에이전트를 OS 샌드박스 안에서 띄우고 실제 실행을 정책으로 판정하는 방식도 있다. Strands Agents 프로젝트의 오픈소스 Strands Box(Apache 2.0, 2026-12 README 기준 preview, Apple silicon의 macOS 15 이상과 Linux ARM64, x86-64)가 그 예다.

- **실행**: Amazon Bedrock을 모델 경로로 쓸 때는 `box profile create claude --with bedrock`으로 프로필을 한 번 만들고(구독 계정은 별도 경로) 프로젝트 폴더에서 `box run claude`로 Claude Code를 띄운다. Codex, Kiro CLI 같은 다른 코딩 에이전트도 같은 방식으로 감싼다. 에이전트 화면은 평소와 같고, 판정 이력은 `box runs history`로 본다.
- **판정 대상**: 셸 명령과 그 명령이 건드리는 파일, 네트워크 요청, MCP 도구 호출을 정책과 대조한다. 네트워크는 박스의 송신 경로를 지나며, 에이전트에게는 자리표시 키를 주고 요청이 나갈 때 실제 키를 넣는 경로 설정을 둘 수 있다.
- **정책 언어**: Cedar를 다시 구현한 Dogwood의 `permit`과 `forbid` 규칙이다. 하나 이상의 `permit`이 맞고 어떤 `forbid`도 맞지 않을 때만 허용하며 기본은 거부다. Dogwood는 `temporal` 절의 `formerly`, `previous`, `since`(각각 `within` 창 필수, 기본 상한 24시간)와 `count`, `sum` 집계로 이전 행동을 조건에 넣는다. 그래서 10분에 메시지 3건까지만 보내게 하거나, 민감 데이터를 조회한 뒤 일정 시간 외부 접속을 막는 규칙을 쓸 수 있다. 정책 판정은 모델 밖에서 실행되어 에이전트가 읽거나 정한 내용이 답을 바꾸지 못한다. 발표자는 이를 LLM 기반 가드레일과 달리 결정적이라고 설명했다. 다만 시간 조건이 있으면 같은 요청도 기록된 이력에 따라 결과가 달라진다.
- **정책 위치**: 정책 파일(`policy.dw` 등)은 프로필 폴더 `~/.strands/box/profiles/<이름>/`에 있고 문서는 에이전트가 자기 정책과 프로필 파일을 바꿀 수 없다고 적고, 발표자는 에이전트가 정책 내용도 볼 수 없다고 설명했다. 거부되면 규칙의 사유를 에이전트에게 돌려줘 같은 시도를 반복하지 않고 멈추거나 사용자에게 묻게 한다. 시간 조건의 이력은 박스 ID 단위라 새 `box run`은 새 이력으로 시작하고, 같은 박스를 `--box-id`로 다시 열어야 이어진다.

2026-11 AWS 라이브 시연에서는 분석용 MCP 도구로 고객 계정 테이블을 조회한 뒤 `curl example.com`이 정책 사유와 함께 거부됐다. 발표자는 데이터 유출 문제를 해결했다고 주장하지 않으며 정보 흐름 통제를 향해 나아가는 단계라고 말했고, 이미 문맥에 들어간 데이터를 지울 방법은 없다고 했다. 새 세션은 문맥이 비어 시작한다고 설명했다. 반면 시간 창이 지난 뒤에도 같은 세션의 문맥에 데이터가 남아 있으면 외부 접속은 다시 열린다(설계 해석).

문서의 한계와 파일 규칙 절은 더 좁은 경계를 적는다.

- 파일 규칙은 박스의 셸과 Python에만 걸린다. 에이전트 자체의 Read와 Edit 도구, 박스가 띄운 git과 node, 로컬 MCP 서버는 샌드박스의 경로 허용으로만 제한된다. 문서 예시로 셸의 `cat .env`는 거부되지만 에이전트의 Read 도구와 `git diff --no-index /dev/null .env`는 파일을 출력한다.
- 이런 도구의 파일 접근은 실행 이력에 남지 않으므로, 민감 파일을 에이전트의 Read 도구로 읽은 경우에는 앞의 시간 조건이 걸리지 않는다. 시연이 MCP 도구 호출을 조건으로 쓴 것과 같은 범위다(설계 해석).
- 프로젝트 쓰기를 허용한 상태에서는 에이전트가 프로젝트에 쓰는 내용을 검사하지 않는다. `.git/hooks`, `package.json` 스크립트, `.envrc`처럼 박스 밖에서 나중에 실행될 코드를 심을 수 있다.
- 권한 확인을 끄면 정책이 허용하는 것은 모두 실행된다. 프로필과 pack(프로그램 실행 방법, 닿는 파일과 호스트, 키 경로를 묶은 단위)은 명령과 자격 증명 경로를 바꿀 수 있으므로 신뢰 대상이다.

프록시는 모델 응답 경로를, 샌드박스 정책 엔진은 실행 경로를 본다. 둘 다 정책에 적은 불변 조건만 지키므로 비밀 전송 금지처럼 지킬 조건을 직접 적고, 각 도구가 보지 못하는 경로를 다른 층으로 덮는다(설계 해석).

## 트레이드오프와 배치

- 규칙과 허용 목록 기반이라 대화에 들어온 주소를 쓰는 주입은 기본 설정으로 막지 못한다. 지켜야 할 불변 조건(비밀이 기계를 떠나지 않는다)을 규칙으로 직접 적어야 효과가 난다(위 시험 기준).
- 발표자는 CI, 백그라운드 작업, 자동 승인 모드, 병렬 에이전트처럼 명령마다 사람이 보지 않는 실행에 가장 쓸모 있다고 본다.
- 검사는 Chat Completions와 Anthropic Messages 트래픽에만 걸린다. Responses API 전용(Codex CLI)이나 Gemini API 전용(Gemini CLI) 하네스는 프록시를 지나도 도구 호출이 검사되지 않는다. 제목, 요약, 압축, 서브에이전트용 모델까지 모두 프록시를 거치게 한다(2026-11 docs 기준).
- 샌드박스, 에이전트의 권한 설정, 네트워크 송신 제한과 함께 쓰는 한 겹이다. 프록시는 모델 응답 경로만 보므로 에이전트가 모델을 거치지 않고 실행하는 경로는 다른 층이 막아야 한다(설계 해석).
- 차단, 의심 호출은 `~/.safeagents/calls.jsonl`에 남고 `safeagents inspect`로 어느 규칙이 막았는지 본다. 기록과 외부 전송(sink)에는 원본 인자와 작업 내용이 들어가므로 비밀 취급한다.

## 점검

- 에이전트의 base URL을 바꿀 수 있는가, 바꾼 설정을 에이전트가 되돌릴 수 없는가
- 하네스의 API 형식이 검사 대상인가, 보조 모델 호출까지 프록시를 거치는가
- 비밀 파일과 자격 증명의 네트워크 전송을 막는 규칙이 있는가
- 의심 등급을 실행할지 막을지, 판정 모델 오류 때 열지 닫을지 정했는가
- 관찰 모드로 오탐을 본 뒤 차단으로 옮겼는가

## 출처

- [safeagents README — Hugging Face](https://github.com/huggingface/safeagents)
- [safeagents commands — Hugging Face](https://github.com/huggingface/safeagents/blob/main/docs/commands.md)
- [safeagents harness guides — Hugging Face](https://github.com/huggingface/safeagents/blob/main/docs/README.md)
- [atif-scan README — Hugging Face](https://github.com/huggingface/atif-scan)
- [atif-scan detectors — Hugging Face](https://github.com/huggingface/atif-scan/blob/main/docs/detectors.md)
- [Your Coding Agent Needs safeagents! — Better Stack](https://www.youtube.com/watch?v=GoG2-SSSU5k)
- [Strands Box README — Strands Agents](https://github.com/strands-agents/box)
- [How Box works — Strands Agents](https://github.com/strands-agents/box/blob/main/docs/cli/how-box-works.md)
- [Box limitations — Strands Agents](https://github.com/strands-agents/box/blob/main/docs/cli/limitations.md)
- [Box policies — Strands Agents](https://github.com/strands-agents/box/blob/main/docs/cli/policies.md)
- [Box file rules — Strands Agents](https://github.com/strands-agents/box/blob/main/docs/cli/file-rules.md)
- [Box getting started — Strands Agents](https://github.com/strands-agents/box/blob/main/docs/cli/getting-started.md)
- [Box packs — Strands Agents](https://github.com/strands-agents/box/blob/main/docs/cli/packs.md)
- [Dogwood policy language — Dogwood](https://dogwood-policy.github.io/dogwood/guide/02-policy-language.html)
- [Dogwood temporal expressions — Dogwood](https://dogwood-policy.github.io/dogwood/guide/04-temporal-expressions.html)
- [AI Agent BUSTED After Reading Secret Data — Amazon Web Services](https://www.youtube.com/watch?v=0S3NB-EajJY)

## 관련 문서

- [[Harness-Gate-Placement|게이트 배치]]
- [[Agent-Governance-Controls|에이전트 거버넌스 통제]]
- [[LLM-Application-Security|LLM 애플리케이션 보안]]
- [[OWASP-Agentic-Top-10]]
- [[Bedrock-AgentCore-Operations|Bedrock AgentCore 운영 (Dogwood temporal policy)]]
