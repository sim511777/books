# 12장. 라이프사이클과 Drift 관리

[◀ 이전: 11장. Workspace와 환경 분리 전략](ch11-Workspace와환경분리전략.md) | [📖 목차](00-목차.md) | [다음: 13장. 기존 인프라 Import와 리팩터링 ▶](ch13-기존인프라Import와리팩터링.md)

---

Terraform으로 인프라를 처음 구축할 때는 `apply` 한 번이면 리소스가 깔끔하게 생성된다. 하지만 진짜 실무는 **배포 이후(Day 2 Operations)** 부터 시작된다. 운영 중인 데이터베이스가 실수로 삭제되지 않도록 막아야 하고, 무중단으로 EC2 인스턴스나 보안 그룹을 교체해야 하며, 누군가 AWS 콘솔에서 직접 수정해 버린 설정(Drift)을 탐지하고 복구해야 한다.

이 장에서는 리소스의 생성·수정·삭제 순서를 세밀하게 제어하는 `lifecycle` 메타 인수와, 코드와 실제 인프라 간의 불일치인 **Drift**를 탐지·관리하는 실무 전략을 다룬다.

---

## 12.1 리소스 라이프사이클의 기본 동작

Terraform은 `terraform plan`을 실행할 때 코드(Desired State), State 파일(Prior State), 실제 클라우드 리소스(Actual State)를 비교하여 다음 네 가지 액션 중 하나를 결정한다.

| 액션 | plan 기호 | 설명 |
| --- | :---: | --- |
| Create | `+` | 신규 리소스 생성 |
| Update in-place | `~` | 리소스를 삭제하지 않고 속성만 제자리 수정 |
| Destroy | `-` | 기존 리소스 삭제 |
| Replace (Destroy & Create) | `-/+` | 기존 리소스를 삭제한 뒤 새 리소스 생성 |

기본적으로 교체가 필요한 변경(예: EC2의 AMI 변경, 서브넷 CIDR 변경)이 발생하면 Terraform은 **기존 리소스를 먼저 삭제하고 새 리소스를 생성(Destroy-then-Create)** 한다. 또한 `terraform apply`는 코드에 명시된 리소스 의존성 그래프(DAG)에 따라 동작하지만, 운영 환경에서는 이 기본 동작이 서비스 중단이나 데이터 유실로 이어질 수 있다.

---

## 12.2 `lifecycle` 메타 인수 심층 분석

`lifecycle` 블록은 모든 `resource` 블록 내부에 작성할 수 있는 특수 메타 인수다. Terraform 1.9 기준으로 지원하는 주요 인수는 다음과 같다.

| 인수 | 타입 | 설명 |
| --- | --- | --- |
| `create_before_destroy` | `bool` | 교체 시 새 리소스를 먼저 생성한 뒤 기존 리소스 삭제 |
| `prevent_destroy` | `bool` | 리소스 삭제 또는 교체를 시도하면 `plan`/`apply` 단계에서 에러 발생 |
| `ignore_changes` | `list(attr)` 또는 `all` | 지정한 속성의 외부 변경(Drift)을 무시 |
| `replace_triggered_by` | `list(ref)` | 참조하는 리소스나 속성이 변경될 때 현재 리소스를 강제로 교체 |
| `precondition` | 블록 | 리소스 생성·수정 전 반드시 참이어야 하는 조건 검사 |
| `postcondition` | 블록 | 리소스 생성·수정 후 반드시 참이어야 하는 조건 검사 |

> **주의:** `lifecycle` 블록 내부의 `create_before_destroy`, `prevent_destroy`, `ignore_changes`에는 변수나 표현식을 넣을 수 없으며, 반드시 정적 리터럴 값(`true`, `false`, 속성 경로 목록)만 지정해야 한다.

### 12.2.1 `create_before_destroy` — 무중단 교체

기본 동작인 "삭제 후 생성"은 교체 시간 동안 다운타임을 유발한다. `create_before_destroy = true`를 설정하면 새 리소스를 먼저 만들고 트래픽이나 참조를 전환한 뒤 기존 리소스를 정리한다.

