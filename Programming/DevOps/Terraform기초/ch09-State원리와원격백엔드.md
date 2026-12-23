# 9장. State 원리와 원격 백엔드

[◀ 이전: 반복문과 동적 블록](ch08-반복문과동적블록.md) | [📖 목차](00-목차.md) | [다음: 모듈 설계와 재사용성 ▶](ch10-모듈설계와재사용성.md)

---

Terraform의 핵심은 **원하는 상태(Desired State)** 를 코드로 선언하면, Terraform이 **현재 상태(Current State)** 와 비교해 그 차이(Diff)만 적용해 준다는 점입니다. 여기서 현재 상태를 기록해 두는 지도가 바로 **State(`terraform.tfstate`)** 입니다.

혼자 실습할 때는 로컬 디스크의 `terraform.tfstate` 파일만으로 충분하지만, 두 명 이상의 엔지니어가 협업하거나 CI/CD 파이프라인에서 인프라를 배포하는 순간 로컬 State는 치명적인 약점이 됩니다. 이 장에서는 State 파일의 내부 구조와 역할, 원격 백엔드(특히 AWS S3 + 잠금 메커니즘), 상태 격리 및 조회(`terraform_remote_state`), 그리고 State를 안전하게 다루는 CLI 명령어를 살펴봅니다.

---

## 9.1 Terraform State의 역할과 내부 구조

State는 JSON 형식의 파일로, 크게 네 가지 핵심 역할을 수행합니다.

1. **실제 리소스와의 매핑(Mapping)**: `.tf` 파일의 논리적 주소(`aws_vpc.main`)와 클라우드에 생성된 실제 리소스 ID(`vpc-0abc123def4567890`)를 연결합니다.
2. **메타데이터 추적**: 리소스 간 암묵적·명시적 의존성(`dependencies`)과 사용된 프로바이더 버전 정보를 저장합니다.
3. **성능 최적화(캐싱)**: `terraform plan` 실행 시 클라우드 API에서 읽어온 마지막 속성값을 캐시하여 대규모 인프라의 비교 속도를 높입니다(`-refresh=false`로 API 호출을 건너뛸 수도 있음).
4. **팀 협업의 단일 진실 공급원(Single Source of Truth)**: 모든 팀원이 동일한 인프라 상태를 기준으로 변경 사항을 계산합니다.

### State 파일 구조 엿보기

간단한 리소스를 배포한 뒤 생성되는 `terraform.tfstate`의 핵심 필드는 다음과 같습니다.

```json
{
  "version": 4,
  "terraform_version": "1.10.5",
  "serial": 3,
  "lineage": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "outputs": {
    "vpc_id": {
      "value": "vpc-0abc123def4567890",
      "type": "string"
    }
  },
  "resources": [
    {
      "mode": "managed",
      "type": "aws_vpc",
      "name": "main",
      "provider": "provider[\"registry.terraform.io/hashicorp/aws\"]",
      "instances": [
        {
          "schema_version": 1,
          "attributes": {
            "id": "vpc-0abc123def4567890",
            "cidr_block": "10.0.0.0/16",
            "tags": {
              "Name": "main-vpc"
            }
          }
        }
      ]
    }
  ]
}
```

| 필드 | 의미 |
|---|---|
| `version` | State 파일 스키마 버전 (현재 v4) |
| `serial` | State가 변경될 때마다 1씩 증가하는 일련번호 (충돌 감지용) |
| `lineage` | State 최초 생성 시 부여되는 고유 UUID (서로 다른 State 덮어쓰기 방지) |
| `outputs` | `output` 블록의 값과 타입 |
| `resources` | 관리 대상(`managed`) 및 데이터 소스(`data`) 리소스의 전체 속성 스냅샷 |

> [!CAUTION]
> **State 파일은 절대로 Git 저장소에 커밋하지 마세요.**
> `sensitive = true`로 표시된 변수나 RDS 마스터 비밀번호, IAM Access Key, TLS 개인키 같은 민감 정보가 State 파일 안에는 **평문(Plaintext)** 으로 저장됩니다. `.gitignore`에 `*.tfstate`, `*.tfstate.*`를 반드시 추가하세요.

---

## 9.2 로컬 백엔드의 한계와 원격 백엔드

기본적으로 Terraform은 `local` 백엔드를 사용합니다. 팀 환경에서 로컬 State를 쓰면 다음과 같은 문제가 즉시 발생합니다.

