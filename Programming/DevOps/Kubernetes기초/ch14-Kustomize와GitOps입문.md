# 14장. Kustomize와 GitOps 입문

[◀ 이전: 13장. Helm 패키지 관리](ch13-Helm패키지관리.md) | [📖 목차](00-목차.md) | [다음: 15장. 관측가능성, 로깅과 모니터링 ▶](ch15-관측가능성_로깅과모니터링.md)

---

Helm이 강력한 템플릿 기반 패키지 매니저라면, **Kustomize**는 템플릿 문법 없이 순수 YAML 위에 환경별 차이점(Overlay)을 선언적으로 덧씌우는 도구입니다. 그리고 이렇게 버전 관리되는 선언적 매니페스트를 클러스터에 자동으로 동기화하는 운영 패러다임이 바로 **GitOps**입니다.

이 장에서는 `kubectl`에 기본 내장된 Kustomize의 **Base + Overlays** 패턴을 익히고, 실무에서 가장 널리 쓰이는 GitOps 컨트롤러인 **Argo CD**를 이용해 Pull 기반 자동 배포 파이프라인을 구축해 봅니다.

## 14.1 Helm vs Kustomize: 언제 무엇을 선택할까?

두 도구는 경쟁 관계라기보다 **상호 보완 관계**입니다.

| 비교 항목 | Helm | Kustomize |
| :--- | :--- | :--- |
| 접근 방식 | Go 템플릿 기반 (매개변수화) | 템플릿 없는 순수 YAML 패치 (Overlay) |
| 설치 여부 | 별도 CLI 설치 필요 | `kubectl`에 기본 내장 (`kubectl apply -k`) |
| 적합한 대상 | 서드파티 솔루션(Prometheus, Redis, Nginx 등) 배포·공유 | 사내 마이크로서비스의 `dev`/`staging`/`prod` 환경별 변형 |
| 버전·롤백 관리 | 자체 리비전/롤백(`helm rollback`) 내장 | Git 커밋 이력과 GitOps 도구에 위임 |

> [!TIP]
> 실무에서는 **서드파티 인프라는 Helm으로 설치**하고, **사내 애플리케이션은 Kustomize로 환경별 설정을 관리**하거나, Argo CD에서 Helm 차트에 Kustomize 패치를 함께 결합해 사용하는 전략이 매우 흔합니다.

## 14.2 Kustomize Base와 Overlays 구조

Kustomize의 핵심은 공통 리소스를 `base/`에 한 번만 정의하고, 각 환경(`overlays/dev`, `overlays/prod`)에서는 변경되는 부분만 패치로 관리하는 것입니다.

```text
k8s/
├── base/
│   ├── kustomization.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   └── configmap.yaml
└── overlays/
    ├── dev/
    │   ├── kustomization.yaml
    │   └── patch-replicas.yaml
    └── prod/
        ├── kustomization.yaml
        ├── patch-deployment.yaml
        └── kustomize-config.env
```

### `base/kustomization.yaml` 작성

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml

commonLabels:
  app.kubernetes.io/part-of: shop-platform

configMapGenerator:
  - name: shop-api-config
    literals:
      - LOG_LEVEL=info
      - FEATURE_PAYMENT_V2=false
```

`configMapGenerator`를 사용하면 ConfigMap 이름 뒤에 **내용 기반 해시 접미사**(예: `shop-api-config-7f9c4b2d8t`)가 자동으로 붙고, Deployment의 참조도 함께 갱신됩니다. 따라서 설정이 바뀔 때마다 자동으로 Rolling Update가 트리거됩니다.

### `overlays/prod/kustomization.yaml` 작성

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: shop-prod
namePrefix: prod-

resources:
  - ../../base

images:
  - name: ghcr.io/example/shop-api
    newTag: "1.4.2"

replicas:
  - name: shop-api
    count: 4

configMapGenerator:
  - name: shop-api-config
    behavior: merge
    literals:
      - LOG_LEVEL=warn
      - FEATURE_PAYMENT_V2=true

patches:
  - path: patch-deployment.yaml
    target:
      kind: Deployment
      name: shop-api
```

