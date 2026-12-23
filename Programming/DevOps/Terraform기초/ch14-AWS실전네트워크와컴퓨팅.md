# 14장. AWS 실전 네트워크와 컴퓨팅

[◀ 이전: 13장. 기존 인프라 Import와 리팩터링](ch13-기존인프라Import와리팩터링.md) | [📖 목차](00-목차.md) | [다음: 15장. 테스트, 검증, 정적 분석 ▶](ch15-테스트_검증_정적분석.md)

---

지금까지 Terraform의 문법, State, 모듈, 라이프사이클, 리팩터링을 모두 익혔다. 이제 실제 AWS 클라우드 위에 **프로덕션 수준의 네트워크와 컴퓨팅 아키텍처**를 직접 코드로 구축해 볼 차례다.

이 장에서는 2개의 가용 영역(AZ)에 걸친 VPC, 퍼블릭·프라이빗 서브넷, Internet Gateway(IGW), NAT Gateway, 라우팅 테이블, 보안 그룹, Application Load Balancer(ALB), 그리고 Auto Scaling/EC2 웹 서버를 한 흐름으로 설계하고 배포한다.

---

## 14.1 목표 아키텍처 설계

보안과 고가용성을 만족하는 표준 웹 서비스 네트워크 구조는 다음과 같다.

```text
                       [ Internet ]
                            │
                  [ Internet Gateway ]
                            │
     ┌──────────────────────┴──────────────────────┐
     │ VPC (10.0.0.0/16)                           │
     │                                             │
     │  AZ-a (ap-northeast-2a)   AZ-c (ap-northeast-2c)
     │  ┌──────────────────┐    ┌──────────────────┐
     │  │ Public Subnet    │    │ Public Subnet    │
     │  │ 10.0.1.0/24      │    │ 10.0.2.0/24      │
     │  │ [ALB] [NAT GW]   │    │ [ALB]            │
     │  └────────┬─────────┘    └────────┬─────────┘
     │           │ (HTTP 8080)           │ (HTTP 8080)
     │  ┌────────▼─────────┐    ┌────────▼─────────┐
     │  │ Private Subnet   │    │ Private Subnet   │
     │  │ 10.0.11.0/24     │    │ 10.0.12.0/24     │
     │  │ [EC2 Web Server] │    │ [EC2 Web Server] │
     │  └──────────────────┘    └──────────────────┘
     └─────────────────────────────────────────────┘
```

### CIDR 설계표

| 계층 | 가용 영역 | CIDR 블록 | 역할 | 외부 접근 |
| --- | --- | --- | --- | --- |
| Public Subnet A | `ap-northeast-2a` | `10.0.1.0/24` | ALB, NAT Gateway | IGW 양방향 |
| Public Subnet C | `ap-northeast-2c` | `10.0.2.0/24` | ALB | IGW 양방향 |
| Private Subnet A | `ap-northeast-2a` | `10.0.11.0/24` | 애플리케이션 서버 | NAT 경유 아웃바운드만 허용 |
| Private Subnet C | `ap-northeast-2c` | `10.0.12.0/24` | 애플리케이션 서버 | NAT 경유 아웃바운드만 허용 |

---

## 14.2 프로젝트 파일 구성

역할별로 `.tf` 파일을 분리해 가독성을 높인다.

```text
aws-web-infra/
├── versions.tf      # Terraform 및 AWS Provider 버전 제약
├── variables.tf     # 입력 변수
├── network.tf       # VPC, Subnet, IGW, NAT GW, Route Table
├── security.tf      # Security Group (ALB / App)
├── compute.tf       # AMI Data Source, Launch Template, ASG
├── alb.tf           # ALB, Target Group, Listener
└── outputs.tf       # ALB DNS 이름 등 출력값
```

### `versions.tf` & `variables.tf`

```hcl
# versions.tf
terraform {
  required_version = ">= 1.9.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.60"
    }
  }
}

provider "aws" {
  region = var.aws_region

  default_tags {
    tags = {
      Project     = var.project_name
      Environment = var.environment
      ManagedBy   = "terraform"
    }
  }
}
```

```hcl
# variables.tf
variable "aws_region" {
  description = "배포할 AWS 리전"
  type        = string
  default     = "ap-northeast-2"
}

variable "project_name" {
  description = "리소스 이름 접두사"
  type        = string
  default     = "tf-web"
}

variable "environment" {
  description = "배포 환경"
  type        = string
  default     = "dev"
}

variable "vpc_cidr" {
  description = "VPC CIDR 블록"
  type        = string
  default     = "10.0.0.0/16"
}

variable "availability_zones" {
  description = "사용할 가용 영역 목록"
  type        = list(string)
  default     = ["ap-northeast-2a", "ap-northeast-2c"]
}

variable "instance_type" {
  description = "EC2 인스턴스 타입"
  type        = string
  default     = "t3.micro"
}
```

---

## 14.3 네트워크 계층 (`network.tf`)

