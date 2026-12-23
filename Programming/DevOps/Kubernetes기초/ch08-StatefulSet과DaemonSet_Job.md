# 8장. StatefulSet과 DaemonSet, Job

[◀ 이전: 7장. 스토리지와 PV/PVC](ch07-스토리지와PV_PVC.md) | [📖 목차](00-목차.md) | [다음: 9장. Ingress와 Gateway API ▶](ch09-Ingress와GatewayAPI.md)

---

4장에서 배운 **Deployment**는 무상태(Stateless) 웹 서버나 API 서버처럼 어느 Pod를 지우고 새로 만들어도 상관없는 워크로드에 최적화되어 있습니다. 하지만 데이터베이스, 메시지 큐, 노드 에이전트, 배치 작업은 Deployment만으로 운영하기 어렵습니다. 이 장에서는 상태가 있는 애플리케이션을 다루는 **StatefulSet**, 모든 노드에 하나씩 띄우는 **DaemonSet**, 완료까지 실행되는 배치 작업을 위한 **Job과 CronJob**의 원리와 실무 활용법을 알아봅니다.

---

## 8.1 워크로드 컨트롤러 비교

실무에서 가장 먼저 해야 할 일은 애플리케이션의 특성에 맞는 워크로드 컨트롤러를 고르는 것입니다.

| 컨트롤러 | 대표 사용 사례 | Pod 이름 규칙 | 스토리지 연결 | 종료/스케일링 특성 |
| :--- | :--- | :--- | :--- | :--- |
| **Deployment** | 웹 서버, REST API, BFF | 임의 해시 (`api-7d9f8b-x2k9p`) | 공유 PVC 또는 무상태 | 순서 무관, 병렬 처리 |
| **StatefulSet** | PostgreSQL, Redis, Kafka, ZooKeeper | 순번 고정 (`db-0`, `db-1`, `db-2`) | Pod별 전용 PVC 자동 생성 | 순차 생성·종료(기본값) |
| **DaemonSet** | Fluent Bit, Prometheus Node Exporter, CNI | 임의 해시 (`agent-k4m2p`) | 주로 hostPath / emptyDir | 노드당 1개 자동 배치 |
| **Job** | DB 마이그레이션, 일회성 리포트 생성 | 임의 해시 (`migrate-8v2q1`) | 필요 시 PVC 마운트 | 지정한 완료 수 도달 시 종료 |
| **CronJob** | 정기 백업, 야간 정산, 캐시 워밍 | Job 이름 + 타임스탬프 | 필요 시 PVC 마운트 | Cron 스케줄에 따라 Job 생성 |

---

## 8.2 StatefulSet: 상태가 있는 애플리케이션

StatefulSet은 Deployment와 달리 다음 세 가지 보장을 제공합니다.

1. **안정적이고 고유한 네트워크 식별자**: Pod 이름이 `<statefulset-name>-<ordinal>` 형식으로 부여됩니다. 예: `pg-0`, `pg-1`, `pg-2`.
2. **안정적이고 지속적인 스토리지**: `volumeClaimTemplates`를 통해 Pod마다 독립된 PVC가 생성되며, Pod가 재시작되거나 다른 노드로 옮겨져도 동일한 PVC가 다시 마운트됩니다.
3. **순서 있는 배포·스케일링·업데이트**: 기본적으로 `0 → 1 → 2` 순서로 생성하고, 축소나 삭제 시에는 `2 → 1 → 0` 역순으로 처리합니다.

### Headless Service와의 결합

StatefulSet은 각 Pod에 고유한 DNS 주소를 부여하기 위해 **Headless Service**(`clusterIP: None`)와 함께 사용합니다.

```mermaid
flowchart LR
    Client["애플리케이션 Pod"]
    HS["Headless Service\npostgres-headless\nclusterIP: None"]
    P0["postgres-0\nPVC: data-postgres-0"]
    P1["postgres-1\nPVC: data-postgres-1"]
    P2["postgres-2\nPVC: data-postgres-2"]

    Client -->|"postgres-0.postgres-headless.db.svc.cluster.local"| HS
    HS --> P0
    HS --> P1
    HS --> P2
```

### 실습: Headless Service와 PostgreSQL StatefulSet 배포

먼저 Headless Service와 StatefulSet 매니페스트를 작성합니다.