### Strategic Merge Patch 파일 (`overlays/prod/patch-deployment.yaml`)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-api
spec:
  template:
    spec:
      containers:
        - name: shop-api
          resources:
            requests:
              cpu: 500m
              memory: 512Mi
            limits:
              cpu: "1"
              memory: 1Gi
```

### 렌더링 확인 및 적용

```bash
# 최종 생성될 YAML 미리보기
kubectl kustomize k8s/overlays/prod

# 클러스터에 직접 적용
kubectl apply -k k8s/overlays/prod

# 변경 사항 diff 미리 확인
kubectl diff -k k8s/overlays/prod
```

## 14.3 GitOps의 4대 원칙과 Push vs Pull

**GitOps**는 OpenGitOps 원칙에 따라 시스템의 원하는 상태(Desired State)를 Git 저장소로 관리하고, 클러스터 내부의 에이전트가 실제 상태(Live State)를 Git과 지속적으로 일치시키는 운영 방식입니다.

1. **선언적(Declarative)**: 모든 인프라와 애플리케이션 상태는 선언적 매니페스트(YAML)로 기술합니다.
2. **버전 관리 및 불변성(Versioned and Immutable)**: 원하는 상태는 Git에 저장되어 모든 변경 이력, 리뷰(PR), 롤백이 투명하게 남습니다.
3. **자동 Pull(Pulled Automatically)**: CI가 클러스터에 밀어넣는(Push) 대신, 클러스터 안의 컨트롤러가 Git 저장소를 감시하고 변경분을 가져옵니다(Pull).
4. **지속적 조정(Continuously Reconciled)**: 누군가 `kubectl edit`으로 클러스터를 수동 수정해도(Drift) 컨트롤러가 이를 감지해 Git 상태로 되돌립니다.

```mermaid
flowchart LR
    DEV["개발자"] -->|"1. 코드 Push"| APP["App Git Repo"]
    APP -->|"2. 빌드 & Push"| CI["CI (GitHub Actions)"]
    CI -->|"3. 이미지 Push"| REG["Container Registry"]
    CI -->|"4. 태그 PR/커밋"| GIT["Manifest Git Repo (SSOT)"]
    ARGO["Argo CD (클러스터 내부)"] -->|"5. 변경 감지 (Pull)"| GIT
    ARGO -->|"6. 동기화 (Reconcile)"| K8S["Kubernetes 클러스터"]
```

Pull 방식은 CI 서버에 클러스터 관리자 kubeconfig를 저장할 필요가 없어 **보안 경계가 훨씬 안전**하며, 장애 시 `git revert` 한 번으로 이전 상태를 복구할 수 있습니다.

## 14.4 Argo CD 설치와 Application 선언

### Argo CD 빠른 설치

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 초기 admin 비밀번호 확인
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo

# 로컬 포트 포워딩으로 Web UI 접속 (https://localhost:8080)
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

### 선언적 `Application` 리소스 작성

Argo CD의 배포 단위는 `Application` CRD입니다. Git 저장소의 Kustomize Overlay 경로를 바라보도록 정의합니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shop-api-prod
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: https://github.com/example/shop-gitops.git
    targetRevision: main
    path: k8s/overlays/prod
  destination:
    server: https://kubernetes.default.svc
    namespace: shop-prod
  syncPolicy:
    automated:
      prune: true       # Git에서 삭제된 리소스를 클러스터에서도 삭제
      selfHeal: true    # 수동 변경(Drift) 발생 시 Git 상태로 자동 복구
    syncOptions:
      - CreateNamespace=true
```

적용 후 상태를 확인합니다.

```bash
kubectl apply -f argocd-app-prod.yaml
kubectl get applications -n argocd
# NAME            SYNC STATUS   HEALTH STATUS
# shop-api-prod   Synced        Healthy
```

