---
tags: [cicd, gitops, argocd, kubernetes, deployment]
status: done
verified_at: 2026-08-31
category: "CI/CD&배포(CI/CD&Delivery)"
aliases: ["Argo CD", "ArgoCD GitOps"]
---

# ArgoCD — GitOps 배포 컨트롤러

Argo CD는 Git에 선언된 desired state를 클러스터의 live state와 계속 비교하고 맞춰 놓는 Kubernetes 컨트롤러다. CNCF 프로젝트 페이지 기준으로 Argo 프로젝트는 2020년 3월 26일 CNCF Incubating으로 받아들여져(TOC 승인 공지는 2020년 4월 7일) 2022년 12월 6일 Graduated가 됐다.

GitOps의 pull 대 push 원리, auto-sync와 prune, selfHeal 옵션, sync wave와 hook 순서, Git revert 롤백, Argo Rollouts를 통한 progressive delivery는 [[K8s-Traffic-Entry-Helm-and-GitOps|Kubernetes traffic entry, Helm과 GitOps]]가 정본이다. 도구 선택 비교는 [[CICD-Tool-Selection|CI/CD 툴 선택]]에 있다. 이 문서는 그 위에 컨트롤러의 내부 구조, 규모가 커질 때의 확장 수단, 권한 분리와 튜닝만 다룬다.

## 구성 요소 — 어디가 장애 지점인가

| 컴포넌트 | 역할 | 죽으면 무엇이 막히나 |
|---|---|---|
| **argocd-server** | UI, CLI, CI 시스템이 쓰는 gRPC/REST API. 인증과 외부 IdP 위임, RBAC 시행, repo와 cluster credential 관리, Git webhook 수신 | 사람이 보고 조작하는 경로가 끊긴다. 컨트롤러의 자동 sync는 계속 돈다 |
| **argocd-repo-server** | repo URL, revision, path, Helm values 같은 입력을 받아 manifest를 생성해 반환하는 내부 서비스 | manifest를 못 만들어 새 revision의 sync가 전부 멈춘다 |
| **argocd-application-controller** | live state와 target state를 비교해 `OutOfSync`를 감지하고 필요하면 교정, PreSync/Sync/PostSync hook 실행 | 실제 클러스터 쓰기가 멈춘다. drift도 교정되지 않는다 |
| **Redis** | manifest 렌더 결과와 리소스 상태 캐시 | 영속 정본은 etcd에 있어 재구축해도 상태가 사라지지는 않는다. 다만 cache miss와 재동기화 동안 UI, 비교와 reconcile이 일시적으로 느려질 수 있다 |
| **Dex 또는 외부 OIDC** | SSO 연동 주체 | 로그인이 막힌다. admin local 계정과 배포 자체는 영향이 덜하다 |

**UI가 죽는 것과 배포가 죽는 것은 다른 사건**이다. [[CICD-Tool-Selection|CI/CD 툴 선택]]이 요구하는 장애 시나리오 설계에서, Argo CD 전면 장애의 우회 경로는 결국 kubectl이나 Helm으로 직접 apply하는 수동 경로다. 그 경로를 열어 두려면 desired-state repo에서 렌더한 manifest가 사람 손으로도 적용 가능한 형태여야 한다.

## Application 리소스 — sync status와 health status는 다른 축

Application은 배포 단위를 정의하는 CRD다. `source`(`repoURL`, `path` 또는 `chart`, `targetRevision`), `destination`(`server`, `namespace`), `syncPolicy`로 구성된다.