- **공유 불가**: 개발자 A가 만든 VPC를 개발자 B의 Terraform은 알지 못합니다.
- **동시 실행 충돌**: 두 사람이 동시에 `terraform apply`를 실행하면 State가 손상되거나 중복 리소스가 생성됩니다.
- **보안 취약**: 민감한 정보가 개인 노트북에 평문으로 방치됩니다.
- **분실 위험**: 노트북 고장이나 실수로 파일이 삭제되면 인프라 관리 연결고리가 끊어집니다.

**원격 백엔드(Remote Backend)** 는 이 문제를 세 가지 기능으로 해결합니다.

1. **원격 저장 및 버전 관리**: S3, GCS, Azure Blob Storage, HCP Terraform 등 중앙 저장소에 State 보관
2. **암호화 및 접근 제어**: 저장 시(At-Rest) 및 전송 중(In-Transit) 암호화, IAM 최소 권한 제어
3. **상태 잠금(State Locking)**: 누군가 `apply`나 `plan`을 수행하는 동안 다른 실행이 State를 수정하지 못하도록 락(Lock) 획득

```mermaid
flowchart LR
    DevA["엔지니어 A / CI"] -->|"1. Lock 획득"| Lock["잠금 저장소 (S3 .tflock / DynamoDB)"]
    DevB["엔지니어 B"] -.->|"차단됨 (Lock 획득 실패)"| Lock
    DevA -->|"2. State 읽기/쓰기"| Store["원격 저장소 (S3 버킷, 암호화+버전관리)"]
```

### 주요 원격 백엔드 비교

| 백엔드 | 제공처 | 상태 잠금 방식 | 특징 |
|---|---|---|---|
| `s3` | AWS | S3 네이티브(`.tflock`) 또는 DynamoDB | AWS 실무의 사실상 표준 |
| `gcs` | GCP | 네이티브 지원 | 버킷 객체 생성 조건을 이용한 자체 잠금 |
| `azurerm` | Azure | 네이티브 지원 | Blob Lease 기반 자체 잠금 |
| `remote` / `cloud` | HashiCorp | 네이티브 지원 | HCP Terraform 연동, UI/RBAC/원격 실행 제공 |
| `http` | 범용 | 선택적(`lock_address`) | GitLab Managed Terraform State 등과 연동 |

---

## 9.3 AWS S3 원격 백엔드 구축 실전

실무에서는 원격 백엔드를 저장할 **S3 버킷(및 선택적으로 DynamoDB 테이블)** 을 먼저 별도의 부트스트랩(Bootstrap) 코드로 생성한 뒤, 실제 프로젝트들이 그 버킷을 백엔드로 참조하도록 구성합니다.

### 1단계: 백엔드용 인프라 생성 (부트스트랩)

```hcl
# bootstrap/main.tf
terraform {
  required_version = ">= 1.10"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.80"
    }
  }
}

provider "aws" {
  region = "ap-northeast-2"
}

resource "aws_s3_bucket" "tfstate" {
  bucket = "myorg-prod-terraform-state-2026"

  # 실수로 버킷을 삭제하는 사고 방지
  lifecycle {
    prevent_destroy = true
  }

  tags = {
    Name    = "terraform-state"
    Purpose = "iac-backend"
  }
}

# 실수로 State가 덮어쓰이거나 손상됐을 때 복구하기 위해 버전 관리 필수
resource "aws_s3_bucket_versioning" "tfstate" {
  bucket = aws_s3_bucket.tfstate.id

  versioning_configuration {
    status = "Enabled"
  }
}

# 기본 암호화(SSE-S3 또는 SSE-KMS) 활성화
resource "aws_s3_bucket_server_side_encryption_configuration" "tfstate" {
  bucket = aws_s3_bucket.tfstate.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

# 모든 퍼블릭 접근 차단
resource "aws_s3_bucket_public_access_block" "tfstate" {
  bucket = aws_s3_bucket.tfstate.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# HTTP(비암호화) 요청 거부 정책
resource "aws_s3_bucket_policy" "enforce_tls" {
  bucket = aws_s3_bucket.tfstate.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid       = "DenyInsecureTransport"
        Effect    = "Deny"
        Principal = "*"
        Action    = "s3:*"
        Resource = [
          aws_s3_bucket.tfstate.arn,
          "${aws_s3_bucket.tfstate.arn}/*"
        ]
        Condition = {
          Bool = {
            "aws:SecureTransport" = "false"
          }
        }
      }
    ]
  })
}
```

