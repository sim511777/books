# 4장. ReplicaSet과 Deployment

[◀ 이전: 3장. Pod와 kubectl 기본기](ch03-Pod와kubectl기본기.md) | [📖 목차](00-목차.md) | [다음: 5장. Service와 네트워킹 기초 ▶](ch05-Service와네트워킹기초.md)

---

3장에서 다룬 Pod는 Kubernetes에서 배포할 수 있는 가장 작은 단위이지만, 실무에서 Pod를 단독으로 생성해 운영하는 경우는 거의 없습니다. 노드에 장애가 발생하거나 Pod가 예기치 않게 종료되면, 단독 Pod는 자동으로 다시 생성되지 않기 때문입니다. 또한 트래픽 증가에 따라 인스턴스 수를 늘리거나, 새 버전을 무중단으로 배포하는 작업 역시 Pod만으로는 해결할 수 없습니다.

이 장에서는 이러한 문제를 해결하는 핵심 워크로드 컨트롤러인 **ReplicaSet**과 **Deployment**의 내부 동작 원리와 실전 활용법을 학습합니다.

---

## 4.1 컨트롤러 패턴과 선언적 관리

Kubernetes의 핵심 설계 철학 중 하나는 **조정 루프(Reconciliation Loop)**입니다. 사용자가 `YAML` 매니페스트로 "원하는 상태(Desired State)"를 선언하면, 컨트롤러는 클러스터의 "현재 상태(Current State)"를 지속적으로 관찰하고 두 상태가 일치하도록 실제 리소스를 생성·수정·삭제합니다.

```mermaid
flowchart LR
    A["사용자 (Desired State)"] -->|kubectl apply| B["kube-apiserver"]
    B --> C["etcd"]
    D["Controller Manager"] -->|1. 감시(Watch)| B
    D -->|2. 차이 계산(Diff)| D
    D -->|3. 조정(Reconcile)| B
    B --> E["Pod 생성 / 삭제 / 갱신"]
```

ReplicaSet과 Deployment는 모두 `kube-controller-manager` 내부에서 실행되는 컨트롤러가 관리합니다.

| 리소스 | API 그룹/버전 | 주요 역할 | 실무 직접 사용 여부 |
| :--- | :--- | :--- | :--- |
| **Pod** | `v1` | 컨테이너 실행의 최소 단위 | 디버깅·테스트 외 직접 사용 지양 |
| **ReplicaSet** | `apps/v1` | 지정된 개수의 동일한 Pod 유지 | 보통 Deployment가 간접 생성·관리 |
| **Deployment** | `apps/v1` | ReplicaSet 관리, 무중단 배포·롤백 | **무상태(Stateless) 앱의 표준** |

---

## 4.2 ReplicaSet: 지정된 개수의 Pod 유지

**ReplicaSet**은 특정 레이블 셀렉터(`spec.selector`)와 일치하는 Pod의 개수(`spec.replicas`)가 항상 지정된 수로 유지되도록 보장합니다.

### ReplicaSet 매니페스트 구조

```yaml
# web-rs.yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: web-rs
  labels:
    app: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
      tier: frontend
  template:
    metadata:
      labels:
        app: web
        tier: frontend
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
```

`spec.selector.matchLabels`에 정의한 레이블은 반드시 `spec.template.metadata.labels`에 모두 포함되어야 합니다. 일치하지 않으면 `kube-apiserver`가 생성 요청 자체를 거부합니다.

> [!NOTE]
> ReplicaSet은 `metadata.ownerReferences` 필드를 통해 자신이 생성한 Pod의 소유권을 기록합니다. 반면, 레이블만 우연히 일치하는 기존 단독 Pod가 클러스터에 이미 실행 중이라면, ReplicaSet은 그 Pod까지 자신의 관리 대상 개수에 포함시킵니다. 이 때문에 서로 다른 컨트롤러가 동일한 레이블 셀렉터를 공유하지 않도록 설계해야 합니다.

### ReplicaSet 생성과 자가 치유(Self-Healing) 확인

```bash
kubectl apply -f web-rs.yaml
kubectl get replicasets
kubectl get pods -l app=web --show-labels
```

실행 결과 예시:

```text
replicaset.apps/web-rs created

NAME     DESIRED   CURRENT   READY   AGE
web-rs   3         3         3       12s

NAME           READY   STATUS    RESTARTS   AGE   LABELS
web-rs-4kq9m   1/1     Running   0          12s   app=web,tier=frontend
web-rs-8tz2p   1/1     Running   0          12s   app=web,tier=frontend
web-rs-n7x4v   1/1     Running   0          12s   app=web,tier=frontend
```

