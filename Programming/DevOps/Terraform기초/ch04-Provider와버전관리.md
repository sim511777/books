# 4장. Provider와 버전 관리

[◀ 이전: 3장. HCL 문법과 데이터 타입](ch03-HCL문법과데이터타입.md) | [📖 목차](00-목차.md) | [다음: 5장. 변수, 출력, 로컬 값 ▶](ch05-변수_출력_로컬값.md)

---

Terraform 자체는 클라우드 API를 직접 알지 못합니다. AWS의 EC2를 만들거나 Kubernetes Deployment를 배포하고, GitHub 저장소를 설정하는 일은 모두 **Provider** 플러그인이 담당합니다. 이 장에서는 Provider의 내부 동작 원리부터 버전 제약 문법, 멀티 리전·멀티 계정을 위한 `alias` 전략, 그리고 팀 전체의 실행 환경을 일관되게 고정하는 Dependency Lock File(`.terraform.lock.hcl`) 관리법까지 실무 중심으로 살펴봅니다.

## 4.1 Provider의 역할과 내부 아키텍처

Terraform은 **Terraform Core**와 **Terraform Provider**라는 두 개의 독립된 프로세스가 통신하는 플러그인 아키텍처로 설계되어 있습니다.

```mermaid
flowchart LR
    Core["Terraform Core\n(HCL 파싱 · State · DAG)"] <-->|"gRPC (로컬 RPC)"| AWS["terraform-provider-aws\n(AWS SDK API 호출)"]
    Core <-->|"gRPC"| Random["terraform-provider-random\n(난수/패스워드 생성)"]
    Core <-->|"gRPC"| K8s["terraform-provider-kubernetes\n(K8s API 호출)"]
    AWS --> AWSAPI["AWS API"]
    K8s --> K8sAPI["Kubernetes API Server"]
```

- **Terraform Core**: `.tf` 파일 파싱, 의존성 그래프(DAG) 계산, State 파일 비교, 실행 계획(Plan) 수립을 담당합니다.
- **Provider Plugin**: 특정 플랫폼(AWS, Azure, GCP, Datadog, Cloudflare 등)의 API와 통신하여 `Create`, `Read`, `Update`, `Delete`(CRUD) 동작을 실제로 수행하는 별도 실행 바이너리입니다.
- **통신 방식**: Terraform Core가 `terraform init`으로 내려받은 Provider 바이너리를 서브프로세스로 실행하고, **gRPC** 프로토콜로 통신합니다.

### Provider Registry 네임스페이스

Terraform 0.13 이후 모든 Provider는 `[hostname]/[namespace]/[type]` 형태의 고유한 소스 주소를 가집니다.

| 예시 주소 | 의미 |
| :--- | :--- |
| `registry.terraform.io/hashicorp/aws` | 공식 HashiCorp AWS Provider (기본 호스트명 생략 가능 → `hashicorp/aws`) |
| `hashicorp/random` | HashiCorp 공식 유틸리티 Provider |
| `terraform-aws-modules/...` | 커뮤니티 네임스페이스 예시 (Registry 공개 Provider) |
| `registry.example.com/platform/internal` | 사내 프라이빗 레지스트리의 커스텀 Provider |

`registry.terraform.io/`는 기본값이므로 일반적으로 `source = "hashicorp/aws"`처럼 네임스페이스와 타입만 적습니다.

## 4.2 `terraform` 블록과 버전 제약 문법

팀 프로젝트에서 가장 흔하게 발생하는 장애 중 하나는 "내 PC에서는 잘 되는데 CI나 동료 PC에서는 Plan 결과가 다르게 나온다"는 문제입니다. 이를 방지하려면 `versions.tf` 파일에 **Terraform CLI 버전**과 **Provider 버전**을 명시적으로 선언해야 합니다.

```hcl
# versions.tf
terraform {
  required_version = ">= 1.9.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.70"
    }

    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
  }
}
```

