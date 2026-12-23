# 7장. 스토리지와 PV/PVC

[◀ 이전: 6장. ConfigMap과 Secret](ch06-ConfigMap과Secret.md) | [📖 목차](00-목차.md) | [다음: 8장. StatefulSet과 DaemonSet, Job ▶](ch08-StatefulSet과DaemonSet_Job.md)

---

컨테이너 내부의 쓰기 가능 레이어(Writable Layer)는 기본적으로 **임시적(ephemeral)**입니다. Pod가 재시작되거나 다른 노드로 재스케줄링되면 컨테이너 안에 저장했던 파일과 데이터는 모두 사라집니다. 또한 같은 Pod 내의 여러 컨테이너가 파일을 공유해야 하는 상황도 자주 발생합니다.

이 장에서는 임시 볼륨(`emptyDir`)부터 영속 데이터를 안전하게 보존하는 **PersistentVolume(PV)**, **PersistentVolumeClaim(PVC)**, 그리고 동적 프로비저닝을 담당하는 **StorageClass**까지 Kubernetes 스토리지 아키텍처를 학습합니다.

---

## 7.1 Kubernetes 볼륨의 종류

Kubernetes 볼륨은 크게 **Pod 수명주기를 따르는 임시 볼륨**과 **Pod와 독립된 영속 볼륨**으로 나뉩니다.

| 볼륨 유형 | 수명 | 주요 용도 |
| :--- | :--- | :--- |
| **`emptyDir`** | Pod와 동일 (Pod 삭제 시 소멸) | 컨테이너 간 파일 공유, 캐시, 스크래치 공간 |
| **`hostPath`** | 노드 파일시스템에 의존 | 노드 로그 수집·시스템 에이전트 (일반 앱 사용 지양) |
| **`configMap` / `secret`** | 리소스 참조 (읽기 전용) | 설정 파일·인증서 마운트 (6장) |
| **`persistentVolumeClaim`** | **Pod와 독립적 (영속 보존)** | 데이터베이스, 업로드 파일, 메시지 큐 저장소 |

### `emptyDir` 실습: 사이드카 컨테이너 간 파일 공유

`emptyDir`은 Pod가 노드에 스케줄링될 때 생성되는 빈 디렉터리입니다. 아래 예시는 `writer` 컨테이너가 5초마다 기록한 로그를 `reader` 컨테이너가 실시간으로 읽습니다.

```yaml
# emptydir-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: emptydir-demo
spec:
  containers:
    - name: writer
      image: busybox:1.37
      command: ["sh", "-c", "while true; do date >> /shared/time.log; sleep 5; done"]
      volumeMounts:
        - name: shared-vol
          mountPath: /shared
    - name: reader
      image: busybox:1.37
      command: ["sh", "-c", "tail -f /data/time.log"]
      volumeMounts:
        - name: shared-vol
          mountPath: /data
          readOnly: true
  volumes:
    - name: shared-vol
      emptyDir:
        sizeLimit: 100Mi
```

```bash
kubectl apply -f emptydir-pod.yaml
kubectl logs emptydir-demo -c reader --tail=3
```

```text
Tue Dec 23 21:25:01 UTC 2026
Tue Dec 23 21:25:06 UTC 2026
Tue Dec 23 21:25:11 UTC 2026
```

Pod 내부의 `writer` 컨테이너만 재시작된다면 데이터는 유지되지만, `emptydir-demo` Pod 자체가 삭제되면 데이터도 함께 사라집니다.

> [!WARNING]
> `hostPath` 볼륨은 호스트 노드의 파일시스템을 직접 노출하므로 보안 위험이 크며, Pod가 다른 노드로 이동하면 기존 데이터에 접근할 수 없습니다. 클러스터 운영·모니터링 도구처럼 노드 자체에 접근해야 하는 특수한 경우(DaemonSet 등)가 아니라면 **일반 애플리케이션에는 `hostPath` 대신 PVC를 사용하세요.**

---

## 7.2 PV, PVC, StorageClass 아키텍처

Kubernetes는 스토리지 인프라(클라우드 디스크, NFS, Ceph 등)의 구현 세부사항을 애플리케이션 개발자로부터 추상화하기 위해 세 가지 핵심 리소스를 제공합니다.

```mermaid
flowchart LR
    Dev["개발자"] -->|요청 (크기/접근모드)| PVC["PVC (PersistentVolumeClaim)"]
    SC["StorageClass (CSI 드라이버)"] -->|동적 생성| PV["PV (PersistentVolume)"]
    PVC <-->|1:1 바인딩| PV
    Pod["Pod"] -->|volumeMounts| PVC
    PV --- Disk["실제 스토리지 (EBS / PD / NFS / local-path)"]
```

