# 13장. 기존 인프라 Import와 리팩터링

[◀ 이전: 12장. 라이프사이클과 Drift 관리](ch12-라이프사이클과Drift관리.md) | [📖 목차](00-목차.md) | [다음: 14장. AWS 실전 네트워크와 컴퓨팅 ▶](ch14-AWS실전네트워크와컴퓨팅.md)

---

실무에서 Terraform을 도입할 때 항상 빈 도화지(Greenfield)에서 시작하지는 않는다. 이미 수개월, 수년 동안 AWS 콘솔이나 셸 스크립트로 만들어 운영 중인 **레거시 인프라(Brownfield)** 를 Terraform 관리 영역으로 편입해야 하는 경우가 훨씬 많다. 또한 Terraform 코드베이스가 커지면 리소스 이름을 바꾸거나, `count`를 `for_each`로 전환하거나, 여러 리소스를 모듈 안으로 옮기는 **리팩터링**이 불가피해진다.

이 장에서는 Terraform 1.5~1.9에 도입된 선언적 블록들—`import`, `moved`, `removed`—을 활용해 기존 인프라를 중단 없이 가져오고 안전하게 리팩터링하는 실전 기법을 익힌다.

---

## 13.1 선언적 리팩터링의 시대

과거에는 리소스를 가져오거나 주소를 바꿀 때 `terraform import`, `terraform state mv`, `terraform state rm` 같은 **명령형 CLI 명령**을 직접 실행해야 했다. 이 방식은 다음과 같은 한계가 있었다.

- State를 직접 건드리므로 **사전에 `plan`으로 결과를 검증할 수 없다.**
- 팀원이 로컬에서 명령을 실행해야 하므로 **PR 코드 리뷰와 CI/CD 자동화에 녹이기 어렵다.**
- 누가 언제 왜 State를 바꿨는지 **Git 이력에 남지 않는다.**

최신 Terraform은 이를 모두 HCL 코드로 선언하는 방식으로 해결한다.

| 작업 목적 | 과거 명령형 CLI | 현대 선언적 HCL 블록 | 도입 버전 |
| --- | --- | --- | :---: |
| 기존 인프라를 State에 편입 | `terraform import` | `import { ... }` | 1.5+ |
| 리소스 주소 이동/이름 변경 | `terraform state mv` | `moved { ... }` | 1.1+ |
| 실제 리소스는 유지하고 관리만 해제 | `terraform state rm` | `removed { ... }` | 1.7+ |

---

## 13.2 `import` 블록으로 기존 인프라 가져오기

### 13.2.1 기본 사용법

`import` 블록은 `to`(Terraform 리소스 주소)와 `id`(클라우드 공급자의 실제 리소스 식별자) 두 인수로 구성된다.

```hcl
import {
  to = aws_s3_bucket.legacy_assets
  id = "my-company-legacy-assets-2024"
}

resource "aws_s3_bucket" "legacy_assets" {
  bucket = "my-company-legacy-assets-2024"

  tags = {
    Environment = "prod"
    ManagedBy   = "terraform"
  }
}
```

이후 `terraform plan`을 실행하면 실제 리소스를 건드리지 않고 State에 편입될 예정임을 보여준다.

```text
aws_s3_bucket.legacy_assets: Preparing import... [id=my-company-legacy-assets-2024]
aws_s3_bucket.legacy_assets: Refreshing state... [id=my-company-legacy-assets-2024]

Plan: 1 to import, 0 to add, 0 to change, 0 to destroy.
```

> **목표는 항상 `0 to add, 0 to change, 0 to destroy`다.** Import 단계에서 속성이 변경(`~`)되거나 교체(`-/+`)된다고 나오면 코드와 실제 인프라 설정이 다르다는 뜻이므로, 코드가 실제 상태를 정확히 반영하도록 수정한 뒤 `apply`해야 한다.

### 13.2.2 `-generate-config-out`으로 HCL 코드 자동 생성

가져올 리소스의 속성이 수십 개에 달할 때는 `resource` 블록을 손으로 일일이 작성하기 어렵다. 이때는 `import` 블록만 작성한 뒤 `-generate-config-out` 옵션을 사용해 HCL 초안을 자동 생성할 수 있다.

```hcl
# imports.tf
import {
  to = aws_security_group.legacy_web
  id = "sg-0987654321fedcba0"
}

import {
  to = aws_instance.legacy_bastion
  id = "i-0a1b2c3d4e5f67890"
}
```

다음 명령을 실행한다.

```bash
terraform plan -generate-config-out=generated_resources.tf
```

실행 결과로 `generated_resources.tf` 파일이 생성되며, 내부에 해당 리소스들의 실제 속성이 모두 채워진 `resource` 블록이 기록된다.

> **주의:** 자동 생성된 코드는 모든 기본값과 하드코딩된 ID까지 그대로 들어 있는 **초안**이다. 반드시 검토하여 불필요한 기본값이나 `null` 속성을 정리하고, 하드코딩된 서브넷/VPC ID를 변수나 Data Source 참조로 다듬어야 한다.

