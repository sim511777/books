# 부록. 실무 치트시트와 트러블슈팅 레퍼런스

[◀ 이전: 18장. 실전 마이크로서비스 배포 프로젝트](ch18-실전마이크로서비스배포프로젝트.md) | [📖 목차](00-목차.md)

---

이 부록은 실무에서 Kubernetes를 운영할 때 즉시 찾아 쓸 수 있는 **`kubectl` 핵심 치트시트**, **API 리소스 단축명**, **자주 발생하는 Pod 오류 진단표**, 그리고 **공식 학습 리소스**를 한곳에 모았습니다.

## A.1 `kubectl` 실무 치트시트

### 셸 생산성 설정 (Bash / Zsh)

```bash
# 자동완성 및 단축 별칭
source <(kubectl completion bash)   # zsh: source <(kubectl completion zsh)
alias k=kubectl
complete -o default -F __start_kubectl k
```

### 컨텍스트·네임스페이스 관리

| 작업 | 명령 |
| :--- | :--- |
| 현재 컨텍스트 확인 | `kubectl config current-context` |
| 컨텍스트 목록 조회 | `kubectl config get-contexts` |
| 컨텍스트 전환 | `kubectl config use-context <context-name>` |
| 기본 네임스페이스 변경 | `kubectl config set-context --current --namespace=<ns>` |

### 리소스 조회 및 필터링

```bash
# 모든 네임스페이스의 비정상 Pod만 조회
kubectl get pods -A --field-selector=status.phase!=Running,status.phase!=Succeeded

# 특정 라벨로 Pod 및 노드 위치 조회
kubectl get pods -n production -l app=order-api -o wide

# JSONPath로 이미지 태그 목록 추출
kubectl get pods -n production -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].image}{"\n"}{end}'

# 최근 이벤트를 시간순 정렬
kubectl get events -n production --sort-by='.lastTimestamp'
```

### 생성·수정·롤아웃·롤백

```bash
# YAML 생성 템플릿 빠르게 추출 (배포 없이 로컬 출력)
kubectl create deployment web --image=nginx:1.27 --dry-run=client -o yaml > web.yaml

# 서버 측 유효성 사전 검증
kubectl apply --dry-run=server -f web.yaml

# 변경 사항 diff 확인 후 적용
kubectl diff -f web.yaml
kubectl apply -f web.yaml

# 롤아웃 상태 확인 / 이력 / 되돌리기
kubectl rollout status deployment/web -n production
kubectl rollout history deployment/web -n production
kubectl rollout undo deployment/web -n production
```

### 로그·실행·디버깅·포트포워딩

```bash
# 실시간 로그 스트리밍 / 직전 크래시 로그
kubectl logs -f deployment/order-api -n production --all-containers=true
kubectl logs <pod> -n production --previous --tail=100

# 컨테이너 셸 접속
kubectl exec -it <pod> -n production -c <container> -- sh

# Distroless Pod에 임시 디버깅 컨테이너 부착
kubectl debug -it <pod> -n production --image=nicolaka/netshoot:v0.13 --target=<container> -- sh

# 로컬 포트를 Service에 임시 연결
kubectl port-forward svc/order-api 8080:8080 -n production
```

### 노드 운영 및 안전 점검

```bash
# 노드 유지보수 (차단 → 이동 → 재개)
kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl uncordon <node>

# 리소스 사용량 상위 확인 (metrics-server 필요)
kubectl top nodes
kubectl top pods -A --sort-by=memory

# RBAC 권한 즉시 검증
kubectl auth can-i create deployments -n production --as=system:serviceaccount:production:ci-bot
```

---

## A.2 주요 API 리소스 단축명(Shortnames)

전체 목록은 클러스터에서 `kubectl api-resources`로 확인할 수 있습니다.

