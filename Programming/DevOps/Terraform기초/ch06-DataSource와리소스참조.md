# 6장. Data Source와 리소스 참조

[◀ 이전: 5장. 변수, 출력, 로컬 값](ch05-변수_출력_로컬값.md) | [📖 목차](00-목차.md) | [다음: 7장. 내장 함수와 표현식 ▶](ch07-내장함수와표현식.md)

---

실무에서 모든 인프라를 처음부터 끝까지 하나의 Terraform 코드로 만들 수는 없습니다. 이미 운영팀이 만들어 둔 VPC를 참조해야 하고, 매달 보안 패치가 올라오는 최신 Amazon Linux 2023 AMI ID를 자동으로 찾아야 하며, 현재 실행 중인 AWS 계정의 ID와 가용 영역(AZ) 목록을 동적으로 알아야 합니다. 이 장에서는 외부 정보를 읽기 전용으로 조회하는 **Data Source**와, 리소스 간 의존성 그래프(DAG)를 안전하게 연결하는 방법을 배웁니다.

## 6.1 Data Source의 개념과 동작 시점

`data` 블록은 **Terraform이 직접 생성·수정·삭제하지 않고, Provider API를 통해 기존 정보만 읽어오는(Read-only)** 리소스입니다.

| 구분 | `resource` 블록 | `data` 블록 |
| :--- | :--- | :--- |
| 역할 | 인프라 생성·수정·삭제 (CRUD) | 기존 인프라/메타데이터 조회 (Read) |
| 참조 문법 | `<TYPE>.<NAME>.<ATTR>` | `data.<TYPE>.<NAME>.<ATTR>` |
| State 기록 | 관리 대상 리소스로 기록 | 조회 시점의 속성 스냅샷만 기록 |
| `destroy` 시 | 실제 리소스 삭제 | 아무것도 삭제하지 않음 |

### 조회 시점 (Plan vs Apply)

- 입력 값이 이미 확정되어 있으면 `terraform plan` 단계에서 즉시 API를 호출해 실제 값을 읽어옵니다.
- 반대로 `data` 블록의 인자 중 하나가 아직 생성되지 않은 리소스의 속성(예: `aws_vpc.main.id`)을 참조하고 있다면, Terraform은 `data` 조회를 `apply` 단계까지 지연시키고 계획 출력에 `(read during apply)`로 표시합니다.

## 6.2 실전 AWS Data Source 예제

자주 쓰이는 핵심 AWS Data Source들을 살펴보겠습니다.

### 1) 현재 AWS 계정 정보 및 리전 조회

계정 ID를 코드에 하드코딩하지 않고 `aws_caller_identity`로 동적 조회하면 멀티 계정 재사용성이 높아집니다.

```hcl
data "aws_caller_identity" "current" {}
data "aws_region" "current" {}

output "account_info" {
  value = {
    account_id = data.aws_caller_identity.current.account_id
    arn        = data.aws_caller_identity.current.arn
    region     = data.aws_region.current.name
  }
}
```

### 2) 사용 가능한 가용 영역(AZ) 조회

```hcl
data "aws_availability_zones" "available" {
  state = "available"
}

# 예: ["ap-northeast-2a", "ap-northeast-2b", "ap-northeast-2c", "ap-northeast-2d"]
locals {
  azs = slice(data.aws_availability_zones.available.names, 0, 2)
}
```

### 3) 최신 Amazon Linux 2023 AMI 조회

리전마다 AMI ID가 다르므로 하드코딩하는 대신 필터로 최신 이미지를 찾습니다.

```hcl
data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }

  filter {
    name   = "architecture"
    values = ["x86_64"]
  }
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.al2023.id
  instance_type = "t3.micro"
  subnet_id     = aws_subnet.public.id
}
```

### 4) 기존에 존재하는 VPC 조회 (태그 기준)

```hcl
data "aws_vpc" "existing" {
  filter {
    name   = "tag:Name"
    values = ["shared-prod-vpc"]
  }
}
```

### 5) IAM 정책 문서를 HCL로 안전하게 생성 (`aws_iam_policy_document`)

JSON 문자열을 직접 이어 붙이는 대신 Data Source로 작성하면 오타나 JSON 문법 오류를 사전에 방지할 수 있습니다.

```hcl
data "aws_iam_policy_document" "ec2_assume_role" {
  statement {
    effect  = "Allow"
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "app" {
  name               = "${local.name_prefix}-app-role"
  assume_role_policy = data.aws_iam_policy_document.ec2_assume_role.json
}
```

## 6.3 리소스 속성 참조와 의존성 그래프 (DAG)

Terraform은 코드가 파일에 적힌 순서대로 실행하지 **않습니다**. 대신 리소스 사이의 참조 관계를 분석해 **방향성 비순환 그래프(DAG, Directed Acyclic Graph)**를 만들고, 서로 독립된 리소스는 병렬로 생성·수정합니다.

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "public" {
  vpc_id            = aws_vpc.main.id # 암시적 의존성 발생
  cidr_block        = "10.0.1.0/24"
  availability_zone = data.aws_availability_zones.available.names[0]
}

