# 3장. Pod와 kubectl 기본기

[◀ 이전: 2장. 아키텍처와 로컬 클러스터 구축](ch02-아키텍처와로컬클러스터구축.md) | [📖 목차](00-목차.md) | [다음: 4장. ReplicaSet과 Deployment ▶](ch04-ReplicaSet과Deployment.md)

---

## 3.1 왜 컨테이너가 아니라 Pod인가?

Docker에 익숙한 개발자들이 Kubernetes를 처음 접할 때 가장 먼저 갖는 의문은 “컨테이너를 직접 배포하지 않고 왜 굳이 **Pod**라는 한 겹을 더 두는가?”입니다.

**Pod(파드)**는 Kubernetes에서 생성하고 배포할 수 있는 **가장 작은 실행 단위**입니다. 하나 이상의 컨테이너를 하나로 묶어 **같은 노드**에서 실행하며, 다음 자원을 **함께 공유**합니다.

- **네트워크 네임스페이스**: Pod 안의 모든 컨테이너는 **동일한 IP 주소와 포트 공간**을 공유합니다. 즉, 서로 `localhost:<포트>`로 통신할 수 있습니다.
- **스토리지 볼륨**: Pod에 정의된 볼륨(예: `emptyDir`)을 여러 컨테이너가 함께 마운트해 파일을 주고받을 수 있습니다.
- **생명주기(Lifecycle)**: 같은 Pod 안의 컨테이너는 항상 **함께 스케줄링되고 함께 종료**됩니다.

```text
+---------------- Pod (IP: 10.244.1.15) ----------------+
|                                                       |
|  +----------------------+   +----------------------+  |
|  |   메인 컨테이너 (app)  |   |  사이드카 (log-agent) |  |
|  |   포트: 8080          |   |  로그 수집·전송        |  |
|  +----------+-----------+   +-----------+----------+  |
|             |       localhost 통신       |             |
|             +-----------[ 공유 볼륨 ]----+             |
|                       (/var/log/app)                  |
+-------------------------------------------------------+
```

> [!NOTE]
> 대부분의 워크로드는 **“1 Pod = 1 Container”**가 기본입니다. 메인 애플리케이션과 반드시 생명주기·네트워크·볼륨을 공유해야 하는 보조 프로세스(프록시, 로그 수집기, 설정 동기화 에이전트 등)가 있을 때만 **멀티 컨테이너 Pod**를 사용합니다.

---

## 3.2 Kubernetes YAML 매니페스트의 4대 필수 필드

모든 Kubernetes 오브젝트 매니페스트는 아래 4개의 최상위 필드를 가집니다.

| 필드 | 의미 | 예시 |
| --- | --- | --- |
| **`apiVersion`** | 리소스가 속한 API 그룹과 버전 | `v1` (Pod, Service), `apps/v1` (Deployment) |
| **`kind`** | 생성할 오브젝트 종류 | `Pod`, `Deployment`, `Service`, `Namespace` |
| **`metadata`** | 이름, 네임스페이스, 라벨, 어노테이션 등 식별 정보 | `name: web-pod`, `labels: { app: web }` |
| **`spec`** | 사용자가 원하는 상태(Desired State) 정의 | 실행할 컨테이너 이미지, 포트, 환경변수, 볼륨 |

*(클러스터에서 조회할 때는 Kubernetes가 채워 주는 `status` 필드가 추가로 보입니다.)*

### 첫 번째 Pod 매니페스트 작성 및 실행

`nginx-pod.yaml` 파일을 작성합니다.

```yaml
# nginx-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: web
    env: dev
  annotations:
    owner: "platform-team"
    description: "실습용 기본 Nginx Pod"
spec:
  containers:
    - name: nginx
      image: nginx:1.27-alpine
      ports:
        - name: http
          containerPort: 80
      resources:
        requests:
          cpu: "50m"
          memory: "64Mi"
        limits:
          cpu: "200m"
          memory: "128Mi"
```

클러스터에 적용하고 상태를 확인해 봅시다.

```bash
kubectl apply -f nginx-pod.yaml
kubectl get pods -o wide
```

예상 출력:

```text
pod/nginx-pod created
NAME        READY   STATUS    RESTARTS   AGE   IP           NODE              NOMINATED NODE
nginx-pod   1/1     Running   0          12s   10.244.1.5   k8s-lab-worker    <none>
```

> [!TIP]
> 매니페스트를 작성하다가 어떤 필드가 있는지 헷갈릴 때는 인터넷을 검색하기 전에 `kubectl explain` 명령을 써 보세요. 현재 클러스터 버전 기준의 정확한 스키마가 바로 출력됩니다.
>
> ```bash
> kubectl explain pod.spec.containers --recursive | head -n 30
> ```

