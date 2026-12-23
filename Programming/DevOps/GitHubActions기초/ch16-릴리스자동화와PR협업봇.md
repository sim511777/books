# 16장. 릴리스 자동화와 PR 협업 봇

[◀ 이전: 15장. 코드 품질과 보안 스캐닝](ch15-코드품질과보안스캐닝.md) | [📖 목차](00-목차.md) | [다음: 17장. 성능 최적화와 비용 관리 ▶](ch17-성능최적화와비용관리.md)

코드가 테스트와 보안 검사를 통과하고 메인 브랜치에 병합되는 것만으로 배포 준비가 끝나지 않습니다. 실무에서는 **버전 번호를 규칙에 맞게 올리고, 변경 이력(CHANGELOG)을 정리하며, GitHub Release를 생성하고, PR(Pull Request) 리뷰 과정의 반복 작업을 자동화**하는 일에 상당한 시간이 소모됩니다. GitHub Actions를 활용하면 시맨틱 버저닝(Semantic Versioning), 릴리스 노트 생성, PR 자동 라벨링, 스테일(stale) 이슈 관리, Dependabot 연동까지 일관된 협업 파이프라인으로 구축할 수 있습니다.

---

## 16.1 Conventional Commits와 시맨틱 버저닝

릴리스 자동화의 출발점은 **사람과 기계가 모두 해석할 수 있는 커밋 메시지 규칙**입니다. **Conventional Commits** 규약은 커밋 타입에 따라 다음 버전 번호를 자동으로 결정할 수 있게 해줍니다.

| 커밋 접두사 | 의미 | SemVer 증가 규칙 | 예시 |
| :--- | :--- | :--- | :--- |
| `fix:` | 버그 수정 | PATCH (`1.2.3` → `1.2.4`) | `fix(auth): 토큰 만료 시간 계산 오류 수정` |
| `feat:` | 새로운 기능 추가 | MINOR (`1.2.3` → `1.3.0`) | `feat(search): 자동완성 필터 API 추가` |
| `feat!:` / `BREAKING CHANGE:` | 하위 호환성이 깨지는 변경 | MAJOR (`1.2.3` → `2.0.0`) | `feat(api)!: v1 응답 필드 구조 변경` |
| `docs:`, `chore:`, `refactor:`, `test:` | 문서·빌드·리팩터링·테스트 | 버전 증가 없음 (설정 가능) | `docs: 로컬 실행 가이드 보강` |

```mermaid
flowchart LR
    A["PR 병합 (Conventional Commits)"] --> B["Release Please 실행"]
    B --> C["릴리스 PR 자동 생성/갱신"]
    C --> D["유지보수자가 릴리스 PR 병합"]
    D --> E["Git 태그 + GitHub Release 생성"]
    E --> F["패키지/컨테이너 배포 트리거"]
```

### PR 제목 규칙 강제하기

스쿼시 병합(Squash and merge)을 사용하는 팀에서는 개별 커밋보다 **PR 제목**이 최종 `main` 커밋 메시지가 됩니다. PR 제목이 규칙을 따르는지 사전에 검증해 두면 릴리스 자동화가 중간에 깨지는 일을 예방할 수 있습니다.

```yaml
# .github/workflows/pr-title-lint.yml
name: PR Title Lint

on:
  pull_request:
    types: [opened, edited, synchronize, reopened]

permissions:
  pull-requests: read

jobs:
  semantic-pr-title:
    runs-on: ubuntu-latest
    steps:
      - name: Validate PR title
        uses: amannn/action-semantic-pull-request@v5
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          types: |
            feat
            fix
            perf
            refactor
            docs
            test
            build
            ci
            chore
          requireScope: false
          subjectPattern: ^(?![A-Z]).+$
          subjectPatternError: |
            PR 제목의 설명 부분은 영문 소문자로 시작하거나 한글로 작성해 주세요.
```

> [!TIP]
> 이 워크플로는 반드시 저장소의 Branch Protection Rule 또는 Ruleset에서 **필수 상태 체크(Required Status Check)**로 지정하세요. 그래야 규칙을 어긴 PR이 `main`에 병합되는 것을 실제로 차단할 수 있습니다.

---

## 16.2 Release Please를 이용한 자동 릴리스

Google이 관리하는 **Release Please**는 `main` 브랜치의 커밋을 분석해 **릴리스 PR**을 자동으로 열고, 유지보수자가 그 PR을 병합하는 순간 태그·`CHANGELOG.md`·GitHub Release를 생성합니다.