```hcl
resource "aws_launch_template" "app" {
  name_prefix   = "web-app-"
  image_id      = var.ami_id
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_autoscaling_group" "app" {
  name                = "web-app-${aws_launch_template.app.latest_version}"
  min_size            = 2
  max_size            = 4
  vpc_zone_identifier = var.private_subnet_ids

  launch_template {
    id      = aws_launch_template.app.id
    version = "$Latest"
  }

  lifecycle {
    create_before_destroy = true
  }
}
```

#### 이름 충돌(Name Collision) 주의사항

`create_before_destroy = true`를 사용할 때 가장 흔히 마주치는 오류는 **고유 이름 충돌**이다. 예를 들어 `name = "web-app-sg"`처럼 고정 이름을 지정하면 기존 리소스가 아직 존재하는 상태에서 같은 이름의 새 리소스를 만들려다 에러가 발생한다. 따라서 `name` 대신 `name_prefix`를 사용하여 Terraform이 고유 접미사를 자동으로 붙이게 해야 한다.

```hcl
resource "aws_security_group" "web" {
  name_prefix = "web-app-"
  vpc_id      = var.vpc_id

  lifecycle {
    create_before_destroy = true
  }
}
```

또한 `create_before_destroy`는 의존성 방향을 따라 **전파**된다. 리소스 A가 B에 의존하고 A에 `create_before_destroy = true`가 설정되어 있으면, B에도 암묵적으로 `create_before_destroy = true`가 적용된다.

### 12.2.2 `prevent_destroy` — 중요 리소스 삭제 방지

운영 DB, 프로덕션 S3 버킷, KMS 키처럼 한 번 삭제되면 복구가 불가능하거나 치명적인 리소스에는 `prevent_destroy = true`를 반드시 설정한다.

```hcl
resource "aws_db_instance" "prod" {
  identifier     = "prod-orders-db"
  engine         = "postgres"
  engine_version = "16.3"
  instance_class = "db.r6g.large"
  allocated_storage = 100
  username       = var.db_username
  password       = var.db_password

  skip_final_snapshot = false
  deletion_protection = true

  lifecycle {
    prevent_destroy = true
  }
}
```

이 상태에서 리소스 블록을 삭제하거나 교체가 필요한 속성을 변경해 `terraform plan`을 실행하면 다음과 같이 거부된다.

```text
Error: Instance cannot be destroyed

  on rds.tf line 1:
   1: resource "aws_db_instance" "prod" {

Resource aws_db_instance.prod has lifecycle.prevent_destroy set, but the plan
calls for this resource to be destroyed. To avoid this error and continue with
the plan, either disable lifecycle.prevent_destroy or reduce the scope of the
plan using the -target option.
```

> **한계점:** `prevent_destroy`는 코드가 리소스 블록을 여전히 추적할 때만 작동한다. 누군가 `aws_db_instance.prod` 블록 자체를 `.tf` 파일에서 아예 지워버리면 `lifecycle` 설정도 함께 사라지므로 삭제를 막지 못한다. 따라서 실제 운영 환경에서는 클라우드 네이티브 삭제 보호(`deletion_protection = true`, IAM Deny 정책 등)와 이중으로 방어해야 한다.

### 12.2.3 `ignore_changes` — 외부 제어 속성 무시

Auto Scaling Group의 `desired_capacity`나 CI/CD 파이프라인이 배포할 때마다 갱신하는 ECS Task Definition의 `container_definitions`, 또는 조직 정책에 의해 외부 도구가 자동으로 덧붙이는 태그처럼 Terraform 외의 주체가 변경하는 속성이 있다. 이런 경우 `ignore_changes`로 불필요한 덮어쓰기를 방지한다.

```hcl
resource "aws_autoscaling_group" "api" {
  name             = "api-asg"
  desired_capacity = 2
  min_size         = 2
  max_size         = 10

  lifecycle {
    ignore_changes = [
      desired_capacity,
      tags["LastScaledBy"],
    ]
  }
}
```

