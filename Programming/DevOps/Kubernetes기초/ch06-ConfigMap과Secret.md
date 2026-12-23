# 6장. ConfigMap과 Secret

[◀ 이전: 5장. Service와 네트워킹 기초](ch05-Service와네트워킹기초.md) | [📖 목차](00-목차.md) | [다음: 7장. 스토리지와 PV/PVC ▶](ch07-스토리지와PV_PVC.md)

---

애플리케이션을 개발환경(dev), 스테이징(staging), 프로덕션(prod)에 배포할 때마다 컨테이너 이미지를 새로 빌드하는 것은 비효율적이고 오류를 유발하기 쉽습니다. **Twelve-Factor App** 원칙에 따라, **설정(Config)은 코드 및 컨테이너 이미지에서 분리**되어야 합니다.

Kubernetes는 비민감 일반 설정을 저장하는 **ConfigMap**과 비밀번호·토큰·인증서 같은 민감 정보를 관리하는 **Secret**을 제공합니다. 이 장에서는 두 리소스의 생성, Pod 주입 방식, 갱신 동작, 그리고 보안 모범 사례를 학습합니다.

---

## 6.1 ConfigMap과 Secret 비교

| 항목 | ConfigMap | Secret |
| :--- | :--- | :--- |
| API 버전 | `v1` | `v1` |
| 용도 | 일반 설정, URL, 설정 파일(`nginx.conf` 등) | 비밀번호, API 키, TLS 인증서, 레지스트리 인증 정보 |
| 저장 형식 | 평문 키-값(`data`) 또는 바이너리(`binaryData`) | Base64 인코딩(`data`) 또는 입력 편의용 평문(`stringData`) |
| 최대 크기 | 1 MiB (etcd 제한) | 1 MiB (etcd 제한) |
| 불변(`immutable`) 지원 | 지원 (`immutable: true`) | 지원 (`immutable: true`) |

> [!CAUTION]
> **Base64는 암호화가 아니라 단순 인코딩입니다.** 누구나 `base64 -d` 명령 한 줄로 원래 값을 볼 수 있습니다. 프로덕션 환경에서는 반드시 **etcd 저장 시 암호화(Encryption at Rest)**, **RBAC 최소 권한**, 그리고 External Secrets Operator / HashiCorp Vault 같은 외부 시크릿 관리 도구 연동을 함께 적용해야 합니다.

---

## 6.2 ConfigMap 생성과 Pod 주입

### 1. 선언적 YAML로 ConfigMap 생성

ConfigMap에는 짧은 키-값 쌍뿐만 아니라 멀티라인 설정 파일 전체를 담을 수 있습니다.

```yaml
# app-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: "production"
  LOG_LEVEL: "info"
  MAX_CONNECTIONS: "100"
  nginx.conf: |
    server {
      listen 80;
      location / {
        default_type text/plain;
        return 200 "Hello from ConfigMap!\n";
      }
    }
```

```bash
kubectl apply -f app-config.yaml
kubectl get configmap app-config
kubectl describe configmap app-config
```

명령형으로 빠르게 생성할 수도 있습니다.

```bash
kubectl create configmap quick-cfg \
  --from-literal=GREETING=hello \
  --from-literal=TIMEOUT=30 \
  --dry-run=client -o yaml > quick-cfg.yaml
```

### 2. 환경 변수로 주입하기 (`env` vs `envFrom`)

ConfigMap 데이터를 Pod의 환경 변수로 주입하는 방법은 두 가지가 있습니다.

- **`env[].valueFrom.configMapKeyRef`**: 특정 키만 선택해 원하는 환경 변수 이름으로 매핑
- **`envFrom[].configMapRef`**: ConfigMap의 모든 키-값을 한꺼번에 환경 변수로 주입

```yaml
# cfg-env-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: cfg-env-pod
spec:
  containers:
    - name: app
      image: busybox:1.37
      command: ["sh", "-c", "env | grep -E 'APP_|LOG_|MAX_'; sleep 3600"]
      env:
        - name: APP_ENV_NAME
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_ENV
      envFrom:
        - configMapRef:
            name: app-config
            optional: false
```

> [!TIP]
> `envFrom`으로 ConfigMap 전체를 환경 변수로 주입할 때 `nginx.conf`처럼 점(`.`)이 포함된 키가 섞여 있으면 유효하지 않은 환경 변수 이름이 될 수 있습니다. 설정 파일은 **볼륨 마운트**로 주입하고, 단순 키-값만 환경 변수용 ConfigMap으로 분리하는 것이 깔끔합니다.