VPC, 퍼블릭/프라이빗 서브넷, IGW, 단일 NAT Gateway(비용 절감형 dev 구성), 라우팅 테이블을 선언한다.

```hcl
# network.tf
locals {
  name_prefix = "${var.project_name}-${var.environment}"

  public_subnets = {
    for idx, az in var.availability_zones : az => cidrsubnet(var.vpc_cidr, 8, idx + 1)
  }

  private_subnets = {
    for idx, az in var.availability_zones : az => cidrsubnet(var.vpc_cidr, 8, idx + 11)
  }
}

resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = "${local.name_prefix}-vpc"
  }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "${local.name_prefix}-igw"
  }
}

resource "aws_subnet" "public" {
  for_each = local.public_subnets

  vpc_id                  = aws_vpc.main.id
  cidr_block              = each.value
  availability_zone       = each.key
  map_public_ip_on_launch = true

  tags = {
    Name = "${local.name_prefix}-public-${each.key}"
    Tier = "public"
  }
}

resource "aws_subnet" "private" {
  for_each = local.private_subnets

  vpc_id            = aws_vpc.main.id
  cidr_block        = each.value
  availability_zone = each.key

  tags = {
    Name = "${local.name_prefix}-private-${each.key}"
    Tier = "private"
  }
}

resource "aws_eip" "nat" {
  domain = "vpc"

  tags = {
    Name = "${local.name_prefix}-nat-eip"
  }
}

resource "aws_nat_gateway" "main" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public[var.availability_zones[0]].id

  tags = {
    Name = "${local.name_prefix}-nat"
  }

  depends_on = [aws_internet_gateway.main]
}

# 퍼블릭 라우팅 테이블
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }

  tags = {
    Name = "${local.name_prefix}-public-rt"
  }
}

resource "aws_route_table_association" "public" {
  for_each = aws_subnet.public

  subnet_id      = each.value.id
  route_table_id = aws_route_table.public.id
}

# 프라이빗 라우팅 테이블
resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main.id
  }

  tags = {
    Name = "${local.name_prefix}-private-rt"
  }
}

resource "aws_route_table_association" "private" {
  for_each = aws_subnet.private

  subnet_id      = each.value.id
  route_table_id = aws_route_table.private.id
}
```

> **운영 고가용성 팁:** 위 예제는 개발 환경 비용 절감을 위해 NAT Gateway를 AZ-a에 1개만 배치했다. 프로덕션 환경에서는 AZ 하나에 장애가 나도 다른 AZ의 아웃바운드 통신이 유지되도록 `for_each = aws_subnet.public`으로 **AZ당 1개씩** NAT Gateway를 두고 라우팅 테이블도 AZ별로 분리해야 한다.

---

## 14.4 보안 그룹 설계 (`security.tf`)

최소 권한 원칙에 따라 **인터넷 → ALB(80)**, **ALB → EC2(8080)** 트래픽만 허용한다. AWS 권장 방식인 단독 규칙 리소스(`aws_vpc_security_group_ingress_rule` / `egress_rule`)를 사용하면 규칙 간 충돌과 순환 참조를 깔끔하게 피할 수 있다.

```hcl
# security.tf
resource "aws_security_group" "alb" {
  name_prefix = "${local.name_prefix}-alb-sg-"
  description = "Security group for public Application Load Balancer"
  vpc_id      = aws_vpc.main.id

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_vpc_security_group_ingress_rule" "alb_http" {
  security_group_id = aws_security_group.alb.id
  description       = "Allow HTTP from Internet"
  from_port         = 80
  to_port           = 80
  ip_protocol       = "tcp"
  cidr_ipv4         = "0.0.0.0/0"
}

resource "aws_vpc_security_group_egress_rule" "alb_to_app" {
  security_group_id            = aws_security_group.alb.id
  description                  = "Forward traffic to app instances"
  from_port                    = 8080
  to_port                      = 8080
  ip_protocol                  = "tcp"
  referenced_security_group_id = aws_security_group.app.id
}

resource "aws_security_group" "app" {
  name_prefix = "${local.name_prefix}-app-sg-"
  description = "Security group for private web instances"
  vpc_id      = aws_vpc.main.id

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_vpc_security_group_ingress_rule" "app_from_alb" {
  security_group_id            = aws_security_group.app.id
  description                  = "Allow traffic only from ALB"
  from_port                    = 8080
  to_port                      = 8080
  ip_protocol                  = "tcp"
  referenced_security_group_id = aws_security_group.alb.id
}

resource "aws_vpc_security_group_egress_rule" "app_outbound" {
  security_group_id = aws_security_group.app.id
  description       = "Allow outbound via NAT Gateway"
  ip_protocol       = "-1"
  cidr_ipv4         = "0.0.0.0/0"
}
```

---

## 14.5 ALB 및 컴퓨팅 계층 (`alb.tf`, `compute.tf`)

