---
tags: [cicd, git, version-control]
status: index
category: "CI/CD&배포(CI/CD&Delivery)"
aliases: ["Version Control", "버전 관리"]
---

# 버전 관리 (Version Control)

버전 관리 도구와 git 협업 워크플로 노트 묶음. 상위 인덱스는 [[CICD&배포(CICD&Delivery)]].

## 문서

- [[Server-Centric-Version-Control|서버 중심 버전 관리]] — Scion, 모노레포 조회/체크아웃, 병합 뒤와 배포 전 검사, 충돌 없는 병합의 동작 검증, Git 프로토콜을 유지한 저장 계층(GitHub Rubicon, GitLab 차세대 SCM, ERSC, Pierre Code Storage, OpenAI Pando, Cursor Continuity, Aspen), 클라이언트 파일 시스템의 지연 로딩 작업 사본(ABFS)

- [[Version-Control-Tooling|버전 관리 도구 선택 (VCS, 호스팅, 클라이언트, 브랜치 전략)]]
- [[Git-Flow|브랜치 전략 (GitHub Flow, Git Flow, Trunk-Based)]]
- [[Development-Workflow|개발 워크플로 (Issue, Branch, PR, Merge, Merge queue, Fork, Conventional Commits)]]
- [[Linux-Kernel-Development-Model|리눅스 커널 개발 모델 (신뢰의 사슬, 병합 창과 회귀 기준의 시간 기반 릴리스, 설계보다 시행착오)]]
- [[GitHub-Repository-Operations|GitHub 저장소 운영 (remote, 새 원격 연결, 원격 브랜치, push 거절과 fetch 검토, PR, Projects, Pages, gh)]]
  - [[GitHub-Repository-Operations-Auth-and-Signing|GitHub 인증과 커밋 서명 (PAT, GCM, SSH 키와 host key, GPG/SSH 서명)]]
- [[git|Git 폴더 인덱스 (멘탈 모델, 커밋, 통합, 복구, 디버깅, worktree, hooks)]]
  - [[Git-Mental-Model|Git 멘탈 모델 (커밋 스냅샷/브랜치 포인터/HEAD, fast-forward, 3-way merge, rebase 원리)]]
  - [[Git-Working-Tree-and-Commits|Git 작업 트리와 커밋 관리 (staging, stash, restore, clean, amend와 rebase -i)]]
  - [[Git-Merge-Strategies|Git 통합 방식 (Merge commit/Squash/Rebase, fast-forward와 히스토리 재작성)]]
  - [[Git-Reset-Reflog|Git Reset과 복구 (reset/revert, revert 충돌과 merge revert, reflog, force-with-lease, range-diff)]]
  - [[Git-History-Debugging|Git 히스토리 분석과 디버깅 (log/diff, blame, bisect, tag)]]
  - [[Git-Worktree-and-Hooks|Git worktree와 hooks (병렬 작업 트리, 샘플 hook, husky와 pre-commit, 로컬 자동화와 CI 경계)]]