### 3. 볼륨으로 마운트하기

설정 파일을 컨테이너 내부 경로에 파일로 배치할 때는 `volumes`와 `volumeMounts`를 사용합니다.

```yaml
# nginx-cfg-deploy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-cfg
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-cfg
  template:
    metadata:
      labels:
        app: nginx-cfg
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
          volumeMounts:
            - name: conf-vol
              mountPath: /etc/nginx/conf.d/default.conf
              subPath: nginx.conf
              readOnly: true
      volumes:
        - name: conf-vol
          configMap:
            name: app-config
            items:
              - key: nginx.conf
                path: nginx.conf
```

적용 후 응답을 확인합니다.

```bash
kubectl apply -f nginx-cfg-deploy.yaml
kubectl exec deploy/nginx-cfg -- wget -qO- http://localhost
```

```text
Hello from ConfigMap!
```

---

## 6.3 환경 변수 vs 볼륨 마운트: 업데이트 동작 차이

ConfigMap이나 Secret을 수정했을 때 실행 중인 Pod가 변경 내용을 즉시 반영하는지는 **주입 방식**에 따라 다릅니다.

```mermaid
flowchart TD
    U["ConfigMap / Secret 수정"] --> E["환경 변수 (env / envFrom)"]
    U --> V["볼륨 마운트 (디렉터리)"]
    U --> S["볼륨 마운트 (subPath 사용)"]
    E --> E1["자동 갱신 안 됨 → Pod 재시작 필요"]
    V --> V1["kubelet 주기적 동기화 (약 1분 내 반영)"]
    S --> S1["자동 갱신 안 됨 → Pod 재시작 필요"]
```

| 주입 방식 | 수정 시 자동 반영 여부 | 비고 |
| :--- | :--- | :--- |
| 환경 변수 (`env`, `envFrom`) | **안 됨** | 프로세스 시작 시점에만 읽음 (`kubectl rollout restart` 필요) |
| 볼륨 마운트 (디렉터리 전체) | **자동 반영됨** | 심볼릭 링크 원자적 교체로 갱신 (앱이 reload 지원해야 함) |
| 볼륨 마운트 (`subPath` 지정) | **안 됨** | 파일 단위 마운트이므로 자동 동기화 제외 |

> [!NOTE]
> 실무에서는 설정 변경 후 예측 가능한 배포를 위해 **Deployment 템플릿에 ConfigMap 해시 어노테이션을 기록**하거나 `kubectl rollout restart deployment/<이름>`을 실행해 Pod를 롤링 재시작하는 패턴(또는 Kustomize `configMapGenerator` 해시 접미사)을 표준으로 사용합니다.

---

## 6.4 Secret 생성과 활용

### 주요 Secret 타입

| `type` | 설명 |
| :--- | :--- |
| `Opaque` (기본값) | 임의의 사용자 정의 키-값 데이터 (DB 비밀번호, API 키 등) |
| `kubernetes.io/tls` | TLS 인증서(`tls.crt`)와 개인키(`tls.key`) |
| `kubernetes.io/dockerconfigjson` | 프라이빗 컨테이너 레지스트리 인증 정보 (`imagePullSecrets`) |
| `kubernetes.io/service-account-token` | ServiceAccount 토큰 |

### 1. `stringData`를 활용한 Secret 매니페스트

YAML에서 직접 Base64 인코딩할 필요 없이 `stringData` 필드에 평문을 적으면, Kubernetes API 서버가 저장 시 자동으로 Base64로 인코딩해 `data`로 변환합니다.

```yaml
# db-secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:
  DB_USER: "appuser"
  DB_PASSWORD: "SuperSecretPassword!23"
```

> [!WARNING]
> 위 예시처럼 평문 비밀번호가 담긴 Secret YAML 파일은 **절대 Git 저장소에 커밋하지 마세요.** 실무에서는 Secret을 CI/CD 시크릿 저장소에서 동적으로 생성하거나, Sealed Secrets / External Secrets Operator로 암호화된 참조 정보만 Git에 보관합니다.

명령형으로 Secret을 생성하는 예시입니다.

```bash
kubectl create secret generic api-secret \
  --from-literal=API_KEY='sk-live-example-key'

# TLS Secret 생성
kubectl create secret tls my-tls-secret \
  --cert=tls.crt \
  --key=tls.key
```

Secret 조회 시 값은 기본적으로 마스킹되지만, YAML/JSON 출력에서는 Base64로 노출됩니다.