- **PersistentVolume (PV)**: 클러스터 수준의 실제 스토리지 조각입니다. 관리자가 미리 만들어 두거나(정적 프로비저닝), StorageClass가 자동으로 생성합니다(동적 프로비저닝).
- **PersistentVolumeClaim (PVC)**: 사용자(네임스페이스 수준)가 "5Gi, `ReadWriteOnce` 스토리지가 필요하다"고 선언하는 요청서입니다.
- **StorageClass (SC)**: 스토리지의 종류(예: SSD, HDD, AWS gp3)와 자동 생성에 사용할 **CSI(Container Storage Interface)** 프로비저너를 정의합니다.

---

## 7.3 접근 모드(AccessModes)와 반환 정책(ReclaimPolicy)

### 접근 모드(AccessModes)

| 모드 | 약어 | 의미 | 대표 스토리지 |
| :--- | :--- | :--- | :--- |
| `ReadWriteOnce` | `RWO` | 단일 **노드**에서 읽기/쓰기 마운트 | AWS EBS, GCP PD, local-path |
| `ReadOnlyMany` | `ROX` | 여러 노드에서 읽기 전용 마운트 | NFS, 일부 블록/파일 스토리지 |
| `ReadWriteMany` | `RWX` | 여러 노드에서 동시에 읽기/쓰기 마운트 | AWS EFS, NFS, CephFS |
| `ReadWriteOncePod` | `RWOP` | 클러스터 전체에서 단일 **Pod**만 읽기/쓰기 (CSI) | 최신 CSI 블록 스토리지 |

> [!TIP]
> `ReadWriteOnce`는 "단일 Pod"가 아니라 **"단일 노드"** 기준입니다. 같은 노드에 스케줄링된 여러 Pod는 `RWO` 볼륨을 함께 마운트할 수 있지만, 다른 노드의 Pod는 마운트할 수 없습니다. 여러 노드에서 동시에 써야 한다면 `RWX`를 지원하는 스토리지를 선택해야 합니다.

### 반환 정책(ReclaimPolicy)

PVC가 삭제되었을 때 바인딩되어 있던 PV(와 그 안의 데이터)를 어떻게 처리할지 결정합니다.

| 정책 | 동작 | 권장 환경 |
| :--- | :--- | :--- |
| **`Delete`** (동적 프로비저닝 기본값) | PVC 삭제 시 PV와 실제 클라우드 디스크까지 **자동 삭제** | 개발/테스트, 임시 워크로드 |
| **`Retain`** | PVC 삭제 후 PV를 `Released` 상태로 유지하고 **데이터 보존** | **프로덕션 데이터베이스** |

---

## 7.4 동적 프로비저닝 실습 (StorageClass + PVC)

kind, minikube, k3s, 클라우드 매니지드 클러스터 대부분은 기본 `StorageClass`가 이미 설정되어 있습니다. 먼저 확인해 봅니다.

```bash
kubectl get storageclass
```

실행 결과 예시 (kind 환경):

```text
NAME                 PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
standard (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  2d
```

여기서 `VOLUMEBINDINGMODE`가 `WaitForFirstConsumer`인 점에 주목하세요. PVC를 생성해도 바로 PV를 만들지 않고, **이 PVC를 실제로 사용하는 Pod가 어느 노드에 스케줄링되는지 결정된 뒤에** 해당 노드에 맞춰 볼륨을 생성합니다. 이 방식은 다중 AZ(가용 영역) 클라우드 환경에서 디스크와 Pod가 서로 다른 존에 배치되는 문제를 방지합니다.

### 1. PVC 생성

```yaml
# data-pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  # storageClassName: standard   # 생략 시 (default) StorageClass 사용
```

### 2. PVC를 마운트하는 Pod 생성

```yaml
# pvc-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-pvc
spec:
  containers:
    - name: nginx
      image: nginx:1.27-alpine
      ports:
        - containerPort: 80
      volumeMounts:
        - name: html-storage
          mountPath: /usr/share/nginx/html
  volumes:
    - name: html-storage
      persistentVolumeClaim:
        claimName: data-pvc
```

적용 후 상태를 확인합니다.

```bash
kubectl apply -f data-pvc.yaml -f pvc-pod.yaml
kubectl get pvc,pv
```

```text
NAME                             STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
persistentvolumeclaim/data-pvc   Bound    pvc-9f3a2c1e-8b4d-4f10-a6c2-7e91d2b5f801   1Gi        RWO            standard       18s

NAME                                                        CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM              STORAGECLASS   AGE
persistentvolume/pvc-9f3a2c1e-8b4d-4f10-a6c2-7e91d2b5f801   1Gi        RWO            Delete           Bound    default/data-pvc   standard       18s
```

### 3. 영속성 검증: Pod 삭제 후 재생성

컨테이너 내부 볼륨 경로에 파일을 작성하고, Pod를 완전히 삭제했다가 다시 생성합니다.

