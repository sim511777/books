# 9장. Ingress와 Gateway API

[◀ 이전: 8장. StatefulSet과 DaemonSet, Job](ch08-StatefulSet과DaemonSet_Job.md) | [📖 목차](00-목차.md) | [다음: 10장. 헬스체크와 리소스 관리 ▶](ch10-헬스체크와리소스관리.md)

---

5장에서 배운 Service의 `LoadBalancer` 타입을 서비스마다 만들면 클라우드 로드밸런서가 수십 개 생성되어 비용이 급증하고, 도메인별 라우팅이나 TLS 인증서 관리도 복잡해집니다. 이 장에서는 단일 진입점으로 HTTP/HTTPS 트래픽을 라우팅하는 **Ingress**와, 그 한계를 해결하고 차세대 표준으로 자리 잡은 **Gateway API**를 실무 중심으로 비교하고 실습합니다.

---

## 9.1 외부 트래픽 진입 구조

Kubernetes에서 외부 사용자의 HTTP/HTTPS 요청은 일반적으로 로드밸런서 1개를 거쳐 클러스터 내부의 **Ingress Controller**(또는 Gateway Controller)로 들어온 뒤, 호스트명·경로·헤더 규칙에 따라 적절한 Service와 Pod로 전달됩니다.

```mermaid
flowchart LR
    User["외부 사용자\nhttps://shop.example.com"]
    LB["클라우드 LoadBalancer\n(단일 공인 IP)"]
    IC["Ingress / Gateway Controller\n(Envoy, NGINX, Cilium 등)"]
    SvcWeb["Service: web-svc:80"]
    SvcApi["Service: api-svc:8080"]
    PodWeb["web Pod"]
    PodApi["api Pod"]

    User --> LB --> IC
    IC -->|"/"| SvcWeb --> PodWeb
    IC -->|"/api"| SvcApi --> PodApi
```

---

## 9.2 Ingress 기초와 실무 설정

**Ingress**는 HTTP/HTTPS 라우팅 규칙을 선언하는 Kubernetes 리소스(`networking.k8s.io/v1`)입니다. 리소스만 만들어서는 아무 동작도 하지 않으며, 클러스터에 **Ingress Controller**(예: `ingress-nginx`, Traefik, Kong, ALB Ingress Controller)가 설치되어 있어야 합니다.

### 핵심 개념

- **IngressClass**: 클러스터에 여러 Ingress Controller가 공존할 때 어떤 컨트롤러가 이 Ingress를 처리할지 지정합니다(`spec.ingressClassName`).
- **Host 기반 라우팅**: `api.example.com`, `admin.example.com`처럼 도메인에 따라 다른 Service로 분기합니다.
- **Path 기반 라우팅**: 같은 도메인 안에서 `/api`는 백엔드, `/`는 프론트엔드로 보냅니다.
  - `Prefix`: 경로 접두사 일치 (가장 많이 사용)
  - `Exact`: 대소문자까지 정확히 일치
  - `ImplementationSpecific`: 컨트롤러 구현에 따라 해석
- **TLS 종료(TLS Termination)**: `spec.tls`에 `kubernetes.io/tls` 타입 Secret을 연결해 HTTPS를 처리합니다.

### 실습: 호스트/경로 라우팅과 TLS가 적용된 Ingress

먼저 테스트용 TLS Secret을 생성합니다(프로덕션에서는 **cert-manager**로 자동 발급·갱신합니다).

```bash
# 로컬 실습용 자체 서명 인증서 생성
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=shop.example.com/O=Example"

kubectl create secret tls shop-tls-secret --cert=tls.crt --key=tls.key
```

다음은 프론트엔드(`/`)와 백엔드 API(`/api`)를 하나의 도메인 아래에서 라우팅하는 Ingress 매니페스트입니다.

```yaml
# shop-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop-ingress
  namespace: default
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - shop.example.com
      secretName: shop-tls-secret
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-svc
                port:
                  number: 8080
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-svc
                port:
                  number: 80
```

배포 및 확인:

```bash
kubectl apply -f shop-ingress.yaml
kubectl get ingress shop-ingress
kubectl describe ingress shop-ingress
```

예상 출력:

```text
NAME           CLASS   HOSTS              ADDRESS         PORTS     AGE
shop-ingress   nginx   shop.example.com   203.0.113.10    80, 443   45s
```

