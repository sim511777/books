# 11장. Workspace와 환경 분리 전략

[◀ 이전: 모듈 설계와 재사용성](ch10-모듈설계와재사용성.md) | [📖 목차](00-목차.md) | [다음: 라이프사이클과 Drift 관리 ▶](ch12-라이프사이클과Drift관리.md)

---

실무 인프라는 거의 항상 `dev`, `staging`, `prod`처럼 여러 환경으로 나뉩니다. 이때 가장 많이 받는 질문은 **"똑같은 Terraform 코드로 여러 환경을 관리할 때, `terraform workspace`를 써야 할까요, 아니면 디렉터리를 분리해야 할까요?"** 입니다.

이 장에서는 Terraform Workspace의 내부 동작 원리와 실습, 그리고 **디렉터리 기반 분리(Directory Layout)** 전략과의 장단점을 명확히 비교합니다. 마지막으로 소규모 팀부터 대규모 엔터프라이즈까지 바로 적용할 수 있는 실무 환경 분리 아키텍처를 제시합니다.

---

## 11.1 Terraform Workspace란?

Workspace는 **동일한 `.tf` 코드와 동일한 백엔드 설정을 공유하면서, 이름별로 서로 다른 State 파일을 분리해 관리**하는 기능입니다. 모든 Terraform 프로젝트는 기본적으로 `default`라는 워크스페이스를 갖습니다.

### Workspace 기본 명령어

| 명령어 | 설명 |
|---|---|
| `terraform workspace list` | 전체 워크스페이스 목록 출력 (`*`가 현재 선택된 워크스페이스) |
| `terraform workspace show` | 현재 활성 워크스페이스 이름만 출력 |
| `terraform workspace new <이름>` | 새 워크스페이스 생성 및 즉시 전환 |
| `terraform workspace select <이름>` | 기존 워크스페이스로 전환 |
| `terraform workspace delete <이름>` | 빈 워크스페이스 삭제 (리소스가 남아 있으면 실패) |

```bash
# 현재 워크스페이스 확인
terraform workspace list
# * default

# dev, prod 워크스페이스 생성
terraform workspace new dev
# Created and switched to workspace "dev"!

terraform workspace new prod
# Created and switched to workspace "prod"!

# dev로 전환
terraform workspace select dev
# Switched to workspace "dev".
```

### State 파일은 어디에 저장되는가?

- **로컬 백엔드**: `terraform.tfstate.d/<workspace_name>/terraform.tfstate`에 저장됩니다(`default`만 루트의 `terraform.tfstate` 사용).
- **S3 원격 백엔드**: 설정한 `key` 앞에 `env:/<workspace_name>/` 프리픽스가 자동으로 붙습니다.
  - `default`: `s3://myorg-tfstate/app/terraform.tfstate`
  - `dev`: `s3://myorg-tfstate/env:/dev/app/terraform.tfstate`
  - `prod`: `s3://myorg-tfstate/env:/prod/app/terraform.tfstate`

### `terraform.workspace` 표현식 활용

코드 내부에서 `terraform.workspace` 내장 값을 참조해 리소스 이름이나 환경별 사양을 분기할 수 있습니다.

```hcl
locals {
  env = terraform.workspace

  instance_config = {
    dev = {
      instance_type = "t3.micro"
      desired_count = 1
      multi_az      = false
    }
    staging = {
      instance_type = "t3.small"
      desired_count = 2
      multi_az      = false
    }
    prod = {
      instance_type = "m6i.large"
      desired_count = 3
      multi_az      = true
    }
  }

  cfg = local.instance_config[local.env]
}

resource "aws_instance" "web" {
  count         = local.cfg.desired_count
  ami           = data.aws_ami.amazon_linux.id
  instance_type = local.cfg.instance_type

  tags = {
    Name        = "${local.env}-web-${count.index + 1}"
    Environment = local.env
  }
}
```

> [!WARNING]
> 실수로 `default` 워크스페이스에서 `terraform plan`을 실행하지 않도록 `validation`이나 `precondition`으로 허용된 워크스페이스 목록을 제한하는 것이 안전합니다.
> ```hcl
> locals {
>   allowed_workspaces = ["dev", "staging", "prod"]
> }
>
> check "valid_workspace" {
>   assert {
>     condition     = contains(local.allowed_workspaces, terraform.workspace)
>     error_message = "허용되지 않은 워크스페이스입니다: ${terraform.workspace}. dev, staging, prod 중 하나를 선택하세요."
>   }
> }
> ```

---

## 11.2 Workspace의 한계

HashiCorp 공식 문서조차 **"CLI 워크스페이스는 `dev`/`staging`/`prod`처럼 강력한 격리가 필요한 환경 분리에는 적합하지 않다"** 고 명시합니다. 이유는 다음과 같습니다.

