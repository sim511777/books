# 5장. Service와 네트워킹 기초

[◀ 이전: 4장. ReplicaSet과 Deployment](ch04-ReplicaSet과Deployment.md) | [📖 목차](00-목차.md) | [다음: 6장. ConfigMap과 Secret ▶](ch06-ConfigMap과Secret.md)

---

4장에서 만든 Deployment의 Pod들은 장애 복구나 롤링 업데이트 때마다 삭제되고 새로 생성됩니다. 이때마다 **Pod의 IP 주소가 매번 바뀝니다.** 또한 여러 개의 복제본 Pod 중 어떤 Pod로 트래픽을 보내야 할지 클라이언트가 직접 알 수도 없습니다.

이 장에서는 Kubernetes 네트워킹의 기본 모델과, 변동하는 Pod 집합에 **안정적인 단일 접근 지점(IP/DNS)**을 제공하는 **Service** 리소스의 동작 원리를 학습합니다.

---

## 5.1 Kubernetes 네트워크 모델

Kubernetes는 클러스터의 모든 네트워크 구현체(CNI 플러그인: Cilium, Calico, Flannel 등)가 반드시 만족해야 하는 다음 원칙을 정의합니다.

1. **Pod당 고유 IP**: 클러스터 내의 모든 Pod는 독립된 IP 주소를 가집니다.
2. **NAT 없는 Pod 간 통신**: 어떤 노드에 있는 Pod든 다른 노드의 Pod IP로 NAT(네트워크 주소 변환) 없이 직접 통신할 수 있습니다.
3. **노드-Pod 간 통신**: 각 노드의 에이전트(kubelet 등)는 해당 노드의 모든 Pod와 직접 통신할 수 있습니다.
4. **컨테이너 간 `localhost` 공유**: 같은 Pod에 속한 컨테이너들은 네트워크 네임스페이스를 공유하므로 `localhost`와 포트로 서로 통신합니다.

```mermaid
flowchart LR
    subgraph Node1["Node 1 (10.0.1.10)"]
        P1["Pod A (10.244.1.5)"]
        P2["Pod B (10.244.1.6)"]
    end
    subgraph Node2["Node 2 (10.0.1.11)"]
        P3["Pod C (10.244.2.8)"]
    end
    P1 <-->|Pod IP 직접 통신| P3
    P1 <-->|Pod IP 직접 통신| P2
```

Pod 네트워크는 CNI가 잘 연결해 주지만, 앞서 말했듯 Pod IP는 수명이 짧아 **임시적(ephemeral)**입니다. 이 문제를 해결하는 리소스가 바로 **Service**입니다.

---

## 5.2 Service의 동작 원리: EndpointSlice와 kube-proxy

**Service**는 레이블 셀렉터(`spec.selector`)와 일치하는 Pod 집합을 논리적으로 묶고, 고정된 가상 IP(**ClusterIP**)와 클러스터 내부 **DNS 이름**을 부여합니다.

```mermaid
flowchart LR
    Client["클라이언트 Pod"] -->|1. DNS 조회: web-svc| DNS["CoreDNS"]
    DNS -->|2. 10.96.45.12 반환| Client
    Client -->|3. HTTP 요청 (10.96.45.12:80)| KP["kube-proxy (iptables / IPVS)"]
    KP -->|4. 부하 분산| P1["Pod 1 (10.244.1.5:8080)"]
    KP -->|4. 부하 분산| P2["Pod 2 (10.244.2.8:8080)"]
```

내부 구성 요소의 역할은 다음과 같습니다.

- **EndpointSlice** (`discovery.k8s.io/v1`): Service의 셀렉터와 일치하고 **Readiness Probe를 통과한** Pod의 IP/포트 목록을 저장합니다. (구버전 `Endpoints` API의 확장성 문제를 개선한 표준 리소스입니다.)
- **kube-proxy**: 각 노드에서 Service와 EndpointSlice 변화를 감시하고, 리눅스 커널의 `iptables` 또는 `IPVS` 규칙을 갱신해 가상 IP로 들어오는 트래픽을 실제 백엔드 Pod IP로 전달합니다.
- **CoreDNS**: 클러스터 내부 DNS 서버로, Service 이름을 ClusterIP로 해석합니다.

> [!NOTE]
> `ClusterIP`는 실제로 어떤 네트워크 인터페이스에도 바인딩되지 않은 **가상 IP**입니다. 따라서 `ping <ClusterIP>`는 응답하지 않습니다. TCP/UDP/SCTP 트래픽이 노드 커널의 `iptables`/`IPVS` 규칙을 통과할 때 목적지 IP가 백엔드 Pod IP로 변환(DNAT)됩니다.

---

