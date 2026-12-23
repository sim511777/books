# 13장. Helm 패키지 관리

[◀ 이전: 12장. 보안과 RBAC, NetworkPolicy](ch12-보안과RBAC_NetworkPolicy.md) | [📖 목차](00-목차.md) | [다음: 14장. Kustomize와 GitOps 입문 ▶](ch14-Kustomize와GitOps입문.md)

---

애플리케이션 규모가 커지면 Deployment, Service, ConfigMap, Ingress, HPA, RBAC 등 수십 개의 YAML 매니페스트를 일일이 복사하고 수정해야 합니다. `dev`, `staging`, `prod` 환경마다 이미지 태그나 레플리카 수만 조금씩 다른데 매니페스트를 중복 관리하면 실수와 설정 드리프트(Configuration Drift)가 발생하기 쉽습니다.

**Helm**은 Kubernetes의 사실상 표준 **패키지 매니저**(리눅스의 `apt`나 `yum`, macOS의 `brew`에 해당)로, 관련된 Kubernetes 리소스들을 하나의 버전 관리 가능한 패키지(**Chart**)로 묶고, 템플릿과 값(Values)을 분리해 손쉽게 배포·업그레이드·롤백할 수 있게 해줍니다.

## 13.1 Helm 3 아키텍처와 핵심 개념

Helm 2 시절에 클러스터 내부에서 높은 권한으로 동작하던 `Tiller` 서버는 Helm 3에서 완전히 제거되었습니다. 이제 Helm CLI는 사용자의 로컬 kubeconfig 권한을 그대로 사용해 Kubernetes API 서버와 직접 통신합니다.

```mermaid
flowchart LR
    U["개발자 / CI"] -->|"helm upgrade --install"| H["Helm 3 CLI"]
    R["Chart Repository / OCI Registry"] -->|"Chart 다운로드"| H
    H -->|"템플릿 + values 렌더링"| K["Kubernetes API Server"]
    K -->|"Release 메타데이터 (Secret)"| S["Cluster Secret (sh.helm.release.v1.*)"]
```

- **Chart(차트)**: Kubernetes 애플리케이션을 배포하는 데 필요한 YAML 템플릿, 기본 설정값, 메타데이터가 담긴 패키지 디렉터리 또는 압축 아카이브(`.tgz`)입니다.
- **Repository / OCI Registry**: 공개 또는 사설 차트를 호스팅하는 저장소입니다. 최근에는 Docker Hub, GHCR, Harbor 같은 **OCI 레지스트리**(`oci://...`)에 차트를 저장하는 방식이 권장됩니다.
- **Release(릴리스)**: 차트를 특정 클러스터의 네임스페이스에 실제로 설치한 인스턴스입니다. 같은 차트를 서로 다른 이름으로 여러 번 설치하면 각각 별개의 릴리스가 됩니다.
- **Revision(리비전)**: 릴리스를 업그레이드할 때마다 증가하는 버전 번호로, `helm rollback` 시 이전 리비전으로 안전하게 되돌아갈 수 있습니다.

## 13.2 Helm 설치와 기본 워크플로우

### 외부 차트 검색 및 설치

```bash
# Helm 3 버전 확인
helm version --short
# v3.16.2+g13654a5

# Bitnami 저장소 추가 및 인덱스 갱신
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# 차트 검색
helm search repo bitnami/nginx

# 기본 값 확인 (설치 전 반드시 점검 권장)
helm show values bitnami/nginx | head -n 40

# 설치 (없으면 설치, 있으면 업그레이드하는 멱등성 명령어)
helm upgrade --install web bitnami/nginx \
  --namespace demo --create-namespace \
  --set service.type=ClusterIP \
  --set replicaCount=2 \
  --atomic --timeout 3m
```

> [!TIP]
> `--atomic` 플래그를 사용하면 배포나 업그레이드 중 헬스체크가 실패해 타임아웃될 경우 자동으로 이전 정상 리비전으로 롤백합니다. 프로덕션 CI/CD 파이프라인에서 매우 유용합니다.

### 릴리스 조회, 히스토리, 롤백, 제거

```bash
# 현재 네임스페이스의 릴리스 목록 확인
helm list -n demo

# 릴리스 변경 이력 확인
helm history web -n demo
# REVISION  UPDATED                   STATUS      CHART         APP VERSION  DESCRIPTION
# 1         Tue Dec 23 10:00:00 2026  superseded  nginx-18.2.0  1.27.2       Install complete
# 2         Tue Dec 23 10:15:00 2026  deployed    nginx-18.2.0  1.27.2       Upgrade complete

# 이전 리비전(1번)으로 롤백
helm rollback web 1 -n demo

# 릴리스 삭제
helm uninstall web -n demo
```