resource "aws_security_group" "web" {
  name   = "${local.name_prefix}-web-sg"
  vpc_id = aws_vpc.main.id # 암시적 의존성 발생
}

resource "aws_instance" "web" {
  ami                    = data.aws_ami.al2023.id
  instance_type          = "t3.micro"
  subnet_id              = aws_subnet.public.id # 암시적 의존성
  vpc_security_group_ids = [aws_security_group.web.id] # 암시적 의존성
}
```

이 코드에서 Terraform이 자동으로 만드는 실행 그래프는 다음과 같습니다.

```mermaid
flowchart TD
    AZ["data.aws_availability_zones.available"] --> Subnet["aws_subnet.public"]
    VPC["aws_vpc.main"] --> Subnet
    VPC --> SG["aws_security_group.web"]
    AMI["data.aws_ami.al2023"] --> EC2["aws_instance.web"]
    Subnet --> EC2
    SG --> EC2
```

- `aws_subnet.public`과 `aws_security_group.web`은 서로 의존하지 않으므로 **동시에(병렬로)** 생성됩니다.
- `aws_instance.web`은 `AMI`, `Subnet`, `SG`가 모두 준비된 뒤에 생성됩니다.
- `terraform destroy` 시에는 그래프의 **정반대 순서**(EC2 → Subnet/SG → VPC)로 안전하게 삭제합니다.

### 의존성 그래프 시각화

```bash
# Graphviz DOT 형식으로 그래프 출력
terraform graph

# Graphviz가 설치되어 있다면 PNG 이미지로 저장
terraform graph | dot -Tpng > graph.png
```

## 6.4 명시적 의존성(`depends_on`)과 사용 기준

대부분의 경우 속성 참조만으로 생기는 **암시적 의존성(Implicit Dependency)**이면 충분합니다. 하지만 코드상으로는 속성을 직접 참조하지 않는데 **런타임 순서가 반드시 필요한 예외적인 경우**에만 `depends_on` 메타 인자를 사용합니다.

대표적인 사례:
- IAM 역할 정책 연결(`aws_iam_role_policy`)이 끝나야 EC2/Lambda/EKS 노드가 정상 부팅되는 경우
- 인터넷 게이트웨이 연결이 끝난 뒤에 NAT 게이트웨이 생성이 성공해야 하는 경우

```hcl
resource "aws_iam_role_policy_attachment" "s3_readonly" {
  role       = aws_iam_role.app.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess"
}

resource "aws_instance" "app" {
  ami                  = data.aws_ami.al2023.id
  instance_type        = "t3.micro"
  iam_instance_profile = aws_iam_instance_profile.app.name

  # 인스턴스가 user_data 실행 시점에 S3 읽기 권한을 이미 갖고 있어야 함
  depends_on = [aws_iam_role_policy_attachment.s3_readonly]
}
```

> **WARNING**: `depends_on`은 필요한 리소스에만 최소한으로 지정하세요. 특히 `data` 블록이나 `module` 전체에 `depends_on`을 남용하면 Terraform이 plan 시점에 많은 속성을 미리 알 수 없게 되어 `(known after apply)`가 연쇄적으로 늘어나고, 병렬 실행 성능도 크게 떨어집니다.

## 6.5 `check` 블록과 `precondition`/`postcondition`으로 데이터 검증

Data Source로 조회한 결과가 기대한 조건을 만족하는지 검증하면, 엉뚱한 VPC나 잘못된 리전에 배포되는 사고를 막을 수 있습니다.

### 1) 리소스의 `postcondition` (Data Source에 적용 가능)

```hcl
data "aws_vpc" "target" {
  id = var.vpc_id

  lifecycle {
    postcondition {
      condition     = self.enable_dns_hostnames == true
      error_message = "대상 VPC는 enable_dns_hostnames가 활성화되어 있어야 합니다."
    }
  }
}
```

### 2) Terraform 1.5+ `check` 블록 (배포를 중단하지 않는 건강/정책 점검)

`check` 블록은 실패해도 `apply`를 중단하지 않고 경고(Warning)를 출력하므로, 지속적인 인프라 검증에 적합합니다.

```hcl
check "ami_owner_check" {
  assert {
    condition     = data.aws_ami.al2023.owner_id == "137112412989"
    error_message = "선택된 AMI가 공식 Amazon 소유의 이미지가 아닙니다."
  }
}
```

## 6.6 `terraform_remote_state` 개요와 대안

다른 Terraform 프로젝트(예: 네트워크 팀의 VPC 스택)가 State에 저장한 `output` 값을 읽어와야 할 때 `terraform_remote_state` Data Source를 사용할 수 있습니다.

```hcl
data "terraform_remote_state" "network" {
  backend = "s3"

  config = {
    bucket = "company-terraform-state"
    key    = "network/prod/terraform.tfstate"
    region = "ap-northeast-2"
  }
}