### 버전 제약 연산자

Semantic Versioning(`MAJOR.MINOR.PATCH`) 기준으로 사용할 수 있는 연산자는 다음과 같습니다.

| 연산자 | 예시 | 허용 범위 | 실무 권장 용도 |
| :--- | :--- | :--- | :--- |
| `=` (또는 생략) | `"= 5.70.0"` / `"5.70.0"` | 정확히 `5.70.0`만 허용 | 재현성이 절대적으로 필요한 루트 모듈 |
| `!=` | `"!= 5.69.1"` | 버그가 있는 특정 버전만 제외 | 알려진 결함 버전 회피 |
| `>`, `>=` | `">= 5.0"` | 지정 버전 이상 | 재사용 가능한 하위 모듈 |
| `<`, `<=` | `"< 6.0"` | 지정 버전 미만 | 메이저 호환성 파괴(Breaking Change) 차단 |
| `~>` | `"~> 5.70"` | `>= 5.70.0, < 6.0.0` | **가장 많이 쓰는 비관적 제약** |
| `~>` | `"~> 5.70.0"` | `>= 5.70.0, < 5.71.0` | 패치 업데이트만 허용할 때 |

> **TIP**: `~>`(Pessimistic Constraint Operator)는 **가장 오른쪽에 있는 자릿수만 증가**를 허용합니다. 따라서 `~> 5.70`은 마이너·패치(`5.71`, `5.99`)를 허용하고, `~> 5.70.0`은 패치(`5.70.1`, `5.70.2`)만 허용합니다. 두 표기의 차이를 반드시 기억하세요.

여러 조건을 쉼표(`,`)로 연결하면 AND 조건이 됩니다.

```hcl
# 5.60 이상, 6.0 미만이지만 5.65.0 버그는 제외
version = ">= 5.60.0, < 6.0.0, != 5.65.0"
```

## 4.3 Provider 설정과 인증 전략

`required_providers`가 "어떤 Provider를 내려받을지" 선언한다면, `provider` 블록은 "그 Provider를 어떻게 설정하고 인증할지" 정의합니다.

```hcl
# providers.tf
provider "aws" {
  region = var.aws_region

  # 로컬 개발 시 사용할 AWS CLI 프로파일 (CI에서는 환경 변수/OIDC 사용 권장)
  # profile = "dev-admin"

  # 모든 AWS 리소스에 공통 태그 자동 부착
  default_tags {
    tags = {
      Environment = var.environment
      ManagedBy   = "Terraform"
      Project     = var.project_name
    }
  }
}
```

### AWS Provider 인증 우선순위와 권장 방식

Provider 블록 안에 Access Key와 Secret Key를 하드코딩하는 것은 **절대 금지**입니다. Terraform AWS Provider는 다음 순서로 자격 증명을 탐색합니다.

1. `provider "aws"` 블록에 명시된 인자(비권장)
2. 환경 변수 (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, `AWS_PROFILE`)
3. 공유 자격 증명 파일 (`~/.aws/credentials` 및 `~/.aws/config`, AWS SSO 포함)
4. 컨테이너 자격 증명 (`ECS` Task Role, `EKS` IRSA/Pod Identity)
5. EC2 인스턴스 프로파일(IMDSv2)

실무에서는 로컬 개발 시 `aws sso login`으로 임시 세션을 발급받아 `AWS_PROFILE` 환경 변수를 지정하고, GitHub Actions 같은 CI/CD 환경에서는 **OIDC 기반 IAM Role Assume**을 사용하는 것이 표준입니다.

```bash
# 로컬 개발 시 AWS SSO 로그인 후 프로파일 지정
aws sso login --profile dev-terraform
export AWS_PROFILE=dev-terraform
terraform plan
```

### `default_tags` 활용 팁