```yaml
# postgres-statefulset.yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
  namespace: default
  labels:
    app: postgres
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
    - name: postgres
      port: 5432
      targetPort: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: default
spec:
  serviceName: postgres-headless
  replicas: 3
  podManagementPolicy: OrderedReady # 기본값. 병렬 기동이 필요하면 Parallel
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      partition: 0 # 특정 인덱스 이상만 카나리 업데이트할 때 사용
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      terminationGracePeriodSeconds: 60
      containers:
        - name: postgres
          image: postgres:16.4-alpine
          ports:
            - containerPort: 5432
              name: postgres
          env:
            - name: POSTGRES_DB
              value: appdb
            - name: POSTGRES_USER
              value: appuser
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: password
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: standard
        resources:
          requests:
            storage: 10Gi
```

> [!IMPORTANT]
> PostgreSQL 컨테이너 이미지를 사용할 때는 PVC 루트 디렉터리에 생기는 `lost+found` 폴더 때문에 초기화가 실패할 수 있습니다. 위 예제처럼 `PGDATA` 환경 변수로 하위 디렉터리(`/var/lib/postgresql/data/pgdata`)를 지정하는 것이 실무 표준입니다.

Secret을 먼저 만들고 StatefulSet을 배포한 뒤 상태를 확인합니다.

```bash
kubectl create secret generic postgres-secret --from-literal=password='StrongPass!2026'
kubectl apply -f postgres-statefulset.yaml
kubectl get statefulset,pod,pvc -l app=postgres -w
```

예상 출력:

```text
NAME                        READY   AGE
statefulset.apps/postgres   3/3     72s

NAME             READY   STATUS    RESTARTS   AGE
pod/postgres-0   1/1     Running   0          72s
pod/postgres-1   1/1     Running   0          48s
pod/postgres-2   1/1     Running   0          25s

NAME                                STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
persistentvolumeclaim/data-postgres-0   Bound    pvc-8f31c2a0-...                       10Gi       RWO            standard       72s
persistentvolumeclaim/data-postgres-1   Bound    pvc-3b7e19d4-...                       10Gi       RWO            standard       48s
persistentvolumeclaim/data-postgres-2   Bound    pvc-9c44a812-...                       10Gi       RWO            standard       25s
```

### PVC 자동 보존과 정리 정책

StatefulSet을 축소(`replicas: 3 → 1`)하거나 삭제해도 생성된 PVC(`data-postgres-1`, `data-postgres-2`)는 **실수로 데이터를 잃지 않도록 자동 삭제되지 않습니다**. Kubernetes 1.27+에서 안정화(GA)된 `persistentVolumeClaimRetentionPolicy`를 사용하면 이 동작을 선언적으로 제어할 수 있습니다.

```yaml
spec:
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain  # StatefulSet 삭제 시 PVC 보존 (기본값)
    whenScaled: Delete   # 스케일 다운 시 해당 PVC 자동 삭제
```

> [!WARNING]
> 프로덕션 데이터베이스에서는 `whenDeleted: Retain`, `whenScaled: Retain`을 기본으로 두고, 불필요한 PVC는 백업 확인 후 수동으로 삭제하는 것이 안전합니다.

### 카나리 롤아웃: `rollingUpdate.partition`

`partition: 2`로 설정하고 이미지를 변경하면 **인덱스가 2 이상인 Pod(`postgres-2`)만** 먼저 업데이트됩니다. 이상이 없으면 `partition`을 `1 → 0`으로 단계적으로 낮춰 전체를 안전하게 업그레이드할 수 있습니다.

---

## 8.3 DaemonSet: 노드당 하나의 에이전트

**DaemonSet**은 클러스터의 모든 노드(또는 `nodeSelector` / `nodeAffinity`로 지정한 노드)에 정확히 하나의 Pod가 실행되도록 보장합니다. 새 노드가 추가되면 자동으로 Pod를 배치하고, 노드가 제거되면 가비지 컬렉션합니다.

대표 활용 사례는 다음과 같습니다.

- **로그 수집기**: Fluent Bit, Promtail, Vector
- **모니터링 에이전트**: Prometheus Node Exporter, Datadog Agent
- **네트워크/스토리지 데몬**: Calico, Cilium, CSI Node Plugin

### 실습: 노드 로그 수집기 DaemonSet

