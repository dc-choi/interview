---
tags: [ai, context, github, mcp, developer-tools]
status: done
verified_at: 2026-11-30
category: "AI엔지니어링(AIEngineering)"
aliases: ["GitHub Repository Context Tools", "저장소 컨텍스트 도구", "Gitingest", "GitMCP", "GitDiagram", "github.dev"]
---

# GitHub 저장소를 LLM 컨텍스트로 여는 도구

처음 보는 GitHub 저장소를 LLM에게 설명시키거나 그 라이브러리로 코드를 쓰게 할 때, 저장소를 어떤 형태로 모델에 넘길지 정하는 도구들이다. 저장소 주소의 일부만 바꾸면 열리는 공개 서비스가 많아 진입 비용이 낮지만, 넘기는 방식이 서로 달라 비용과 정확도의 성격도 다르다.

## 네 가지 방식

| 목적 | 도구 | 주소 바꾸기 | 모델에 넘기는 것 |
|---|---|---|---|
| 저장소 전체를 한 번에 넘긴다 | Gitingest | `github.com`의 `hub`를 `ingest`로 | 요약, 디렉터리 구조와 파일 내용을 이은 텍스트 하나 |
| 필요한 문서만 그때그때 조회한다 | GitMCP | `github.com`을 `gitmcp.io`로 | 저장소별 원격 MCP 서버의 문서 조회, 검색 도구 |
| 사람이 구조를 먼저 파악한다 | GitDiagram | `github.com`의 `hub`를 `diagram`으로 | 모델 입력이 아니라 사람이 보는 구조도 |
| 사람이 코드를 바로 훑는다 | github.dev | 저장소 화면에서 `.` 키, 또는 `github.com`을 `github.dev`로 | 모델 입력이 아니라 브라우저 안의 VS Code |

### Gitingest: 저장소 전체를 텍스트 하나로

- 결과는 Summary, Directory Structure, Files Content 세 부분이다. 요약에 저장소, commit이나 branch, 분석한 파일 수와 추정 토큰 수가 나온다. 토큰 추정에는 tiktoken을 쓴다.
- 웹 화면에서 파일 크기 상한(기본 50kB 미만 포함)과 포함, 제외 패턴을 고를 수 있다. CLI는 기본으로 `.gitignore` 대상을 건너뛰며 `--include-gitignored`로 포함한다. Submodule은 `--include-submodules`로 포함한다.
- `pip`로 받는 `gitingest` 패키지는 CLI(`gitingest`, 기본 출력 `digest.txt`, `-o -`이면 표준 출력)와 Python API(`from gitingest import ingest`가 `summary, tree, content`를 돌려준다)를 함께 준다. Python 3.8 이상, MIT 라이선스다.
- 비공개 저장소는 GitHub Personal Access Token(`--token` 또는 `GITHUB_TOKEN`)으로 읽는다. 웹 서비스는 토큰을 저장하지 않고 처리 뒤 clone을 지운다고 밝히지만 외부 서비스에 토큰을 넘기는 일이므로, 비공개 코드는 로컬 CLI로 돌리는 편이 경계가 분명하다.

전체를 넣으면 모델이 저장소 전체를 한 번에 본다. 대신 토큰을 많이 쓰고 긴 문맥에서는 위치에 따라 놓치는 내용이 생긴다. 추정 토큰이 크면 패턴으로 범위를 줄이거나 아래의 조회 방식으로 바꾼다. 긴 문맥의 한계는 [[Long-Context-Evaluation|긴 문맥 평가]]를 본다.

### GitMCP: 문서를 도구로 조회

- 공개 GitHub 저장소마다 원격 MCP 서버를 만들어 준다. 주소는 `gitmcp.io/{owner}/{repo}`, GitHub Pages 사이트는 `{owner}.gitmcp.io/{repo}`, 저장소를 대화 중에 고르는 범용 주소는 `gitmcp.io/docs`다.
- 문서는 `llms.txt`, AI용으로 정리한 문서, `README.md` 순으로 찾는다. [[LLMs-Txt|llms.txt]]를 가장 먼저 쓰므로, 있으면 그 내용이 조회의 우선 근거가 된다.
- 저장소용 서버의 도구는 `fetch_<저장소>_documentation`, `search_<저장소>_documentation`, `search_<저장소>_code`(GitHub 코드 검색 사용), `fetch_url_content`다.
- 공개 저장소를 대상으로 하며(비공개 저장소 지원은 README에 없다), 개인 식별 정보에 접근하거나 저장하지 않고 에이전트의 질의도 저장하지 않으며 저장소 데이터를 영구 저장하지 않는다고 밝힌다. Apache-2.0이고 직접 호스팅할 수 있다.