> [!NOTE]
> **S3 네이티브 상태 잠금 vs DynamoDB 테이블**
> - **Terraform 1.10+ (권장 최신 방식)**: `use_lockfile = true` 옵션을 사용하면 별도의 DynamoDB 테이블 없이 S3의 조건부 쓰기(`If-None-Match`) 기능을 이용해 `.tflock` 파일로 상태 잠금을 처리합니다. Terraform 1.10에서는 실험적 기능, 1.11부터 정식 기능(GA)으로 제공됩니다.
> - **Terraform 1.9 이하 또는 레거시 환경**: 아래와 같이 파티션 키가 `LockID`(String)인 DynamoDB 테이블을 생성하고 `dynamodb_table` 인수로 지정해야 합니다.

```hcl
# Terraform 1.9 이하 호환이 필요한 경우에만 추가
resource "aws_dynamodb_table" "tfstate_lock" {
  name         = "myorg-terraform-locks"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }
}
```

### 2단계: 프로젝트에 `backend "s3"` 설정

`backend` 블록 내부에는 **변수(`var.xxx`)나 로컬 값(`local.xxx`)을 사용할 수 없습니다.** 백엔드 초기화(`terraform init`)는 표현식을 평가하기 전에 실행되기 때문입니다.

```hcl
# app/backend.tf
terraform {
  required_version = ">= 1.10"

  backend "s3" {
    bucket       = "myorg-prod-terraform-state-2026"
    key          = "network/prod/terraform.tfstate"
    region       = "ap-northeast-2"
    encrypt      = true
    use_lockfile = true # Terraform 1.10+ 네이티브 잠금 (1.9 이하는 dynamodb_table = "myorg-terraform-locks")
  }
}
```

기존 로컬 State가 있는 디렉터리에서 이 파일을 추가하고 초기화하면, Terraform이 자동으로 원격 저장소로 마이그레이션을 제안합니다.

```bash
terraform init -migrate-state
```

```text
Initializing the backend...
Do you want to copy existing state to the new backend?
  Pre-existing state was found while migrating the previous "local" backend to the
  newly configured "s3" backend. No existing state was found in the newly
  configured "s3" backend. Do you want to copy this state to the new backend?
  Enter "yes" to copy and "no" to start with an empty state.

  Enter a value: yes

Successfully configured the backend "s3"! Terraform will automatically
use this backend unless the backend configuration changes.
```

> [!TIP]
> 환경별로 `bucket`이나 `key`만 다르게 설정하고 싶다면 `backend "s3" {}` 처럼 비워두고, **부분 설정(Partial Configuration)** 파일(`backend-prod.hcl`)과 `terraform init -backend-config=backend-prod.hcl` 명령어를 조합할 수 있습니다.

---

## 9.4 상태 잠금(State Locking)의 동작과 강제 해제

팀원 A가 `terraform apply`를 실행하는 동안 팀원 B가 동시에 `terraform plan`을 실행하면 다음과 같은 오류가 표시됩니다.

```text
Error: Error acquiring the state lock

Lock Info:
  ID:        9f8e7d6c-5b4a-3210-fedc-ba9876543210
  Path:      myorg-prod-terraform-state-2026/network/prod/terraform.tfstate
  Operation: OperationTypeApply
  Who:       alice@macbook.local
  Version:   1.10.5
  Created:   2026-12-23 21:20:15.123456 +0000 UTC
```

CI/CD 잡이 강제 종료되어 락이 고아(Orphan) 상태로 남았을 때만, 다른 실행이 없음을 확실히 확인한 뒤 수동으로 해제합니다.

```bash
terraform force-unlock 9f8e7d6c-5b4a-3210-fedc-ba9876543210
```

> [!WARNING]
> 누군가 실제로 `apply` 중일 때 `force-unlock`을 실행하면 State 파일이 손상되어 리소스 추적 정보가 영구적으로 어긋날 수 있습니다. 반드시 CI 파이프라인과 팀원 상태를 확인한 뒤 실행하세요.

---

## 9.5 다른 State의 출력값 참조: `terraform_remote_state`

인프라 규모가 커지면 하나의 거대한 State 대신 계층별(예: `network`, `database`, `app`)로 State를 분리합니다. 이때 `app` 스택이 `network` 스택에서 생성한 `vpc_id`나 `private_subnet_ids`를 읽으려면 `terraform_remote_state` 데이터 소스를 사용합니다.

```hcl
data "terraform_remote_state" "network" {
  backend = "s3"

  config = {
    bucket = "myorg-prod-terraform-state-2026"
    key    = "network/prod/terraform.tfstate"
    region = "ap-northeast-2"
  }
}

resource "aws_security_group" "app" {
  name   = "app-sg"
  vpc_id = data.terraform_remote_state.network.outputs.vpc_id
}
```

