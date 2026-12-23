# 3장. HCL 문법과 데이터 타입

[◀ 이전: 2장. 설치와 첫 번째 리소스 배포](ch02-설치와첫번째리소스배포.md) | [📖 목차](00-목차.md) | [다음: 4장. Provider와 버전 관리 ▶](ch04-Provider와버전관리.md)

---

Terraform 코드는 **HCL (HashiCorp Configuration Language)**로 작성합니다. 현재 사용되는 HCL2는 JSON보다 사람이 읽고 쓰기 편하면서도, 프로그래밍 언어처럼 표현식·변수·조건문·타입 검사를 깔끔하게 지원합니다.

이 장에서는 HCL의 기본 구조와 모든 데이터 타입, 문자열 템플릿, 연산자, 그리고 실습 중 표현식을 즉시 실험해 볼 수 있는 `terraform console` 활용법을 익힙니다.

---

## 3.1 HCL2의 구조와 설계 철학

HCL 파일은 크게 **블록(Block)**, **아규먼트(Argument)**, **표현식(Expression)**, **주석(Comment)** 네 가지 요소로 구성됩니다.

```hcl
# 한 줄 주석: # 권장 (// 도 가능)
/*
  여러 줄 주석:
  설명이 긴 경우에만 제한적으로 사용
*/

<BLOCK_TYPE> "<LABEL_1>" "<LABEL_2>" {
  # 아규먼트: 이름 = 표현식
  identifier = expression

  # 중첩 블록(Nested Block)
  nested_block {
    enabled = true
  }
}
```

실제 예시를 보면 구조가 바로 눈에 들어옵니다.

```hcl
resource "aws_s3_bucket" "app_assets" {
  bucket = "my-service-assets-prod"

  tags = {
    Environment = "prod"
    ManagedBy   = "terraform"
  }
}
```

- **블록 타입**: `resource` (그 외 `provider`, `variable`, `output`, `locals`, `data`, `module`, `terraform` 등)
- **레이블(Label)**: `"aws_s3_bucket"`(리소스 타입), `"app_assets"`(로컬 식별 이름). 두 값을 조합해 코드 다른 곳에서 `aws_s3_bucket.app_assets`로 참조합니다.
- **아규먼트(Argument)**: `bucket = "my-service-assets-prod"`처럼 `=` 기호로 값을 대입합니다.
- **식별자(Identifier)**: 영문 대소문자, 숫자, 밑줄(`_`), 하이픈(`-`)을 사용할 수 있으며 숫자로 시작할 수 없습니다. 관례상 리소스 이름과 변수 이름은 **snake_case**(예: `app_assets`, `vpc_cidr`)를 사용합니다.

> **참고**: Terraform은 실행 시 현재 디렉터리에 있는 모든 `.tf` 파일을 하나의 설정으로 병합합니다. 따라서 파일 순서나 블록 작성 순서가 실행 순서에 영향을 주지 않습니다.

---

## 3.2 기본 데이터 타입 (Primitive Types)

HCL의 가장 단순한 값들은 세 가지 원시 타입으로 표현됩니다.

| 타입 | 설명 | 예시 |
|---|---|---|
| `string` | 유니코드 문자열 (큰따옴표 사용) | `"ap-northeast-2"`, `"prod"` |
| `number` | 정수 및 부동소수점 숫자 (단일 타입) | `80`, `3.14`, `0` |
| `bool` | 참 / 거짓 논리값 | `true`, `false` |

```hcl
locals {
  region       = "ap-northeast-2" # string
  instance_cnt = 3                # number
  cpu_ratio    = 0.75             # number
  enable_https = true             # bool
}
```

> **팁**: HCL에서는 문자열과 숫자, 불리언 사이의 암묵적 변환이 비교적 유연합니다. 예를 들어 `"${80}"`은 `"80"`이 되고, `true`는 문자열 보간 시 `"true"`로 변환됩니다. 다만 타입을 명확히 선언하면(5장에서 다루는 `variable`의 `type`) 실수를 실행 전에 잡아낼 수 있습니다.

---

## 3.3 컬렉션 타입 (Collection Types)

같은 타입의 여러 값을 묶어 다룰 때는 **컬렉션 타입**을 사용합니다.

| 타입 | 순서 보장 | 중복 허용 | 접근 방식 | 예시 |
|---|---|---|---|---|
| `list(T)` | 예 | 예 | 인덱스(`[0]`) | `["a", "b", "a"]` |
| `set(T)` | 아니요 | 아니요 | 직접 인덱싱 불가 (`for_each` 등) | `toset(["a", "b"])` |
| `map(T)` | 키 기준 정렬 | 키 중복 불가 | 키(`["key"]` 또는 `.key`) | `{ dev = "t3.micro", prod = "m6i.large" }` |