### 왜 릴리스 PR 방식이 유리한가?

커밋을 푸시할 때마다 곧바로 태그를 찍고 배포하면 의도치 않은 중간 커밋이 외부에 공개될 수 있습니다. 릴리스 PR 방식은 다음과 같은 장점이 있습니다.

- `feat`/`fix`가 누적될 때마다 하나의 릴리스 PR에 버전 번호와 변경 이력이 자동으로 갱신됩니다.
- 배포 직전에 릴리스 노트를 검토하고 문구를 다듬을 수 있습니다.
- **"릴리스 PR 병합 = 공식 릴리스 확정"**이라는 명확한 승인 경계가 생깁니다.

### 설정 파일 구성

저장소 루트에 `release-please-config.json`과 `.release-please-manifest.json`을 추가합니다.

```json
// release-please-config.json
{
  "$schema": "https://raw.githubusercontent.com/googleapis/release-please/main/schemas/config.json",
  "release-type": "node",
  "packages": {
    ".": {
      "package-name": "order-service",
      "changelog-path": "CHANGELOG.md",
      "bump-minor-pre-major": true,
      "bump-patch-for-minor-pre-major": false
    }
  },
  "changelog-sections": [
    { "type": "feat", "section": "새로운 기능" },
    { "type": "fix", "section": "버그 수정" },
    { "type": "perf", "section": "성능 개선" },
    { "type": "refactor", "section": "리팩터링", "hidden": true },
    { "type": "chore", "section": "기타 작업", "hidden": true }
  ]
}
```

```json
// .release-please-manifest.json
{
  ".": "1.2.0"
}
```

### Release Please 워크플로 작성

```yaml
# .github/workflows/release-please.yml
name: Release Please

on:
  push:
    branches: [main]

permissions:
  contents: write
  pull-requests: write

jobs:
  release-please:
    runs-on: ubuntu-latest
    outputs:
      release_created: ${{ steps.release.outputs.release_created }}
      tag_name: ${{ steps.release.outputs.tag_name }}
    steps:
      - name: Run Release Please
        id: release
        uses: googleapis/release-please-action@v4
        with:
          config-file: release-please-config.json
          manifest-file: .release-please-manifest.json

  publish:
    needs: release-please
    if: ${{ needs.release-please.outputs.release_created == 'true' }}
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - name: Checkout released tag
        uses: actions/checkout@v4
        with:
          ref: ${{ needs.release-please.outputs.tag_name }}

      - name: Log release version
        run: echo "배포 대상 태그: ${{ needs.release-please.outputs.tag_name }}"
```

> [!IMPORTANT]
> 기본 `GITHUB_TOKEN`으로 생성한 태그나 릴리스는 **다른 워크플로(`on: push: tags`)를 트리거하지 못합니다**(무한 루프 방지 정책). 따라서 위 예제처럼 `release-please` Job의 `outputs.release_created`를 받아 같은 워크플로 내 후속 `publish` Job을 실행하거나, 별도 워크플로가 필요하면 GitHub App 토큰을 발급해 사용하세요.

---

## 16.3 GitHub 자동 생성 릴리스 노트와 태그 기반 릴리스

Release Please까지 도입하지 않아도, 기존에 태그를 직접 관리하는 프로젝트라면 GitHub 기본 **자동 릴리스 노트(Generated Release Notes)**와 `gh release create`만으로 깔끔한 릴리스를 만들 수 있습니다.

```yaml
# .github/workflows/tag-release.yml
name: Tag Release

on:
  push:
    tags:
      - 'v*.*.*'

permissions:
  contents: write

jobs:
  create-release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Build release artifacts
        run: |
          mkdir -p dist
          echo "app-binary-${GITHUB_REF_NAME}" > dist/app.txt
          tar -czf "dist/app-${GITHUB_REF_NAME}.tar.gz" -C dist app.txt
          sha256sum "dist/app-${GITHUB_REF_NAME}.tar.gz" > dist/checksums.txt

      - name: Create GitHub Release
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          PRERELEASE_FLAG=""
          if [[ "${GITHUB_REF_NAME}" == *-* ]]; then
            PRERELEASE_FLAG="--prerelease"
          fi

          gh release create "${GITHUB_REF_NAME}" \
            "dist/app-${GITHUB_REF_NAME}.tar.gz" \
            "dist/checksums.txt" \
            --generate-notes \
            --verify-tag \
            ${PRERELEASE_FLAG}
```