## 13.3 나만의 Helm Chart 만들기

직접 마이크로서비스를 패키징해 보겠습니다. `helm create` 명령어로 표준 디렉터리 구조를 생성할 수 있습니다.

```bash
helm create shop-api
```

생성된 디렉터리 구조와 각 파일의 역할은 다음과 같습니다.

| 경로 | 역할 |
| :--- | :--- |
| `Chart.yaml` | 차트 이름, 버전, 설명, 의존성(dependencies) 등 메타데이터 정의 |
| `values.yaml` | 템플릿에 주입할 기본 설정값 |
| `templates/` | Go 템플릿 문법으로 작성된 Kubernetes 매니페스트 모음 |
| `templates/_helpers.tpl` | 여러 템플릿에서 재사용하는 이름·라벨 헬퍼 함수 정의 |
| `templates/NOTES.txt` | 설치/업그레이드 완료 후 터미널에 출력할 안내 메시지 |
| `charts/` | 의존하는 하위 차트(Subchart) 저장소 |
| `.helmignore` | 차트 패키징 시 제외할 파일 목록 |

### `Chart.yaml` 작성

```yaml
apiVersion: v2
name: shop-api
description: Shop 마이크로서비스 API용 Helm 차트
type: application
version: 0.1.0        # 차트 자체의 SemVer 버전
appVersion: "1.2.0"   # 배포되는 애플리케이션 컨테이너 버전
```

### `values.yaml` 작성

```yaml
replicaCount: 2

image:
  repository: ghcr.io/example/shop-api
  pullPolicy: IfNotPresent
  tag: "" # 비어 있으면 Chart.yaml의 appVersion 사용

service:
  type: ClusterIP
  port: 80
  targetPort: 8080

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 256Mi

env:
  LOG_LEVEL: info
  SPRING_PROFILES_ACTIVE: prod

autoscaling:
  enabled: false
  minReplicas: 2
  maxReplicas: 6
  targetCPUUtilizationPercentage: 70
```

### `templates/_helpers.tpl` 작성

```gotemplate
{{- define "shop-api.fullname" -}}
{{- if .Values.fullnameOverride -}}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" -}}
{{- else -}}
{{- printf "%s-%s" .Release.Name .Chart.Name | trunc 63 | trimSuffix "-" -}}
{{- end -}}
{{- end -}}

{{- define "shop-api.labels" -}}
helm.sh/chart: {{ printf "%s-%s" .Chart.Name .Chart.Version | quote }}
app.kubernetes.io/name: {{ .Chart.Name }}
app.kubernetes.io/instance: {{ .Release.Name }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end -}}
```