> [!WARNING]
> 프로덕션에서 `automated.prune: true`를 사용할 때는 실수로 매니페스트를 삭제하는 순간 실제 운영 리소스(특히 PVC나 StatefulSet)까지 삭제될 수 있습니다. 중요한 데이터 리소스에는 `argocd.argoproj.io/sync-options: Prune=false` 어노테이션을 부여해 보호하세요.

### App of Apps 패턴과 ApplicationSet

마이크로서비스가 20개, 50개로 늘어나면 `Application` YAML도 일일이 관리하기 버거워집니다. 이때는 Git 디렉터리 구조나 리스트를 기반으로 여러 `Application`을 자동 생성하는 **ApplicationSet**을 사용합니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: shop-services
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - env: dev
            namespace: shop-dev
          - env: prod
            namespace: shop-prod
  template:
    metadata:
      name: "shop-api-{{env}}"
    spec:
      project: default
      source:
        repoURL: https://github.com/example/shop-gitops.git
        targetRevision: main
        path: "k8s/overlays/{{env}}"
      destination:
        server: https://kubernetes.default.svc
        namespace: "{{namespace}}"
      syncPolicy:
        automated:
          selfHeal: true
```

## 14.5 Kustomize + GitOps 운영 모범 사례

- **App 저장소와 Manifest(GitOps) 저장소 분리**: 빌드와 배포 커밋이 섞여 무한 CI 루프가 발생하지 않도록 분리하거나, 모노레포라면 경로 필터를 철저히 구성합니다.
- **Git 브랜치보다 디렉터리(Overlay) 전략 선호**: `dev`/`prod`를 브랜치로 나누면 환경 간 `merge`/`cherry-pick` 충돌이 잦습니다. `main` 단일 브랜치 아래 `overlays/dev`, `overlays/prod` 디렉터리로 관리하는 것이 표준 모범 사례입니다.
- **Sync Health 체크 및 알림 연동**: Argo CD Notifications를 Slack 등에 연동해 `OutOfSync`나 `Degraded` 상태를 즉시 감지하세요.

## 요약

1. **Kustomize**는 템플릿 없이 `base/`와 `overlays/` 계층 구조로 환경별 차이를 선언적으로 패치하며, `configMapGenerator`의 해시 접미사로 무중단 설정 갱신을 지원합니다.
2. **GitOps**는 Git을 단일 진실 공급원(SSOT)으로 삼고 클러스터 내부 컨트롤러가 Pull 방식으로 상태를 지속 조정(Reconcile)하는 운영 패러다임입니다.
3. **Argo CD**의 `Application` 리소스로 Kustomize 경로를 연결하고 `selfHeal`, `prune` 정책을 조합해 설정 드리프트를 자동으로 복구할 수 있습니다.
4. 중요 데이터 리소스에는 `Prune=false` 보호 어노테이션을 부여하고, 다수의 환경·서비스는 **ApplicationSet**으로 확장합니다.

## 연습문제

1. `base/`에 간단한 Nginx Deployment와 Service를 두고, `overlays/dev`(레플리카 1, `LOG_LEVEL=debug`)와 `overlays/prod`(레플리카 3, `LOG_LEVEL=error`)를 작성한 뒤 `kubectl kustomize` 결과를 비교하세요.
2. `configMapGenerator`의 `literals` 값을 변경했을 때 Deployment가 참조하는 ConfigMap 이름 해시가 어떻게 바뀌는지 확인하세요.
3. 로컬 클러스터에 Argo CD를 설치하고 `shop-api-dev` Application을 배포한 뒤, `kubectl scale`로 레플리카 수를 수동 변경해 `selfHeal: true`에 의해 몇 초 만에 원복되는지 관찰하세요.
4. 브랜치 기반 환경 분리(`dev`/`prod` 브랜치)와 디렉터리 기반 환경 분리(`overlays/dev`, `overlays/prod`)의 장단점을 비교해 정리하세요.

---

[◀ 이전: 13장. Helm 패키지 관리](ch13-Helm패키지관리.md) | [📖 목차](00-목차.md) | [다음: 15장. 관측가능성, 로깅과 모니터링 ▶](ch15-관측가능성_로깅과모니터링.md)