특수 키워드 `all`을 지정하면 리소스 생성 이후 발생하는 모든 속성 변경을 무시한다.

```hcl
lifecycle {
  ignore_changes = all
}
```

단, `ignore_changes = all`은 해당 리소스의 형상 관리를 사실상 포기하는 것과 같으므로 마이그레이션 과도기 등 특수한 상황 외에는 남용하지 않는다.

### 12.2.4 `replace_triggered_by` — 연관 변경 시 강제 교체

Terraform은 기본적으로 어떤 리소스 자체의 속성이 바뀌지 않으면 교체하지 않는다. 하지만 설정 파일이나 보안 그룹, IAM 정책 버전 등이 바뀔 때 EC2 인스턴스나 Null/Terraform Data 리소스를 강제로 재배포해야 할 때가 있다.

```hcl
resource "terraform_data" "app_config_revision" {
  input = var.app_config_version
}

resource "aws_instance" "worker" {
  ami           = var.ami_id
  instance_type = "t3.small"
  subnet_id     = var.private_subnet_id

  lifecycle {
    replace_triggered_by = [
      terraform_data.app_config_revision,
    ]
  }
}
```

> **Terraform 1.4+ 팁:** 과거에는 트리거용 리소스로 외부 프로바이더인 `null_resource`를 사용했지만, 최신 Terraform에서는 별도 프로바이더 설치가 필요 없는 내장 리소스 `terraform_data`를 사용하는 것이 표준이다.

### 12.2.5 `precondition`과 `postcondition` — 런타임 계약 검증

Terraform 1.2에서 도입된 `precondition`과 `postcondition`은 변수 `validation` 블록과 달리 Data Source나 다른 리소스의 출력값까지 참조할 수 있어 훨씬 강력한 검증을 수행한다.

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }
}

resource "aws_instance" "app" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"

  lifecycle {
    precondition {
      condition     = data.aws_ami.ubuntu.architecture == "x86_64"
      error_message = "선택된 AMI는 반드시 x86_64 아키텍처여야 합니다."
    }

    postcondition {
      condition     = self.public_ip != ""
      error_message = "인스턴스에 퍼블릭 IP가 할당되지 않았습니다."
    }
  }
}
```

| 구분 | 평가 시점 | 참조 가능 대상 | 주요 활용 |
| --- | --- | --- | --- |
| `precondition` | 리소스 계획(plan) / 생성 전 | 변수, Data Source, 다른 리소스 | AMI 아키텍처, 서브넷 가용 영역 등 사전 제약 확인 |
| `postcondition` | 리소스 생성·수정 완료 후 | 위 항목 + `self` (현재 리소스 속성) | 생성된 IP, 암호화 여부, ARN 형식 등 사후 보증 |

---

## 12.3 Drift(형상 불일치)의 원인과 유형

**Drift**란 Terraform 코드·State가 기대하는 상태와 실제 클라우드 환경의 상태가 서로 어긋난 현상을 말한다.

```text
  [Terraform Code] ──plan──▶ [Desired State]
                                   │
                              비교 (Diff)
                                   │
  [Cloud Console / CLI] ──▶ [Actual State]  ◀── Drift 발생!