| 리소스 (Kind) | 단축명 | API 그룹 | 네임스페이스 범위 |
| :--- | :--- | :--- | :---: |
| `Pod` | `po` | `v1` | O |
| `Service` | `svc` | `v1` | O |
| `Namespace` | `ns` | `v1` | X |
| `Node` | `no` | `v1` | X |
| `ConfigMap` | `cm` | `v1` | O |
| `PersistentVolume` | `pv` | `v1` | X |
| `PersistentVolumeClaim` | `pvc` | `v1` | O |
| `ServiceAccount` | `sa` | `v1` | O |
| `Event` | `ev` | `v1` | O |
| `ReplicationController` | `rc` | `v1` | O |
| `Deployment` | `deploy` | `apps/v1` | O |
| `ReplicaSet` | `rs` | `apps/v1` | O |
| `StatefulSet` | `sts` | `apps/v1` | O |
| `DaemonSet` | `ds` | `apps/v1` | O |
| `CronJob` | `cj` | `batch/v1` | O |
| `Ingress` | `ing` | `networking.k8s.io/v1` | O |
| `NetworkPolicy` | `netpol` | `networking.k8s.io/v1` | O |
| `StorageClass` | `sc` | `storage.k8s.io/v1` | X |
| `HorizontalPodAutoscaler` | `hpa` | `autoscaling/v2` | O |
| `PodDisruptionBudget` | `pdb` | `policy/v1` | O |
| `CustomResourceDefinition` | `crd` | `apiextensions.k8s.io/v1` | X |
| `CertificateSigningRequest` | `csr` | `certificates.k8s.io/v1` | X |

---

## A.3 자주 발생하는 Pod 오류 진단표

| 증상 / 상태 | 가장 흔한 원인 | 핵심 확인 명령 | 해결 방향 |
| :--- | :--- | :--- | :--- |
| `Pending` | 노드 CPU/메모리 부족, Taint/Affinity 불일치, PVC 미바인딩 | `kubectl describe pod <pod>` | 노드 증설, `requests` 조정, Toleration/PVC 설정 수정 |
| `ImagePullBackOff` / `ErrImagePull` | 이미지 이름/태그 오타, `imagePullSecrets` 누락, 네트워크 차단 | `kubectl describe pod <pod>` | 이미지 태그 검증, 동일 네임스페이스에 인증 Secret 생성 |
| `CrashLoopBackOff` | 앱 기동 오류, DB 연결 실패, 잘못된 `command`/`args`, 과도한 LivenessProbe | `kubectl logs <pod> --previous` | 로그/스택 트레이스 수정, `startupProbe` 추가 |
| `OOMKilled` (Exit `137`) | 메모리 `limits` 초과 또는 메모리 누수 | `kubectl describe pod <pod>` | 메모리 누수 점검, `requests`/`limits` 적정값 산정 |
| `CreateContainerConfigError` | 참조 ConfigMap/Secret 또는 특정 키 누락 | `kubectl describe pod <pod>` | 참조 이름/네임스페이스/키 오타 확인 |
| `CreateContainerError` | 볼륨 마운트 충돌, 잘못된 `entrypoint`, 보안 정책 차단 | `kubectl describe pod <pod>` | `volumeMounts`, 이미지 `CMD`, `securityContext` 점검 |
| `Init:CrashLoopBackOff` | InitContainer 실패(예: DB 대기 타임아웃, 권한 오류) | `kubectl logs <pod> -c <init>` | InitContainer 로그 및 의존 서비스 기동 상태 확인 |
| `Evicted` | 노드 `DiskPressure` 또는 `MemoryPressure` | `kubectl describe pod <pod>` | 노드 디스크/로그 정리, `requests` 현실화 |
| `Terminating` (장기 정체) | Finalizer 잔존, 노드 `NotReady`, 긴 종료 유예 시간 | `kubectl get pod <pod> -o yaml` | 원인 해결 후 필요 시 Finalizer 정리 (신중히 수행) |
| `RunContainerError` | 호스트 경로/파일 권한, 컨테이너 런타임 오류 | `kubectl describe pod <pod>` | `securityContext`, 볼륨 권한, 노드 `kubelet` 로그 점검 |

---

## A.4 추천 공식 문서 및 학습 리소스

- **Kubernetes 공식 문서 (한국어/영어)**: <https://kubernetes.io/docs/home/>
- **kubectl Quick Reference**: <https://kubernetes.io/docs/reference/kubectl/quick-reference/>
- **Kubernetes API Reference (1.30+)**: <https://kubernetes.io/docs/reference/kubernetes-api/>
- **CNCF Cloud Native Landscape**: <https://landscape.cncf.io/>
- **Gateway API 공식 문서**: <https://gateway-api.sigs.k8s.io/>
- **Helm 공식 문서**: <https://helm.sh/docs/>
- **Kustomize 공식 문서**: <https://kustomize.io/>
- **자격증 학습 트랙**: CNCF의 **CKAD**(개발자), **CKA**(관리자), **CKS**(보안 전문가) 실기 시험 준비와 병행하면 실무 감각을 빠르게 높일 수 있습니다.

---

[◀ 이전: 18장. 실전 마이크로서비스 배포 프로젝트](ch18-실전마이크로서비스배포프로젝트.md) | [📖 목차](00-목차.md)