- **`targetRevision`의 이동성을 의도에 맞춘다.** 브랜치 추적은 변경을 계속 reconcile하는 GitOps 흐름에서 지원되는 방식이지만 `main`이라는 문자열은 시점마다 다른 commit을 가리킨다. 특정 배포를 재현해야 하면 Application이 해석한 commit SHA를 기록하고, 불변 릴리스가 필요하면 tag나 commit SHA로 고정한다. Helm dependency와 Kustomize remote base 같은 upstream 참조도 별도로 pin한다.
- **sync status**는 live state가 target state와 같은가를 본다. Git이 말하는 것과 클러스터에 있는 것이 같은지의 diff 축이다.
- **health status**는 그 리소스가 실제로 정상 동작하는가를 본다. Deployment의 observed generation과 updated replicas, LoadBalancer Service의 `status.loadBalancer.ingress`, PVC의 `Bound` 같은 내장 판정이 있다.
- Application health는 **직속 자식 리소스 health의 최악값**(Healthy, Suspended, Progressing, Missing, Degraded, Unknown 순)이며, 리소스 health는 자식에서 상속되지 않고 그 리소스 자신의 정보만으로 계산된다.
- 따라서 내장 판정도 커스텀 판정도 없는 CRD는 health 축에 기여하지 못한다. **Synced이면서 Healthy로 보여도 CRD 컨트롤러가 실제 프로비저닝에 실패한 상태일 수 있다.** 먼저 사용하는 Argo CD 버전에 해당 CRD의 health check가 포함돼 있는지 확인한다. 2026-10-14 대조한 v3.5.4 소스에는 `external-secrets.io/ExternalSecret`과 `cert-manager.io/Certificate`의 Lua health check가 기본 제공된다. 적절한 기본 판정이 없거나 기존 판정을 보완해야 할 때 `argocd-cm`의 `resource.customizations.health.<group>_<kind>`에 Lua health check를 정의한다. health는 컨트롤러가 보고한 상태를 해석하므로 실제 서비스의 종단 간 검증을 대신하지 않는다.
- 반대로 특정 자식이 Application health를 흔들지 않게 하려면 `argocd.argoproj.io/ignore-healthcheck: "true"` 어노테이션으로 제외한다.

### Rollout 일시정지와 Application 상태

2026-10-14 Argo Rollouts 공식 FAQ의 Argo CD 통합 설명을 대조했다. Argo CD는 Rollout 리소스의 health check로 `Progressing`, `Suspended`, `Degraded`, `Healthy` 상태를 해석한다. Rollout이 일시정지되면 Application이 `Suspended`로 표시될 수 있으며, 검증 뒤 resource action으로 일시정지를 해제해 진행할 수 있다.

운영 적용 예시: Git의 선언이 반영됐는지와 새 버전으로의 전환이 끝났는지를 별도로 확인한다. `Suspended`를 곧바로 장애로 처리하거나 sync 성공만으로 배포 완료를 기록하지 않고, 의도한 대기 단계인지와 재개 조건을 확인한다. 이 절은 상태 해석에 한정하며 트래픽 전환 전략은 기존 GitOps 정본을 따른다.

## 규모 확장 — App of Apps와 ApplicationSet

앱이 수십 개가 되면 Application을 손으로 만들지 않는다. 두 수단의 역할이 다르다.

| 수단 | 하는 일 | 적합한 상황 |
|---|---|---|
| **App of Apps** | 부모 Application이 자식 Application manifest들만 담은 디렉터리를 관리 | 클러스터 부트스트랩, 플랫폼 공통 컴포넌트를 한 번에 세우기 |
| **ApplicationSet** | generator가 만든 파라미터 집합으로 Application을 템플릿 전개 | 같은 앱을 N개 클러스터나 N개 디렉터리로 반복 배포 |

주요 generator는 고정 key/value 목록을 쓰는 **List**, Argo CD에 등록된 클러스터 목록을 쓰는 **Cluster**, repo의 파일이나 디렉터리 구조를 쓰는 **Git**, 두 generator의 파라미터를 조합하는 **Matrix**, base generator 값을 덮어쓰며 병합하는 **Merge**다. SCM Provider, Pull Request, Cluster Decision Resource, Plugin generator도 있다.