```

실무에서 Drift가 발생하는 대표적인 원인은 다음과 같다.

1. **긴급 장애 대응(Hotfix):** 새벽 장애 상황에서 엔지니어가 AWS 콘솔에서 보안 그룹 포트를 임시로 열거나 인스턴스 사양을 올린 뒤 코드에 반영하지 않은 경우.
2. **외부 자동화 도구:** Auto Scaling, Kubernetes Cluster Autoscaler, 보안 스캐너가 태그나 용량을 자동으로 수정하는 경우.
3. **클라우드 Provider 기본값 변경:** AWS가 새 기본 속성을 추가하거나 구버전 TLS 정책을 강제로 마이그레이션하는 경우.
4. **권한 과다 부여:** 개발/운영 계정에 쓰기 권한이 열려 있어 Terraform 외 경로로 리소스가 변경·삭제되는 경우.

---

## 12.4 Drift 탐지 워크플로

### 12.4.1 `terraform plan -refresh-only`

실제 인프라의 변경 사항을 State 파일에만 반영할지 검토할 때 `-refresh-only` 옵션을 사용한다. 코드로 리소스를 덮어쓰지 않으므로 안전하게 현재 상태를 파악할 수 있다.

```bash
terraform plan -refresh-only
```

예상 출력:

```text
aws_security_group.web: Refreshing state... [id=sg-0a1b2c3d4e5f67890]

Note: Objects have changed outside of Terraform

Terraform detected the following changes made outside of Terraform since the
last "terraform apply" which may have affected this plan:

  # aws_security_group.web has changed
  ~ resource "aws_security_group" "web" {
        id = "sg-0a1b2c3d4e5f67890"
      ~ ingress = [
          + {
              cidr_blocks = ["203.0.113.10/32"]
              from_port   = 22
              protocol    = "tcp"
              to_port     = 22
            },
        ]
    }
```

### 12.4.2 `-detailed-exitcode`로 CI 자동 탐지

정기적인 Drift 감지 파이프라인(GitHub Actions cron 등)에서는 `-detailed-exitcode` 플래그를 사용하면 종료 코드로 Drift 유무를 즉시 판별할 수 있다.

| 종료 코드 | 의미 | 파이프라인 동작 |
| :---: | --- | --- |
| `0` | 변경 사항 없음 (Drift 없음) | 정상 종료 |
| `1` | 에러 발생 | 알림 발송 및 실패 처리 |
| `2` | 변경 사항 존재 (Drift 탐지!) | Slack/Teams 알림 및 이슈 자동 생성 |

```bash
set +e
terraform plan -detailed-exitcode -lock=false -no-color > plan.txt
EXIT_CODE=$?
set -e

if [ "$EXIT_CODE" -eq 2 ]; then
  echo "Drift detected! Check plan.txt and notify the team."
elif [ "$EXIT_CODE" -eq 1 ]; then
  echo "Terraform plan failed."
  exit 1
else
  echo "No drift detected."
fi
```

---

## 12.5 Drift 해결 전략 비교

Drift를 발견했을 때는 무조건 `terraform apply`를 눌러 덮어쓰기 전에, **어떤 상태가 의도된 정답인지** 먼저 확인해야 한다.

| 상황 | 권장 조치 | 명령어 / 작업 |
| --- | --- | --- |
| 콘솔에서 실수로 잘못 변경함 | 코드 기준으로 복원 (Revert) | `terraform apply` |
| 긴급 대응 등 정당한 변경이었음 | 코드에 변경 내용 반영 후 State 동기화 | `.tf` 수정 후 `terraform plan` 확인, `apply` |
| 외부 도구가 의도적으로 관리하는 속성 | `ignore_changes` 추가 | `lifecycle { ignore_changes = [...] }` |
| 코드 수정 없이 State만 현실에 맞춤 | Refresh-only 적용 (주의해서 사용) | `terraform apply -refresh-only` |

> **경고:** `terraform apply -refresh-only`는 State만 현실로 업데이트할 뿐 `.tf` 코드는 고치지 않는다. 이후 다른 팀원이 일반 `terraform plan`을 실행하면 다시 콘솔 변경을 되돌리려는 diff가 나타난다. 따라서 반드시 `.tf` 코드 업데이트와 짝지어 사용해야 한다.

---

## 12.6 리소스 강제 교체와 타기팅

### 12.6.1 `-replace` 옵션 (구 `taint` 대체)

Terraform 0.15.2 이후로 `terraform taint` 명령은 권장되지 않는다. 대신 `plan`/`apply` 시 `-replace` 플래그를 사용하면 State를 미리 오염시키지 않고 안전하게 특정 리소스만 교체할 수 있다.

```bash
# 교체 계획 미리보기
terraform plan -replace="aws_instance.worker"