---

## 3.3 네임스페이스(Namespace), 라벨(Label), 어노테이션(Annotation)

### 네임스페이스(Namespace)

네임스페이스는 하나의 물리 클러스터 안에서 **팀, 프로젝트, 환경(dev/staging/prod)별로 리소스를 논리적으로 격리**하는 공간입니다.

- 기본으로 제공되는 네임스페이스: `default`, `kube-system`(핵심 시스템), `kube-public`, `kube-node-lease`
- 리소스 이름은 **네임스페이스 안에서 고유**하면 됩니다(서로 다른 네임스페이스에 같은 이름의 `Pod`나 `Service` 생성 가능).
- 단, `Node`, `Namespace`, `PersistentVolume`, `ClusterRole` 같은 클러스터 범위(Cluster-scoped) 리소스는 네임스페이스에 속하지 않습니다.

```yaml
# lab-ns.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: lab
  labels:
    purpose: training
```

```bash
kubectl apply -f lab-ns.yaml

# 특정 네임스페이스에 Pod 생성
kubectl apply -n lab -f nginx-pod.yaml

# 현재 컨텍스트의 기본 네임스페이스를 lab으로 변경 (매번 -n 생략 가능)
kubectl config set-context --current --namespace=lab

# 다시 default로 되돌리기
kubectl config set-context --current --namespace=default
```

### 라벨(Label)과 셀렉터(Selector)

**라벨**은 오브젝트에 붙이는 `key: value` 형태의 태그입니다. Kubernetes에서 `Service`, `Deployment`, `NetworkPolicy` 등이 대상을 연결할 때 IP가 아니라 **라벨 셀렉터**를 사용하므로 매우 중요합니다.

```bash
# 라벨 기준으로 Pod 조회
kubectl get pods -l app=web
kubectl get pods -l 'env in (dev, staging)'

# 모든 라벨 컬럼 출력
kubectl get pods --show-labels

# 실행 중인 Pod에 라벨 추가/수정/삭제
kubectl label pod nginx-pod tier=frontend
kubectl label pod nginx-pod tier=edge --overwrite
kubectl label pod nginx-pod tier-
```

### 어노테이션(Annotation)

**어노테이션**도 `key: value` 형태이지만 **검색·선택(Selector)에 사용하지 않고** 부가 메타데이터를 기록하는 용도입니다(예: 담당 팀, Git 커밋 해시, Ingress 설정 옵션, 배포 도구 메모).

---

## 3.4 멀티 컨테이너 Pod: Init Container와 Sidecar Container

실무에서는 메인 컨테이너 하나만으로 부족할 때 `initContainers`를 활용합니다. 특히 **Kubernetes 1.29부터 기본 활성화된 네이티브 사이드카(Native Sidecar)** 패턴을 이해해 두면 매우 유용합니다.

| 종류 | 정의 위치 | 동작 방식 | 대표 용도 |
| --- | --- | --- | --- |
| **일반 Init Container** | `spec.initContainers` (`restartPolicy` 기본) | 메인 컨테이너 **시작 전에 순서대로 실행**되고 성공 종료해야 다음 단계 진행 | DB 준비 대기, 초기 설정 파일 생성, 마이그레이션 점검 |
| **네이티브 Sidecar (K8s 1.29+)** | `spec.initContainers` + `restartPolicy: Always` | 메인 컨테이너보다 **먼저 시작**해 **Pod 종료 시점까지 함께 유지** | Envoy 프록시, 로그/메트릭 에이전트, Secret 갱신기 |
| **일반 Sidecar** | `spec.containers` | 메인 컨테이너와 **동시에 시작** (기동 순서 보장 없음) | 단순 보조 프로세스 |

```yaml
# multi-container-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-with-sidecar
  labels:
    app: web-demo
spec:
  initContainers:
    # 1) 일반 Init Container: 시작 파일 준비 후 종료
    - name: init-html
      image: busybox:1.36
      command:
        - sh
        - -c
        - 'echo "<h1>Hello from Init Container</h1>" > /work-dir/index.html'
      volumeMounts:
        - name: html
          mountPath: /work-dir

    # 2) 네이티브 Sidecar (Kubernetes 1.29+): Pod가 끝날 때까지 함께 실행
    - name: log-watcher
      image: busybox:1.36
      restartPolicy: Always
      command:
        - sh
        - -c
        - 'while true; do date; sleep 30; done'

  containers:
    - name: nginx
      image: nginx:1.27-alpine
      ports:
        - containerPort: 80
      volumeMounts:
        - name: html
          mountPath: /usr/share/nginx/html

  volumes:
    - name: html
      emptyDir: {}
```