작은 SRE 팀에 결정적인 이유는 Matrix 조합이다. Cluster generator로 클러스터 목록을, Git generator로 서비스 디렉터리 목록을 뽑아 곱하면 클러스터 x 서비스 개수만큼의 Application이 자동으로 생기고 없어진다. 클러스터를 한 대 추가하는 작업이 cluster secret 하나 등록으로 끝나며, 클러스터별 차이는 generator가 주입하는 값으로 values 파일을 분기해 흡수한다.

## 멀티테넌시와 권한 — AppProject와 RBAC

AppProject는 팀 단위 경계다. `sourceRepos`로 manifest를 가져올 수 있는 repo를, `destinations`로 배포 가능한 cluster와 namespace를, `clusterResourceWhitelist`와 `namespaceResourceBlacklist`로 다룰 수 있는 리소스 종류를 제한하고, `roles`로 프로젝트 범위 권한을 정의한다.

Argo CD RBAC은 Casbin 기반이다. `p, <subject>, <resource>, <action>, <object>, <effect>` 정책 라인과 `g, <user/group>, <role>` 그룹 라인으로 쓰고, 내장 역할은 읽기 전용 `role:readonly`와 무제한 `role:admin` 둘이다. `scopes` 설정으로 OIDC의 어떤 claim을 그룹으로 볼지 정해 IdP 그룹을 그대로 권한에 매핑한다.

주의할 함정 두 가지가 있다. 첫째, **Argo CD가 설치된 namespace에 배포 권한을 주는 프로젝트는 사실상 admin 권한**이다. Argo CD 자신의 설정을 고칠 수 있기 때문이다. 둘째, 임의 프로젝트에 Application을 만들 수 있다는 것 자체가 admin 능력이므로 공식 문서는 App of Apps를 admin 전용 도구로 규정하고 부모 repo의 push 권한을 관리자로 제한하라고 한다.

push 기반 CI 대비 이점은 여기서 나온다. CI 러너가 클러스터 credential을 아예 갖지 않고, 클러스터에 쓰는 주체는 클러스터 안의 컨트롤러 ServiceAccount 하나로 좁혀진다. 단, 이것이 review gate가 되려면 CI 토큰이 protected production branch에 직접 push하거나 승인 없이 auto-merge할 수 없어야 한다. 러너가 PR만 만들 수 있고 해당 branch가 승인된 머지를 요구할 때에만 탈취가 곧바로 클러스터 쓰기 권한으로 이어지지 않는다. 컨트롤러 ServiceAccount 권한도 필요한 리소스로 최소화한다.

## 보안 패치 — Git 밖의 렌더링과 삭제 경로

2026-10-13 공식 보안 공지와 v3.5.4 릴리스 노트를 대조한 범위다. 아래 네 취약점의 패치 릴리스에는 3.3.15, 3.4.10, 3.5.4와 3.6.0-rc2가 포함된다. 실제 업그레이드는 사용하는 계열의 후속 보안 공지와 호환성도 확인한다.

- **렌더링 입력 권한:** 영향받는 버전에서는 Kustomize 파일을 Git에 커밋하는 경로 외에 `POST /api/v1/applications/manifestsWithFiles`로 업로드하는 경로가 있다. 후자는 기존 Application의 `get` 권한만으로 가능하며 Git 쓰기, Application 수정이나 sync 권한을 요구하지 않는다. Jsonnet도 기존 directory Application의 조회 권한을 통한 업로드 경로가 있다.
- **완화 범위:** 업로드 경로를 막아도 Git에 들어온 파일의 렌더링은 남는다. Kustomize remote ref 취약점은 로컬 전송 경로를 사용할 수 있어 repo-server의 외부 통신 차단만으로 막히지 않는다. Helm config home 취약점은 Kustomize의 `--enable-helm` 사용이 전제다.
- **렌더링 결과:** Jsonnet 취약점의 임시 완화책인 `jsonnet.enable: "false"`는 `.jsonnet` 파일을 오류로 거절하는 대신 렌더링에서 제외한다. 따라서 sync 성공만 보지 말고 기대한 리소스가 생성 결과에 남아 있는지 확인한다.
- **삭제 권한:** 패치 전 PreDelete/PostDelete hook 생성 경로는 sync 때의 AppProject 검사를 우회할 수 있다. Git에 hook을 넣는 권한, Application을 삭제하는 권한과 대상 클러스터에 대한 application-controller의 권한을 함께 제한한다. 패치는 삭제 hook에도 destination과 resource 검사를 적용한다.
- **호환성:** v3.5.4에서는 Kustomize의 `helmGlobals.configHome`을 통한 Helm 플러그인 로딩에 의존한 빌드가 동작하지 않는다. 일반 `http`, `https`, `oci` chart 저장소는 계속 지원한다. OCI manifest가 4 MiB보다 크면 거부하므로 차트 아카이브 크기와 혼동하지 않는다.