```hcl
locals {
  # list(string): 순서가 중요하고 중복 가능
  availability_zones = ["ap-northeast-2a", "ap-northeast-2c"]

  # set(string): 순서 무관, 중복 자동 제거
  allowed_roles = toset(["admin", "developer", "admin"]) # {"admin", "developer"}

  # map(string): 키-값 쌍 (모든 값의 타입이 같아야 함)
  instance_types = {
    dev     = "t3.micro"
    staging = "t3.small"
    prod    = "m6i.large"
  }

  # 값 접근 예시
  first_az      = local.availability_zones[0]
  prod_instance = local.instance_types["prod"]
  dev_instance  = local.instance_types.dev
}
```

> **주의**: `set`은 순서가 없기 때문에 `local.allowed_roles[0]`처럼 숫자로 인덱싱하면 오류가 발생합니다. 특정 순서나 첫 번째 요소가 필요하다면 `tolist(local.allowed_roles)[0]`처럼 `list`로 변환해야 합니다.

---

## 3.4 구조적 타입 (Structural Types)

서로 **다른 타입**의 값들을 하나의 묶음으로 다룰 때는 구조적 타입(`object`, `tuple`)을 사용합니다.

### `object({ ... })`

키마다 서로 다른 타입을 지정할 수 있어, 실무에서 서버 설정이나 네트워크 규격을 정의할 때 가장 많이 쓰입니다.

```hcl
variable "app_config" {
  type = object({
    name         = string
    port         = number
    enable_tls   = bool
    allowed_cidr = list(string)
  })
  default = {
    name         = "billing-api"
    port         = 8080
    enable_tls   = true
    allowed_cidr = ["10.0.0.0/16"]
  }
}
```

### `tuple([ ... ])`

리스트와 비슷하게 순서가 있지만, 각 위치마다 다른 타입을 가질 수 있습니다.

```hcl
variable "server_spec" {
  type    = tuple([string, number, bool])
  default = ["t3.medium", 2, true]
}
```

### `any` 타입

`any`는 어떤 타입이든 허용한다는 표시이며, 변수 선언 시 타입 제약을 유연하게 두고 싶을 때 사용합니다. 다만 프로덕션 모듈에서는 오타나 잘못된 데이터 구조를 조기에 발견할 수 있도록 구체적인 `object`·`list`·`map` 타입을 명시하는 것이 좋습니다.

---

## 3.5 `null`, 빈 값, `optional()` 속성

Terraform에서 **`null`은 "값이 없음(아규먼트를 아예 지정하지 않음)"**을 의미합니다. 빈 문자열 `""`이나 빈 리스트 `[]`와는 다릅니다.

```hcl
locals {
  empty_str  = ""   # 빈 문자열이 실제로 전달됨
  unset_val  = null # 아규먼트를 생략한 것과 동일 (Provider 기본값 사용)
}
```

Terraform 1.3 이상부터는 `object` 타입 안에서 **`optional()`**을 사용해 선택적 속성과 기본값을 깔끔하게 정의할 수 있습니다. (OpenTofu 1.6+ 동일 지원)

```hcl
variable "service" {
  type = object({
    name    = string
    port    = optional(number, 8080) # 생략 시 기본값 8080
    comment = optional(string)       # 생략 시 null
  })
  default = {
    name = "orders-api"
  }
}
```

이 기능은 모듈 인터페이스를 설계할 때 하위 호환성을 유지하면서 새 옵션을 추가할 수 있게 해줍니다.

---

## 3.6 문자열 템플릿, 이스케이프, Heredoc

### 문자열 보간 (`${...}`)

큰따옴표 문자열 안에서 `${...}` 구문으로 변수나 표현식 결과를 삽입할 수 있습니다.

```hcl
locals {
  env     = "prod"
  service = "payment"
  name    = "${local.service}-${local.env}-api" # "payment-prod-api"
}
```

리터럴 `${` 문자를 그대로 출력해야 할 때는 `$$`처럼 두 번 써서 이스케이프합니다. (예: `"$${HOME}/app"` → `"${HOME}/app"`)

### Heredoc (`<<EOF` vs `<<-EOF`)

IAM 정책 JSON, 셸 스크립트(`user_data`), 여러 줄 텍스트는 **Heredoc** 문법으로 작성하면 훨씬 읽기 좋습니다.

```hcl
locals {
  # <<-EOT (하이픈 포함): 가장 왼쪽 들여쓰기 공백을 자동으로 제거
  user_data = <<-EOT
    #!/bin/bash
    echo "Service: ${local.service}"
    echo "Environment: ${local.env}"
  EOT
}
```

`<<EOF`는 모든 들여쓰기를 그대로 남기지만, `<<-EOF`는 코드 정렬을 위해 넣은 공통 선행 공백을 제거해 줍니다. 실무에서는 거의 항상 **`<<-`** 형식을 권장합니다.

---

## 3.7 연산자와 조건 표현식, `terraform console` 실습

### 주요 연산자

| 분류 | 연산자 | 예시 |
|---|---|---|
| **산술** | `+`, `-`, `*`, `/`, `%` | `2 + 3 * 4` → `14` |
| **비교** | `==`, `!=`, `<`, `<=`, `>`, `>=` | `local.port == 443` |
| **논리** | `&&`, `\|\|`, `!` | `local.is_prod && local.enable_tls` |
| **조건(삼항)** | `condition ? true_val : false_val` | `local.env == "prod" ? "m6i.large" : "t3.micro"` |

