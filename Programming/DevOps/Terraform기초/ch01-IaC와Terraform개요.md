# 1장. IaC와 Terraform 개요

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 설치와 첫 번째 리소스 배포 ▶](ch02-설치와첫번째리소스배포.md)

---

클라우드 인프라를 처음 다룰 때는 웹 콘솔에 로그인해 버튼 몇 번으로 서버와 네트워크를 만드는 방식이 가장 직관적입니다. 하지만 서비스가 성장하고 환경이 개발(dev)·스테이징(staging)·운영(prod)으로 늘어나면, 수동 클릭에 의존하는 방식은 빠르게 한계에 부딪힙니다.

이 장에서는 **Infrastructure as Code (IaC)**가 왜 현대 인프라 운영의 표준이 되었는지 살펴보고, Terraform의 핵심 철학·아키텍처·실행 워크플로·State 구조를 전체적으로 조망합니다.

---

## 1.1 수동 인프라 운영의 한계와 IaC의 등장

수동으로 인프라를 구축하고 운영하는 환경을 흔히 **ClickOps**라고 부릅니다. ClickOps가 소규모 환경에서는 편리하지만, 팀과 시스템이 커질수록 다음과 같은 구조적 문제를 일으킵니다.

| 문제 영역 | ClickOps (수동 운영) | IaC (코드 기반 운영) |
|---|---|---|
| **재현성** | 운영 환경과 동일한 스테이징을 다시 만들기 어렵고 누락이 발생 | 동일한 코드로 여러 환경을 일관되게 생성 |
| **변경 추적** | 콘솔에서 누가, 언제, 왜 옵션을 바꿨는지 파악하기 어려움 | Git 커밋 이력과 Pull Request(PR)로 모든 변경 맥락 기록 |
| **리뷰와 승인** | 변경 후 장애가 발생해야 문제를 인지하는 경우가 많음 | `plan` 결과를 PR로 리뷰하고 승인 후 배포 |
| **복구 속도** | 리소스 오삭제 시 기억이나 위키 문서에 의존해 수동 복구 | 코드와 자동화 파이프라인으로 신속하게 재생성 |
| **문서화** | 실제 인프라와 문서가 금방 어긋남(문서 부패) | 코드 자체가 최신 인프라 상태를 설명하는 문서 역할 수행 |

IaC의 핵심은 단순히 "인프라를 텍스트 파일로 적는다"는 데 있지 않습니다. **소프트웨어 엔지니어링에서 검증된 관행**(버전 관리, 코드 리뷰, 자동화된 테스트, CI/CD 배포)을 인프라 운영에도 그대로 적용할 수 있게 해준다는 점이 본질입니다.

---

## 1.2 선언적(Declarative) vs 명령형(Imperative) 접근 방식

인프라를 코드로 다루는 방식은 크게 **명령형(Imperative)**과 **선언적(Declarative)**으로 나뉩니다.

### 명령형(Imperative) 접근: "어떻게(How) 만들 것인가"

명령형 방식에서는 원하는 상태를 만들기 위한 **절차와 순서**를 직접 코드로 작성합니다. 예를 들어 AWS CLI나 셸 스크립트가 여기에 속합니다.

```bash
# 명령형 예시: 절차를 직접 지정
aws ec2 create-vpc --cidr-block 10.0.0.0/16
aws ec2 create-subnet --vpc-id vpc-0123456789abcdef0 --cidr-block 10.0.1.0/24
```

이 스크립트를 두 번 실행하면 어떻게 될까요? 이미 VPC가 존재하는지 확인하는 예외 처리 코드를 직접 넣지 않으면 중복 VPC가 생기거나 오류가 발생합니다.

### 선언적(Declarative) 접근: "무엇(What)을 원하는가"

선언적 방식에서는 최종적으로 도달해야 할 **목표 상태(Desired State)**만 정의합니다. 그 상태에 도달하기 위해 어떤 API를 어떤 순서로 호출할지는 도구가 계산합니다.