운영 점검 제안은 사용 버전 확인, 권한 경로 확인, 패치 전후 렌더링 결과 비교와 삭제 hook 검증을 분리하는 것이다. 실제 클러스터에서 재현한 결과는 아니며 기존 튜닝 기본값 전체를 다시 검증한 것도 아니다.

## CI와 CD의 경계 — desired state를 누가 쓰는가

공식 best practices는 애플리케이션 코드 repo와 manifest repo를 분리하라고 권한다. 이유는 replica 수만 바꾸려는데 전체 CI 빌드를 돌릴 필요가 없다는 점, 배포 이력만 담긴 깨끗한 audit trail, 코드 커밋 권한과 프로덕션 배포 권한의 분리, 그리고 config 변경이 빌드를 유발하고 그 빌드가 다시 config를 바꾸는 무한 루프 방지다.

경계는 이렇게 그어진다. CI는 이미지를 빌드해 registry에 올리고 **digest를 발행하는 데서 끝난다.** desired-state repo에 그 digest를 담은 PR을 올리는 것까지가 CI의 책임이고, 클러스터에 쓰는 일은 하지 않는다. mutable tag(`latest`, `v1`, 심지어 브랜치명)를 커밋하면 같은 Git revision이 시점마다 다른 이미지를 가리켜 롤백이 무의미해진다. 태그 전략은 [[Docker-Image-Pipeline|Docker image build pipeline]]을 따른다.

Argo CD Image Updater를 붙이면 registry의 새 이미지를 자동 반영할 수 있으나 트레이드오프가 있다. 기본 `argocd` write-back 방식은 Application 리소스를 직접 고치는 pseudo-persistent 변경이라 Application을 지우고 다시 만들거나 Git 버전을 sync하면 변경이 사라진다. `git` 방식은 repo에 커밋해 영속화하지만 이번엔 **자동 커밋이 리뷰 게이트를 우회한다.** 프로덕션은 PR 리뷰를 남기고, dev 환경에만 자동 write-back을 쓰는 식으로 환경별로 다르게 정하는 편이 안전하다.

## 처음 구축할 때 막히는 지점

설치 직후 UI 접속과 첫 Application 생성에서 자주 막히는 지점이다. 2026-11-30 Argo CD stable 문서와 대조한 범위다. 홈랩 실습 기준의 우회는 운영 구성과 다르므로 노출 범위와 TLS 종단을 따로 설계한다.