1. **동일한 백엔드·자격 증명 공유**: 모든 워크스페이스가 같은 S3 버킷과 같은 AWS 계정/IAM 권한으로 실행되는 경우가 많아, `prod`와 `dev`를 물리적으로 분리하기 어렵습니다.
2. **인적 실수 위험(Human Error)**: `terraform workspace show`를 깜빡하고 `prod`에 있는 줄 모른 채 `terraform destroy`를 실행하는 사고가 잦습니다.
3. **코드만 봐서는 현재 인프라를 알 수 없음**: `main.tf`만 열어서는 현재 어떤 환경에 어떤 리소스가 어떤 값으로 배포되어 있는지 직관적으로 파악하기 어렵습니다.
4. **환경별 버전 차이(Drift) 허용 불가**: `dev`에서 먼저 모듈 v2.0을 검증한 뒤 `prod`는 v1.5로 유지하며 점진적으로 승격(Promote)하는 워크플로를 만들기 까다롭습니다.

> [!NOTE]
> **Workspace가 정말 빛나는 경우**: Feature 브랜치마다 일시적으로 만들었다 지우는 **임시 프리뷰(Ephemeral) 환경**(`pr-142`, `pr-143`)처럼, 구조와 백엔드가 완전히 동일하고 수명이 짧은 환경입니다.

---

## 11.3 디렉터리 기반 환경 분리 전략

실무에서 가장 널리 권장되는 방식은 **재사용 모듈(`modules/`)과 환경별 루트 디렉터리(`envs/`)를 분리**하는 구조입니다.

```text
infra/
├── modules/                      # 공통 재사용 모듈 (환경 독립적)
│   ├── network/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── app-service/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── envs/                         # 환경별 루트 모듈 (각각 독립 State & 백엔드)
    ├── dev/
    │   ├── backend.tf            # dev 전용 S3 버킷/계정
    │   ├── providers.tf          # dev AWS 계정 AssumeRole
    │   ├── main.tf               # modules/ 호출
    │   └── terraform.tfvars
    ├── staging/
    │   ├── backend.tf
    │   ├── providers.tf
    │   ├── main.tf
    │   └── terraform.tfvars
    └── prod/
        ├── backend.tf            # prod 전용 S3 버킷/계정 (강화된 IAM)
        ├── providers.tf          # prod AWS 계정 AssumeRole
        ├── main.tf
        └── terraform.tfvars
```

### 환경별 `envs/prod/backend.tf` 예시

```hcl
terraform {
  required_version = ">= 1.10"

  backend "s3" {
    bucket       = "myorg-prod-tfstate"
    key          = "app/terraform.tfstate"
    region       = "ap-northeast-2"
    encrypt      = true
    use_lockfile = true
  }
}
```

### 환경별 `envs/prod/main.tf` 예시

```hcl
module "network" {
  source = "../../modules/network"

  environment = "prod"
  vpc_cidr    = "10.30.0.0/16"
  single_nat  = false
}

module "app" {
  source = "../../modules/app-service"

  environment   = "prod"
  vpc_id        = module.network.vpc_id
  subnet_ids    = module.network.private_subnet_ids
  instance_type = "m6i.large"
  desired_count = 3
}
```

### 디렉터리 분리의 장점
- **명확한 폭발 반경(Blast Radius) 격리**: `dev` 디렉터리에서 아무리 실험해도 `prod` State에는 절대 접근할 수 없습니다.
- **AWS 계정(Account) 분리와 완벽한 궁합**: 환경별로 다른 S3 백엔드, 다른 IAM Role, 다른 `terraform.tfvars`를 자연스럽게 연결합니다.
- **점진적 모듈 승격**: `dev`는 Git 모듈 `?ref=v2.0.0`, `prod`는 `?ref=v1.9.0`을 참조하여 안전하게 업그레이드를 검증할 수 있습니다.
- **직관적인 코드 리뷰**: PR에서 어떤 디렉터리가 바뀌었는지 보는 것만으로 영향 범위가 즉시 드러납니다.

---

## 11.4 Workspace vs 디렉터리 분리 종합 비교

| 비교 항목 | Workspace | 디렉터리 분리 (`envs/`) |
|---|---|---|
| State 격리 | 같은 백엔드 내 파일 분리 | 완전히 독립된 백엔드/버킷 가능 |
| AWS 계정/권한 분리 | 어렵고 복잡함 | 디렉터리별로 매우 자연스러움 |
| 코드 중복 | 거의 없음 | 환경별 루트 호출 코드 소량 반복 |
| 점진적 버전 승격 | 어려움 | 환경별 모듈 버전 태그로 매우 쉬움 |
| 인적 실수 위험 | 높음 (현재 워크스페이스 혼동) | 낮음 (디렉터리 경로가 곧 환경) |
| 코드 가시성 | 변수/조건문에 숨어 있음 | 각 환경 폴더에서 즉시 확인 가능 |
| 추천 용도 | PR 임시 테스트 환경, HCP Terraform | **대부분의 `dev`/`staging`/`prod` 운영 환경** |