# 교체 실행
terraform apply -replace="aws_instance.worker"
```

### 12.6.2 `-target` 사용 시 주의점

특정 리소스만 임시로 적용할 때 `-target`을 사용할 수 있지만, 의존성 그래프의 일부만 반영하여 **부분 적용 상태**를 만들 수 있으므로 일상적인 배포 워크플로에서는 지양해야 한다.

```bash
terraform apply -target="aws_security_group.web"
```

---

## 12.7 실무 체크리스트 및 자주 하는 실수

- **체크리스트**
  - [ ] 프로덕션 DB, S3, KMS 키에 `prevent_destroy = true`와 클라우드 레벨 삭제 보호를 동시에 설정했는가?
  - [ ] `create_before_destroy = true`를 사용하는 리소스에 `name` 대신 `name_prefix`를 썼는가?
  - [ ] 매일 또는 매주 주기적으로 `-detailed-exitcode` 기반 Drift 검사 워크플로를 실행하고 있는가?
  - [ ] AWS 콘솔에 대한 일반 엔지니어의 쓰기 권한을 Read-Only로 제한하고 긴급 권한(Break-Glass)만 감사 로그와 함께 허용하는가?
- **자주 하는 실수**
  - `ignore_changes`에 오타를 내거나 너무 넓은 범위(`all`)를 지정해 실제 설정 오류를 놓치는 경우.
  - `prevent_destroy = true`만 믿고 `.tf` 파일에서 리소스 블록을 삭제해 버리는 경우.
  - `create_before_destroy`를 ASG에만 설정하고 Launch Template에는 고정 `name`을 남겨두어 배포가 실패하는 경우.

---

## 요약

1. `lifecycle` 메타 인수는 `create_before_destroy`, `prevent_destroy`, `ignore_changes`, `replace_triggered_by`, `precondition`/`postcondition`으로 Day 2 운영 안전성을 높인다.
2. `create_before_destroy` 사용 시 고유 이름 충돌을 피하려면 `name_prefix`를 사용해야 한다.
3. Drift는 `terraform plan -refresh-only`와 `-detailed-exitcode`(종료 코드 `2`)로 탐지할 수 있다.
4. Drift를 해결할 때는 무조건 덮어쓰지 말고 **코드 복원 / 코드 현행화 / `ignore_changes`** 중 알맞은 전략을 선택한다.
5. 리소스를 강제로 재생성할 때는 구식 `taint` 대신 `-replace` 옵션을 사용한다.

---

## 연습문제

1. `aws_security_group`에 `create_before_destroy = true`를 설정할 때, `name = "app-sg"` 대신 `name_prefix = "app-sg-"`를 사용해야 하는 이유를 설명하고 HCL 코드를 작성해 보자.
2. Auto Scaling Group 리소스에서 외부 스케일링 정책이 변경하는 `desired_capacity` 속성은 무시하되, `min_size`와 `max_size` 변경은 Terraform이 계속 관리하도록 `lifecycle` 블록을 작성해 보자.
3. `terraform plan -detailed-exitcode` 명령의 종료 코드 `0`, `1`, `2`가 각각 무엇을 의미하는지 설명하고, 이를 GitHub Actions의 야간 Drift 점검 스텝으로 어떻게 활용할지 의사 코드를 작성해 보자.
4. `precondition`과 `postcondition`의 차이점을 평가 시점과 참조 가능한 대상(`self` 포함 여부) 관점에서 비교하고, S3 버킷의 퍼블릭 액세스 차단이 활성화되었는지 확인하는 예시를 만들어 보자.

---

[◀ 이전: 11장. Workspace와 환경 분리 전략](ch11-Workspace와환경분리전략.md) | [📖 목차](00-목차.md) | [다음: 13장. 기존 인프라 Import와 리팩터링 ▶](ch13-기존인프라Import와리팩터링.md)