- **포트 포워딩 범위:** 시작 문서의 `kubectl port-forward svc/argocd-server -n argocd 8080:443`은 `--address` 기본값 `localhost`에만 바인딩된다. 다른 장비에서 접속하려고 `--address 0.0.0.0`을 주면 명령을 실행한 장비의 모든 네트워크 인터페이스에 UI가 열린다. 필요한 인터페이스의 IP만 지정해 범위를 좁힌다.
- **자체 서명 인증서와 `server.insecure`:** 기본 설치는 자체 서명 인증서를 쓰므로 브라우저 경고가 난다. `argocd-cmd-params-cm`의 `server.insecure: "true"`나 `argocd-server`의 `--insecure` 플래그는 API 서버의 TLS를 끈다. 이름이 같은 `argocd` CLI의 `--insecure`는 클라이언트의 인증서 검사를 건너뛰는 별개 옵션이다. Ingress 문서는 이를 앞단 ingress나 프록시가 TLS를 종단하는 구성에서 쓰는 설정으로 다룬다. 외부에 노출한다면 TLS를 처리할 앞단을 반드시 함께 둔다.
- **HTTP 전환 뒤 로그인 반복:** 로그인 요청은 성공했는데 직후 요청이 unauthenticated로 실패하며 로그인 화면으로 돌아오면, HTTPS 접속 때 받은 쿠키가 남아 있는지 의심한다. Argo CD는 insecure 모드가 아닐 때만 토큰 쿠키에 `Secure`를 붙인다. `Secure` 쿠키는 `https:` 요청에만 실리고(localhost는 예외), 브라우저는 비보안 요청의 응답이 같은 이름, 도메인과 경로의 기존 `Secure` 쿠키를 덮어쓰지 못하게 한다. 그래서 HTTP로 바꾼 뒤 새로 받은 토큰 쿠키는 무시되고 옛 쿠키는 실리지 않는다. 해당 사이트의 쿠키를 지우고 다시 로그인한다.
- **저장소를 먼저 등록:** private repo의 manifest를 쓰려면 Application이 아니라 저장소 단위로 자격 증명을 등록한다(`argocd repo add`나 Settings의 Repositories, URL 접두어로 맞추는 credential template). 등록 없이 Application부터 만들면 인증 오류로 막힌다. GitLab 토큰은 clone, fetch, pull에 필요한 `read_repository` 범위면 충분하다.
- **UI의 DIRECTORY 값이 도구 감지를 막는다:** Argo CD는 `Chart.yaml`이 있으면 Helm, `kustomization.yaml`, `kustomization.yml`이나 `Kustomization`이 있으면 Kustomize, 둘 다 없으면 plain directory로 감지한다. 도구를 명시하면 감지보다 우선하고 UI 생성 마법사의 기본값은 Directory다. 생성할 때 Directory 절에 값을 넣어 `spec.source.directory`가 저장되면 나중에 `kustomization.yaml`을 추가해도 Kustomize로 바뀌지 않는다. `directory` 키를 지운 뒤 hard refresh로 캐시된 manifest를 버리고 다시 생성한다.
- **동작 확인:** `replicas`를 1에서 2로 바꿔 커밋하면 polling 주기(최대 약 3분, 아래 튜닝 참조) 뒤 `OutOfSync`가 되고 sync하면 Pod가 늘어 `Synced`로 돌아온다. 클러스터에 직접 명령하지 않고 Git 변경만으로 반영되는지가 첫 검증이다. Kustomize는 내장이라 따로 설치하지 않으며, 환경별 차이가 생기면 base와 overlays로 나눈다.

## 운영 부담과 튜닝

[[CICD-Tool-Selection|CI/CD 툴 선택]]이 메모리 사용량이 크다고만 적은 항목의 실체는 대부분 두 컴포넌트다. 아래 기본값은 Argo CD stable 문서 기준이다.