모델이 실제 문서를 근거로 답하게 되어 존재하지 않는 API를 지어낼 위험은 줄어든다. 다만 문서에 없는 동작, 문서와 코드가 어긋난 부분과 버전 차이는 여전히 틀릴 수 있으므로 생성한 코드는 실행해 확인한다. 외부 MCP 서버를 붙일 때의 권한과 신뢰 경계는 [[MCP-Security-Boundaries|MCP 보안 경계]]를 따른다.

### GitDiagram: 사람용 구조도

- 저장소를 AI로 분석해 Mermaid 기반 구조도와 설명을 만든다. 구성 요소를 누르면 연결된 파일이나 디렉터리로 이동하고, PNG로 내보내거나 Mermaid 원문을 복사할 수 있다.
- 헤더의 Private Repos에 GitHub 토큰을 넣으면 비공개 저장소도 처리한다. MIT 라이선스이고, 직접 실행하려면 OpenAI나 OpenRouter API 키가 필요하다. 구조도를 어느 모델이 만드는지는 README에 명시되지 않았다.

생성된 구조도는 모델의 해석이라 실제 호출 관계와 다를 수 있다. 처음 읽을 위치를 고르는 지도로 쓰고, 설계 판단은 코드에서 확인한다.

### github.dev: 브라우저 안의 VS Code

- 로그인한 상태에서 저장소나 PR 화면에서 `.`을 누르면 같은 탭에서, `>`를 누르면 새 탭에서 열린다. 주소를 `github.dev`로 바꿔도 된다.
- 저장소를 clone하지 않고 브라우저 샌드박스 안에서만 돈다. 연결된 컴퓨팅이 없어 빌드, 실행과 통합 터미널은 쓸 수 없고, 확장은 웹에서 도는 일부만 보인다. commit하지 않은 변경은 브라우저 로컬 저장소에만 남으므로 자주 commit한다.
- 무료이며 바로 열린다. 실행이나 터미널이 필요하면 VM을 띄우는 Codespaces로 간다.

## 고르는 기준

- 작은 저장소를 통째로 이해시키거나 한 번 질문하고 끝낼 때는 Gitingest가 간단하다.
- 큰 저장소나 라이브러리 문서를 근거로 반복해서 코드를 쓸 때는 GitMCP나 [[MCP|MCP]] 기반 문서 조회로 필요한 부분만 가져오면 전체 투입보다 토큰을 덜 쓸 수 있다. 도구 정의와 반복 호출도 컨텍스트를 쓰므로 사용 방식에 따라 다르다. 도구 출력이 컨텍스트를 채우는 비용은 [[Tool-Output-Filtering|도구 출력 필터링]]을 본다.
- 모델에게 넘기기 전에 사람이 어디부터 읽을지 정하려면 GitDiagram과 github.dev를 쓴다.
- 비공개 코드는 외부 웹 서비스에 토큰을 넘기기 전에 로컬 실행이나 직접 호스팅을 먼저 검토한다.

## 출처

- [coderamp-labs/gitingest — GitHub](https://github.com/coderamp-labs/gitingest)
- [Gitingest](https://gitingest.com/)
- [idosal/git-mcp — GitHub](https://github.com/idosal/git-mcp)
- [GitMCP](https://gitmcp.io/)
- [ahmedkhaleel2004/gitdiagram — GitHub](https://github.com/ahmedkhaleel2004/gitdiagram)
- [GitHub Docs, The github.dev web-based editor](https://docs.github.com/en/codespaces/the-githubdev-web-based-editor)

## 관련 문서

- [[Context-Hub|컨텍스트]]
- [[Context-Engineering|컨텍스트 엔지니어링]]
- [[LLMs-Txt|llms.txt 웹 문서 안내]]
- [[MCP|MCP]]
- [[Tool-Output-Filtering|도구 출력 필터링]]
