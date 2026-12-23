# 12장. 보안과 RBAC, NetworkPolicy

[◀ 이전: 11장. 스케줄링 심화와 오토스케일링](ch11-스케줄링심화와오토스케일링.md) | [📖 목차](00-목차.md) | [다음: 13장. Helm 패키지 관리 ▶](ch13-Helm패키지관리.md)

---

기본 설정으로 배포된 Kubernetes 클러스터는 편리하지만 프로덕션 환경에서는 보안에 취약합니다. 기본적으로 모든 Pod는 같은 클러스터 내의 다른 Pod와 자유롭게 통신할 수 있고, 컨테이너는 루트(root) 권한으로 실행될 수 있으며, 잘못 구성된 ServiceAccount는 API 서버에 과도한 권한을 가질 수 있습니다.

이 장에서는 클라우드 네이티브 보안의 핵심인 **심층 방어(Defense in Depth)** 원칙에 따라 **RBAC(Role-Based Access Control)**로 API 접근을 제어하고, **Pod Security Standards(PSS)** 및 **SecurityContext**로 컨테이너 런타임을 강화하며, **NetworkPolicy**로 Pod 간 네트워크 트래픽을 격리하는 방법을 실전 중심으로 다룹니다.

## 12.1 Kubernetes API 요청 처리 파이프라인

`kubectl`이나 클러스터 내부의 애플리케이션이 Kubernetes API 서버에 요청을 보내면, 요청은 다음 3단계를 거쳐 최종적으로 etcd에 저장됩니다.

```mermaid
flowchart LR
    A["클라이언트 / Pod"] --> B["1. 인증 (Authentication)"]
    B -->|"신원 확인 실패 (401)"| X["거부"]
    B -->|"사용자/SA 식별"| C["2. 인가 (Authorization)"]
    C -->|"권한 없음 (403)"| X
    C -->|"RBAC 허용"| D["3. 어드미션 제어 (Admission Control)"]
    D -->|"PSS 위반 / 정책 거부"| X
    D -->|"검증·변조 통과"| E["etcd 저장 및 리소스 생성"]
```

- **인증(Authentication)**: 요청자가 누구인지 확인합니다. 사용자(X.509 인증서, OIDC 토큰)와 워크로드(**ServiceAccount** 토큰)가 대표적입니다.
- **인가(Authorization)**: 확인된 주체가 해당 리소스에 특정 동작(`get`, `list`, `create`, `delete` 등)을 수행할 권한이 있는지 검사합니다. 현대 Kubernetes는 **RBAC**을 표준으로 사용합니다.
- **어드미션 제어(Admission Control)**: 인가를 통과한 요청 객체를 수정(Mutating)하거나 최종 검증(Validating)합니다. Pod Security Admission(PSA), LimitRange, ResourceQuota, OPA Gatekeeper, Kyverno 등이 이 단계에서 동작합니다.

## 12.2 ServiceAccount와 RBAC 핵심 리소스

### ServiceAccount(SA)와 토큰 관리

Kubernetes는 일반 사용자를 위한 `User` 리소스를 직접 관리하지 않으며, 클러스터 내부에서 실행되는 Pod의 신원을 표현하기 위해 **ServiceAccount**를 제공합니다.

Kubernetes 1.24 이후로는 ServiceAccount 생성 시 정적 시크릿 토큰이 자동 생성되지 않습니다. 대신 `TokenRequest` API를 통해 만료 시간이 짧은 **Bound ServiceAccount Token**이 Projected Volume 형태로 Pod에 마운트됩니다.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: order-reader-sa
  namespace: shop
automountServiceAccountToken: false # 기본적으로 API 접근이 필요 없으면 비활성화 권장
```

> [!TIP]
> API 서버와 통신할 필요가 없는 일반 웹/백엔드 Pod에는 `automountServiceAccountToken: false`를 지정하세요. 컨테이너가 침해되더라도 공격자가 API 토큰을 탈취해 클러스터를 탐색하는 것을 방지할 수 있습니다.

### Role / ClusterRole과 Binding 구조

RBAC은 **"누가(Subject)"**, **"어디서(Namespace 또는 Cluster)"**, **"무엇을(Role / ClusterRole)"** 할 수 있는지 선언적으로 연결합니다.

| 리소스 | 적용 범위 | 설명 |
| :--- | :--- | :--- |
| `Role` | 특정 네임스페이스 | 네임스페이스 내부 리소스(Pod, ConfigMap, Secret 등)에 대한 권한 규칙 정의 |
| `ClusterRole` | 클러스터 전역 | 노드, 네임스페이스 같은 클러스터 범위 리소스 또는 여러 네임스페이스에서 재사용할 공통 규칙 정의 |
| `RoleBinding` | 특정 네임스페이스 | Subject에게 같은 네임스페이스의 `Role` 또는 전역 `ClusterRole`을 해당 네임스페이스 한정으로 부여 |
| `ClusterRoleBinding` | 클러스터 전역 | Subject에게 `ClusterRole`을 클러스터 전체에 걸쳐 부여 |

### 실습: 최소 권한 원칙(Least Privilege) 기반 RBAC 구성

`shop` 네임스페이스에서 Pod와 Service의 상태만 조회할 수 있는 `order-reader-sa`를 구성해 보겠습니다.

```yaml
# rbac-order-reader.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: order-reader-sa
  namespace: shop
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-service-reader
  namespace: shop