### 13.2.3 `for_each`를 활용한 대량 Import

Terraform 1.7부터는 `import` 블록에도 `for_each`를 사용할 수 있어 유사한 리소스 수십 개를 깔끔하게 가져올 수 있다.

```hcl
locals {
  existing_buckets = {
    logs    = "acme-prod-logs"
    backups = "acme-prod-backups"
    reports = "acme-prod-reports"
  }
}

import {
  for_each = local.existing_buckets
  to       = aws_s3_bucket.imported[each.key]
  id       = each.value
}

resource "aws_s3_bucket" "imported" {
  for_each = local.existing_buckets
  bucket   = each.value
}
```

`apply`가 완료되어 State에 모든 리소스가 편입된 후에는 다음 배포 시 혼동을 피하기 위해 `import` 블록을 삭제해도 된다.

### 13.2.4 AWS 리소스별 Import ID 형식

클라우드 리소스마다 `id` 형식이 다르므로 반드시 Provider 문서를 확인해야 한다. 자주 쓰는 AWS 리소스의 ID 형식은 다음과 같다.

| AWS 리소스 | Import ID 예시 |
| --- | --- |
| `aws_vpc` | `vpc-0123456789abcdef0` |
| `aws_subnet` | `subnet-0123456789abcdef0` |
| `aws_security_group` | `sg-0123456789abcdef0` |
| `aws_s3_bucket` | `my-bucket-name` |
| `aws_iam_role` | `my-role-name` |
| `aws_iam_role_policy_attachment` | `my-role-name/arn:aws:iam::aws:policy/ReadOnlyAccess` |
| `aws_route53_record` | `Z1234567890ABC_app.example.com_A` |

---

## 13.3 `moved` 블록으로 무중단 리팩터링

리소스 이름을 바꾸거나 모듈로 추출할 때 아무런 조치 없이 코드만 수정하면 Terraform은 **기존 리소스를 삭제(`-`)하고 새 리소스를 생성(`+`)** 하려 든다. `moved` 블록을 추가하면 실제 인프라는 건드리지 않고 State 안의 주소만 변경한다.

### 13.3.1 리소스 이름 변경

```hcl
resource "aws_instance" "app_server" {
  ami           = var.ami_id
  instance_type = "t3.micro"
}

moved {
  from = aws_instance.web
  to   = aws_instance.app_server
}
```

`terraform plan` 출력:

```text
  # aws_instance.web has moved to aws_instance.app_server
    resource "aws_instance" "app_server" {
        id = "i-0123456789abcdef0"
        ...
    }

Plan: 0 to add, 0 to change, 0 to destroy.
```

### 13.3.2 `count`에서 `for_each`로 안전하게 마이그레이션

실무에서 가장 흔하면서도 위험한 리팩터링이 `count`를 `for_each`로 바꾸는 작업이다. `count`는 정수 인덱스로 리소스를 식별하므로 중간 요소를 지우면 뒤쪽 리소스가 전부 교체된다.

```hcl
# 변경 전 (count)
# resource "aws_subnet" "private" {
#   count             = 2
#   vpc_id            = aws_vpc.main.id
#   cidr_block        = ["10.0.10.0/24", "10.0.20.0/24"][count.index]
#   availability_zone = ["ap-northeast-2a", "ap-northeast-2c"][count.index]
# }

# 변경 후 (for_each)
locals {
  private_subnets = {
    a = { cidr = "10.0.10.0/24", az = "ap-northeast-2a" }
    c = { cidr = "10.0.20.0/24", az = "ap-northeast-2c" }
  }
}

resource "aws_subnet" "private" {
  for_each          = local.private_subnets
  vpc_id            = aws_vpc.main.id
  cidr_block        = each.value.cidr
  availability_zone = each.value.az
}

moved {
  from = aws_subnet.private[0]
  to   = aws_subnet.private["a"]
}

moved {
  from = aws_subnet.private[1]
  to   = aws_subnet.private["c"]
}
```

### 13.3.3 리소스를 모듈 내부로 이동

루트 모듈에 있던 리소스를 재사용 모듈 안으로 옮길 때도 `moved` 블록이 그대로 동작한다.

```hcl
module "network" {
  source = "./modules/network"
}

moved {
  from = aws_vpc.main
  to   = module.network.aws_vpc.main
}

moved {
  from = aws_subnet.public
  to   = module.network.aws_subnet.public
}
```

> **팁:** `moved` 블록은 여러 환경(dev, staging, prod)에 모두 적용이 끝날 때까지 유지해야 한다. 공개 모듈을 배포하는 경우라면 사용자가 순차적으로 업그레이드할 수 있도록 최소 한 개 메이저 버전 동안 `moved` 블록을 남겨두는 것이 관례다.

---

## 13.4 `removed` 블록으로 안전하게 관리 해제

Terraform 1.7에서 추가된 `removed` 블록은 리소스를 `.tf` 코드에서 지울 때 **실제 클라우드 리소스를 삭제하지 않고 State에서만 빼고 싶을 때** 사용한다. 다른 팀으로 리소스 소유권을 이관하거나, 수동 관리로 전환할 때 매우 유용하다.