`curl`의 `--resolve` 옵션을 사용하면 DNS 레코드를 수정하지 않고도 즉시 라우팅을 테스트할 수 있습니다.

```bash
curl -k --resolve shop.example.com:443:203.0.113.10 https://shop.example.com/api/health
```

---

## 9.3 Ingress의 한계

Ingress는 단순하고 널리 쓰이지만, 규모가 커지면 다음과 같은 한계가 드러납니다.

1. **비표준 어노테이션 남발**: 타임아웃, 헤더 조작, 재시도, 가중치 기반 카나리 배포 같은 기능이 컨트롤러마다 다른 어노테이션에 의존해 이식성이 떨어집니다.
2. **역할 분리의 어려움**: 클러스터 인프라를 관리하는 플랫폼 팀과 라우팅 규칙을 관리하는 앱 개발 팀이 하나의 `Ingress` 리소스를 공유해야 합니다.
3. **L4/다양한 프로토콜 지원 부족**: 기본적으로 HTTP/HTTPS 중심으로 설계되어 gRPC, TCP, UDP 라우팅을 표준화하기 어렵습니다.

---

## 9.4 Gateway API: 차세대 Kubernetes 라우팅 표준

**Gateway API**(`gateway.networking.k8s.io/v1`)는 Ingress의 한계를 해결하기 위해 Kubernetes SIG-Network가 설계한 공식 차세대 표준입니다. 핵심은 **역할 기반 리소스 분리(Role-Oriented Design)**입니다.

| 리소스 | 담당 역할 | 설명 |
| :--- | :--- | :--- |
| **GatewayClass** | 인프라 공급자 | 컨트롤러 종류 정의 (`StorageClass`와 유사한 개념) |
| **Gateway** | 플랫폼/운영 팀 | 실제 리스너(포트, 프로토콜, TLS)와 진입점 구성 |
| **HTTPRoute** | 애플리케이션 개발 팀 | 호스트, 경로, 헤더, 가중치 등 HTTP 라우팅 규칙 정의 |
| **GRPCRoute** | 애플리케이션 개발 팀 | gRPC 서비스/메서드 단위 라우팅 정의 |

```mermaid
flowchart TB
    GC["GatewayClass\n(인프라 공급자)"]
    GW["Gateway\n(플랫폼 팀: 리스너·TLS)"]
    HR1["HTTPRoute: shop-web\n(프론트엔드 팀)"]
    HR2["HTTPRoute: shop-api\n(백엔드 팀)"]
    S1["Service: web-svc"]
    S2["Service: api-svc-v1 / v2"]

    GC --> GW
    GW --> HR1 --> S1
    GW --> HR2 --> S2
```

### Ingress vs Gateway API 비교

| 항목 | Ingress (`networking.k8s.io/v1`) | Gateway API (`gateway.networking.k8s.io/v1`) |
| :--- | :--- | :--- |
| 역할 분리 | 단일 리소스 | Gateway / Route 계층 분리 |
| 고급 라우팅 | 컨트롤러별 어노테이션 의존 | 헤더 매칭, 리다이렉트, 가중치, 트래픽 미러링 표준화 |
| 멀티 네임스페이스 | 제한적 | `allowedRoutes`로 안전하게 허용 |
| 프로토콜 | HTTP/HTTPS 중심 | HTTP, HTTPS, gRPC, TLS, TCP, UDP |
| 이식성 | 낮음(벤더 종속 어노테이션) | 높음(Envoy Gateway, Cilium, Kong, Istio 등 지원) |

---

## 9.5 실습: Gateway와 HTTPRoute로 카나리 라우팅 구성

클러스터에 Gateway API CRD와 구현체(예: Envoy Gateway, Cilium, NGINX Gateway Fabric)가 설치되어 있다고 가정합니다.

### 1단계: 플랫폼 팀이 `Gateway` 생성

```yaml
# shared-gateway.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: prod-gateway
  namespace: gateway-system
spec:
  gatewayClassName: envoy-gateway
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: "*.example.com"
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: wildcard-example-tls
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels:
              gateway-access: "true"
```

### 2단계: 앱 개발 팀이 `HTTPRoute` 생성 (가중치 + 헤더 라우팅)

