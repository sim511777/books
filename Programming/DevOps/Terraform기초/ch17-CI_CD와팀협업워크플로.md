# 17장. CI/CD와 팀 협업 워크플로

[◀ 이전: 16장. 보안과 시크릿 관리](ch16-보안과시크릿관리.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 3티어 인프라 프로젝트 ▶](ch18-실전3티어인프라프로젝트.md)

---

개인 프로젝트에서는 로컬 터미널에서 `terraform apply`를 실행해도 큰 문제가 없지만, 여러 엔지니어가 같은 클라우드 환경을 운영하는 팀에서는 곧바로 충돌과 사고가 발생합니다. 로컬에 남아 있는 오래된 코드, 서로 다른 Terraform 버전, 리뷰 없는 변경 사항, 개인 자격 증명 유출 위험 때문입니다.

이 장에서는 **Git 저장소를 단일 진실 공급원(Single Source of Truth)**으로 삼아 Pull Request 단계에서 변경 계획을 자동으로 검증하고, 승인 후 머지 시 안전하게 배포하는 **Terraform CI/CD 파이프라인**을 GitHub Actions와 AWS OIDC 기반으로 구축하는 방법을 다룹니다.

---

## 17.1 GitOps 기반 Terraform 워크플로

팀 협업 환경에서의 표준 Terraform 워크플로는 **모든 인프라 변경이 PR(Pull Request)과 코드 리뷰, 자동화된 `plan` 검증을 거치도록 강제**하는 것입니다.

```mermaid
flowchart LR
    Dev["엔지니어<br/>(기능 브랜치 수정)"] --> PR["Pull Request 생성"]
    PR --> CIPlan["GitHub Actions<br/>(fmt / validate / plan)"]
    CIPlan --> Comment["PR 코멘트에<br/>Plan 결과 자동 게시"]
    Comment --> Review["팀 리뷰 & 승인"]
    Review --> Merge["main 브랜치 머지"]
    Merge --> EnvGate["Environment 승인<br/>(prod 보호 규칙)"]
    EnvGate --> CIApply["GitHub Actions<br/>(terraform apply)"]
```

| 구분 | 로컬 직접 실행 | CI/CD 자동화 |
| --- | --- | --- |
| 실행 환경 | 개발자 PC마다 버전·OS 상이 | 고정된 러너 버전 및 Terraform 버전 |
| 변경 검토 | 구두 공유 또는 사후 확인 | PR 코멘트의 `plan` 결과를 보며 사전 리뷰 |
| 인증 방식 | 개인 자격 증명(SSO/키) | OIDC 기반 단기 임시 역할(Role) |
| 감사 추적 | 누가 무엇을 바꿨는지 추적 어려움 | Git 커밋·PR·Actions 로그에 전체 이력 보존 |
| 동시성 제어 | 팀원 간 State 락 충돌 빈번 | `concurrency` 그룹과 State Lock 이중 보호 |

---

## 17.2 GitHub Actions와 AWS OIDC 연동

CI/CD 파이프라인에 `AWS_ACCESS_KEY_ID`와 `AWS_SECRET_ACCESS_KEY`를 GitHub Secrets로 등록하는 방식은 키 로테이션 부담과 유출 위험이 큽니다. 대신 **OIDC(OpenID Connect)**를 연동하면 GitHub Actions 실행 시점마다 AWS STS에서 단기 임시 토큰을 발급받을 수 있습니다.

### 1. Terraform으로 OIDC Provider 및 IAM Role 생성

```hcl
# GitHub Actions OIDC Identity Provider (AWS 계정당 1회 생성)
resource "aws_iam_openid_connect_provider" "github" {
  url             = "https://token.actions.githubusercontent.com"
  client_id_list  = ["sts.amazonaws.com"]
  thumbprint_list = ["6938fd4d98bab03faadb97b34396831e3780aea1"]
}

# 신뢰 정책: 특정 저장소와 브랜치/환경에서만 역할 수임 허용
data "aws_iam_policy_document" "github_actions_trust" {
  statement {
    effect  = "Allow"
    actions = ["sts:AssumeRoleWithWebIdentity"]

    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }

    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }

    # 주의: organization/repository 이름을 실제 값으로 변경
    # main 브랜치와 prod 환경, PR에서만 허용하도록 제한
    condition {
      test     = "StringLike"
      variable = "token.actions.githubusercontent.com:sub"
      values = [
        "repo:myorg/infra-terraform:ref:refs/heads/main",
        "repo:myorg/infra-terraform:environment:prod",
      ]
    }
  }
}

resource "aws_iam_role" "terraform_apply" {
  name               = "github-actions-terraform-apply"
  assume_role_policy = data.aws_iam_policy_document.github_actions_trust.json
}
```