```hcl
removed {
  from = aws_s3_bucket.shared_logs

  lifecycle {
    destroy = false
  }
}
```

`terraform plan`을 실행하면 다음과 같이 삭제 대신 State 제거(forget)로 계획된다.

```text
  # aws_s3_bucket.shared_logs will no longer be managed by Terraform, but will not be destroyed
  # (destroy = false is set in the configuration.)
  . resource "aws_s3_bucket" "shared_logs" {
        id = "acme-shared-logs"
        ...
    }

Plan: 0 to add, 0 to change, 0 to destroy.
```

> **참고:** `lifecycle { destroy = true }`로 설정하면 실제 리소스까지 삭제하도록 명시할 수 있지만, 실무에서는 대개 `destroy = false`로 안전하게 소유권을 분리하는 목적으로 `removed` 블록을 사용한다.

---

## 13.5 레거시 인프라 Import 단계별 실전 전략

한꺼번에 수백 개의 레거시 리소스를 가져오려 하면 실패할 확률이 높다. 다음 5단계로 점진적으로 편입하는 것이 안전하다.

1. **목록화 및 계층 분리:** 네트워크(VPC/Subnet) → 보안/IAM → 데이터 계층(RDS/S3) → 컴퓨팅(EC2/ECS) 순으로 레이어를 나눈다.
2. **읽기 전용 Import PR 작성:** `import` 블록과 `-generate-config-out`으로 코드 초안을 만든다.
3. **정합성 정리:** `terraform plan` 결과가 **`Plan: N to import, 0 to add, 0 to change, 0 to destroy`** 가 될 때까지 속성을 맞춘다.
4. **코드 리뷰 및 Apply:** 변경 사항이 `0 to change, 0 to destroy`임을 팀원이 확인한 뒤 병합·적용한다.
5. **모듈화 및 `moved` 리팩터링:** 안정적으로 State에 들어온 리소스들을 `moved` 블록으로 모듈 구조에 맞춰 깔끔하게 재배치하고 `import` 블록은 정리한다.

---

## 13.6 자주 하는 실수와 주의사항

- **Import 전 백업 누락:** 기존 인프라를 편입하기 전에는 원격 State 버저닝이 켜져 있는지 반드시 확인한다.
- **교체(`-/+`) 계획 무시:** Import 중 `to change`나 `to destroy`가 떴는데 그대로 `apply`하면 운영 서비스가 즉시 중단된다.
- **순환 `moved` 블록:** `A -> B`로 옮긴 뒤 `B -> A`를 동시에 남겨두면 에러가 발생한다.
- **`import` 블록 방치:** 모든 환경에 반영된 후에도 `import` 블록을 남겨두면 코드가 지저분해진다. `apply`가 끝난 다음 PR에서 정리하자.

---

## 요약

1. 최신 Terraform에서는 `terraform import`, `state mv`, `state rm` 대신 PR 리뷰가 가능한 선언적 블록(`import`, `moved`, `removed`)을 사용한다.
2. `terraform plan -generate-config-out=<파일>`을 활용하면 기존 리소스의 HCL 코드 초안을 빠르게 생성할 수 있다.
3. Import의 첫 번째 목표는 언제나 `Plan: N to import, 0 to add, 0 to change, 0 to destroy`를 달성하는 것이다.
4. `moved` 블록은 리소스 이름 변경, `count` → `for_each` 전환, 모듈 추출 시 무중단 State 이전을 보장한다.
5. `removed` 블록에 `lifecycle { destroy = false }`를 지정하면 실제 인프라를 파괴하지 않고 Terraform 관리에서만 안전하게 해제할 수 있다.

---

## 연습문제

1. 이미 AWS에 존재하는 VPC(`vpc-0abc123456789def0`)를 `aws_vpc.legacy`로 편입하기 위한 `import` 블록을 작성하고, HCL 코드 초안을 자동 생성하는 명령어를 적어보자.
2. `count = 3`으로 생성된 `aws_subnet.app[0]`, `[1]`, `[2]`를 키가 `"a"`, `"b"`, `"c"`인 `for_each` 리소스로 변경할 때 필요한 `moved` 블록 3개를 작성해 보자.
3. 팀 개편으로 인해 `aws_db_instance.analytics`를 Terraform 관리에서 제외하되 실제 데이터베이스는 계속 유지해야 한다. 어떤 선언적 블록을 작성해야 하는지 예시를 만들어 보자.
4. 레거시 AWS 인프라 100여 개를 한 번의 PR로 Import하지 않고 계층별로 나누어 진행해야 하는 이유를 두 가지 이상 설명해 보자.

---

[◀ 이전: 12장. 라이프사이클과 Drift 관리](ch12-라이프사이클과Drift관리.md) | [📖 목차](00-목차.md) | [다음: 14장. AWS 실전 네트워크와 컴퓨팅 ▶](ch14-AWS실전네트워크와컴퓨팅.md)