```hcl
# 선언적 예시: 목표 상태만 정의
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "app-vpc"
  }
}

resource "aws_subnet" "public_a" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

이 코드를 처음 실행하면 VPC와 서브넷을 생성합니다. 같은 코드를 수정 없이 다시 실행하면 "이미 목표 상태와 일치함"을 확인하고 아무 변경도 하지 않습니다. 이런 성질을 **멱등성(Idempotency)**이라고 합니다.

> **참고**: Terraform은 철저하게 선언적 모델을 따릅니다. 덕분에 운영자는 "지금 VPC가 이미 있는지"를 매번 분기문으로 검사하지 않아도 됩니다.

---

## 1.3 IaC 도구 비교: Terraform, OpenTofu, Ansible, CloudFormation, Pulumi

IaC 생태계에는 목적이 조금씩 다른 여러 도구가 존재합니다. 각 도구의 강점을 이해하면 적재적소에 조합할 수 있습니다.

| 도구 | 주요 목적 | 언어/형식 | 클라우드 지원 | State 관리 |
|---|---|---|---|---|
| **Terraform** | 인프라 프로비저닝 | HCL (선언적) | 멀티 클라우드 / SaaS | 명시적 State 파일 |
| **OpenTofu** | 인프라 프로비저닝 (Terraform 오픈소스 포크) | HCL (Terraform 호환) | 멀티 클라우드 / SaaS | 명시적 State 파일 |
| **CloudFormation** | AWS 전용 인프라 프로비저닝 | YAML / JSON (선언적) | AWS 전용 | AWS 서비스 내부 관리 |
| **Ansible** | 구성 관리(OS 패키지, 설정 파일 배포) | YAML (절차+선언 혼합) | 에이전트리스 SSH/API | 별도 State 없음 |
| **Pulumi** | 범용 프로그래밍 언어 기반 프로비저닝 | TypeScript, Python, Go 등 | 멀티 클라우드 | 명시적 State 파일 |

### Terraform과 OpenTofu의 관계

2023년 HashiCorp가 Terraform의 라이선스를 MPL 2.0에서 BSL(Business Source License)로 변경한 이후, 리눅스 재단 산하에서 완전한 오픈소스 포크인 **OpenTofu**가 출범했습니다. 현재도 두 도구는 대부분의 HCL 문법과 Provider 생태계를 공유합니다.

이 책의 예제는 **Terraform 1.9 이상**을 기준으로 작성하되, 핵심 개념과 HCL 문법 대부분이 **OpenTofu 1.8 이상**과도 호환되도록 구성했습니다. State 암호화처럼 OpenTofu 전용 기능이나 Terraform 전용 신기능이 나오는 경우에만 별도로 구분해 안내합니다.

### Terraform vs Ansible은 경쟁 관계가 아닌 보완 관계

실무에서는 "인프라 생성(Provisioning)"과 "서버 내부 설정(Configuration Management)"을 구분하는 경우가 많습니다.

- **Terraform**: VPC, 서브넷, 로드 밸런서, RDS, Kubernetes 클러스터, IAM 역할 같은 **기반 인프라**를 생성하고 수명 주기를 관리합니다.
- **Ansible / Packer**: 생성된 가상 머신 내부에 패키지를 설치하고, 보안 패치를 적용하며, 설정 파일을 배치합니다.

---

## 1.4 Terraform 아키텍처와 핵심 구성 요소

Terraform은 단일 바이너리 CLI처럼 보이지만, 내부적으로는 명확하게 역할이 분리된 구성 요소들이 협력해 동작합니다.

1. **Terraform Core**
   - 사용자가 작성한 `.tf` 파일(HCL)과 현재 상태 파일(`terraform.tfstate`)을 읽어 들입니다.
   - 두 상태를 비교해 리소스 변경 계획을 계산하고, 리소스 간 의존성을 분석해 **방향성 비순환 그래프(DAG, Directed Acyclic Graph)**를 생성합니다.
   - 그래프에 따라 독립적인 리소스는 병렬로 생성·수정·삭제하도록 작업을 조율합니다.

2. **Provider 플러그인**
   - Terraform Core 자체는 AWS나 GCP의 API를 모릅니다. 실제 클라우드 서비스나 SaaS(GitHub, Datadog, Cloudflare 등)의 API와 통신하는 번역기 역할을 **Provider**가 담당합니다.
   - `terraform init`을 실행하면 필요한 Provider 바이너리가 `.terraform/providers/` 디렉터리에 다운로드됩니다.
   - Provider와 Core는 로컬 gRPC 인터페이스로 통신합니다.

3. **Backend**
   - State 파일(`terraform.tfstate`)을 어디에 저장하고, 동시 실행을 어떻게 잠글지(Locking) 결정하는 계층입니다.
   - 기본값은 로컬 디스크(`local`)이지만, 팀 협업 시에는 `s3`, `gcs`, `azurerm` 같은 원격 백엔드를 사용합니다.

---

## 1.5 Terraform 핵심 워크플로

Terraform으로 인프라를 배포하는 작업은 대부분 **코드 작성 → `init` → `plan` → `apply`**의 일관된 흐름을 따릅니다.

![Terraform 핵심 워크플로](images/terraform-workflow.svg)

각 단계의 역할은 다음과 같습니다.

1. **HCL 코드 작성 (Write)**
   - `.tf` 확장자 파일에 필요한 리소스, 변수, 출력 값을 선언적으로 정의합니다.
   - 변경 내용은 Git 브랜치에 커밋하고 PR로 관리하는 것이 표준입니다.

2. **초기화 (`terraform init`)**
   - 작업 디렉터리에서 가장 먼저 실행하는 명령입니다.
   - 필요한 Provider 플러그인과 외부 모듈을 다운로드하고, Backend 설정을 초기화합니다.
   - Provider 버전이나 Backend 설정이 바뀌면 다시 실행해야 합니다.

3. **실행 계획 수립 (`terraform plan`)**
   - 현재 State와 실제 클라우드 리소스를 조회(Refresh)한 뒤, 작성한 HCL 코드와 비교합니다.
   - **인프라를 실제로 변경하지 않고** 어떤 리소스가 생성(`+`), 수정(`~`), 삭제(`-`), 재생성(`-/+`)될지 미리 보여줍니다.

4. **변경 적용 (`terraform apply`)**
   - `plan` 결과를 사용자에게 보여주고 승인을 받은 뒤(또는 저장된 plan 파일을 전달받아), Provider API를 호출해 실제 인프라를 변경합니다.
   - 작업이 완료되면 최신 리소스 ID와 속성을 State 파일에 업데이트합니다.

> **주의**: 실무에서 `terraform plan` 확인 없이 곧바로 `terraform apply -auto-approve`를 습관적으로 실행하는 것은 매우 위험합니다. 특히 데이터베이스나 VPC처럼 파괴적 변경(`-/+`, `-`)이 발생하면 데이터 유실이나 서비스 중단으로 이어질 수 있습니다.

---

## 1.6 State와 팀 협업 아키텍처 미리보기

Terraform이 선언적 도구가면서도 "어떤 리소스를 내가 만들고 관리 중인지" 정확히 아는 이유는 **State 파일(`terraform.tfstate`)** 덕분입니다. State는 HCL 코드의 리소스 블록(`aws_vpc.main`)과 실제 클라우드 리소스 ID(`vpc-0a1b2c3d4e5f6`)를 1:1로 매핑하는 JSON 문서입니다.

혼자 학습할 때는 로컬 디스크에 State 파일을 두어도 괜찮지만, 여러 명이 동시에 작업하거나 CI/CD 파이프라인이 배포를 담당하는 순간에는 아래 그림과 같은 **원격 State 아키텍처**가 필수입니다.

![Terraform State 아키텍처와 팀 협업 구조](images/terraform-state-architecture.svg)

위 구조의 핵심 요소 세 가지는 9장에서 자세히 실습하지만, 지금부터 개념을 잡아두면 이후 모든 장을 이해하기 쉬워집니다.

- **Remote Backend (S3 / GCS 등)**: State 파일을 중앙에 저장해 모든 팀원과 CI/CD가 동일한 최신 상태를 바라보게 합니다. 버전 관리와 암호화(KMS)를 함께 활성화해 사고와 정보 유출을 방지합니다.
- **State Locking (DynamoDB / S3 Lockfile 등)**: 두 명이 동시에 `apply`를 실행하면 State 파일이 꼬이거나 리소스가 중복 생성될 수 있습니다. 실행 중 잠금을 획득해 동시 변경을 차단합니다.
- **Resource Graph & Drift Detection**: 최신 State를 기준으로 의존성 그래프(DAG)를 구성하고, 누군가 콘솔에서 몰래 변경한 **Drift(코드와 실제 인프라의 불일치)**를 감지합니다.

> **보안 경고**: State 파일에는 데이터베이스 비밀번호, TLS 개인키, 액세스 토큰 등 민감한 값이 **평문**으로 저장될 수 있습니다. 따라서 **`terraform.tfstate` 파일은 절대 Git 저장소에 커밋해서는 안 됩니다.**

---

## 1.7 변경 불가능한 인프라(Immutable Infrastructure)와 멱등성

IaC와 함께 자주 등장하는 두 가지 중요한 설계 원칙이 있습니다.

### 1. 변경 불가능한 인프라 (Immutable Infrastructure)

기존 서버에 SSH로 접속해 패키지를 올리고 설정을 덧붙이는 방식(**Mutable**, 가변 인프라)은 시간이 지날수록 서버마다 미묘하게 다른 상태(**Configuration Drift**)를 만들어냅니다. 반면 변경 불가능한 인프라 모델에서는 변경이 필요할 때 기존 리소스를 패치하지 않고 **새 버전으로 교체한 뒤 이전 리소스를 폐기**합니다.

Terraform에서 특정 리소스 속성(예: EC2의 AMI ID, 서브넷의 CIDR 블록)을 바꿨을 때 `~ update in-place`가 아니라 `-/+ destroy and then create replacement`가 표시되는 것도 이 철학과 맞닿아 있습니다.

### 2. 멱등성 (Idempotency)

같은 코드를 1번 실행하든 10번 실행하든 결과 상태가 동일해야 합니다. Terraform은 매 실행마다 현재 State와 실제 리소스를 비교해 필요한 최소한의 변경(Diff)만 수행하므로, 기본적으로 멱등성을 만족합니다.

---

## 1.8 모범 사례와 흔한 오해

### Terraform 도입 시 흔한 오해

- **"Terraform은 모든 리소스를 대신 배포해 준다?"**
  애플리케이션 코드 배포(예: Docker 이미지 롤링 업데이트, DB 스키마 마이그레이션)까지 Terraform으로 처리하려 하면 상태 관리가 복잡해집니다. 인프라 계층은 Terraform으로, 앱 배포는 CI/CD나 Kubernetes(Argo CD, Helm 등)로 역할을 분리하는 것이 깔끔합니다.
- **"한 번 `apply`하면 끝이다?"**
  누군가 장애 대응 중 콘솔에서 보안 그룹 포트를 임시로 열 수 있습니다. 주기적인 `terraform plan`(Drift 감지)으로 코드와 실제 인프라가 어긋나지 않았는지 점검해야 합니다.
- **"Terraform 코드는 한 파일(`main.tf`)에 다 넣어야 한다?"**
  규모가 커지면 `providers.tf`, `variables.tf`, `outputs.tf`, `network.tf`, `compute.tf`처럼 역할별로 파일을 분리하는 것이 가독성과 리뷰 효율에 유리합니다. Terraform은 실행 시 현재 디렉터리의 모든 `.tf` 파일을 하나로 병합해 읽습니다.

### 초기부터 지킬 모범 사례

1. 모든 Terraform 프로젝트는 **Git 저장소**에서 관리하고, `.gitignore`에 `.terraform/`, `*.tfstate*`, `*.tfvars`(민감 정보 포함 시)를 즉시 등록합니다.
2. Provider와 Terraform **버전을 명시적으로 고정**해 팀원 간 실행 결과 차이를 줄입니다.
3. 변경 사항 적용 전에는 반드시 **`terraform plan` 출력을 검토**하고, 파괴적 변경(`-`, `-/+`)이 의도된 것인지 확인합니다.

---

## 요약

- **IaC**는 인프라를 코드로 정의해 재현성, 변경 추적, 코드 리뷰, 신속한 복구를 가능하게 합니다.
- **Terraform**은 목표 상태만 정의하는 **선언적(Declarative)** 도구이며, **Core · Provider · Backend** 세 계층으로 동작합니다.
- 핵심 워크플로는 **코드 작성 → `terraform init` → `terraform plan` → `terraform apply`**이며, 변경 사항은 `State` 파일에 기록됩니다.
- 팀 협업 환경에서는 로컬 State를 Git에 올리지 말고 **원격 백엔드와 상태 잠금(Locking)**을 사용해야 합니다.

---

## 연습문제

1. 여러분의 팀(또는 과거 프로젝트)에서 수동으로 콘솔 클릭(ClickOps)을 통해 인프라를 관리하다 겪었던 불편함이나 실수 사례를 2가지 떠올리고, 이를 IaC로 전환했을 때 어떤 점이 개선되는지 정리해 보세요.
2. 다음 작업 중 **명령형(Imperative)**에 가까운 것과 **선언적(Declarative)**에 가까운 것을 각각 구분하고 그 이유를 설명해 보세요.
   - A. 셸 스크립트로 `aws s3api create-bucket`을 순차 실행한다.
   - B. HCL 파일에 `resource "aws_s3_bucket" "logs" { ... }` 블록을 정의한다.
   - C. Python 스크립트로 방화벽 규칙 목록을 순회하며 HTTP POST 요청을 보낸다.
3. Terraform과 Ansible의 역할을 비교할 때, "새 웹 서비스용 VPC·ALB·EC2 생성"과 "EC2 내부 Nginx 설치 및 설정 파일 배포"를 각각 어떤 도구로 담당하는 것이 적합한지 설명해 보세요.
4. `terraform.tfstate` 파일을 Git 저장소에 커밋하면 안 되는 이유를 최소 2가지(보안 관점, 협업 관점) 이상 적어 보세요.

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 설치와 첫 번째 리소스 배포 ▶](ch02-설치와첫번째리소스배포.md)