적용 후 컨테이너별 로그를 확인해 봅시다.

```bash
kubectl apply -f multi-container-pod.yaml
kubectl get pod web-with-sidecar

# Init 컨테이너 로그 확인
kubectl logs web-with-sidecar -c init-html

# Sidecar 컨테이너 로그 확인
kubectl logs web-with-sidecar -c log-watcher

# 메인 컨테이너 로그 확인
kubectl logs web-with-sidecar -c nginx
```

예상 출력:

```text
NAME               READY   STATUS    RESTARTS   AGE
web-with-sidecar   2/2     Running   0          15s
```

`READY` 컬럼이 `2/2`인 이유는 네이티브 사이드카(`log-watcher`)와 메인 컨테이너(`nginx`) 2개가 모두 실행 중이기 때문입니다.

---

## 3.5 Pod 생명주기(Lifecycle)와 상태 이해

장애를 빠르게 진단하려면 Pod의 `Phase`와 컨테이너 `State`를 정확히 구분할 수 있어야 합니다.

### Pod Phase

| Phase | 의미 | 흔한 원인 |
| --- | --- | --- |
| **`Pending`** | 클러스터에 수락되었지만 아직 모든 컨테이너가 실행되지 않음 | 노드 자원 부족, 스케줄링 조건 불일치, 이미지 다운로드 중 |
| **`Running`** | 노드에 바인딩되었고 하나 이상의 컨테이너가 생성됨 | 정상 실행 중(단, `READY`가 `0/1`이면 아직 트래픽 준비 안 됨) |
| **`Succeeded`** | 모든 컨테이너가 정상 종료(`exit 0`)됨 | `Job` / 일회성 배치 완료 |
| **`Failed`** | 모든 컨테이너가 종료되었고 하나 이상이 비정상 종료 | 애플리케이션 에러, OOMKilled |
| **`Unknown`** | 노드와의 통신 단절로 Pod 상태를 알 수 없음 | `kubelet` 중단, 네트워크 장애 |

### 컨테이너 상태(State)

- **`Waiting`**: 이미지 풀(`ContainerCreating`, `ImagePullBackOff`), 반복 크래시 대기(`CrashLoopBackOff`)
- **`Running`**: 프로세스 정상 실행 중
- **`Terminated`**: 종료 코드(`exitCode`)와 함께 실행 종료(예: `137`은 `SIGKILL`/OOMKilled, `143`은 `SIGTERM`)

---

## 3.6 매일 쓰는 `kubectl` 핵심 명령어

실무에서 하루에도 수십 번 사용하는 핵심 `kubectl` 명령을 목적별로 익혀 봅시다.

### 조회 및 상세 확인

```bash
kubectl get pods                         # 기본 목록
kubectl get pods -A                      # 모든 네임스페이스 조회
kubectl get pods -o wide                 # IP, 노드 정보 포함
kubectl get pod nginx-pod -o yaml        # 실제 저장된 전체 YAML 출력
kubectl describe pod nginx-pod           # 이벤트, 볼륨, 상태 상세 확인 (디버깅 1순위)
kubectl get events --sort-by=.lastTimestamp  # 최근 클러스터 이벤트 시간순 확인
```

### 로그, 접속, 포트 포워딩, 파일 복사

```bash
# 실시간 로그 스트리밍 (-f), 최근 50줄 (--tail), 이전 크래시 로그 (-p)
kubectl logs -f --tail=50 nginx-pod
kubectl logs -p nginx-pod

# 컨테이너 내부 셸 접속
kubectl exec -it nginx-pod -- sh

# 로컬 PC 포트를 Pod 포트로 임시 연결 (Service 없이 빠른 확인용)
kubectl port-forward pod/nginx-pod 8080:80
# 브라우저 또는 다른 터미널에서: curl http://localhost:8080

# 로컬 <-> 컨테이너 파일 복사
kubectl cp ./local.txt nginx-pod:/tmp/local.txt
```

### 생성, 수정, 삭제

```bash
# 선언형 적용 (생성 및 업데이트)
kubectl apply -f nginx-pod.yaml

# 변경 예정 사항 미리보기 (실제 반영 X)
kubectl diff -f nginx-pod.yaml

# 빠른 명령형 테스트용 Pod (종료 시 자동 삭제)
kubectl run curl-test --rm -it --image=curlimages/curl:8.10.1 -- sh

# 리소스 삭제
kubectl delete -f nginx-pod.yaml
kubectl delete pod nginx-pod
```