```yaml
# fluent-bit-daemonset.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-log-agent
  namespace: kube-system
  labels:
    app: node-log-agent
spec:
  selector:
    matchLabels:
      app: node-log-agent
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
  template:
    metadata:
      labels:
        app: node-log-agent
    spec:
      tolerations:
        # 컨트롤 플레인 노드에도 로그 수집기를 띄우기 위한 설정
        - key: node-role.kubernetes.io/control-plane
          operator: Exists
          effect: NoSchedule
      containers:
        - name: fluent-bit
          image: cr.fluentbit.io/fluent/fluent-bit:3.1
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 200m
              memory: 128Mi
          volumeMounts:
            - name: varlog
              mountPath: /var/log
              readOnly: true
            - name: container-logs
              mountPath: /var/lib/docker/containers
              readOnly: true
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
        - name: container-logs
          hostPath:
            path: /var/lib/docker/containers
```

배포 후 각 노드에 배치된 상태를 확인합니다.

```bash
kubectl apply -f fluent-bit-daemonset.yaml
kubectl get daemonset -n kube-system node-log-agent
kubectl get pods -n kube-system -l app=node-log-agent -o wide
```

예상 출력:

```text
NAME             DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
node-log-agent   3         3         3       3            3           <none>          28s
```

> [!TIP]
> DaemonSet은 `hostPath`를 읽기 전용(`readOnly: true`)으로 마운트하는 것이 원칙이며, `resources.limits`를 반드시 지정해 에이전트 장애가 노드 전체의 메모리 고갈로 번지지 않도록 해야 합니다.

---

## 8.4 Job: 완료까지 실행되는 배치 작업

Deployment나 StatefulSet은 컨테이너가 종료되면 계속 재시작합니다. 반면 **Job**은 지정한 작업이 **성공적으로 끝날 때까지** 실행하고, 완료되면 Pod를 `Completed` 상태로 유지합니다.

### 주요 필드 정리

| 필드 | 설명 | 기본값 |
| :--- | :--- | :--- |
| `completions` | 성공적으로 완료되어야 하는 Pod 수 | `1` |
| `parallelism` | 동시에 실행할 수 있는 최대 Pod 수 | `1` |
| `backoffLimit` | 실패로 간주하기 전 재시도 횟수 | `6` |
| `activeDeadlineSeconds` | Job 전체 실행 제한 시간(초) | 무제한 |
| `ttlSecondsAfterFinished` | 완료/실패 후 Job과 Pod 자동 정리 대기 시간(초) | 미설정(영구 보존) |
| `completionMode` | `NonIndexed` 또는 `Indexed`(각 Pod에 `JOB_COMPLETION_INDEX` 주입) | `NonIndexed` |

### 실습: Indexed 병렬 Job 실행

예를 들어 0~4번 샤드(총 5개) 데이터를 병렬(동시 2개)로 처리하는 배치 Job입니다.

```yaml
# batch-report-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: shard-report-job
  namespace: default
spec:
  completionMode: Indexed
  completions: 5
  parallelism: 2
  backoffLimit: 3
  activeDeadlineSeconds: 600
  ttlSecondsAfterFinished: 3600
  template:
    spec:
      restartPolicy: Never # Job에서는 Never 또는 OnFailure만 허용
      containers:
        - name: worker
          image: busybox:1.36
          command:
            - sh
            - -c
            - |
              echo "샤드 #${JOB_COMPLETION_INDEX} 처리 시작"
              sleep 3
              echo "샤드 #${JOB_COMPLETION_INDEX} 처리 완료"
```

실행 및 결과 확인:

```bash
kubectl apply -f batch-report-job.yaml
kubectl get jobs -w
kubectl logs job/shard-report-job --all-containers=true
```

예상 출력:

```text
NAME               STATUS     COMPLETIONS   DURATION   AGE
shard-report-job   Complete   5/5           14s        16s
```

> [!NOTE]
> `Job`의 Pod 템플릿에서는 `restartPolicy: Always`(기본값)를 사용할 수 없습니다. 반드시 `OnFailure` 또는 `Never`를 지정해야 합니다.

---

## 8.5 CronJob: 정기 스케줄 배치 작업

**CronJob**은 리눅스 `crontab` 문법을 이용해 지정한 주기마다 Job을 자동으로 생성합니다.

### 핵심 운영 옵션

- **`concurrencyPolicy`**: 이전 Job이 아직 끝나지 않았을 때 다음 스케줄을 어떻게 처리할지 결정합니다.
  - `Allow`(기본값): 동시 실행 허용
  - `Forbid`: 이전 Job이 실행 중이면 새 실행 건너뛰기(중복 정산 방지)
  - `Replace`: 이전 Job을 중단하고 새 Job으로 교체