```bash
kubectl get secret db-secret
kubectl get secret db-secret -o jsonpath='{.data.DB_USER}' | base64 -d
```

```text
NAME        TYPE     DATA   AGE
db-secret   Opaque   2      10s
appuser
```

### 2. Pod에 Secret 주입하기

민감한 데이터는 가능한 **읽기 전용 볼륨 마운트**로 주입하는 것이 더 안전합니다(환경 변수는 크래시 덤프, 디버그 로그, 자식 프로세스에 실수로 노출될 위험이 있기 때문입니다).

```yaml
# secret-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-demo
spec:
  containers:
    - name: app
      image: busybox:1.37
      command: ["sh", "-c", "ls -la /etc/secrets; sleep 3600"]
      env:
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: DB_USER
      volumeMounts:
        - name: secret-vol
          mountPath: /etc/secrets
          readOnly: true
  volumes:
    - name: secret-vol
      secret:
        secretName: db-secret
        defaultMode: 0400   # 소유자 읽기 전용 권한
```

`defaultMode: 0400`을 지정하면 컨테이너 내부에서도 파일 권한이 엄격하게 제한됩니다.

---

## 6.5 프라이빗 레지스트리용 `imagePullSecrets`

사내 프라이빗 레지스트리(Harbor, AWS ECR, GitHub Container Registry 등)에서 이미지를 가져오려면 인증 Secret을 만들어 Pod 스펙의 `imagePullSecrets`에 지정합니다.

```bash
kubectl create secret docker-registry regcred \
  --docker-server=ghcr.io \
  --docker-username=myuser \
  --docker-password=ghp_exampletoken
```

```yaml
spec:
  imagePullSecrets:
    - name: regcred
  containers:
    - name: private-app
      image: ghcr.io/myorg/private-app:1.2.0
```

---

## 6.6 성능과 안정성을 높이는 `immutable` 옵션

변경될 일이 거의 없는 ConfigMap/Secret에 `immutable: true`를 설정하면 두 가지 이점이 있습니다.

1. 실수로 값을 덮어써서 장애가 나는 것을 API 서버 수준에서 차단합니다.
2. `kubelet`이 해당 리소스의 변경 감시(Watch)를 중단하므로 대규모 클러스터에서 **API 서버 부하가 크게 줄어듭니다.**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: static-config-v1
immutable: true
data:
  REGION: "ap-northeast-2"
```

---

## 요약

- **ConfigMap**은 비민감 설정 정보를, **Secret**은 비밀번호·토큰·인증서 같은 민감 정보를 컨테이너 이미지로부터 분리합니다.
- Secret의 `data`는 단순 **Base64 인코딩**일 뿐이므로, 프로덕션에서는 etcd 암호화, RBAC, 외부 Secret 관리 도구 연동이 필수입니다.
- **환경 변수**와 **`subPath` 마운트**는 원본 변경 시 자동 갱신되지 않으므로 Pod 재시작이 필요하며, 디렉터리 볼륨 마운트는 주기적으로 자동 동기화됩니다.
- 민감 정보는 환경 변수보다 `readOnly: true` 및 `defaultMode: 0400`을 지정한 볼륨 마운트가 권장됩니다.
- 거의 변경되지 않는 리소스는 `immutable: true`로 보호하고 API 서버 부하를 줄일 수 있습니다.

---

## 연습문제

1. `APP_MODE=staging`, `MAX_RETRY=3`을 담은 ConfigMap `svc-config`를 YAML로 작성하고, Pod에 환경 변수로 주입해 `kubectl exec ... env`로 값이 들어갔는지 확인하세요.
2. `default.conf` 파일 내용을 담은 ConfigMap을 만들고, Nginx Deployment에 **디렉터리 단위**로 마운트한 뒤 내용을 수정해 자동 갱신 여부를 관찰하세요.
3. `kubectl create secret generic` 명령으로 `DB_PASS`가 담긴 Secret을 생성하고, `-o jsonpath`와 `base64 -d`로 값을 복원해 확인하세요.
4. `immutable: true`로 생성한 ConfigMap의 값을 `kubectl patch`로 수정해 보며 어떤 오류 메시지가 발생하는지 확인하세요.

---

[◀ 이전: 5장. Service와 네트워킹 기초](ch05-Service와네트워킹기초.md) | [📖 목차](00-목차.md) | [다음: 7장. 스토리지와 PV/PVC ▶](ch07-스토리지와PV_PVC.md)