> [!IMPORTANT]
> **Plan 역할과 Apply 역할을 분리하세요.** `pull_request` 이벤트에서는 포크 저장소나 리뷰 전 코드가 실행될 수 있으므로, PR용 OIDC 역할에는 읽기 권한(`ReadOnlyAccess` + State Lock 권한 등)만 부여하고 변경 권한이 있는 `terraform_apply` 역할은 `main` 브랜치 머지 및 보호된 GitHub Environment(`prod`)에서만 수임할 수 있도록 신뢰 정책(`sub` 조건)을 좁혀야 합니다.

---

## 17.3 PR 검증 및 Plan 코멘트 워크플로

Pull Request가 열리거나 갱신될 때 자동으로 포맷 검사, 초기화, 문법 검증, `plan`을 실행하고 결과를 PR 코멘트로 남기는 `.github/workflows/terraform-plan.yml` 예제입니다.

```yaml
name: Terraform Plan

on:
  pull_request:
    branches: [main]
    paths:
      - "envs/prod/**"
      - "modules/**"
      - ".github/workflows/terraform-plan.yml"

permissions:
  id-token: write      # AWS OIDC 토큰 발급에 필수
  contents: read       # 저장소 체크아웃
  pull-requests: write # PR 코멘트 작성

env:
  TF_VERSION: "1.9.8"
  AWS_REGION: "ap-northeast-2"
  WORKING_DIR: "envs/prod"

jobs:
  plan:
    name: Validate & Plan (prod)
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ${{ env.WORKING_DIR }}

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Configure AWS credentials (OIDC - ReadOnly)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_PLAN_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}

      - name: Terraform Format Check
        id: fmt
        run: terraform fmt -check -recursive ../../
        continue-on-error: true

      - name: Terraform Init
        id: init
        run: terraform init -input=false

      - name: Terraform Validate
        id: validate
        run: terraform validate -no-color

      - name: Terraform Plan
        id: plan
        run: terraform plan -no-color -input=false -lock-timeout=5m
        continue-on-error: true

      - name: Post Plan Result to PR
        uses: actions/github-script@v7
        if: github.event_name == 'pull_request'
        env:
          PLAN_OUT: ${{ steps.plan.outputs.stdout }}
        with:
          script: |
            const output = `### Terraform Plan 결과 (\`${{ env.WORKING_DIR }}\`)
            * Format: \`${{ steps.fmt.outcome }}\`
            * Init: \`${{ steps.init.outcome }}\`
            * Validate: \`${{ steps.validate.outcome }}\`
            * Plan: \`${{ steps.plan.outcome }}\`

            <details><summary>Plan 상세 보기</summary>

            \`\`\`terraform
            ${process.env.PLAN_OUT.slice(0, 60000)}
            \`\`\`

            </details>`;

            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: output
            });

      - name: Fail if Format or Plan failed
        if: steps.fmt.outcome == 'failure' || steps.plan.outcome == 'failure'
        run: exit 1
```

위 워크플로의 핵심 포인트는 다음과 같습니다.

- **`paths` 필터**: 관련 없는 문서 수정 시 불필요하게 `plan`이 돌지 않도록 경로를 제한합니다.
- **`-input=false`**: CI 환경에서 대화형 프롬프트 대기로 인해 잡이 무한 멈추는 현상을 방지합니다.
- **`-lock-timeout=5m`**: 다른 PR 검증과 잠시 겹치더라도 즉시 실패하지 않고 락이 해제될 때까지 최대 5분 대기합니다.
- **결과 길이 제한(`.slice(0, 60000)`)**: GitHub 코멘트 길이 제한(65,535자) 초과로 코멘트 게시가 실패하는 일을 예방합니다.

---

## 17.4 Main 머지 Apply 워크플로

코드 리뷰를 마치고 `main` 브랜치에 머지되면 `terraform apply`를 실행하는 `.github/workflows/terraform-apply.yml` 예제입니다.

```yaml
name: Terraform Apply

on:
  push:
    branches: [main]
    paths:
      - "envs/prod/**"
      - "modules/**"

permissions:
  id-token: write
  contents: read

concurrency:
  group: terraform-prod-apply
  cancel-in-progress: false # 실행 중인 apply를 절대 중간에 취소하지 않음

env:
  TF_VERSION: "1.9.8"
  AWS_REGION: "ap-northeast-2"
  WORKING_DIR: "envs/prod"

jobs:
  apply:
    name: Apply (prod)
    runs-on: ubuntu-latest
    environment: prod # GitHub Environments 수동 승인 게이트 연동
    defaults:
      run:
        working-directory: ${{ env.WORKING_DIR }}

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Configure AWS credentials (OIDC - Apply)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_APPLY_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}

      - name: Terraform Init
        run: terraform init -input=false

      - name: Terraform Plan
        run: terraform plan -out=tfplan -input=false -lock-timeout=5m

      - name: Terraform Apply
        run: terraform apply -auto-approve -input=false -lock-timeout=5m tfplan