- **`startingDeadlineSeconds`**: 지정한 시각을 놓쳤을 때 몇 초 이내라면 뒤늦게라도 실행할지 결정합니다.
- **`successfulJobsHistoryLimit` / `failedJobsHistoryLimit`**: 보관할 성공/실패 Job 이력 개수(기본 3개 / 1개).
- **`timeZone`**: Cron 표현식 기준 시간대(Kubernetes 1.27+ GA). 미지정 시 kube-controller-manager 시간대(보통 UTC)를 사용합니다.

### 실습: 매일 새벽 2시(KST) DB 백업 CronJob

```yaml
# db-backup-cronjob.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: postgres-nightly-backup
  namespace: default
spec:
  schedule: "0 2 * * *"
  timeZone: "Asia/Seoul"
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 300
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 2
  jobTemplate:
    spec:
      backoffLimit: 2
      ttlSecondsAfterFinished: 86400
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: pg-dump
              image: postgres:16.4-alpine
              env:
                - name: PGPASSWORD
                  valueFrom:
                    secretKeyRef:
                      name: postgres-secret
                      key: password
              command:
                - sh
                - -c
                - |
                  echo "[$(date -Iseconds)] 백업 시작"
                  pg_dump -h postgres-0.postgres-headless -U appuser appdb > /tmp/backup.sql
                  echo "[$(date -Iseconds)] 백업 완료: $(wc -c < /tmp/backup.sql) bytes"
```

CronJob을 기다리지 않고 즉시 수동 테스트하려면 다음과 같이 실행합니다.

```bash
kubectl apply -f db-backup-cronjob.yaml
kubectl create job --from=cronjob/postgres-nightly-backup manual-backup-test
kubectl logs -l job-name=manual-backup-test -f
```

---

## 8.6 자주 하는 실수와 모범 사례

1. **StatefulSet에 일반 ClusterIP Service 연결**: `serviceName`에는 반드시 `clusterIP: None`인 Headless Service를 지정해야 `pod-0.service-name` 형식의 DNS 레코드가 생성됩니다.
2. **StatefulSet 삭제 후 남은 PVC 방치**: 재배포 시 예전 데이터가 그대로 남아 스키마 충돌이 날 수 있습니다. 의도한 초기화라면 `kubectl delete pvc -l app=postgres`로 함께 정리하세요.
3. **Job에 `ttlSecondsAfterFinished` 누락**: 배치 Job이 매일 수십 개씩 쌓이면 etcd와 API 서버 부하가 커집니다. 반드시 자동 정리 시간을 지정하세요.
4. **CronJob 시간대 혼동**: `timeZone: "Asia/Seoul"`을 명시하지 않으면 UTC 기준으로 실행되어 예상과 9시간 차이가 납니다.

---

## 요약

- **StatefulSet**은 고정 이름, Headless Service 기반 DNS, Pod별 전용 PVC(`volumeClaimTemplates`), 순차 배포/종료를 제공해 데이터베이스와 분산 시스템을 안정적으로 운영합니다.
- **DaemonSet**은 모든(또는 지정된) 노드에 Pod를 1개씩 배치하며 로그 수집, 모니터링, CNI/CSI 에이전트에 적합합니다.
- **Job**은 일회성/병렬 배치 작업을 완료까지 실행하고 `backoffLimit`, `activeDeadlineSeconds`, `ttlSecondsAfterFinished`로 실패 및 리소스 정리를 제어합니다.
- **CronJob**은 Cron 표현식과 `timeZone`, `concurrencyPolicy`로 정기 작업을 중복 없이 자동화합니다.

---

## 연습문제

1. `replicas: 3`인 Redis StatefulSet과 Headless Service를 작성하고, `nslookup redis-1.redis-headless` 명령으로 개별 Pod DNS가 해석되는지 확인하세요.
2. `postgres` StatefulSet의 `updateStrategy.rollingUpdate.partition`을 `2`로 설정한 뒤 이미지를 변경하고, 어떤 Pod만 먼저 업데이트되는지 관찰하세요.
3. 특정 라벨(`node-role=monitoring`)이 붙은 노드에만 실행되도록 `nodeSelector`가 포함된 DaemonSet을 작성하세요.
4. `timeZone: "Asia/Seoul"`, 매 5분마다 실행되며 이전 작업이 끝나지 않으면 건너뛰는(`Forbid`) CronJob을 작성하고, `kubectl create job --from=cronjob/...`으로 수동 테스트하세요.

---

[◀ 이전: 7장. 스토리지와 PV/PVC](ch07-스토리지와PV_PVC.md) | [📖 목차](00-목차.md) | [다음: 9장. Ingress와 Gateway API ▶](ch09-Ingress와GatewayAPI.md)