```hcl
# alb.tf
resource "aws_lb" "web" {
  name               = "${local.name_prefix}-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = [for s in aws_subnet.public : s.id]

  drop_invalid_header_fields = true
}

resource "aws_lb_target_group" "web" {
  name_prefix = "web-"
  port        = 8080
  protocol    = "HTTP"
  vpc_id      = aws_vpc.main.id

  health_check {
    path                = "/health"
    healthy_threshold   = 2
    unhealthy_threshold = 3
    interval            = 15
    timeout             = 5
  }

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.web.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.web.arn
  }
}
```

컴퓨팅 계층에서는 Amazon Linux 2023 최신 AMI를 Data Source로 조회하고, IMDSv2를 강제하며, Auto Scaling Group으로 프라이빗 서브넷에 인스턴스를 분산 배치한다.

```hcl
# compute.tf
data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }
}

resource "aws_launch_template" "web" {
  name_prefix   = "${local.name_prefix}-lt-"
  image_id      = data.aws_ami.al2023.id
  instance_type = var.instance_type

  vpc_security_group_ids = [aws_security_group.app.id]

  metadata_options {
    http_endpoint = "enabled"
    http_tokens   = "required" # IMDSv2 강제
  }

  user_data = base64encode(<<-EOF
    #!/bin/bash
    set -euo pipefail
    dnf install -y python3
    mkdir -p /opt/web
    echo "ok" > /opt/web/health
    echo "Hello from Terraform ASG ($(hostname))" > /opt/web/index.html
    nohup python3 -m http.server 8080 --directory /opt/web >/var/log/web.log 2>&1 &
  EOF
  )

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_autoscaling_group" "web" {
  name_prefix         = "${local.name_prefix}-asg-"
  desired_capacity    = 2
  min_size            = 2
  max_size            = 4
  vpc_zone_identifier = [for s in aws_subnet.private : s.id]
  target_group_arns   = [aws_lb_target_group.web.arn]

  launch_template {
    id      = aws_launch_template.web.id
    version = "$Latest"
  }

  instance_refresh {
    strategy = "Rolling"
  }

  lifecycle {
    ignore_changes = [desired_capacity]
  }
}
```

### `outputs.tf`

```hcl
output "vpc_id" {
  description = "생성된 VPC ID"
  value       = aws_vpc.main.id
}

output "alb_dns_name" {
  description = "웹 서비스 접속용 ALB DNS 이름"
  value       = "http://${aws_lb.web.dns_name}"
}
```

---

## 14.6 배포 및 동작 확인

```bash
terraform init
terraform plan
terraform apply
```

배포 완료 후 출력된 `alb_dns_name`으로 요청을 보내 정상 응답을 확인한다.

```bash
curl "$(terraform output -raw alb_dns_name)"
```

예상 출력:

```text
Hello from Terraform ASG (ip-10-0-11-42.ap-northeast-2.compute.internal)
```

반복해서 요청하면 2개의 AZ에 분산된 인스턴스로 트래픽이 고르게 로드 밸런싱되는 것을 볼 수 있다. 실습이 끝나면 비용이 발생하지 않도록(특히 NAT Gateway, ALB) 반드시 정리한다.

```bash
terraform destroy
```

---

## 요약

1. `cidrsubnet()`과 `for_each`를 조합하면 가용 영역 수에 맞춰 서브넷과 라우팅 테이블을 중복 없이 선언할 수 있다.
2. NAT Gateway는 `depends_on = [aws_internet_gateway.main]`을 명시해 생성 순서를 보장한다.
3. 보안 그룹 규칙은 인라인 블록 대신 `aws_vpc_security_group_ingress_rule`/`egress_rule` 리소스를 사용해 순환 참조와 덮어쓰기를 방지한다.
4. EC2 Launch Template에는 `http_tokens = "required"`로 IMDSv2를 강제하고, 프라이빗 서브넷에 배치해 외부 직접 노출을 차단한다.
5. 실습 종료 후에는 `terraform destroy`로 NAT Gateway, ALB, EIP 등 과금 리소스를 반드시 정리한다.

---

## 연습문제

1. 위 `network.tf`를 수정하여 개발 환경은 단일 NAT Gateway, 프로덕션 환경은 AZ별 NAT Gateway가 생성되도록 `var.single_nat_gateway` 변수를 추가해 보자.
2. `alb.tf`의 HTTP(80) 리스너를 HTTPS(443)로 전환하고 80번 포트는 443으로 리다이렉트하도록 수정하려면 어떤 리소스와 인수가 필요한지 작성해 보자.
3. 보안 그룹 `aws_security_group.app`에 SSH(22) 인바운드를 열지 않고도 운영자가 프라이빗 EC2에 안전하게 접속하려면 AWS의 어떤 서비스를 추가해야 하는지(IAM Role 포함) 설계해 보자.

---

[◀ 이전: 13장. 기존 인프라 Import와 리팩터링](ch13-기존인프라Import와리팩터링.md) | [📖 목차](00-목차.md) | [다음: 15장. 테스트, 검증, 정적 분석 ▶](ch15-테스트_검증_정적분석.md)
