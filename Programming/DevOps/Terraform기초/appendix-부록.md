# 부록. Terraform 실무 치트 시트 및 트러블슈팅 가이드

[◀ 이전: 18장. 실전 3티어 인프라 프로젝트](ch18-실전3티어인프라프로젝트.md) | [📖 목차](00-목차.md)

---

이 부록은 실무에서 Terraform을 사용할 때 빠르게 찾아볼 수 있는 CLI 명령어 치트 시트, HCL 메타 인수 정리, 주요 환경 변수, 자주 발생하는 오류의 해결 방법, 그리고 공식 학습 자료를 모은 레퍼런스입니다.

---

## A. Terraform CLI 핵심 명령어 치트 시트

### 초기화·검증·포맷팅

| 명령어 | 설명 |
| --- | --- |
| `terraform init` | 작업 디렉터리 초기화, 백엔드 연결 및 Provider/모듈 다운로드 |
| `terraform init -upgrade` | 버전 제약 조건 내에서 Provider와 모듈을 최신 버전으로 업그레이드 |
| `terraform init -reconfigure` | 기존 백엔드 State 마이그레이션 없이 새 백엔드 설정 적용 |
| `terraform init -migrate-state` | 기존 State를 새 백엔드로 마이그레이션 |
| `terraform fmt -recursive` | 현재 디렉터리와 하위 디렉터리의 모든 `.tf` 파일 자동 포맷팅 |
| `terraform fmt -check -recursive` | CI용 포맷 검사 (변경 필요 시 종료 코드 3 반환) |
| `terraform validate` | API 호출 없이 HCL 문법 및 리소스 참조 정합성 검사 |
| `terraform test` | `*.tftest.hcl` 기반 네이티브 테스트 실행 |

### 계획·적용·삭제

| 명령어 | 설명 |
| --- | --- |
| `terraform plan` | 현재 코드와 State/실제 인프라 차이를 비교해 실행 계획 출력 |
| `terraform plan -out=tfplan` | 실행 계획을 파일로 저장 (승인된 계획 그대로 `apply` 시 권장) |
| `terraform plan -detailed-exitcode` | CI/Drift 감지용 (0: 변경 없음, 1: 오류, 2: 변경 있음) |
| `terraform plan -var="env=prod"` | CLI에서 단일 변수 값 전달 |
| `terraform plan -var-file="prod.tfvars"` | 지정한 `.tfvars` 파일로 변수 값 전달 |
| `terraform apply` | 실행 계획을 확인 후 승인(`yes`)하여 인프라에 적용 |
| `terraform apply tfplan` | 저장된 계획 파일을 추가 프롬프트 없이 그대로 적용 |
| `terraform apply -auto-approve` | 대화형 승인 생략 (CI/CD 환경 전용) |
| `terraform apply -replace="aws_instance.web"` | 특정 리소스를 강제로 재생성 (`-taint`의 현대적 대체) |
| `terraform destroy` | 관리 중인 모든 리소스 삭제 |

### State·Output·Workspace 관리

| 명령어 | 설명 |
| --- | --- |
| `terraform state list` | State에 기록된 모든 리소스 주소 목록 출력 |
| `terraform state show aws_vpc.main` | 특정 리소스의 상세 속성 출력 |
| `terraform state mv <src> <dst>` | State 내 리소스 주소 이동 (리팩터링 시 `moved` 블록 권장) |
| `terraform state rm <addr>` | 실제 리소스는 유지한 채 State 관리 대상에서만 제거 (`removed` 블록 권장) |
| `terraform force-unlock <LOCK_ID>` | 비정상 종료로 남은 State 잠금을 강제 해제 (주의 필요) |
| `terraform output` | 모든 출력 값 확인 (`sensitive` 값은 마스킹됨) |
| `terraform output -raw alb_url` | 따옴표 없이 단일 출력 문자열 반환 (스크립트 연동에 유용) |
| `terraform console` | 표현식과 내장 함수를 대화형으로 즉시 테스트 |
| `terraform workspace list / new / select` | 워크스페이스 목록 조회, 생성, 전환 |

---

## B. HCL 메타 인수(Meta-Arguments) 요약

| 메타 인수 / 블록 | 적용 대상 | 역할 |
| --- | --- | --- |
| `depends_on` | `resource`, `module`, `data` | 암묵적 참조로 표현되지 않는 명시적 의존성 지정 |
| `count` | `resource`, `module`, `data` | 정수 개수만큼 동일 블록 생성 (`count.index` 사용) |
| `for_each` | `resource`, `module`, `data` | `map`/`set` 기준으로 블록 생성 (`each.key`, `each.value` 사용) |
| `provider` | `resource`, `module`, `data` | 기본 Provider 대신 `alias`가 지정된 특정 Provider 선택 |
| `lifecycle.create_before_destroy` | `resource` | 교체 시 새 리소스를 먼저 생성한 뒤 기존 리소스 삭제 |
| `lifecycle.prevent_destroy` | `resource` | `plan`/`apply` 시 해당 리소스 삭제를 오류로 차단 |
| `lifecycle.ignore_changes` | `resource` | 지정된 속성(예: `tags`, `desired_count`)의 Drift 무시 |
| `lifecycle.replace_triggered_by` | `resource` | 다른 리소스나 속성 변경 시 현재 리소스를 함께 교체 |
| `moved` 블록 | 루트/모듈 최상위 | 리소스/모듈 주소 변경 시 삭제 없이 State 안전 이동 |
| `import` 블록 | 루트 최상위 | 기존 클라우드 리소스를 코드 기반으로 선언적 Import |
| `removed` 블록 | 루트 최상위 | `lifecycle { destroy = false }`와 함께 State에서 선언적 제거 |