> [!TIP]
> Linux/macOS 환경에서는 셸 자동 완성과 짧은 별칭(`alias k=kubectl`)을 설정하면 작업 속도가 비약적으로 빨라집니다.
>
> ```bash
> source <(kubectl completion bash)   # 또는 zsh
> alias k=kubectl
> complete -o default -F __start_kubectl k
> ```

---

## 3.7 모범 사례와 흔한 실수

### 모범 사례
- **단독 Pod 대신 상위 컨트롤러를 사용하세요.** 이 장에서는 Pod 자체의 구조를 배우기 위해 직접 생성했지만, 실제 서비스에서는 노드가 죽으면 복구되지 않는 단독 Pod를 쓰지 않고 `Deployment`(4장)나 `StatefulSet`(8장)으로 관리합니다.
- **일관된 라벨 규칙을 팀 표준으로 정하세요.** Kubernetes 권장 라벨(`app.kubernetes.io/name`, `app.kubernetes.io/version`, `app.kubernetes.io/part-of`)을 사용하면 Helm, Kustomize, 모니터링 도구와 자연스럽게 연동됩니다.
- **컨테이너 이미지 태그를 명시하고 `requests`/`limits`를 기본으로 작성하세요.**

### 흔한 실수(Pitfalls)
1. **Pod의 `spec.containers[*].image` 외 대부분 필드는 불변(Immutable)입니다.** 포트나 볼륨, 환경변수를 수정하고 `kubectl apply`를 실행하면 거부될 수 있습니다. 단독 Pod는 삭제 후 재생성해야 하며, 실무에서는 `Deployment`가 새 Pod로 교체해 줍니다.
2. **`kubectl port-forward`를 운영 노출 수단으로 오해하는 경우**: `port-forward`는 개발자 로컬 디버깅용 터널일 뿐이며, 터미널을 닫으면 즉시 끊깁니다.
3. **잘못된 네임스페이스에서 조회하고 “Pod가 사라졌다”고 당황하는 경우**: `kubectl get pods`는 현재 컨텍스트의 기본 네임스페이스만 보여 줍니다. 보이지 않으면 `-A` 옵션을 붙여 확인하세요.

---

## 요약

- **Pod**는 Kubernetes의 최소 배포 단위로, 내부 컨테이너들이 **네트워크(IP/포트), 볼륨, 생명주기**를 공유합니다.
- 모든 매니페스트는 **`apiVersion`, `kind`, `metadata`, `spec`** 4대 필드로 구성되며, `kubectl explain`으로 스키마를 즉시 확인할 수 있습니다.
- **네임스페이스**로 리소스를 논리적으로 격리하고, **라벨/셀렉터**로 리소스 간 연결 관계를 정의합니다.
- **`initContainers`**는 초기화 작업뿐 아니라 Kubernetes 1.29+의 `restartPolicy: Always` 설정으로 **네이티브 사이드카**를 구현하는 데도 쓰입니다.
- 디버깅의 기본 루틴은 **`get` → `describe` → `logs` → `exec` / `port-forward`** 순서입니다.

---

## 연습문제

1. **Pod 생성 및 확인**: `lab` 네임스페이스에 `app: hello`, `env: practice` 라벨을 가진 `nginx:1.27-alpine` Pod(`hello-pod`)를 작성하고 배포한 뒤, `kubectl get pods -n lab -l app=hello -o wide`로 IP와 배치된 노드를 확인하세요.
2. **포트 포워딩 검증**: `kubectl port-forward -n lab pod/hello-pod 8081:80`을 실행한 상태에서 다른 터미널로 `curl -I http://localhost:8081`을 호출해 HTTP `200 OK` 응답을 확인하세요.
3. **멀티 컨테이너 공유 볼륨**: `multi-container-pod.yaml`을 수정해 `init-html` 컨테이너가 현재 시간(`date`)과 호스트 이름(`hostname`)을 `/work-dir/index.html`에 기록하도록 바꾸고, `port-forward`로 결과를 확인해 보세요.
4. **불변성 실험**: 실행 중인 `hello-pod`의 `containerPort`나 `env`를 변경하고 `kubectl apply`를 실행했을 때 어떤 오류 메시지가 나오는지 직접 관찰하고, 단독 Pod 대신 상위 컨트롤러가 필요한 이유를 한 줄로 정리해 보세요.

---

[◀ 이전: 2장. 아키텍처와 로컬 클러스터 구축](ch02-아키텍처와로컬클러스터구축.md) | [📖 목차](00-목차.md) | [다음: 4장. ReplicaSet과 Deployment ▶](ch04-ReplicaSet과Deployment.md)