> [!TIP]
> **보안 팁**: `terraform_remote_state`는 대상 State 파일 **전체**를 읽어올 수 있는 S3 읽기 권한을 요구합니다. 대상 State에 민감 정보가 많다면 `terraform_remote_state` 대신, 네트워크 스택이 `aws_ssm_parameter`에 `vpc_id`를 저장하고 앱 스택이 `data "aws_ssm_parameter"`로 조회하는 **느슨한 결합(Loose Coupling)** 패턴을 권장합니다.

---

## 9.6 State 관리 핵심 CLI 명령어

State 파일은 절대로 텍스트 에디터로 직접 편집하지 말고, 반드시 `terraform state` 하위 명령어를 사용합니다.

| 명령어 | 설명 |
|---|---|
| `terraform state list` | State에 등록된 모든 리소스 주소 나열 |
| `terraform state show <주소>` | 특정 리소스의 상세 속성 출력 |
| `terraform state mv <원본> <대상>` | State 내 리소스 주소 변경 (또는 코드의 `moved` 블록 사용) |
| `terraform state rm <주소>` | 실제 클라우드 리소스는 유지한 채 State에서만 관리 해제 |
| `terraform state pull` | 원격 State JSON을 표준 출력(stdout)으로 확인 |
| `terraform state push` | 로컬 State JSON을 원격으로 강제 업로드 (비상 복구용) |

```bash
# 관리 중인 리소스 목록 조회
terraform state list

# 특정 서브넷의 실제 AWS 속성 확인
terraform state show 'aws_subnet.this["public-a"]'

# 리소스를 Terraform 관리 대상에서만 제거 (실제 AWS 리소스는 삭제되지 않음)
terraform state rm aws_s3_bucket.legacy_logs
```

> [!NOTE]
> Terraform 1.1+에서는 `terraform state mv` 명령어를 직접 치는 대신 코드에 `moved` 블록을, 1.7+에서는 `terraform state rm` 대신 코드에 `removed` 블록(`lifecycle { destroy = false }`)을 작성하는 **선언형 State 리팩터링**이 표준입니다. Git 이력과 코드 리뷰로 상태 변경이 투명하게 남기 때문입니다.

---

## 요약

- State(`terraform.tfstate`)는 코드와 실제 인프라를 매핑하고 메타데이터·캐시를 보관하는 JSON 파일이며, 민감 정보가 평문으로 포함되므로 **절대 Git에 커밋하지 않아야 합니다.**
- 팀 협업과 CI/CD를 위해 S3 등 원격 백엔드를 사용하고 **버전 관리, 암호화, 퍼블릭 접근 차단, 상태 잠금(Locking)** 을 반드시 활성화합니다.
- Terraform 1.10+에서는 `use_lockfile = true`로 별도 DynamoDB 테이블 없이 S3 네이티브 상태 잠금을 구성할 수 있으며, 1.9 이하에서는 `dynamodb_table`을 사용합니다.
- `backend` 블록에는 변수나 로컬 값을 쓸 수 없으며, 환경별 설정이 필요하면 `-backend-config` 부분 설정을 활용합니다.
- State를 수동으로 편집하지 말고 `terraform state` 명령어 또는 `moved`/`removed` 선언형 블록을 사용합니다.

---

## 연습문제

1. **원격 백엔드 설계**: `bootstrap/` 디렉터리에 버전 관리, AES256 암호화, 퍼블릭 접근 차단, TLS 강제 정책이 포함된 S3 State 버킷 코드를 작성하고, 실제 계정이 없다면 `terraform validate`로 구문을 검증해 보세요.
2. **State 조회 실습**: 아무 리소스(예: `random_pet` 또는 `aws_vpc`)를 2개 생성한 뒤 `terraform state list`와 `terraform state show`로 내부 속성을 조회해 보세요. `lineage`와 `serial` 값이 `apply` 전후에 어떻게 변하는지 확인하세요.
3. **부분 설정 구성**: `backend "s3" {}` 빈 블록과 `env/dev.s3.tfbackend`, `env/prod.s3.tfbackend` 파일을 작성하고, `terraform init -reconfigure -backend-config=...` 명령어로 백엔드 키를 전환하는 흐름을 정리해 보세요.
4. **보안 분석**: `terraform_remote_state` 데이터 소스를 사용할 때 최소 권한 원칙(Least Privilege) 관점에서 어떤 단점이 생기는지 설명하고, 이를 SSM Parameter Store로 대체하는 구조를 코드로 설계해 보세요.

---

[◀ 이전: 반복문과 동적 블록](ch08-반복문과동적블록.md) | [📖 목차](00-목차.md) | [다음: 모듈 설계와 재사용성 ▶](ch10-모듈설계와재사용성.md)