이제 Pod 하나를 강제로 삭제해 보겠습니다.

```bash
kubectl delete pod web-rs-4kq9m
kubectl get pods -l app=web
```

```text
pod "web-rs-4kq9m" deleted

NAME           READY   STATUS              RESTARTS   AGE
web-rs-8tz2p   1/1     Running             0          45s
web-rs-n7x4v   1/1     Running             0          45s
web-rs-r5c1w   0/1     ContainerCreating   0          2s
```

기존 Pod가 삭제되자마자 ReplicaSet 컨트롤러가 현재 상태(`CURRENT: 2`)와 원하는 상태(`DESIRED: 3`)의 차이를 감지해 새 Pod(`web-rs-r5c1w`)를 즉시 생성합니다.

### 왜 ReplicaSet만으로 부족한가?

ReplicaSet의 템플릿(`spec.template.spec.containers[0].image`)을 수정해도 **이미 실행 중인 기존 Pod의 이미지는 교체되지 않습니다.** ReplicaSet은 오직 "Pod 개수 유지"만 책임지기 때문입니다. 따라서 애플리케이션 버전을 업그레이드하거나 설정을 변경하고 이전 버전으로 롤백하려면 상위 추상화 리소스인 **Deployment**가 필요합니다.

실습이 끝난 단독 ReplicaSet은 정리해 둡니다.

```bash
kubectl delete -f web-rs.yaml
```

---

## 4.3 Deployment: 선언적 애플리케이션 배포

**Deployment**는 ReplicaSet을 소유하고 제어하면서 다음 기능을 제공합니다.

- **선언적 업데이트**: 이미지 태그나 환경 변수를 변경하면 새 ReplicaSet을 생성해 점진적으로 Pod를 교체합니다.
- **배포 전략 제어**: `RollingUpdate`(무중단 순차 교체)와 `Recreate`(일괄 재생성)를 지원합니다.
- **리비전 이력과 롤백**: 이전 ReplicaSet을 `revisionHistoryLimit` 개수만큼 보관해 문제 발생 시 즉시 이전 버전으로 되돌릴 수 있습니다.
- **배포 일시정지/재개**: 여러 변경 사항을 한 번에 묶어 적용할 때 유용합니다.

```mermaid
flowchart TD
    D["Deployment: web-deploy"]
    RS1["ReplicaSet v1 (replicas: 0)"]
    RS2["ReplicaSet v2 (replicas: 3)"]
    P1["Pod v2-a"]
    P2["Pod v2-b"]
    P3["Pod v2-c"]
    D --> RS1
    D --> RS2
    RS2 --> P1
    RS2 --> P2
    RS2 --> P3
```

### 실전 Deployment 매니페스트 작성

Kubernetes 1.30+ 환경의 실무에서 권장하는 기본 속성을 포함한 Deployment 예시입니다.

```yaml
# web-deploy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deploy
  labels:
    app: web
    version: v1
spec:
  replicas: 4
  revisionHistoryLimit: 5
  progressDeadlineSeconds: 300
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
        version: v1
    spec:
      containers:
        - name: nginx
          image: nginx:1.26-alpine
          ports:
            - name: http
              containerPort: 80
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 200m
              memory: 128Mi
          readinessProbe:
            httpGet:
              path: /
              port: http
            initialDelaySeconds: 2
            periodSeconds: 5
```

> [!TIP]
> `spec.selector.matchLabels`는 Deployment가 생성된 이후 **변경할 수 없는(immutable)** 필드입니다. 반면 `spec.template.metadata.labels`에는 `version: v1`처럼 릴리스마다 바뀌는 레이블을 추가할 수 있습니다(단, `selector`에 포함된 레이블은 반드시 유지).

Deployment를 적용하고 생성된 리소스를 확인합니다.

```bash
kubectl apply -f web-deploy.yaml
kubectl get deployment,rs,pod -l app=web
```

출력 예시:

```text
NAME                         READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/web-deploy   4/4     4            4           20s

NAME                                    DESIRED   CURRENT   READY   AGE
replicaset.apps/web-deploy-6b9d7f8c5    4         4         4       20s

NAME                              READY   STATUS    RESTARTS   AGE
pod/web-deploy-6b9d7f8c5-2k8lm    1/1     Running   0          20s
pod/web-deploy-6b9d7f8c5-9x4qp    1/1     Running   0          20s
pod/web-deploy-6b9d7f8c5-d7w2n    1/1     Running   0          20s
pod/web-deploy-6b9d7f8c5-t5j8r    1/1     Running   0          20s
```