`.github/release.yml` 파일을 저장소에 두면 `--generate-notes`가 PR 라벨 기준으로 릴리스 노트를 분류해 줍니다.

```yaml
# .github/release.yml
changelog:
  exclude:
    labels:
      - ignore-for-release
      - duplicate
  categories:
    - title: Breaking Changes
      labels:
        - breaking-change
    - title: New Features
      labels:
        - enhancement
        - feat
    - title: Bug Fixes
      labels:
        - bug
        - fix
    - title: Dependencies
      labels:
        - dependencies
```

---

## 16.4 PR 협업 봇 자동화

PR 수가 늘어나면 리뷰어 지정, 라벨 부착, 크기 안내, 오래된 이슈 정리 같은 반복 작업이 병목이 됩니다. 아래 세 가지 패턴은 대부분의 팀에서 즉시 효과를 볼 수 있는 협업 자동화입니다.

### 1) 변경 경로 기반 자동 라벨러

`actions/labeler@v5`를 사용해 수정된 파일 경로에 따라 PR 라벨을 자동으로 붙입니다.

```yaml
# .github/labeler.yml
area/frontend:
  - changed-files:
      - any-glob-to-any-file: 'apps/web/**'

area/backend:
  - changed-files:
      - any-glob-to-any-file: 'services/api/**'

area/infra:
  - changed-files:
      - any-glob-to-any-file:
          - 'terraform/**'
          - '.github/**'

docs:
  - changed-files:
      - any-glob-to-any-file:
          - '**/*.md'
          - 'docs/**'
```

```yaml
# .github/workflows/pr-labeler.yml
name: PR Labeler

on:
  pull_request_target:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  pull-requests: write

jobs:
  label:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/labeler@v5
        with:
          configuration-path: .github/labeler.yml
          sync-labels: false
```

> [!WARNING]
> `pull_request_target`은 포크(fork) PR에도 쓰기 권한이 있는 토큰과 시크릿을 노출할 수 있습니다. 위 예제처럼 **포크의 코드를 체크아웃(`actions/checkout`)하거나 실행하지 않는 경우에만** 제한적으로 사용하세요.

### 2) `actions/github-script`로 PR 크기 안내 코멘트 남기기

간단한 GitHub API 작업은 별도 액션을 설치하지 않고 `actions/github-script@v7`으로 직접 구현하면 유지보수가 훨씬 가볍습니다.

```yaml
# .github/workflows/pr-size-comment.yml
name: PR Size Comment

on:
  pull_request:
    types: [opened, synchronize]

permissions:
  pull-requests: write

jobs:
  size-check:
    runs-on: ubuntu-latest
    steps:
      - name: Comment on large PRs
        uses: actions/github-script@v7
        with:
          script: |
            const pr = context.payload.pull_request;
            const changed = pr.additions + pr.deletions;
            const marker = '<!-- pr-size-bot -->';

            if (changed < 500) {
              core.info(`변경 라인 수(${changed})가 기준 이하입니다.`);
              return;
            }

            const body = [
              marker,
              `이 PR의 변경량은 총 **${changed}줄**(+${pr.additions} / -${pr.deletions})입니다.`,
              '리뷰 효율을 위해 기능 단위로 PR을 나누거나 핵심 변경 파일부터 설명에 요약해 주세요.'
            ].join('\n\n');

            const { data: comments } = await github.rest.issues.listComments({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: pr.number,
            });

            const existing = comments.find(c => c.body?.includes(marker));
            if (existing) {
              await github.rest.issues.updateComment({
                owner: context.repo.owner,
                repo: context.repo.repo,
                comment_id: existing.id,
                body,
              });
            } else {
              await github.rest.issues.createComment({
                owner: context.repo.owner,
                repo: context.repo.repo,
                issue_number: pr.number,
                body,
              });
            }
```

### 3) 스테일(Stale) 이슈·PR 정리

`actions/stale@v9`는 일정 기간 활동이 없는 이슈와 PR에 안내 라벨을 붙이고 자동으로 닫습니다. 단, 중요한 이슈가 실수로 닫히지 않도록 `exempt-issue-labels`를 반드시 설정하세요.