> **주의**: 조건 표현식에서 참 결과와 거짓 결과의 타입이 서로 다르면 Terraform이 두 값을 공통 타입으로 변환하려고 시도하며, 경우에 따라 오류가 날 수 있습니다. 가능한 한 양쪽의 타입을 일치시키세요.

### `terraform console`로 표현식 즉시 테스트하기

작성한 HCL 표현식이 어떤 값을 반환하는지 궁금할 때는 리소스를 배포하지 않고도 **`terraform console`**로 바로 확인할 수 있습니다.

실습 디렉터리에 `main.tf`를 만들고 아래 코드를 작성해 봅시다.

```hcl
locals {
  env   = "prod"
  ports = [80, 443, 8080]
  tags = {
    Service = "web"
    Owner   = "platform"
  }
}
```

터미널에서 `terraform console`을 실행하고 표현식을 입력합니다.

```bash
terraform console
```

```text
> local.env == "prod" ? "t3.large" : "t3.micro"
"t3.large"
> local.ports[1]
443
> length(local.ports)
3
> local.tags["Service"]
"web"
> merge(local.tags, { Env = local.env })
{
  "Env" = "prod"
  "Owner" = "platform"
  "Service" = "web"
}
> exit
```

`terraform console`은 복잡한 `for` 표현식, 네트워크 함수(`cidrsubnet`), `map`/`object` 병합 결과를 검증할 때 가장 빠른 디버깅 도구입니다.

---

## 3.8 코드 스타일과 흔한 실수

### 흔한 실수

1. **큰따옴표 vs 작은따옴표**: HCL에서는 문자열에 **큰따옴표(`"`)만** 허용합니다. 작은따옴표(`'prod'`)는 구문 오류입니다.
2. **불필요한 문자열 보간**: `subnet_id = "${aws_subnet.main.id}"`처럼 표현식 하나만 감쌀 때는 따옴표 없이 `subnet_id = aws_subnet.main.id`로 작성하는 것이 표준입니다.
3. **Map 키에 하이픈이 있을 때 점 표기법 사용**: `local.cfg.my-key`는 뺄셈으로 해석될 수 있으므로 `local.cfg["my-key"]` 대괄호 표기법을 사용합니다.

### 포맷팅 베스트 프랙티스

- 들여쓰기는 **스페이스 2칸**을 사용합니다.
- 같은 블록 안에서 연속된 아규먼트는 `=` 기호 열이 정렬되도록 `terraform fmt -recursive`를 실행합니다.
- CI 파이프라인에 `terraform fmt -check -recursive`를 넣어 포맷이 깨진 코드가 병합되지 않도록 방지합니다.

---

## 요약

- HCL2는 **블록, 아규먼트, 표현식, 주석**으로 구성되며, 같은 디렉터리의 모든 `.tf` 파일이 하나로 합쳐져 해석됩니다.
- 데이터 타입은 **원시(`string`, `number`, `bool`)**, **컬렉션(`list`, `set`, `map`)**, **구조적(`object`, `tuple`)**으로 나뉩니다.
- `null`은 값을 지정하지 않은 상태이며, `optional()`을 활용하면 유연한 `object` 타입을 정의할 수 있습니다.
- 여러 줄 문자열은 `<<-EOT` Heredoc을 쓰고, 복잡한 표현식은 **`terraform console`**로 즉시 검증하세요.

---

## 연습문제

1. `locals` 블록에 서비스 이름(`string`), 포트 목록(`list(number)`), TLS 활성화 여부(`bool`), 환경별 인스턴스 타입(`map(string)`)을 직접 정의해 보세요.
2. 위에서 만든 `locals`를 바탕으로 `terraform console`에서 다음 표현식의 결과를 확인해 보세요.
   - 포트 목록의 첫 번째 값
   - `env`가 `"prod"`일 때와 `"dev"`일 때 선택되는 인스턴스 타입 (조건 표현식 사용)
   - `toset(["a", "b", "a", "c"])`의 길이(`length(...)`)
3. `object` 타입과 `optional()`을 사용해 `name`(필수), `replicas`(선택, 기본값 `2`), `description`(선택, 기본값 `null`) 속성을 갖는 변수 정의를 작성해 보세요.
4. 아래 코드에서 HCL 문법 오류나 스타일 위반 사항을 3가지 찾아 고쳐 보세요.
   ```hcl
   locals {
     env   = 'staging'
     label = "${local.env}"
     cfg   = {
       app-name = "api"
     }
     result = local.cfg.app-name
   }
   ```

---

[◀ 이전: 2장. 설치와 첫 번째 리소스 배포](ch02-설치와첫번째리소스배포.md) | [📖 목차](00-목차.md) | [다음: 4장. Provider와 버전 관리 ▶](ch04-Provider와버전관리.md)