## 5.3 Service 타입 4가지 비교

| 타입 | 접근 범위 | 특징 | 주요 용도 |
| :--- | :--- | :--- | :--- |
| **ClusterIP** (기본값) | 클러스터 내부 전용 | 내부 고정 IP 및 DNS 제공 | 마이크로서비스 간 내부 통신 |
| **NodePort** | 클러스터 외부 (노드 IP:포트) | 모든 노드의 `30000`~`32767` 포트 개방 | 로컬 실습(kind/minikube), 개발 환경 |
| **LoadBalancer** | 클러스터 외부 (공인 LB) | 클라우드 LB 프로비저닝(AWS NLB 등) | 프로덕션 외부 노출 |
| **ExternalName** | 클러스터 내부 → 외부 | Selector 없이 CNAME 레코드 반환 | 외부 DB/API 도메인 추상화 |

---

## 5.4 실습용 워크로드와 ClusterIP Service

먼저 백엔드 역할을 할 Deployment를 배포합니다.

```yaml
# echo-deploy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: echo-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: echo
  template:
    metadata:
      labels:
        app: echo
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - name: http
              containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: http
            periodSeconds: 5
```

이제 `ClusterIP` Service를 정의합니다.

```yaml
# echo-svc.yaml
apiVersion: v1
kind: Service
metadata:
  name: echo-svc
spec:
  type: ClusterIP
  selector:
    app: echo
  ports:
    - name: http
      protocol: TCP
      port: 8080          # 클라이언트가 Service에 접근할 포트
      targetPort: http    # 백엔드 Pod의 컨테이너 포트(이름 또는 숫자 80)
```

> [!TIP]
> `targetPort`는 숫자(`80`) 대신 컨테이너의 `ports[].name`(`http`)을 참조하는 것을 권장합니다. 나중에 컨테이너 내부 포트가 바뀌더라도 Service 매니페스트를 수정할 필요가 없습니다.

리소스를 적용하고 Service와 `EndpointSlice`를 확인합니다.

```bash
kubectl apply -f echo-deploy.yaml -f echo-svc.yaml
kubectl get svc echo-svc
kubectl get endpointslices -l kubernetes.io/service-name=echo-svc
```

실행 결과 예시:

```text
NAME       TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
echo-svc   ClusterIP   10.96.182.41   <none>        8080/TCP   15s

NAME             ADDRESSTYPE   PORTS   ENDPOINTS                           AGE
echo-svc-7z9kp   IPv4          80      10.244.1.12,10.244.2.15,10.244.2.16 15s
```

`ENDPOINTS`에 Pod 3개의 IP가 정상적으로 등록되었습니다.

### 클러스터 내부에서 DNS 통신 테스트

임시 테스트 Pod를 띄워 Service 이름과 전체 도메인(FQDN)으로 접속해 봅니다.

```bash
kubectl run curl-test --rm -it --restart=Never --image=curlimages/curl:8.11.1 -- \
  sh -c "curl -sI http://echo-svc:8080 | head -n 5"
```

```text
HTTP/1.1 200 OK
Server: nginx/1.27.3
Date: Tue, 23 Dec 2026 21:20:11 GMT
Content-Type: text/html
Content-Length: 615
```

### Kubernetes DNS 네이밍 규칙

Service는 생성된 네임스페이스에 따라 다음과 같은 FQDN을 갖습니다.

```text
<service-name>.<namespace>.svc.cluster.local
```

- **같은 네임스페이스**: `http://echo-svc:8080`
- **다른 네임스페이스(`prod`)**: `http://echo-svc.prod:8080` 또는 `http://echo-svc.prod.svc.cluster.local:8080`

---

## 5.5 NodePort, LoadBalancer, ExternalName

### 1. NodePort

클러스터 외부에서 노드 IP와 고정 포트로 접근해야 할 때 사용합니다.

```yaml
# echo-nodeport.yaml
apiVersion: v1
kind: Service
metadata:
  name: echo-nodeport
spec:
  type: NodePort
  selector:
    app: echo
  ports:
    - name: http
      port: 80
      targetPort: http
      nodePort: 30080   # 생략 시 30000-32767 중 자동 할당
```

`NodePort`를 생성하면 내부적으로 `ClusterIP`도 함께 할당됩니다. 로컬 환경에서는 빠르게 테스트하기 위해 포트 포워딩을 자주 병행합니다.

```bash
kubectl port-forward service/echo-svc 8080:8080
```

### 2. LoadBalancer

AWS EKS, GKE, AKS 같은 매니지드 클러스터에서는 `type: LoadBalancer`를 생성하면 클라우드 컨트롤러가 자동으로 외부 로드밸런서를 생성하고 `EXTERNAL-IP`를 채워 줍니다.