`default_tags`를 설정하면 Provider가 생성하는 거의 모든 AWS 리소스에 지정한 태그가 자동으로 적용됩니다. 개별 리소스에도 `tags`를 지정하면 병합되며, 같은 키가 있으면 리소스 수준 값이 우선합니다. 단, Auto Scaling Group처럼 태그 전파 방식이 특수한 일부 리소스에서는 동작을 문서로 확인해야 합니다.

## 4.4 멀티 리전·멀티 계정을 위한 `alias` 활용

하나의 Terraform 구성에서 서울 리전(`ap-northeast-2`)과 버지니아 북부 리전(`us-east-1`, 예: CloudFront용 ACM 인증서 발급)을 동시에 다뤄야 하거나, 서로 다른 AWS 계정에 리소스를 배포해야 할 때는 `alias` 메타 인자를 사용합니다.

```hcl
# providers.tf
# 기본(Default) Provider — 별칭 없음
provider "aws" {
  region = "ap-northeast-2"

  default_tags {
    tags = {
      ManagedBy = "Terraform"
    }
  }
}

# CloudFront용 ACM 인증서 발급을 위한 버지니아 북부 리전 Provider
provider "aws" {
  alias  = "us_east_1"
  region = "us-east-1"

  default_tags {
    tags = {
      ManagedBy = "Terraform"
    }
  }
}

# 별도 보안 계정에 감사 로그를 적재하기 위한 Assume Role Provider
provider "aws" {
  alias  = "security_account"
  region = "ap-northeast-2"

  assume_role {
    role_arn     = "arn:aws:iam::222233334444:role/TerraformCrossAccountRole"
    session_name = "terraform-security-audit"
  }
}
```

리소스나 데이터 소스에서 특정 별칭의 Provider를 쓰려면 `provider = <TYPE>.<ALIAS>` 형태로 지정합니다. 지정하지 않으면 항상 별칭이 없는 기본 Provider가 사용됩니다.

```hcl
# main.tf
resource "aws_vpc" "main" {
  # provider 미지정 → 기본 aws (ap-northeast-2) 사용
  cidr_block = "10.0.0.0/16"
}

resource "aws_acm_certificate" "cloudfront" {
  provider          = aws.us_east_1
  domain_name       = "cdn.example.com"
  validation_method = "DNS"
}

resource "aws_s3_bucket" "audit_logs" {
  provider = aws.security_account
  bucket   = "company-central-audit-logs-222233334444"
}
```

> **NOTE**: 하위 모듈(Module)에 별칭 Provider를 넘길 때는 `module` 블록 안에서 `providers = { aws = aws.us_east_1 }`처럼 매핑 맵을 전달합니다. 모듈 설계는 10장에서 자세히 다룹니다.

## 4.5 Dependency Lock File (`.terraform.lock.hcl`) 원리와 실무 관리

`terraform init`을 실행하면 작업 디렉터리에 `.terraform.lock.hcl` 파일이 생성됩니다. 이 파일은 `package-lock.json`이나 `poetry.lock`과 같은 역할을 합니다.

```hcl
# .terraform.lock.hcl (자동 생성 파일 예시)
provider "registry.terraform.io/hashicorp/aws" {
  version     = "5.72.1"
  constraints = "~> 5.70"
  hashes = [
    "h1:aBcDeFgHiJkLmNoPqRsTuVwXyZ0123456789+abcDEF=",
    "zh:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  ]
}
```

### Lock 파일의 핵심 역할

1. **정확한 버전 고정**: `required_providers`에 `~> 5.70`처럼 범위를 적어두어도, Lock 파일에 `5.72.1`이 기록되어 있으면 모든 팀원과 CI가 정확히 `5.72.1`을 사용합니다.
2. **무결성 검증**: `hashes` 목록에 바이너리 체크섬이 기록됩니다.
   - `h1:` — 압축 해제 후 로컬 바이너리 내용 기준 해시
   - `zh:` — Registry에서 내려받는 `.zip` 아카이브의 SHA-256 해시

### `.terraform.lock.hcl`은 반드시 Git에 커밋하세요