---

## C. 주요 환경 변수

| 환경 변수 | 예시 값 | 용도 |
| --- | --- | --- |
| `TF_LOG` | `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR` | 상세 디버그 로그 출력 레벨 지정 |
| `TF_LOG_PATH` | `./terraform.log` | 디버그 로그를 파일로 저장 |
| `TF_VAR_<name>` | `TF_VAR_env=prod` | `variable "<name>"`에 환경 변수로 값 주입 |
| `TF_IN_AUTOMATION` | `true` | CI/CD 환경에서 후속 수동 명령어 안내 문구 생략 |
| `TF_CLI_ARGS` | `-no-color` | 모든 Terraform 명령에 기본 CLI 옵션 적용 |
| `TF_PLUGIN_CACHE_DIR` | `$HOME/.terraform.d/plugin-cache` | Provider 바이너리를 로컬 캐시에 공유해 `init` 속도 향상 |
| `TF_DATA_DIR` | `.terraform-prod` | 기본 `.terraform` 디렉터리 경로 변경 |

---

## D. 자주 만나는 오류 및 트러블슈팅

| 오류 메시지 / 증상 | 주요 원인 | 해결 방법 |
| --- | --- | --- |
| `Error acquiring the state lock` | 다른 CI 잡/사용자가 실행 중이거나 이전 실행이 비정상 종료됨 | 실제 실행 중인 프로세스가 없는지 반드시 확인 후 `terraform force-unlock <LOCK_ID>` 실행 |
| `Error: Cycle: ...` | 리소스나 모듈 간 순환 참조 발생 | 보안 그룹 인라인 규칙 대신 별도의 `aws_security_group_rule` 리소스로 분리해 의존성 방향을 단방향으로 끊기 |
| `Error: Output refers to sensitive values` | `sensitive` 변수를 참조하는 출력에 `sensitive = true` 누락 | 해당 `output` 블록에 `sensitive = true` 추가 |
| `Error: Invalid index` / `for_each` 키 오류 | 아직 생성되지 않은 동적 값(Unknown)을 `count` 또는 `for_each` 키에 사용 | 정적 값/로컬 변수로 키를 확정하거나 2단계(`-target`) 적용으로 선행 리소스 생성 |
| `Instance cannot be destroyed` | `lifecycle { prevent_destroy = true }` 설정 또는 AWS 삭제 보호 활성화 | 의도한 삭제가 맞다면 보호 옵션을 먼저 해제하고 `apply`한 뒤 삭제 진행 |
| `AlreadyExists` / 충돌 오류 | 콘솔이나 다른 스택에서 이미 생성된 동일 이름의 리소스 존재 | 기존 리소스를 `import` 블록으로 편입하거나 이름을 고유하게 변경 |
| `Inconsistent dependency lock file` | `.terraform.lock.hcl`에 기록된 Provider 버전/해시와 현재 환경 불일치 | 의도한 업그레이드라면 `terraform init -upgrade` 실행 후 lock 파일 커밋 |
| `Error: Unsupported argument` | Provider 버전이 오래되었거나 삭제된 인수 사용 | `required_providers` 버전과 공식 Registry 문서 확인 |

> [!TIP]
> API 호출 오류 원인이 명확하지 않을 때는 PowerShell에서 `$env:TF_LOG="DEBUG"; terraform plan`, Bash에서 `TF_LOG=DEBUG terraform plan`으로 실행하면 Provider가 주고받는 실제 HTTP 요청·응답(일부 헤더 마스킹)을 확인할 수 있습니다.

---

## E. 추천 학습 자료 및 공식 문서

- **Terraform 공식 문서**: <https://developer.hashicorp.com/terraform/docs>
- **Terraform Registry (Provider & 모듈 검색)**: <https://registry.terraform.io/>
- **AWS Provider 공식 문서**: <https://registry.terraform.io/providers/hashicorp/aws/latest/docs>
- **Terraform Best Practices (커뮤니티 가이드)**: <https://www.terraform-best-practices.com/>
- **정적 분석 및 보안 도구**: `tflint`, `checkov`, `trivy`, `gitleaks`
- **워크플로 자동화 도구**: GitHub Actions, Atlantis, HCP Terraform

---

[◀ 이전: 18장. 실전 3티어 인프라 프로젝트](ch18-실전3티어인프라프로젝트.md) | [📖 목차](00-목차.md)