```yaml
# .github/workflows/stale.yml
name: Mark Stale Issues and PRs

on:
  schedule:
    - cron: '0 1 * * 1-5' # 평일 KST 10:00 (UTC 01:00)
  workflow_dispatch:

permissions:
  issues: write
  pull-requests: write

jobs:
  stale:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/stale@v9
        with:
          days-before-issue-stale: 45
          days-before-issue-close: 14
          days-before-pr-stale: 30
          days-before-pr-close: 7
          stale-issue-label: stale
          stale-pr-label: stale
          exempt-issue-labels: 'pinned,security,roadmap'
          exempt-pr-labels: 'pinned,wip,dependencies'
          stale-issue-message: |
            45일 이상 활동이 없어 `stale` 라벨을 부여했습니다. 계속 진행이 필요하면 코멘트를 남겨 주세요.
          stale-pr-message: |
            30일 이상 업데이트가 없어 `stale` 라벨을 부여했습니다. 리뷰가 필요하면 코멘트나 푸시로 알려 주세요.
```

---

## 16.5 Dependabot PR 자동 병합 전략

의존성 업데이트 PR은 보안 패치 지연을 줄여 주지만, 매주 수십 개가 쌓이면 리뷰 피로가 커집니다. **패치·마이너 업데이트 중 모든 CI 체크를 통과한 PR만 자동 병합**하도록 구성하면 안전성과 생산성을 함께 얻을 수 있습니다.

```yaml
# .github/workflows/dependabot-auto-merge.yml
name: Dependabot Auto-merge

on:
  pull_request:

permissions:
  contents: write
  pull-requests: write

jobs:
  auto-merge:
    runs-on: ubuntu-latest
    if: github.actor == 'dependabot[bot]'
    steps:
      - name: Fetch Dependabot metadata
        id: metadata
        uses: dependabot/fetch-metadata@v2
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}

      - name: Enable auto-merge for patch/minor updates
        if: >-
          steps.metadata.outputs.update-type == 'version-update:semver-patch' ||
          steps.metadata.outputs.update-type == 'version-update:semver-minor'
        run: gh pr merge --auto --squash "$PR_URL"
        env:
          PR_URL: ${{ github.event.pull_request.html_url }}
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

> [!CAUTION]
> 자동 병합을 켜기 전에 반드시 저장소 설정에서 **Allow auto-merge**를 활성화하고, Branch Protection Rule에 단위 테스트·빌드·보안 스캔 체크를 필수 항목으로 등록해 두어야 합니다. 테스트가 없는 저장소에서의 자동 병합은 장애로 직결됩니다.

---

## 요약

- Conventional Commits 규칙과 PR 제목 검증을 결합하면 버전 증가와 변경 이력을 기계적으로 계산할 수 있습니다.
- Release Please는 릴리스 PR을 통해 승인 절차를 유지하면서 태그, `CHANGELOG.md`, GitHub Release를 자동화합니다.
- `GITHUB_TOKEN`으로 만든 태그/릴리스는 후속 워크플로를 트리거하지 않으므로, 동일 워크플로의 후속 Job이나 GitHub App 토큰을 활용해야 합니다.
- `actions/labeler`, `actions/github-script`, `actions/stale`, Dependabot 자동 병합을 조합하면 PR 협업의 반복 업무를 크게 줄일 수 있습니다.

## 연습문제

1. **PR 제목 검증 규칙 커스터마이징**: `amannn/action-semantic-pull-request` 워크플로를 작성해 `feat`, `fix`, `docs`만 허용하고, `scope`를 필수로 요구하도록 수정해 보세요.
2. **Release Please 후속 배포 연결**: `release-please` Job의 `release_created`, `tag_name` 출력을 사용해, 새 릴리스가 만들어졌을 때만 `CHANGELOG.md`와 버전 정보를 Job Summary(`$GITHUB_STEP_SUMMARY`)에 기록하는 후속 Job을 추가해 보세요.
3. **중복 없는 PR 코멘트 봇**: `actions/github-script`를 사용해 PR에 `breaking-change` 라벨이 붙어 있으면 체크리스트 코멘트를 남기고, 이미 같은 마커가 포함된 코멘트가 있다면 새로 작성하지 않고 건너뛰도록 구현해 보세요.
4. **안전한 Dependabot 정책 설계**: `semver-major` 업데이트는 자동 병합하지 않고 대신 `needs-review` 라벨을 자동으로 붙이도록 `dependabot-auto-merge.yml`에 조건 분기를 추가해 보세요.

[◀ 이전: 15장. 코드 품질과 보안 스캐닝](ch15-코드품질과보안스캐닝.md) | [📖 목차](00-목차.md) | [다음: 17장. 성능 최적화와 비용 관리 ▶](ch17-성능최적화와비용관리.md)