아래 예시는 일반 트래픽의 **90%를 `api-svc-v1`**, **10%를 `api-svc-v2`**로 보내면서, `X-Canary: true` 헤더가 있는 요청은 항상 `v2`로 라우팅하는 표준 매니페스트입니다. 어노테이션이 단 하나도 필요 없습니다.

```yaml
# api-httproute.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: shop-api-route
  namespace: shop-app
spec:
  parentRefs:
    - name: prod-gateway
      namespace: gateway-system
      sectionName: https
  hostnames:
    - "api.example.com"
  rules:
    # 1. 내부 QA/카나리 헤더가 있으면 무조건 v2로 전달
    - matches:
        - headers:
            - name: X-Canary
              value: "true"
      backendRefs:
        - name: api-svc-v2
          port: 8080
    # 2. 일반 트래픽은 v1 90% : v2 10% 분할
    - matches:
        - path:
            type: PathPrefix
            value: /v1
      backendRefs:
        - name: api-svc-v1
          port: 8080
          weight: 90
        - name: api-svc-v2
          port: 8080
          weight: 10
```

상태 확인:

```bash
kubectl label namespace shop-app gateway-access=true
kubectl apply -f shared-gateway.yaml
kubectl apply -f api-httproute.yaml
kubectl get gateway -n gateway-system
kubectl get httproute -n shop-app
```

`kubectl describe httproute shop-api-route -n shop-app`에서 `Status.Parents.Conditions`에 `Accepted: True`와 `ResolvedRefs: True`가 표시되면 정상적으로 연결된 것입니다.

---

## 9.6 자주 하는 실수와 모범 사례

1. **Ingress `spec.ingressClassName` 누락**: 기본 IngressClass가 없는 클러스터에서는 Ingress가 `ADDRESS`를 할당받지 못한 채 방치됩니다.
2. **Service 포트와 `targetPort` 혼동**: Ingress와 HTTPRoute가 가리키는 포트는 컨테이너 포트가 아니라 **Service의 `port`**입니다.
3. **Gateway `allowedRoutes` 미설정**: 보안상 다른 네임스페이스의 `HTTPRoute` 연결이 거부될 수 있습니다. 필요한 네임스페이스만 라벨 셀렉터로 허용하세요.
4. **TLS 인증서 수동 갱신**: 프로덕션에서는 `cert-manager`를 도입해 Let's Encrypt 또는 사내 CA 인증서를 자동 발급·갱신하는 것이 필수입니다.

---

## 요약

- **Ingress**는 단일 로드밸런서 뒤에서 호스트/경로 기반 HTTP/HTTPS 라우팅과 TLS 종료를 수행하며, 반드시 Ingress Controller와 함께 동작합니다.
- 컨트롤러별 어노테이션 의존성과 역할 분리 한계 때문에 차세대 표준인 **Gateway API**로 전환하는 추세가 가속화되고 있습니다.
- **Gateway API**는 `GatewayClass` → `Gateway` → `HTTPRoute`/`GRPCRoute`로 책임을 분리하며, 가중치 카나리 배포와 헤더 기반 라우팅을 표준 필드로 제공합니다.

---

## 연습문제

1. `app.example.com/frontend`와 `app.example.com/backend`를 각각 서로 다른 Service로 보내는 Ingress 매니페스트를 작성하고 `kubectl describe ingress`로 규칙을 확인하세요.
2. 자체 서명 TLS 인증서를 생성해 `kubernetes.io/tls` Secret으로 등록한 뒤, Ingress에 HTTPS를 적용하고 `curl -k --resolve`로 응답을 확인하세요.
3. Gateway API의 `Gateway`와 `HTTPRoute`를 사용해 `v1` 80%, `v2` 20%로 트래픽을 나누는 매니페스트를 작성해 보세요.
4. `X-Env: staging` 헤더가 포함된 요청만 `api-svc-staging`으로 라우팅하는 `HTTPRoute` 규칙을 추가해 보세요.

---

[◀ 이전: 8장. StatefulSet과 DaemonSet, Job](ch08-StatefulSet과DaemonSet_Job.md) | [📖 목차](00-목차.md) | [다음: 10장. 헬스체크와 리소스 관리 ▶](ch10-헬스체크와리소스관리.md)