ReplicaSet 이름 뒤의 해시(`6b9d7f8c5`)는 `spec.template` 내용으로 계산된 `pod-template-hash` 값입니다.

---

## 4.4 배포 전략 심화: RollingUpdate vs Recreate

Deployment는 `spec.strategy.type`으로 두 가지 전략을 제공합니다.

| 항목 | `RollingUpdate` (기본값) | `Recreate` |
| :--- | :--- | :--- |
| 동작 방식 | 구버전과 신버전을 점진적으로 교체 | 기존 Pod를 모두 종료한 뒤 신버전 생성 |
| 다운타임 | 없음 (Readiness Probe 설정 시) | 발생함 |
| 리소스 여유분 | `maxSurge`만큼 추가 노드 자원 필요 | 추가 자원 불필요 |
| 적합한 워크로드 | 일반적인 웹/API 서버 | 구버전과 신버전이 공존하면 안 되는 앱 |

### `maxSurge`와 `maxUnavailable` 이해하기

`replicas: 4`일 때 두 값은 정수 또는 백분율(`25%` 등)로 지정할 수 있습니다.

- **`maxSurge`**: 업데이트 중 원하는 개수(`replicas`)를 **초과**할 수 있는 최대 Pod 수.
  - 예: `replicas: 4`, `maxSurge: 1` → 최대 5개까지 Pod가 동시에 존재 가능.
- **`maxUnavailable`**: 업데이트 중 **사용 불가능**해도 허용되는 최대 Pod 수.
  - 예: `replicas: 4`, `maxUnavailable: 1` → 최소 3개는 항상 가용 상태 유지.

```yaml
# 트래픽 손실을 최소화하고 싶은 프로덕션 설정 예시
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 25%
    maxUnavailable: 0
```

> [!WARNING]
> `maxSurge`와 `maxUnavailable`을 **동시에 `0`으로 설정할 수 없습니다.** Pod를 새로 추가할 수도 없고 기존 Pod를 내릴 수도 없어 롤아웃 자체가 불가능하기 때문입니다.

---

## 4.5 롤아웃, 스케일링, 롤백 실습

### 1. 이미지 업데이트와 롤아웃 추적

```bash
kubectl set image deployment/web-deploy nginx=nginx:1.27-alpine
kubectl rollout status deployment/web-deploy
```

실행 결과 예시:

```text
deployment.apps/web-deploy image updated
Waiting for deployment "web-deploy" rollout to finish: 1 out of 4 new replicas have been updated...
Waiting for deployment "web-deploy" rollout to finish: 2 out of 4 new replicas have been updated...
Waiting for deployment "web-deploy" rollout to finish: 3 out of 4 new replicas have been updated...
Waiting for deployment "web-deploy" rollout to finish: 1 old replicas are pending termination...
deployment "web-deploy" successfully rolled out
```

업데이트 후 ReplicaSet 목록을 확인하면 구버전 ReplicaSet의 `DESIRED`가 `0`으로 남아 있고, 신버전 ReplicaSet이 `4`를 담당하는 것을 볼 수 있습니다.

```bash
kubectl get rs -l app=web
```

```text
NAME                   DESIRED   CURRENT   READY   AGE
web-deploy-6b9d7f8c5   0         0         0       3m
web-deploy-7f4c9b2d1   4         4         4       40s
```

### 2. 배포 이력 확인과 변경 사유 기록

`kubectl rollout history`로 리비전 목록을 확인합니다.

```bash
kubectl annotate deployment/web-deploy kubernetes.io/change-cause="nginx 1.27-alpine 보안 패치" --overwrite
kubectl rollout history deployment/web-deploy
```

```text
deployment.apps/web-deploy
REVISION  CHANGE-CAUSE
1         <none>
2         nginx 1.27-alpine 보안 패치
```

특정 리비전의 상세 템플릿은 `--revision` 옵션으로 확인합니다.

```bash
kubectl rollout history deployment/web-deploy --revision=2
```

### 3. 롤백(Rollback)

존재하지 않는 이미지 태그를 배포해 장애 상황을 시뮬레이션해 보겠습니다.

```bash
kubectl set image deployment/web-deploy nginx=nginx:1.99-broken
kubectl rollout status deployment/web-deploy --timeout=30s
```

새 Pod가 `ImagePullBackOff` 상태에 빠지지만, `maxUnavailable: 1` 설정 덕분에 기존 정상 Pod 3개는 계속 서비스를 유지합니다. 이제 직전 정상 리비전으로 즉시 롤백합니다.