rules:
  - apiGroups: [""] # 코어 API 그룹은 빈 문자열
    resources: ["pods", "services"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: bind-order-reader
  namespace: shop
subjects:
  - kind: ServiceAccount
    name: order-reader-sa
    namespace: shop
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-service-reader
```

적용 후 `kubectl auth can-i` 명령어로 권한이 의도대로 부여되었는지 반드시 검증합니다.

```bash
kubectl create namespace shop
kubectl apply -f rbac-order-reader.yaml

# 권한 허용 확인
kubectl auth can-i get pods -n shop \
  --as=system:serviceaccount:shop:order-reader-sa
# yes

# 권한 거부 확인 (delete 권한 없음)
kubectl auth can-i delete pods -n shop \
  --as=system:serviceaccount:shop:order-reader-sa
# no

# 다른 네임스페이스 접근 거부 확인
kubectl auth can-i get pods -n kube-system \
  --as=system:serviceaccount:shop:order-reader-sa
# no
```

> [!WARNING]
> RBAC 규칙 작성 시 `verbs: ["*"]`, `resources: ["*"]`, `apiGroups: ["*"]` 같은 와일드카드나 기본 제공 `cluster-admin` ClusterRole의 남용을 피하세요. 특정 Secret만 읽어야 한다면 `resourceNames: ["db-credentials"]`를 지정해 접근 대상을 좁힐 수 있습니다.

## 12.3 컨테이너 런타임 보안: SecurityContext와 PSS

Kubernetes 1.25에서 PodSecurityPolicy(PSP)가 완전히 제거된 이후, **Pod Security Standards(PSS)**와 빌트인 어드미션 컨트롤러인 **Pod Security Admission(PSA)**이 표준 보안 기준이 되었습니다.

### PSS 3가지 보안 프로파일

| 프로파일 | 설명 | 권장 대상 |
| :--- | :--- | :--- |
| `privileged` | 제한 없음 (호스트 네트워크, 권한 상승 등 허용) | CNI, CSI 드라이버 등 시스템 컴포넌트 |
| `baseline` | 알려진 권한 상승 공격 차단 (최소한의 보안 기준) | 레거시 워크로드, 기본 전환 단계 |
| `restricted` | 최신 보안 모범 사례 강제 (Non-root, Capability 전체 드롭, Seccomp 필수) | **모든 일반 프로덕션 워크로드** |

### 네임스페이스 단위 PSA 적용

PSA는 네임스페이스 라벨만으로 즉시 활성화할 수 있으며, `enforce`(차단), `audit`(감사 로그 기록), `warn`(경고 메시지 출력) 모드를 조합할 수 있습니다.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: v1.30
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

### `restricted` 프로파일을 통과하는 SecurityContext 설정

`restricted`가 강제된 네임스페이스에 배포하려면 아래의 보안 설정을 갖춘 Pod 스펙이 필요합니다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-server
  namespace: shop
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api-server
  template:
    metadata:
      labels:
        app: api-server
    spec:
      serviceAccountName: order-reader-sa
      automountServiceAccountToken: true
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        fsGroup: 10001
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: app
          image: ghcr.io/example/shop-api:1.2.0
          ports:
            - containerPort: 8080
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir: {}
```

`readOnlyRootFilesystem: true`를 설정하면 애플리케이션이 임시 파일이나 캐시를 루트 파일시스템에 쓸 수 없으므로, 필요한 경로(`/tmp` 등)만 `emptyDir`로 마운트해 공격자의 악성 파일 저장을 차단합니다.

## 12.4 NetworkPolicy로 Pod 간 트래픽 격리

Kubernetes 네트워크 모델은 기본적으로 **Flat Network**이므로 별도의 정책이 없으면 `dev` 네임스페이스의 Pod가 `prod` 네임스페이스의 데이터베이스에 직접 접속할 수 있습니다. **NetworkPolicy**는 L3/L4 계층의 방화벽 규칙을 선언적으로 정의합니다.

> [!IMPORTANT]
> NetworkPolicy 리소스를 생성하는 것만으로는 트래픽이 차단되지 않습니다. 클러스터의 CNI 플러그인(**Calico**, **Cilium** 등)이 NetworkPolicy를 지원해야 실제로 적용됩니다. 기본 Flannel 단독 환경에서는 무시됩니다.

### 트래픽 격리 아키텍처

```mermaid
flowchart LR
    EXT["외부 / Ingress"] -->|"TCP 8080 허용"| FE["frontend Pod"]
    FE -->|"TCP 8080 허용"| BE["backend Pod"]
    BE -->|"TCP 5432 허용"| DB["postgres Pod"]
    FE -.->|"차단 (Default Deny)"| DB
    OTHER["타 네임스페이스 Pod"] -.->|"차단"| BE
```

### 1단계: 네임스페이스 기본 차단(Default Deny) 정책

보안의 출발점은 **"명시적으로 허용하지 않은 모든 트래픽은 차단한다"**입니다. 단, DNS 조회(`UDP/TCP 53`)까지 차단되면 서비스 디스커버리가 마비되므로 Egress에 DNS 허용 규칙을 함께 두는 것이 안전합니다.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: shop
spec:
  podSelector: {} # 빈 셀렉터는 네임스페이스의 모든 Pod를 의미
  policyTypes:
    - Ingress
    - Egress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-egress
  namespace: shop
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

### 2단계: 계층별 명시적 허용 정책

이제 `backend` Pod가 오직 `frontend` Pod로부터 8080 포트 인바운드를 받고, `postgres` Pod로의 5432 포트 아웃바운드만 허용하도록 설정합니다.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-policy
  namespace: shop
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: postgres
      ports:
        - protocol: TCP
          port: 5432
```

### NetworkPolicy 흔한 실수: AND vs OR 조건

YAML 배열에서 하이픈(`-`) 유무에 따라 논리 연산자가 완전히 달라집니다.

```yaml
# AND 조건: monitoring 네임스페이스 안에 있으면서 app=prometheus 라벨을 가진 Pod만 허용
ingress:
  - from:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: monitoring
        podSelector:
          matchLabels:
            app: prometheus

# OR 조건: monitoring 네임스페이스의 모든 Pod 또는 같은 네임스페이스의 app=prometheus Pod 허용
ingress:
  - from:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: monitoring
      - podSelector:
          matchLabels:
            app: prometheus
```

## 12.5 보안 모범 사례 및 자주 겪는 함정

- **기본 `default` ServiceAccount 사용 금지**: 워크로드마다 전용 ServiceAccount를 생성하고 `automountServiceAccountToken: false`를 기본으로 둡니다.
- **Secret 평문 저장 주의**: etcd에 저장되는 Secret은 기본적으로 Base64 인코딩일 뿐 암호화가 아닙니다. EncryptionConfiguration을 통한 etcd 암호화(Encryption at Rest)나 External Secrets Operator(Vault, AWS Secrets Manager 연동) 도입을 권장합니다.
- **NetworkPolicy 적용 후 통신 장애**: Egress Default Deny 적용 시 CoreDNS(53번 포트)와 외부 API/이미지 레지스트리 허용을 누락해 장애가 발생하는 경우가 매우 많습니다. `enforce` 적용 전 반드시 테스트 네임스페이스에서 검증하세요.
- **이미지 공급망 보안**: `:latest` 태그 대신 불변 태그나 Digest(`@sha256:...`)를 사용하고, Trivy 등으로 컨테이너 이미지 취약점을 CI 단계에서 스캔하세요.

## 요약

1. Kubernetes API 요청은 **인증(Authentication) → 인가(RBAC) → 어드미션 제어(PSA 등)** 순서로 처리됩니다.
2. **RBAC**은 ServiceAccount, Role/ClusterRole, RoleBinding/ClusterRoleBinding을 조합해 최소 권한 원칙을 구현하며 `kubectl auth can-i`로 검증합니다.
3. **Pod Security Standards(PSS)**는 네임스페이스 라벨만으로 `restricted` 수준을 강제할 수 있으며, `runAsNonRoot`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `seccompProfile: RuntimeDefault`가 핵심입니다.
4. **NetworkPolicy**는 CNI 지원이 필수이며, `default-deny-all` 정책과 CoreDNS 허용 규칙을 먼저 배치한 뒤 필요한 통신만 명시적으로 개방합니다.

## 연습문제

1. `analytics` 네임스페이스에 `report-viewer` ServiceAccount를 만들고, `configmaps` 리소스에 대해 `get`, `list` 권한만 부여하는 Role 및 RoleBinding을 작성한 뒤 `kubectl auth can-i`로 `delete configmaps`가 거부되는지 확인하세요.
2. `restricted` PSS가 `enforce` 모드로 설정된 네임스페이스에 의도적으로 루트 사용자로 실행되는 Nginx Pod를 배포하고, 어드미션 컨트롤러가 출력하는 거부 메시지를 분석해 통과하도록 수정하세요.
3. `shop` 네임스페이스에서 `app=frontend` Pod가 `app=postgres` Pod의 5432 포트에 접근하지 못하도록 차단하고, `app=backend` Pod만 접근할 수 있는 NetworkPolicy를 작성해 테스트하세요.
4. `from` 절에서 `namespaceSelector`와 `podSelector`를 AND 조건과 OR 조건으로 각각 작성하고, 어떤 트래픽 패턴에서 보안 허점이 발생할 수 있는지 설명하세요.

---

[◀ 이전: 11장. 스케줄링 심화와 오토스케일링](ch11-스케줄링심화와오토스케일링.md) | [📖 목차](00-목차.md) | [다음: 13장. Helm 패키지 관리 ▶](ch13-Helm패키지관리.md)