```yaml
# echo-lb.yaml
apiVersion: v1
kind: Service
metadata:
  name: echo-lb
spec:
  type: LoadBalancer
  selector:
    app: echo
  ports:
    - name: http
      port: 80
      targetPort: http
```

### 3. ExternalName

외부 SaaS API나 클러스터 외부의 데이터베이스 주소를 코드 변경 없이 Kubernetes 서비스 이름처럼 참조하고 싶을 때 사용합니다.

```yaml
# external-db.yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  type: ExternalName
  externalName: db.example.com
```

애플리케이션은 환경별 외부 주소 대신 항상 `external-db`로 접속하면 됩니다.

---

## 5.6 Headless Service (`clusterIP: None`)

가끔은 로드밸런싱 없이 **각 Pod의 IP 목록을 DNS에서 직접 얻고 싶을 때**가 있습니다(예: 데이터베이스 클러스터, Kafka, StatefulSet). 이때 `spec.clusterIP: None`을 지정한 **Headless Service**를 사용합니다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db-headless
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
    - name: postgres
      port: 5432
      targetPort: 5432
```

일반 `ClusterIP` Service는 DNS 조회 시 가상 IP 1개를 반환하지만, Headless Service는 연결된 모든 Ready Pod의 IP A 레코드를 반환합니다.

---

## 5.7 Service 연결이 안 될 때 점검 순서

실무에서 Service 통신 장애를 겪을 때는 아래 순서대로 확인하면 원인의 90% 이상을 빠르게 찾을 수 있습니다.

1. **셀렉터와 Pod 레이블 일치 여부 확인**:
   ```bash
   kubectl get svc echo-svc -o jsonpath='{.spec.selector}'
   kubectl get pods --show-labels
   ```
2. **EndpointSlice에 IP가 존재하는지 확인**: 비어 있다면 셀렉터 오타이거나 Pod가 `Ready` 상태가 아닙니다.
   ```bash
   kubectl get endpointslices -l kubernetes.io/service-name=echo-svc
   ```
3. **포트 매핑 확인**: `targetPort`가 컨테이너가 실제로 수신 대기 중인 포트와 일치하는지 확인합니다.
4. **컨테이너 바인딩 주소 확인**: 애플리케이션이 `127.0.0.1`이 아닌 `0.0.0.0`으로 리슨해야 외부 Pod의 요청을 받을 수 있습니다.

> [!WARNING]
> 가장 흔한 실수 중 하나는 `spec.ports[].port`와 `targetPort`를 혼동하는 것입니다.
> - `port`: **Service 자체**가 노출하는 포트 (클라이언트가 호출)
> - `targetPort`: **백엔드 Pod 컨테이너**가 실제로 열고 있는 포트

---

## 요약

- Kubernetes 네트워크 모델에서 모든 Pod는 고유 IP를 가지며 NAT 없이 서로 통신합니다.
- **Service**는 임시적인 Pod IP 집합에 고정 **ClusterIP**, **DNS 이름**, 그리고 부하 분산을 제공합니다.
- `EndpointSlice`가 Ready Pod 목록을 유지하고, `kube-proxy`가 노드별 포워딩 규칙을 관리합니다.
- 주요 타입은 `ClusterIP`(내부), `NodePort`(노드 포트), `LoadBalancer`(외부 LB), `ExternalName`(외부 CNAME)이며, DNS로 개별 Pod IP를 얻는 **Headless Service**(`clusterIP: None`)도 널리 쓰입니다.

---

## 연습문제

1. `echo-app` Deployment에 `app: echo` 대신 잘못된 셀렉터(`app: wrong`)를 가진 Service를 만들고, `kubectl get endpointslices` 결과가 어떻게 나오는지 확인한 뒤 올바르게 수정하세요.
2. 다른 네임스페이스(`client-ns`)를 생성하고, 그 안에서 임시 `curl` Pod를 띄워 FQDN(`http://echo-svc.default.svc.cluster.local:8080`)으로 통신을 확인하세요.
3. `echo-nodeport` Service를 `nodePort: 30080`으로 배포하고 `kubectl describe svc echo-nodeport`로 `IP`, `Port`, `TargetPort`, `NodePort`, `Endpoints` 값을 비교해 보세요.
4. `clusterIP: None`을 설정한 Headless Service를 만들고 `nslookup` 명령으로 DNS 응답이 일반 `ClusterIP` Service와 어떻게 다른지 비교하세요.

---

[◀ 이전: 4장. ReplicaSet과 Deployment](ch04-ReplicaSet과Deployment.md) | [📖 목차](00-목차.md) | [다음: 6장. ConfigMap과 Secret ▶](ch06-ConfigMap과Secret.md)