resource "aws_instance" "app" {
  ami           = data.aws_ami.al2023.id
  instance_type = "t3.micro"
  subnet_id     = data.terraform_remote_state.network.outputs.private_subnet_ids[0]
}
```

### 실무에서의 주의점과 더 나은 대안

`terraform_remote_state`는 편리하지만 **소비자 스택이 생산자 스택의 전체 State 파일 읽기 권한**을 가져야 한다는 보안상 단점이 있습니다. (State 파일 안에는 다른 민감 값도 포함될 수 있기 때문입니다.)

따라서 보안과 결합도를 고려한 실무에서는 네트워크 스택이 자신의 출력 값을 **AWS SSM Parameter Store**에 저장하고, 앱 스택은 `aws_ssm_parameter` Data Source로 필요한 값만 읽어오는 패턴을 더 선호합니다.

```hcl
# 앱 스택: 전체 State 권한 없이 필요한 파라미터 하나만 안전하게 조회
data "aws_ssm_parameter" "private_subnet_1" {
  name = "/network/prod/private_subnet_1_id"
}
```

## 6.7 베스트 프랙티스와 자주 겪는 함정

### 베스트 프랙티스

1. **암시적 의존성 우선**: 참조 가능한 속성이 있으면 반드시 참조 표현식을 사용하고, `depends_on`은 런타임 순서가 숨겨진 경우에만 사용합니다.
2. **AMI 업데이트로 인한 의도치 않은 교체 방지**: `data.aws_ami`에 `most_recent = true`를 쓰면 새 AMI가 나올 때마다 운영 EC2가 교체(Replace)될 수 있습니다. 운영 환경에서는 `ignore_changes = [ami]`(12장 참고)를 조합하거나 AMI 버전을 명시적으로 고정하세요.
3. **고유한 필터 지정**: `data.aws_vpc`나 `data.aws_ami` 조회 결과가 2개 이상이면 오류가 발생하므로 필터를 충분히 구체적으로 작성합니다.

### 자주 겪는 함정

| 증상 / 오류 | 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `Error: Your query returned no results` | Data Source 필터 조건 불일치 또는 잘못된 리전 | 리전 확인 및 AWS CLI(`aws ec2 describe-images` 등)로 필터 값 검증 |
| `Error: multiple VPCs matched` | 태그 필터가 2개 이상의 리소스와 일치 | 더 구체적인 필터 추가 또는 `id` 직접 지정 |
| `Error: Cycle: ...` | A가 B를 참조하고 B가 다시 A를 참조(순환 의존성) | 참조 구조 분리 (예: Security Group Rule을 별도 리소스로 분리) |
| 예상치 못한 EC2 인스턴스 교체 | `data.aws_ami`의 `most_recent = true`로 최신 ID가 바뀜 | 운영 인스턴스는 버전 고정 또는 `lifecycle { ignore_changes = [ami] }` 적용 |

## 요약

- `data` 블록은 기존 인프라나 클라우드 메타데이터를 읽기 전용으로 조회하며 `data.<TYPE>.<NAME>.<ATTR>`로 참조합니다.
- `aws_caller_identity`, `aws_availability_zones`, `aws_ami`, `aws_iam_policy_document`는 실무에서 가장 자주 쓰이는 핵심 Data Source입니다.
- Terraform은 속성 참조를 기반으로 **DAG(의존성 그래프)**를 자동 생성하여 병렬 실행 및 역순 삭제를 수행합니다.
- `depends_on`은 속성 참조로 표현되지 않는 런타임 순서가 필요할 때만 제한적으로 사용합니다.
- 스택 간 값 공유에는 `terraform_remote_state`도 쓸 수 있지만, 최소 권한 원칙을 지키기 위해 **SSM Parameter Store** 같은 중간 저장소를 권장합니다.

## 연습문제

1. **기본 메타데이터 조회**: `aws_caller_identity`, `aws_region`, `aws_availability_zones` Data Source를 조합해 현재 계정 ID, 리전, 사용 가능한 첫 번째 AZ를 `output`으로 출력하세요.
2. **의존성 그래프 분석**: VPC → Public Subnet → Route Table Association → EC2 구성을 작성한 뒤 `terraform graph` 결과에서 어떤 리소스가 병렬로 생성 가능한지 찾아보세요.
3. **IAM 정책 문서 변환**: JSON 문자열 대신 `aws_iam_policy_document`를 사용하여 특정 S3 버킷의 `s3:GetObject`만 허용하는 IAM 정책을 작성하세요.
4. **교차 검증 실습**: `data.aws_ami.al2023`의 결과가 `hvm` 가상화 타입인지 검증하는 `postcondition` 또는 `check` 블록을 추가해 보세요.

---

[◀ 이전: 5장. 변수, 출력, 로컬 값](ch05-변수_출력_로컬값.md) | [📖 목차](00-목차.md) | [다음: 7장. 내장 함수와 표현식 ▶](ch07-내장함수와표현식.md)