```bash
kubectl exec web-pvc -- sh -c "echo '<h1>Persisted Data!</h1>' > /usr/share/nginx/html/index.html"
kubectl delete pod web-pvc
kubectl apply -f pvc-pod.yaml
kubectl wait --for=condition=Ready pod/web-pvc --timeout=60s
kubectl exec web-pvc -- cat /usr/share/nginx/html/index.html
```

```text
<h1>Persisted Data!</h1>
```

Pod가 삭제되고 새로 생성되었지만, `data-pvc`에 연결된 데이터는 그대로 보존되었습니다.

---

## 7.5 프로덕션 StorageClass 예시 (AWS EBS CSI)

실무 클라우드 환경에서는 보통 `Retain` 정책과 볼륨 온라인 확장을 허용하는 커스텀 `StorageClass`를 별도로 정의합니다.

```yaml
# sc-gp3-retain.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3-retain
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: "true"
reclaimPolicy: Retain
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```

`allowVolumeExpansion: true`가 설정되어 있으면, PVC의 `spec.resources.requests.storage` 값을 더 큰 용량(예: `10Gi` → `20Gi`)으로 수정하는 것만으로 무중단 확장이 가능합니다(단, 용량 **축소**는 지원되지 않습니다).

---

## 7.6 자주 발생하는 실수와 모범 사례

1. **`Pending` 상태에 멈춘 PVC 확인**: `kubectl describe pvc <이름>`의 `Events`를 확인하세요. 원인은 대부분 ① 기본 StorageClass 부재, ② `WaitForFirstConsumer` 상태에서 아직 Pod가 생성되지 않음, ③ 요청한 `accessModes`(예: `RWX`)를 지원하지 않는 스토리지입니다.
2. **PVC 삭제 보호**: 실수로 중요한 데이터베이스 PVC가 삭제되지 않도록 프로덕션에서는 반드시 `reclaimPolicy: Retain`을 사용하고, 주기적인 볼륨 스냅샷(VolumeSnapshot) 및 외부 백업(Velero 등)을 구성하세요.
3. **Deployment와 `RWO` PVC 조합 주의**: `replicas: 2` 이상인 Deployment에 하나의 `RWO` PVC를 연결하고 `RollingUpdate`를 실행하면, 새 Pod가 다른 노드에 스케줄링될 때 `Multi-Attach error`가 발생하며 배포가 멈출 수 있습니다. 상태를 가지는 워크로드는 다음 장에서 배울 **StatefulSet**을 사용해야 합니다.

---

## 요약

- 컨테이너 파일시스템은 임시적이므로 공유·캐시에는 **`emptyDir`**, 영속 데이터에는 **PVC**를 사용합니다.
- **PV**(실제 스토리지), **PVC**(사용자의 스토리지 요청), **StorageClass**(CSI 기반 동적 프로비저너)가 협력해 스토리지를 추상화합니다.
- **접근 모드**(`RWO`, `ROX`, `RWX`, `RWOP`)와 **반환 정책**(`Delete`, `Retain`)은 워크로드 특성에 맞게 신중히 선택해야 합니다.
- `WaitForFirstConsumer` 바인딩 모드는 Pod가 배치된 노드에 맞춰 볼륨을 생성해 스케줄링 충돌을 예방합니다.
- 프로덕션 DB용 볼륨은 `reclaimPolicy: Retain`, 암호화, 확장 가능(`allowVolumeExpansion: true`), 그리고 백업 체계를 갖추어야 합니다.

---

## 연습문제

1. `emptyDir` 볼륨을 사용해 한 컨테이너가 `index.html`을 생성하고, `nginx:1.27-alpine` 컨테이너가 이를 읽어 서빙하는 멀티 컨테이너 Pod를 작성해 동작을 확인하세요.
2. `data-pvc`(1Gi, `ReadWriteOnce`)와 이를 마운트하는 Pod를 배포한 뒤, 파일을 쓰고 Pod를 삭제·재생성해 데이터가 유지되는지 검증하세요.
3. 클러스터의 `StorageClass` 목록을 조회해 `PROVISIONER`, `RECLAIMPOLICY`, `VOLUMEBINDINGMODE`를 확인하고, `WaitForFirstConsumer`가 왜 `Immediate`보다 유리한지 정리해 보세요.
4. 실습에 사용한 `web-pvc` Pod와 `data-pvc`를 삭제한 뒤 `kubectl get pv`로 PV도 함께 정리되었는지 확인하세요.

---

[◀ 이전: 6장. ConfigMap과 Secret](ch06-ConfigMap과Secret.md) | [📖 목차](00-목차.md) | [다음: 8장. StatefulSet과 DaemonSet, Job ▶](ch08-StatefulSet과DaemonSet_Job.md)