```bash
kubectl rollout undo deployment/web-deploy
kubectl rollout status deployment/web-deploy
```

특정 리비전으로 되돌리려면 `--to-revision`을 사용합니다.

```bash
kubectl rollout undo deployment/web-deploy --to-revision=1
```

### 4. 수동 스케일링과 배포 일시정지/재개

```bash
# 복제본 수를 6개로 즉시 확장
kubectl scale deployment/web-deploy --replicas=6

# 여러 변경 사항을 한 번의 롤아웃으로 묶어 적용
kubectl rollout pause deployment/web-deploy
kubectl set image deployment/web-deploy nginx=nginx:1.27-alpine
kubectl set resources deployment/web-deploy -c=nginx --requests=cpu=100m,memory=128Mi
kubectl rollout resume deployment/web-deploy
```

### 5. 무중단 재시작(Restart)

ConfigMap이나 Secret 변경 후 Pod를 새로 띄워야 할 때, 매니페스트 수정 없이도 다음 명령으로 안전하게 롤링 재시작할 수 있습니다.

```bash
kubectl rollout restart deployment/web-deploy
```

내부적으로는 `spec.template.metadata.annotations`에 `kubectl.kubernetes.io/restartedAt` 타임스탬프를 기록하여 템플릿 변경을 유발합니다.

---

## 4.6 자주 발생하는 실수와 모범 사례

1. **`:latest` 이미지 태그 사용 금지**: 태그가 같으면 롤아웃이 트리거되지 않거나 노드마다 서로 다른 이미지가 실행될 수 있습니다. `nginx:1.27.3-alpine`처럼 명시적 버전이나 이미지 다이제스트(`@sha256:...`)를 사용하세요.
2. **Git 선언적 파일과 `kubectl set image` 혼용 주의**: 명령형 명령으로 이미지를 변경한 뒤 예전 YAML 파일을 다시 `kubectl apply`하면 이미지가 구버전으로 되돌아갑니다. 운영 환경에서는 YAML 파일(또는 GitOps 저장소)을 단일 진실 공급원(Single Source of Truth)으로 유지하세요.
3. **`revisionHistoryLimit` 적절히 설정**: 기본값은 `10`입니다. 너무 크게 두면 etcd에 오래된 ReplicaSet 메타데이터가 누적되고, `0`으로 두면 롤백이 불가능합니다. 보통 `5`~`10`을 권장합니다.
4. **Readiness Probe 필수 구성**: Readiness Probe가 없으면 컨테이너가 시작되자마자(애플리케이션 초기화 전) 롤링 업데이트가 성공으로 간주되어 트래픽 오류가 발생합니다.

---

## 요약

- Kubernetes 컨트롤러는 **조정 루프**를 통해 현재 상태를 원하는 상태로 지속적으로 맞춥니다.
- **ReplicaSet**은 레이블 셀렉터 기반으로 지정된 개수의 Pod를 유지하고 자가 치유를 제공합니다.
- **Deployment**는 ReplicaSet을 추상화하여 선언적 업데이트, `RollingUpdate`/`Recreate` 전략, 리비전 이력 관리, 즉시 롤백을 지원합니다.
- `maxSurge`와 `maxUnavailable` 조합으로 배포 속도와 가용성 사이의 균형을 제어할 수 있습니다.
- `kubectl rollout status`, `history`, `undo`, `restart`, `pause/resume` 명령으로 배포 수명주기를 안전하게 운영할 수 있습니다.

---

## 연습문제

1. `replicas: 3`, 이미지 `nginx:1.26-alpine`, `maxSurge: 1`, `maxUnavailable: 0`을 사용하는 `my-api` Deployment 매니페스트를 작성하고 배포하세요.
2. `my-api`의 이미지를 `nginx:1.27-alpine`으로 업데이트하고, `kubectl get rs`로 구버전과 신버전 ReplicaSet이 어떻게 전환되는지 확인하세요.
3. `my-api`의 이미지를 잘못된 태그(`nginx:does-not-exist`)로 변경한 뒤 기존 서비스가 완전히 중단되지 않음을 `kubectl get pods`로 확인하고, `kubectl rollout undo`로 복구하세요.
4. `kubectl rollout pause`와 `resume`을 사용해 이미지 버전과 `cpu/memory` 리소스 요청값을 **단 한 번의 리비전**으로 함께 변경해 보세요.

---

[◀ 이전: 3장. Pod와 kubectl 기본기](ch03-Pod와kubectl기본기.md) | [📖 목차](00-목차.md) | [다음: 5장. Service와 네트워킹 기초 ▶](ch05-Service와네트워킹기초.md)