`.terraform/` 디렉터리(실제 바이너리 파일)는 `.gitignore`에 넣어야 하지만, `.terraform.lock.hcl`은 **반드시 Git 저장소에 커밋**해야 합니다.

### 멀티 플랫폼 해시 잠금 (macOS / Linux / Windows 혼용 팀)

개발자는 macOS(`darwin_arm64`)나 Windows(`windows_amd64`)를 쓰고, CI 러너는 Linux(`linux_amd64`)를 쓰는 경우가 많습니다. 이때 한 플랫폼에서만 `terraform init`을 실행하면 다른 플랫폼의 `h1:` 해시가 없어 CI에서 경고가 나거나 `init -lockfile=readonly`가 실패할 수 있습니다.

다음 명령으로 필요한 모든 플랫폼의 해시를 Lock 파일에 미리 기록합니다.

```bash
terraform providers lock \
  -platform=linux_amd64 \
  -platform=darwin_arm64 \
  -platform=windows_amd64
```

실행 결과 예시:

```text
- Fetching hashicorp/aws 5.72.1 for linux_amd64...
- Retrieved hashicorp/aws 5.72.1 for linux_amd64 (signed by HashiCorp)
- Fetching hashicorp/aws 5.72.1 for darwin_arm64...
- Retrieved hashicorp/aws 5.72.1 for darwin_arm64 (signed by HashiCorp)
- Fetching hashicorp/aws 5.72.1 for windows_amd64...
- Retrieved hashicorp/aws 5.72.1 for windows_amd64 (signed by HashiCorp)
- Obtained hashicorp/aws checksums for linux_amd64; Additional checksums for this platform are now tracked in the lock file.
- Obtained hashicorp/aws checksums for darwin_arm64; Additional checksums for this platform are now tracked in the lock file.
- Obtained hashicorp/aws checksums for windows_amd64; Additional checksums for this platform are now tracked in the lock file.

Success! Terraform has updated the lock file.
```

### Provider 버전 업그레이드 절차

`required_providers`의 버전을 올렸거나 제약 범위 내의 최신 패치를 받고 싶을 때는 `-upgrade` 옵션을 사용합니다.

```bash
# 제약 조건 범위 내에서 최신 버전으로 Lock 파일 갱신
terraform init -upgrade

# 변경된 Provider 목록 및 요구 사항 확인
terraform providers

# 갱신 후 반드시 plan으로 의도치 않은 리소스 변경(diff)이 없는지 검증
terraform plan
```

## 4.6 Provider 미러링과 오프라인 환경 대응

금융권·공공기관처럼 외부 인터넷(`registry.terraform.io`) 접근이 차단된 폐쇄망 환경에서는 CLI 설정 파일(`~/.terraformrc` 또는 Windows의 `%APPDATA%\terraform.rc`)에 미러 설정을 추가할 수 있습니다.

```hcl
# ~/.terraformrc
provider_installation {
  filesystem_mirror {
    path    = "/opt/terraform/providers"
    include = ["registry.terraform.io/*/*"]
  }
  direct {
    exclude = ["registry.terraform.io/*/*"]
  }
}
```

사내 Artifactory나 Nexus 같은 HTTP 기반 프록시를 쓴다면 `network_mirror` 블록을 사용합니다. 사전에 `terraform providers mirror /opt/terraform/providers` 명령으로 온라인 환경에서 Provider 패키지를 내려받아 반입하면 됩니다.

## 4.7 베스트 프랙티스와 자주 겪는 함정

### 베스트 프랙티스