---

## 11.5 대규모 환경을 위한 계층(Layer) 분리

단일 환경(`prod`) 안에서도 리소스의 **변경 빈도**와 **영향 범위**에 따라 디렉터리를 한 번 더 계층으로 나누면 안전성과 속도가 크게 향상됩니다.

```text
envs/prod/
├── 01-network/      # 변경 빈도 낮음, 영향 범위 매우 큼 (VPC, 서브넷, NAT)
├── 02-data/         # 변경 빈도 낮음, 데이터 손실 위험 높음 (RDS, ElastiCache)
├── 03-platform/     # 중간 빈도 (EKS/ECS 클러스터, IAM Role)
└── 04-app/          # 변경 빈도 높음, 배포 속도 중요 (서비스, 태스크, ALB 규칙)
```

이 구조에서는 애플리케이션 배포(`04-app`)를 하루에 20번 실행해도 `01-network`와 `02-data`의 State는 아예 건드리지 않으므로 `plan` 속도가 빠르고 장애 가능성이 극적으로 줄어듭니다.

---

## 11.6 부록 패턴: `tfvars` 파일로 환경 구분하기

디렉터리 분리의 코드 중복을 조금이라도 줄이고 싶다면, 단일 루트 디렉터리에 환경별 `.tfvars` 파일과 `.tfbackend` 파일을 조합할 수도 있습니다.

```bash
# dev 배포
terraform init -reconfigure -backend-config="envs/dev.tfbackend"
terraform apply -var-file="envs/dev.tfvars"

# prod 배포
terraform init -reconfigure -backend-config="envs/prod.tfbackend"
terraform apply -var-file="envs/prod.tfvars"
```

> [!CAUTION]
> 이 방식 역시 로컬의 `.terraform/` 캐시가 이전 환경 백엔드를 가리킬 수 있으므로 CI/CD 파이프라인처럼 매번 깨끗한 환경에서 실행할 때 사용하는 것이 안전합니다.

---

## 요약

- **Workspace**는 동일한 코드와 백엔드에서 `env:/<name>/` 경로로 State만 나누는 기능이며, 수명이 짧은 임시 프리뷰(PR) 환경에 적합합니다.
- **디렉터리 분리(`envs/dev`, `envs/staging`, `envs/prod` + `modules/`)** 는 백엔드·계정·권한·모듈 버전을 완전히 격리할 수 있어 실무 `dev`/`staging`/`prod` 운영의 표준 패턴입니다.
- 환경 내부에서도 변경 빈도와 위험도에 따라 `network` → `data` → `platform` → `app` 계층으로 State를 분리하면 폭발 반경과 `plan` 시간을 모두 줄일 수 있습니다.
- Terragrunt 같은 래퍼 도구를 도입하기 전, 먼저 순수 Terraform 디렉터리 + 모듈 구조로 팀의 규칙을 단단히 세우는 것이 좋습니다.

---

## 연습문제

1. **Workspace 실습**: 로컬 백엔드 환경에서 `dev`와 `prod` 워크스페이스를 생성하고 `terraform.workspace` 값에 따라 리소스 태그와 개수가 달라지도록 구성한 뒤, `terraform.tfstate.d/` 디렉터리 구조를 직접 확인해 보세요.
2. **안전 장치 추가**: `check` 블록 또는 변수 `validation`을 활용해 `default` 워크스페이스에서는 경고가 발생하도록 설정해 보세요.
3. **디렉터리 구조 설계**: 사내 3티어 웹 서비스(VPC, RDS, ECS)를 `modules/`와 `envs/{dev,staging,prod}`로 나누는 전체 디렉터리 트리를 설계하고, 각 환경별 S3 State `key` 명명 규칙을 정의해 보세요.
4. **의사결정 연습**: 팀에 (a) PR별 2시간짜리 테스트 환경, (b) 금융 규제를 받는 `dev`/`prod` 분리 계정 환경이 있습니다. 각각에 Workspace와 디렉터리 분리 중 무엇을 선택할지 근거와 함께 정리해 보세요.

---

[◀ 이전: 모듈 설계와 재사용성](ch10-모듈설계와재사용성.md) | [📖 목차](00-목차.md) | [다음: 라이프사이클과 Drift 관리 ▶](ch12-라이프사이클과Drift관리.md)