### `templates/deployment.yaml` 작성

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "shop-api.fullname" . }}
  labels:
    {{- include "shop-api.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      app.kubernetes.io/name: {{ .Chart.Name }}
      app.kubernetes.io/instance: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app.kubernetes.io/name: {{ .Chart.Name }}
        app.kubernetes.io/instance: {{ .Release.Name }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - name: http
              containerPort: {{ .Values.service.targetPort }}
              protocol: TCP
          env:
            {{- range $key, $value := .Values.env }}
            - name: {{ $key }}
              value: {{ $value | quote }}
            {{- end }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

### 템플릿 문법 핵심 치트시트

- `{{- ... -}}`: 좌우 하이픈(`-`)을 붙이면 템플릿 태그 앞뒤의 불필요한 공백과 줄바꿈을 제거합니다.
- `| nindent 4`: 줄바꿈 후 지정한 칸수(4칸)만큼 들여쓰기를 추가합니다. YAML 구조가 깨지지 않게 해주는 필수 함수입니다.
- `| toYaml`: 맵/리스트 객체를 그대로 YAML 문자열로 직렬화합니다.
- `| quote`: 숫자가 문자열로 해석되어야 하는 값(`env` 값, 버전 번호 등)에 큰따옴표를 붙입니다.
- `| default "fallback"`: 값이 비어 있거나 `nil`일 때 기본값을 반환합니다.

## 13.4 환경별 Values 분리와 배포 검증

운영에서는 `--set` 옵션을 길게 나열하기보다 환경별 파일(`values-dev.yaml`, `values-prod.yaml`)을 Git에 저장해 관리합니다.

```yaml
# values-prod.yaml
replicaCount: 4
image:
  tag: "1.2.5"
resources:
  requests:
    cpu: 500m
    memory: 512Mi
  limits:
    cpu: "1"
    memory: 1Gi
autoscaling:
  enabled: true
  minReplicas: 4
  maxReplicas: 12
```

배포 전에는 반드시 정적 검증과 렌더링 확인을 거칩니다.

```bash
# 1. 차트 문법 및 모범 사례 검사
helm lint ./shop-api -f values-prod.yaml

# 2. 실제 클러스터에 적용하지 않고 렌더링 결과만 확인
helm template shop-prod ./shop-api -f values-prod.yaml -n prod

# 3. 서버 사이드 드라이런으로 API 스키마 검증
helm upgrade --install shop-prod ./shop-api \
  -f values-prod.yaml -n prod --dry-run=server

# 4. 실제 배포
helm upgrade --install shop-prod ./shop-api \
  -f values-prod.yaml -n prod --atomic --cleanup-on-fail
```

### Helm Hooks와 OCI 차트 배포

데이터베이스 마이그레이션처럼 Deployment 배포 **직전**에 실행해야 하는 작업은 Helm **Hook** 어노테이션을 Job에 붙여 처리합니다.

```yaml
metadata:
  name: {{ include "shop-api.fullname" . }}-migrate
  annotations:
    "helm.sh/hook": pre-install,pre-upgrade
    "helm.sh/hook-weight": "-5"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
```

또한 사내 차트를 패키징해 OCI 레지스트리에 푸시하면 버전 관리가 더욱 간결해집니다.

```bash
helm package ./shop-api
helm push shop-api-0.1.0.tgz oci://ghcr.io/example/charts
helm upgrade --install shop-prod oci://ghcr.io/example/charts/shop-api --version 0.1.0 -n prod
```

## 13.5 자주 겪는 함정과 모범 사례

- **ConfigMap 변경 시 Pod가 재시작되지 않는 문제**: Helm은 Deployment 스펙이 바뀌지 않으면 Pod를 롤링 재시작하지 않습니다. `template.metadata.annotations`에 `checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}`을 추가하면 설정 변경 시 자동으로 재배포됩니다.
- **`values.yaml`의 깊은 병합과 리스트 덮어쓰기**: 맵(dict)은 깊은 병합(Deep Merge)되지만 리스트(array)는 **통째로 덮어써집니다**. 예를 들어 `values-prod.yaml`에 `tolerations` 항목 하나만 추가해도 기본값의 나머지 항목은 사라집니다.
- **차트 `version` vs `appVersion` 혼동**: `version`은 템플릿이나 기본값이 바뀔 때 올리고, `appVersion`은 애플리케이션 컨테이너 이미지가 바뀔 때 올립니다.
- **민감 정보 평문 커밋 금지**: 비밀번호나 API 키를 `values-prod.yaml`에 그대로 적지 말고 `helm-secrets`(SOPS/KMS)나 External Secrets Operator를 연동하세요.

## 요약

1. **Helm 3**는 Tiller 없이 kubeconfig 권한으로 동작하며, 차트(패키지)·릴리스(설치 인스턴스)·리비전(이력)으로 애플리케이션 수명주기를 관리합니다.
2. `Chart.yaml`, `values.yaml`, `templates/`, `_helpers.tpl` 구조로 재사용 가능한 차트를 구성하고 `nindent`, `toYaml`, `quote` 같은 템플릿 함수를 적극 활용합니다.
3. 배포 전 `helm lint` → `helm template` → `helm upgrade --install --dry-run=server` 순서로 검증하고, 운영에서는 `--atomic` 옵션으로 실패 시 자동 롤백을 보장합니다.
4. `checksum/config` 어노테이션과 Helm Hooks(`pre-install`, `pre-upgrade`)를 활용하면 실무 배포 안정성이 크게 향상됩니다.

## 연습문제

1. `helm create my-web`으로 차트를 생성하고, `values-dev.yaml`(`replicaCount: 1`)과 `values-staging.yaml`(`replicaCount: 3`)을 만든 뒤 `helm template` 결과를 비교하세요.
2. 13.3절의 `templates/deployment.yaml`에 `ConfigMap`을 추가하고, `checksum/config` 어노테이션을 넣어 설정 값 변경 시 Pod 템플릿 해시가 바뀌는지 `helm template`으로 확인하세요.
3. `templates/migrate-job.yaml`을 작성해 `pre-upgrade` 훅으로 동작하도록 만들고, `hook-delete-policy` 옵션별 차이를 정리하세요.
4. `helm upgrade`로 존재하지 않는 이미지 태그를 배포한 뒤 `--atomic` 옵션이 없을 때와 있을 때의 `helm history` 차이를 비교하세요.

---

[◀ 이전: 12장. 보안과 RBAC, NetworkPolicy](ch12-보안과RBAC_NetworkPolicy.md) | [📖 목차](00-목차.md) | [다음: 14장. Kustomize와 GitOps 입문 ▶](ch14-Kustomize와GitOps입문.md)