1. **`versions.tf`와 `providers.tf`를 분리**: 버전 요구 사항과 실행 환경 설정을 나누어 두면 가독성이 좋아지고 코드 리뷰가 편해집니다.
2. **루트 모듈은 `~> X.Y`, 하위 모듈은 `>= X.Y, < Z.0`**: 루트 모듈은 예측 가능성을 우선하고, 재사용 모듈은 소비자의 버전 선택권을 과도하게 제한하지 않도록 범위를 넓게 둡니다.
3. **CI에서는 `terraform init -lockfile=readonly`**: CI가 몰래 Lock 파일을 수정하지 못하게 막고, 버전 불일치를 즉시 실패로 감지합니다.
4. **Dependabot / Renovate 자동화**: Provider 업데이트 PR을 주기적으로 자동 생성하고 `plan` 검증을 통과하면 병합하는 습관을 들입니다.

### 자주 겪는 함정

| 증상 / 오류 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `Error: Locked provider does not match configured constraint` | `versions.tf`의 버전 제약을 바꿨으나 `.terraform.lock.hcl`은 구버전 고정 | `terraform init -upgrade` 실행 후 Lock 파일 커밋 |
| `Error: Provider produced inconsistent final plan` | 주로 구버전 Provider 버그 또는 API 측 기본값 자동 보정 | Provider 최신 패치로 업그레이드 후 릴리스 노트 확인 |
| `Error: Failed to install provider ... no matching checksum` | 다른 OS의 체크섬이 Lock 파일에 없음 | `terraform providers lock -platform=...` 실행 |
| `alias` 리소스가 의도치 않은 리전에 생성됨 | 리소스에 `provider = aws.us_east_1` 지정 누락 | `provider` 메타 인자 확인 및 `plan` 출력에서 ARN 리전 검증 |

## 요약

- Terraform은 **Core**와 **Provider Plugin**이 gRPC로 통신하는 아키텍처를 사용하며, Provider는 `[hostname]/[namespace]/[type]` 형식으로 식별됩니다.
- `versions.tf`의 `required_version`과 `required_providers`에 `~>` 비관적 제약 연산자를 적절히 활용해 예기치 않은 메이저 버전 업그레이드를 차단합니다.
- 자격 증명은 절대 코드에 넣지 않고 환경 변수, AWS SSO 프로파일, CI OIDC 역할 Assume을 사용하며, `default_tags`로 공통 태그를 자동화합니다.
- 멀티 리전·멀티 계정 구성에는 `alias`를 사용하고, 리소스에 `provider = aws.<alias>`를 명시합니다.
- `.terraform.lock.hcl`은 반드시 Git에 커밋하고, 다양한 OS 환경이 섞여 있다면 `terraform providers lock -platform=...`으로 해시를 모두 기록합니다.

## 연습문제

1. **버전 제약 해석**: 다음 두 제약 조건이 허용하는 AWS Provider 버전 범위를 각각 적고, 어느 쪽이 `5.73.0`을 허용하는지 설명하세요.
   - `version = "~> 5.70"`
   - `version = "~> 5.70.0"`
2. **멀티 리전 구성 작성**: `ap-northeast-2`를 기본 Provider로 두고, `us-east-1`을 `alias = "virginia"`로 추가한 뒤 두 리전에 각각 `aws_s3_bucket` 또는 `data.aws_region`을 선언하는 `providers.tf`와 `main.tf`를 작성하세요.
3. **Lock 파일 실습**: 작업 디렉터리에서 `terraform providers lock -platform=linux_amd64 -platform=darwin_arm64`를 실행하고, `.terraform.lock.hcl`의 `hashes` 항목이 어떻게 달라지는지 확인하세요.
4. **Provider 업그레이드 시뮬레이션**: `required_providers`의 버전을 올린 뒤 `terraform init`과 `terraform init -upgrade`의 차이를 직접 확인하고, CI 파이프라인에서 `-lockfile=readonly`를 써야 하는 이유를 한 문장으로 정리하세요.

---

[◀ 이전: 3장. HCL 문법과 데이터 타입](ch03-HCL문법과데이터타입.md) | [📖 목차](00-목차.md) | [다음: 5장. 변수, 출력, 로컬 값 ▶](ch05-변수_출력_로컬값.md)