- **application-controller**: 관리 리소스가 늘면 메모리와 reconcile 지연이 먼저 문제가 된다. StatefulSet replica를 늘리고 `ARGOCD_CONTROLLER_REPLICAS`를 같은 값으로 맞춰 클러스터 단위로 샤딩한다. `--sharding-method`는 UID 기반 `legacy`, 균등 분배 `round-robin`, bounded load `consistent-hashing` 중에 고르며 뒤 둘은 문서상 experimental이다. cluster secret의 `shard` 필드로 수동 고정도 가능하다.
- **reconcile 주기**: `argocd-cm`의 `timeout.reconciliation` 기본값은 120초이고 기본 jitter 60초가 더해져 polling 간격은 최대 3분이다. 이 값을 줄이는 대신 Git webhook으로 즉시 refresh를 트리거하는 편이 부하 대비 효율이 좋다. 대량 변경이 한꺼번에 몰릴 때는 `timeout.reconciliation.jitter`와 `webhook.refresh.jitter`, `webhook.refresh.jitter.threshold`(기본 10개)로 refresh 스파이크를 흩는다.
- **repo-server**: `--parallelismlimit`으로 동시 manifest 생성 수를 제한해 OOM kill을 막는다. helm이나 kustomize를 fork해 실행하며 기본 90초 timeout이 걸리고 `ARGOCD_EXEC_TIMEOUT`으로 조정한다. 큰 chart의 렌더가 느리면 여기가 병목이다.
- **argocd-server**는 stateless라 문서 표현으로 문제를 일으킬 가능성이 가장 낮은 축이며 수평 확장이 쉽다.

## 흔한 실수

- **UI에서 수동 sync와 리소스 편집을 습관화** — Git과 클러스터가 조용히 어긋나고, 다음 자동 sync 때 되돌아가면서 원인 불명 장애처럼 보인다.
- **selfHeal 없이 drift를 방치하거나, 반대로 검토 없이 자동화 옵션을 전부 켜기** — prune과 selfHeal은 편의 기능이 아니라 파괴 권한이다. 옵션별 의미는 [[K8s-Traffic-Entry-Helm-and-GitOps|K8s traffic entry, Helm과 GitOps]] 참조.
- **Helm CLI 릴리스와 Argo CD가 같은 리소스를 이중 관리** — helm upgrade와 컨트롤러가 서로의 변경을 되돌린다. 하나로 소유권을 통일한다.
- **prune 대상에 공유 리소스가 섞임** — 팀 공통 namespace나 CRD가 한 앱의 prune에 휩쓸려 다른 팀 워크로드까지 내려간다. AppProject의 리소스 화이트리스트로 미리 자른다.
- **`targetRevision: HEAD` 문자열만 보고 롤백 대상을 정함** — sync history에는 실제 resolved commit SHA가 남으므로 그 SHA를 고정점으로 써야 한다. branch 이름만으로는 어느 시점의 manifest인지 특정할 수 없다.
- **클러스터 1개짜리 규모에 도입** — 컨트롤러와 repo-server, Redis, SSO를 운영하는 부담이 얻는 것보다 크다. Helm과 스크립트로 충분한 구간이 있다.

## 면접 체크포인트

- pull 기반이 CI 자격증명 노출을 줄이는 메커니즘과 그 대가로 커지는 컨트롤러 ServiceAccount 권한 관리 책임
- sync status(Git 대비 diff)와 health status(실제 동작)의 차이, health check 없는 CRD가 만드는 오판
- ApplicationSet의 Matrix generator가 클러스터 x 서비스 조합에서 해결하는 문제
- AppProject의 `sourceRepos`, `destinations`, 리소스 화이트리스트로 팀 권한을 자르는 방법
- mutable tag가 아니라 digest나 commit SHA를 Git에 커밋해야 롤백이 성립하는 이유
- Argo CD가 죽었을 때의 우회 배포 경로, 그리고 UI 장애와 배포 장애를 구분하는 시각