```

> [!CAUTION]
> **`cancel-in-progress: false`를 반드시 설정하세요.** `terraform apply`가 진행되는 도중에 새 커밋이 푸시되었다고 해서 실행 중인 잡을 강제로 취소하면, 리소스가 절반만 생성되거나 State 락이 잠긴 채(Stuck Lock) 남는 심각한 장애가 발생할 수 있습니다.

---

## 17.5 팀 협업과 저장소 운영 전략

도구 설정만큼 중요한 것이 팀 규칙입니다. 다음 네 가지를 저장소에 함께 적용하면 운영 안정성이 크게 높아집니다.

### 1. 브랜치 보호 규칙 (Branch Protection)
- `main` 브랜치 직접 푸시 금지, Pull Request 필수
- 최소 1~2명의 코드 리뷰 승인 필수
- `Validate & Plan (prod)` 상태 체크 통과 필수
- 최신 `main` 기준으로 리베이스/업데이트된 PR만 머지 허용 (Stale Plan 방지)

### 2. `CODEOWNERS`로 핵심 디렉터리 리뷰 지정
네트워크, IAM, 운영 환경 디렉터리는 담당 플랫폼 팀의 승인을 강제합니다.

```text
# .github/CODEOWNERS
/modules/iam/        @myorg/security-team
/envs/prod/          @myorg/platform-team
/.github/workflows/  @myorg/platform-team
```

### 3. 정기 Drift 감지 워크플로 (스케줄 실행)
누군가 AWS 콘솔에서 긴급하게 설정을 바꾼 뒤 코드에 반영하지 않으면 Drift가 쌓입니다. `schedule` 트리거로 매일 아침 `terraform plan -detailed-exitcode`를 실행해 변경 사항(종료 코드 `2`)이 감지되면 Slack 알림을 보내도록 구성하면 좋습니다.

```yaml
on:
  schedule:
    - cron: "0 0 * * 1-5" # 평일 오전 9시 (KST 기준)
```

`terraform plan -detailed-exitcode`의 종료 코드 의미는 다음과 같습니다.

| 종료 코드 | 의미 | 후속 조치 |
| --- | --- | --- |
| `0` | 변경 사항 없음 (코드와 실제 인프라 일치) | 정상 |
| `1` | 실행 오류 (권한, 문법, 네트워크 등) | 에러 알림 발송 |
| `2` | Drift 또는 변경 예정 사항 존재 | 담당 채널에 알림 발송 |

---

## 17.6 실무 CI/CD 대안 도구 비교

직접 GitHub Actions YAML을 유지보수하는 것 외에도, Terraform 전용 워크플로 도구를 도입하는 팀이 많습니다.

| 도구 | 특징 | 적합한 팀 |
| --- | --- | --- |
| **GitHub Actions (직접 구성)** | 추가 인프라 불필요, 높은 유연성, OIDC 연동 용이 | 소~중규모 팀, GitHub 중심 조직 |
| **Atlantis** | 오픈소스 셀프호스팅, PR 코멘트(`atlantis plan/apply`) 기반 | 자체 서버에서 락/워크플로를 제어하고 싶은 팀 |
| **HCP Terraform** | HashiCorp 매니지드, State/락/Policy(Sentinel/OPA) 내장 | 운영 부담을 줄이고 싶은 엔터프라이즈 팀 |
| **Spacelift / env0** | 멀티 IaC(Terraform, OpenTofu, Pulumi) 지원, 드리프트 감지 내장 | 복잡한 멀티 클라우드·대규모 조직 |

---

## 요약

- 팀 협업에서는 로컬 `apply` 대신 Git 저장소를 단일 진실 공급원으로 삼고 PR → `plan` 리뷰 → 머지 → `apply` 흐름을 자동화합니다.
- GitHub Actions와 AWS **OIDC**를 연동하면 정적 Access Key 없이 단기 임시 자격 증명을 안전하게 발급받을 수 있습니다.
- `plan` 전용 읽기 역할과 `apply` 전용 변경 역할을 분리하고, `prod` 배포에는 GitHub Environment 승인 게이트와 `concurrency(cancel-in-progress: false)`를 적용하세요.
- `CODEOWNERS`, 브랜치 보호 규칙, 정기 Drift 감지(`-detailed-exitcode`)를 결합하면 운영 사고를 크게 줄일 수 있습니다.

---

## 연습문제

1. **OIDC 신뢰 정책 제한**: 본문의 `aws_iam_policy_document.github_actions_trust`를 수정하여 `myorg/shop-infra` 저장소의 `dev` 환경용 `plan` 역할 신뢰 정책을 작성하세요.
2. **PR Plan 워크플로 개선**: 17.3절의 워크플로에서 `envs/dev`와 `envs/prod`를 모두 검증할 수 있도록 `strategy.matrix`를 적용한 YAML 스니펫을 작성하세요.
3. **Drift 감지 잡 추가**: 매주 월요일 오전 9시(KST)에 `terraform plan -detailed-exitcode`를 실행하고, 종료 코드가 `2`일 때만 경고 메시지를 출력하는 GitHub Actions 워크플로를 작성하세요.

---

[◀ 이전: 16장. 보안과 시크릿 관리](ch16-보안과시크릿관리.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 3티어 인프라 프로젝트 ▶](ch18-실전3티어인프라프로젝트.md)