## 출처
- [Certificate health check (v3.5.4) — Argo Project](https://github.com/argoproj/argo-cd/blob/v3.5.4/resource_customizations/cert-manager.io/Certificate/health.lua)
- [ExternalSecret health check (v3.5.4) — Argo Project](https://github.com/argoproj/argo-cd/blob/v3.5.4/resource_customizations/external-secrets.io/ExternalSecret/health.lua)
- [Argo Rollouts, FAQ: How does Argo Rollouts integrate with Argo CD?](https://argoproj.github.io/argo-rollouts/FAQ/#how-does-argo-rollouts-integrate-with-argo-cd)
- [Argo CD v3.5.4 release notes — Argo Project](https://github.com/argoproj/argo-cd/releases/tag/v3.5.4)
- [A Kustomize remote ref can run commands in the repo-server — Argo Project](https://github.com/argoproj/argo-cd/security/advisories/GHSA-9v9p-x54c-58gc)
- [A Kustomize Helm config home can run commands in the repo-server — Argo Project](https://github.com/argoproj/argo-cd/security/advisories/GHSA-fw5c-w8rc-j7fx)
- [A Jsonnet import can read files from the repo-server — Argo Project](https://github.com/argoproj/argo-cd/security/advisories/GHSA-m3vr-7329-44ww)
- [AppProject restrictions bypassed by PreDelete/PostDelete resource hooks — Argo Project](https://github.com/argoproj/argo-cd/security/advisories/GHSA-fmxq-cgp8-87wp)
- [Argo CD, Architecture Overview](https://argo-cd.readthedocs.io/en/stable/operator-manual/architecture/)
- [Argo CD, Core Concepts](https://argo-cd.readthedocs.io/en/stable/core_concepts/)
- [Argo CD, Declarative Setup](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/)
- [Argo CD, Resource Health](https://argo-cd.readthedocs.io/en/stable/operator-manual/health/)
- [Argo CD, Cluster Bootstrapping](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping/)
- [Argo CD, ApplicationSet Generators](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators/)
- [Argo CD, RBAC Configuration](https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/)
- [Argo CD, High Availability](https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/)
- [Argo CD, Best Practices](https://argo-cd.readthedocs.io/en/stable/user-guide/best_practices/)
- [Argo CD, Getting Started](https://argo-cd.readthedocs.io/en/stable/getting_started/)
- [Argo CD, Ingress Configuration](https://argo-cd.readthedocs.io/en/stable/operator-manual/ingress/)
- [Argo CD, Private Repositories](https://argo-cd.readthedocs.io/en/stable/user-guide/private-repositories/)
- [Argo CD, Tool Detection](https://argo-cd.readthedocs.io/en/stable/user-guide/tool_detection/)
- [Kubernetes Documentation, kubectl port-forward](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/)
- [GitLab Docs, Personal access tokens](https://docs.gitlab.com/user/profile/personal_access_tokens/)
- [MDN, Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
- [IETF, Cookies: HTTP State Management Mechanism (RFC 6265bis draft)](https://datatracker.ietf.org/doc/html/draft-ietf-httpbis-rfc6265bis)
- [Argo CD, argocd app get](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app_get/)
- [util/http/http.go — Argo Project](https://github.com/argoproj/argo-cd/blob/master/util/http/http.go)
- [Argo CD Image Updater, Update methods](https://argocd-image-updater.readthedocs.io/en/stable/basics/update-methods/)
- [CNCF, Argo project page](https://www.cncf.io/projects/argo/)
- [TOC welcomes Argo into the CNCF incubator — CNCF](https://www.cncf.io/blog/2020/04/07/toc-welcomes-argo-into-the-cncf-incubator/)

## 관련 문서
- [[K8s-Traffic-Entry-Helm-and-GitOps|GitOps 원리, sync 옵션과 Helm 운영 (정본)]]
- [[CICD-Tool-Selection|CD 도구 비교와 도입 의사결정]]
- [[Helm|Helm 차트]]
- [[Docker-Image-Pipeline|이미지 태그와 digest 파이프라인]]
- [[GitHub-Actions|CI 워크플로 구현]]
- [[Secret-Management|GitOps에서의 시크릿 주입]]
- [[Blue-Green|Blue-Green 배포]]
- [[Rollback|롤백 전략]]
- [[Deploy-Observability|배포 관측과 성공 판정]]
- [[K8s-Core-Workloads-and-Service|K8s 워크로드와 Service]]
- [[EKS|EKS]]
- [[IaC|IaC와 구성 드리프트]]
