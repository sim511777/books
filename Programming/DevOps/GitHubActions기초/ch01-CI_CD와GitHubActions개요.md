# 1장. CI/CD와 GitHub Actions 개요

[📖 목차](00-목차.md) | [다음: 2장. 첫 번째 워크플로 작성 ▶](ch02-첫번째워크플로작성.md)

---

소프트웨어 개발에서 가장 반복적이고 실수가 잦은 순간은 "코드를 합치고, 테스트하고, 서버에 배포하는 일"입니다. 한 명의 개발자가 노트북에서 명령어를 직접 입력해 배포하는 방식은 프로젝트가 작을 때는 문제없어 보이지만, 팀원이 늘고 배포 주기가 짧아지면 **"제 로컬에서는 되는데요?"**라는 문제와 야간 배포 장애로 이어집니다.

이 장에서는 이러한 문제를 구조적으로 해결하는 **CI/CD**의 개념을 정리하고, 현재 가장 널리 쓰이는 자동화 플랫폼인 **GitHub Actions**의 아키텍처와 핵심 구성 요소를 살펴봅니다.

---

## 1.1 CI/CD란 무엇인가?

CI/CD는 소프트웨어 변경 사항을 빠르고 안정적으로 사용자에게 전달하기 위한 자동화 문화이자 파이프라인 체계입니다. 크게 세 단계로 구분합니다.

### 지속적 통합(CI, Continuous Integration)

개발자들이 각자 작업한 코드를 메인 브랜치(`main`)에 **자주 병합**하고, 병합할 때마다 **자동으로 빌드·린트·테스트를 실행**해 문제를 조기에 발견하는 방식입니다.

- 하루나 일주일치 코드를 한꺼번에 합치다 발생하는 대규모 충돌(Merge Hell)을 방지합니다.
- PR(Pull Request)이 올라온 즉시 깨진 테스트나 코드 스타일 위반을 자동으로 알려줍니다.

### 지속적 전달(Continuous Delivery)과 지속적 배포(Continuous Deployment)

CD는 맥락에 따라 두 가지 의미로 사용됩니다.

| 구분 | 지속적 전달 (Continuous Delivery) | 지속적 배포 (Continuous Deployment) |
| :--- | :--- | :--- |
| **자동화 범위** | 빌드 → 테스트 → 스테이징 배포까지 자동화 | 운영 환경 배포까지 전 과정 완전 자동화 |
| **운영 배포 방식** | 사람이 승인 버튼(Approval Gate)을 눌러 배포 | 모든 검증 통과 시 즉시 운영 서버에 반영 |
| **적합한 환경** | 금융·결제·엔터프라이즈 등 규정 준수가 중요한 서비스 | 배포 빈도가 높은 SaaS, 웹 서비스, 빠른 실험 조직 |

아래 다이어그램은 PR 생성부터 검증(CI), 컨테이너 빌드, 스테이징 검증, 승인 게이트, 운영 배포, 릴리스 알림까지 이어지는 전형적인 실무 CI/CD 파이프라인의 전체 흐름입니다.

![실무 CI/CD 파이프라인 전체 흐름](images/cicd-pipeline-flow.svg)

---

## 1.2 왜 GitHub Actions인가?

CI/CD 도구는 다양합니다. 대표적인 도구들과 GitHub Actions를 실무 관점에서 비교해 봅시다.

| 비교 항목 | GitHub Actions | Jenkins | GitLab CI/CD | CircleCI |
| :--- | :--- | :--- | :--- | :--- |
| **인프라 관리** | GitHub 완전 관리형(SaaS) | 직접 서버 설치·업그레이드 | SaaS 및 자체 호스팅 | 주로 SaaS |
| **설정 파일** | `.github/workflows/*.yml` | `Jenkinsfile` (Groovy) | `.gitlab-ci.yml` | `.circleci/config.yml` |
| **GitHub 연동** | 네이티브(최상) | Webhook/플러그인 설정 필요 | 미러링/외부 연동 필요 | OAuth/앱 연동 |
| **확장 생태계** | Marketplace(수만 개 액션) | 방대한 플러그인(유지보수 편차) | 컴포넌트/템플릿 | Orbs 생태계 |
| **초기 도입 난이도** | 매우 낮음 | 높음(운영 부담 큼) | 낮음(GitLab 사용 시) | 낮음 |

GitHub Actions의 가장 큰 강점은 **소스 코드와 자동화 파이프라인이 같은 플랫폼에 있다**는 점입니다. 별도의 CI 서버를 띄우거나 Webhook 토큰을 수동으로 연결하지 않아도, 저장소에 YAML 파일 하나만 추가하면 PR 체크, 이슈 라벨링, 보안 스캔, 클라우드 배포까지 즉시 연동됩니다.

> [!NOTE]
> **GitHub Actions가 모든 상황에 정답일까?**
> 이미 대규모 Jenkins 인프라와 사내 전용 빌드 파이프라인에 깊게 투자한 조직이라면 당장 전면 교체하기보다 신규 저장소부터 GitHub Actions로 점진 전환하는 것이 현실적입니다. 또한 특수한 하드웨어(macOS 빌드 클러스터, GPU, 폐쇄망 접근)가 필요하다면 5장에서 다룰 **Self-hosted Runner**를 조합해 사용합니다.

---

## 1.3 GitHub Actions 핵심 아키텍처

GitHub Actions는 **이벤트 기반(Event-Driven)** 실행 엔진입니다. 저장소에서 특정 이벤트가 발생하면 YAML로 정의된 워크플로가 트리거되고, 할당된 러너(Runner) 위에서 Job과 Step이 순서대로 실행됩니다.

![GitHub Actions 핵심 아키텍처](images/github-actions-architecture.svg)

위 그림을 구성하는 **6가지 핵심 용어**는 이후 모든 장에서 반복적으로 등장하므로 정확히 익혀 두어야 합니다.

### ① Event (이벤트)
워크플로 실행을 시작시키는 방아쇠입니다. `push`, `pull_request`, `schedule`(정기 실행), `workflow_dispatch`(수동 실행), `release` 등 수십 가지 이벤트가 있으며, GitHub 외부에서 REST API(`repository_dispatch`)로 호출할 수도 있습니다.

### ② Workflow (워크플로)
`.github/workflows/` 디렉터리에 저장하는 YAML 파일 하나가 하나의 워크플로입니다. 하나의 저장소에 여러 워크플로(예: `ci.yml`, `deploy.yml`, `codeql.yml`)를 둘 수 있으며, 각 워크플로는 하나 이상의 Job을 포함합니다.

### ③ Job (잡)
워크플로 안의 큰 작업 단위입니다(예: `lint`, `test`, `build`, `deploy`).
- 각 Job은 **서로 다른 독립된 러너(가상 머신 또는 컨테이너)**에서 실행됩니다.
- 의존성(`needs`)을 지정하지 않으면 모든 Job이 **기본적으로 병렬(Parallel)** 실행됩니다.
- 독립된 환경이므로 이전 Job에서 만든 파일이나 환경 변수는 자동으로 공유되지 않습니다. 파일을 넘기려면 **Artifacts**, 단순 문자열 값을 넘기려면 **Outputs**를 사용합니다.

### ④ Step (스텝)
하나의 Job 내부에서 **순차적으로** 실행되는 개별 작업입니다. 셸 명령어를 직접 실행(`run`)하거나, 미리 만들어진 액션(`uses`)을 호출할 수 있습니다. 한 Job 안의 Step들은 같은 러너와 파일 시스템을 공유합니다.

### ⑤ Action (액션)
반복되는 작업(코드 체크아웃, Node.js 설치, AWS 로그인, Docker 이미지 푸시 등)을 재사용 가능하게 패키징한 최소 실행 단위입니다. `owner/repo@version` 형태로 호출합니다.
- 예: `actions/checkout@v4`, `actions/setup-node@v4`, `actions/cache@v4`

### ⑥ Runner (러너)
실제로 Job의 Step들을 실행하는 컴퓨팅 환경(서버/VM)입니다.
- **GitHub-hosted Runner**: GitHub이 매 Job마다 깨끗한 새 VM(`ubuntu-latest`, `windows-latest`, `macos-latest`)을 띄우고 작업이 끝나면 즉시 폐기합니다.
- **Self-hosted Runner**: 기업 내부망, 온프레미스, 클라우드 VPC 안에 직접 설치·운영하는 러너입니다.

### 핵심 리소스 한눈에 보기

| 리소스 | 역할 | 대표 사용 예시 |
| :--- | :--- | :--- |
| **Services** | Job 실행 중 함께 띄우는 사이드카 컨테이너 | 통합 테스트용 PostgreSQL, Redis |
| **Secrets & Vars** | 암호화된 자격 증명 및 일반 설정 변수 | `secrets.AWS_ROLE_ARN`, `vars.ENV` |
| **Cache** | 의존성 패키지와 빌드 결과를 저장·재사용 | `~/.npm`, `~/.cache/pip`, Docker 레이어 |
| **Artifacts** | Job 간 산출물 전달 및 실행 결과 보관 | 빌드 결과(`dist/`), 테스트 리포트, 커버리지 |

---

## 1.4 첫눈에 보는 워크플로 구조

아직 2장에 들어가기 전이지만, 앞서 배운 6가지 요소가 실제 YAML 파일에 어떻게 나타나는지 간단히 확인해 봅시다.

```yaml
# .github/workflows/example.yml
name: CI 예시 워크플로                 # 워크플로 이름 (GitHub Actions 탭에 표시)

on:                                    # [1] Event: 언제 실행할 것인가
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:                                  # [2] Job 목록: 무엇을 실행할 것인가
  test-job:                            # Job ID
    runs-on: ubuntu-latest             # [3] Runner: 어디서 실행할 것인가

    steps:                             # [4] Step 목록: 어떤 순서로 실행할 것인가
      - name: 저장소 코드 체크아웃
        uses: actions/checkout@v4      # [5] Action 호출

      - name: 환영 메시지 출력
        run: |                         # [6] 셸 명령어 직접 실행
          echo "Event: ${{ github.event_name }}"
          echo "Branch: ${{ github.ref_name }}"
          uname -a
```

이 파일은 저장소의 `.github/workflows/example.yml` 위치에 있어야 GitHub이 워크플로로 인식합니다.

---

## 1.5 GitHub-hosted Runner의 실행 생명주기

`jobs.test-job`이 시작되면 내부적으로는 다음 순서가 자동으로 진행됩니다.

```text
[1] 이벤트 감지 (GitHub Platform)
       │
[2] 워크플로 YAML 파싱 및 실행 그래프(DAG) 생성
       │
[3] 새 가상 머신(Runner) 프로비저닝 & 초기화
       │
[4] Job에 지정된 Actions 다운로드 / Services 컨테이너 기동
       │
[5] Steps 순차 실행 (Post 스텝 포함, 예: 캐시 저장·임시 자격 증명 정리)
       │
[6] 실행 결과(성공/실패)·로그·아티팩트를 GitHub UI에 보고
       │
[7] 가상 머신 즉시 폐기 (다음 Job에 이전 상태가 남지 않음)
```

> [!IMPORTANT]
> **매 Job마다 깨끗한 환경(Ephemeral)이라는 점이 핵심입니다.**
> 로컬 PC처럼 이전에 설치한 패키지나 빌드 파일이 남아 있지 않으므로, **"환경 차이로 인한 재현 불가 버그"**가 사라집니다. 반대로 `actions/checkout@v4`를 생략하면 러너 작업 디렉터리는 완전히 비어 있다는 점을 항상 기억하세요.

---

## 1.6 GitHub Actions 요금과 무료 할당량

GitHub Actions는 계정 플랜과 저장소 공개 여부에 따라 과금 방식이 다릅니다. (※ 정확한 최신 요금 및 분당 단가는 GitHub 공식 Billing 문서를 반드시 확인하세요.)

### 공개(Public) 저장소
- 표준 GitHub-hosted Runner 사용 시 **무료·무제한**으로 실행할 수 있습니다. 오픈소스 프로젝트들이 GitHub Actions를 사실상 표준으로 채택한 가장 큰 이유입니다.

### 비공개(Private) 저장소
계정/조직 플랜에 따라 매월 일정량의 무료 실행 시간(Minutes)과 패키지·아티팩트 저장 공간(Storage)이 제공됩니다.

| 플랜 | 월간 무료 실행 시간 (Linux 기준) | 아티팩트·패키지 저장 공간 |
| :--- | :--- | :--- |
| **GitHub Free** | 2,000분 | 500MB |
| **GitHub Pro** | 3,000분 | 1GB |
| **GitHub Team** | 3,000분 | 2GB |
| **GitHub Enterprise Cloud** | 50,000분 | 50GB |

### OS별 실행 시간 차감 배율(Multiplier)
비공개 저장소에서 Windows나 macOS 러너를 쓰면 Linux보다 실행 시간이 빠르게 차감됩니다.

| 러너 OS | 차감 배율 (표준 러너 기준) | 예시: 실제 10분 실행 시 차감량 |
| :--- | :--- | :--- |
| **Linux** (`ubuntu-latest`) | **1×** | 10분 |
| **Windows** (`windows-latest`) | **2×** | 20분 |
| **macOS** (`macos-latest`) | **10×** | 100분 |

> [!TIP]
> **초기 비용 절약 원칙:** 크로스 플랫폼 빌드가 꼭 필요한 작업이 아니라면 기본 러너는 항상 `ubuntu-latest`를 사용하세요. 불필요한 중복 실행을 막는 캐싱(7장)과 동시성 제어(8장), 비용 최적화 전략(17장)을 함께 적용하면 비공개 저장소에서도 무료 한도 안에서 넉넉하게 운영할 수 있습니다.

---

## 1.7 GitHub Actions 생태계와 공식 액션

GitHub Actions가 빠르게 표준으로 자리 잡은 또 다른 이유는 **GitHub Marketplace**와 **공식 유지보수 액션(`actions/*`)** 생태계입니다. 직접 복잡한 셸 스크립트를 작성하지 않아도 검증된 액션을 조합해 파이프라인을 구축할 수 있습니다.

| 공식/대표 액션 | 역할 | 주요 버전 |
| :--- | :--- | :--- |
| `actions/checkout` | 저장소 소스 코드를 러너 작업 디렉터리로 복제 | `@v4` |
| `actions/setup-node` | Node.js 런타임 설치 및 npm/pnpm/yarn 캐시 자동화 | `@v4` |
| `actions/setup-python` | Python 버전 설치 및 pip/poetry 캐시 연동 | `@v5` |
| `actions/setup-java` | JDK 배포판(Temurin 등) 설치 및 Gradle/Maven 캐시 | `@v4` |
| `actions/cache` | 임의의 디렉터리·의존성 캐시 저장 및 복원 | `@v4` |
| `actions/upload-artifact` | 빌드 산출물·테스트 리포트를 아티팩트로 업로드 | `@v4` |
| `actions/download-artifact` | 다른 Job에서 올린 아티팩트 다운로드 | `@v4` |
| `docker/build-push-action` | Buildx 기반 Docker 이미지 빌드 및 레지스트리 푸시 | `@v6` |

### 실무 도입 4단계 로드맵

한 번에 완벽한 자동화를 구축하려 하기보다, 다음 4단계로 점진 확장하면 팀의 적응 부담을 줄이고 빠르게 효과를 볼 수 있습니다.

| 단계 | 목표 | 핵심 자동화 항목 |
| :--- | :--- | :--- |
| **1단계 (기초 CI)** | PR 품질 안전망 확보 | 린트, 포맷 검사, 단위 테스트, 빌드 검증 |
| **2단계 (보안·속도)** | 안정성과 피드백 속도 개선 | 캐싱, 매트릭스 테스트, CodeQL/Dependabot, 최소 권한 |
| **3단계 (CD 자동화)** | 수동 배포 실수 제거 | Docker 빌드·GHCR 푸시, 스테이징 자동 배포, 승인 게이트 |
| **4단계 (표준화·최적화)** | 조직 전체 확장 | 재사용 워크플로(`workflow_call`), 모노레포 선택 빌드, 비용 관리 |

---

## 1.8 실무 도입 시 자주 하는 실수와 모범 사례

1. **모든 작업을 하나의 거대한 Job에 몰아넣지 않기**
   - 린트·단위 테스트·빌드를 별도 Job으로 분리하면 병렬 실행으로 전체 CI 시간이 크게 단축되고, 실패 원인을 GitHub UI에서 즉시 파악할 수 있습니다.
2. **서드파티 액션의 버전을 고정하지 않고 쓰기**
   - `@main`이나 `@master` 대신 `@v4` 같은 메이저 태그나, 보안이 중요한 저장소에서는 전체 커밋 SHA로 고정해야 공급망 공격(Supply Chain Attack)을 예방할 수 있습니다. (9장에서 상세히 다룹니다.)
3. **한 번에 완벽한 CD까지 만들려다 지치기**
   - 첫 단계에서는 PR마다 돌아가는 **린트 + 단위 테스트(CI)**부터 가볍게 구축하세요. 팀이 초록색 체크 표시(Status Check)에 익숙해진 뒤 컨테이너 빌드, 스테이징 배포, 운영 승인 게이트를 차례로 붙이는 것이 가장 성공률이 높습니다.
4. **비밀 값(Secret)을 YAML 파일에 하드코딩하지 않기**
   - API 키, 배포 비밀번호, 클라우드 자격 증명은 절대 코드에 적지 말고 GitHub Secrets 또는 OIDC 연동으로 주입합니다.

---

## 요약

- **CI/CD**는 코드 통합·검증(CI)과 배포(Delivery/Deployment)를 자동화해 품질과 배포 속도를 동시에 높이는 체계입니다.
- **GitHub Actions**는 별도 서버 관리 부담 없이 저장소와 네이티브로 결합되는 이벤트 기반 자동화 플랫폼입니다.
- 핵심 구성 요소는 **Event → Workflow → Runner → Job → Step → Action**이며, 각 Job은 기본적으로 독립된 새 러너에서 병렬 실행됩니다.
- 공개 저장소는 표준 러너가 무료이며, 비공개 저장소는 Linux(1×) 기준으로 월간 무료 시간을 효율적으로 관리하는 것이 중요합니다.

---

## 연습문제

1. 여러분이 현재 진행 중이거나 최근에 작업한 프로젝트에서 **수동으로 반복하는 작업 3가지**(예: 테스트 실행, 포맷 검사, 빌드 파일 압축, 서버 업로드 등)를 적고, 각각 CI와 CD 중 어디에 해당하는지 분류해 보세요.
2. 하나의 워크플로 안에 `lint`, `test`, `build` 세 개의 Job이 정의되어 있고 `needs` 키워드를 사용하지 않았습니다. 이 세 Job은 어떤 순서로, 몇 개의 러너에서 실행되나요? 또한 `test` Job에서 만든 `report.xml` 파일을 `build` Job이 바로 읽을 수 있는지 그 이유와 함께 설명해 보세요.
3. 비공개 GitHub Free 저장소(월 2,000분 무료)에서 하루에 `macos-latest` 러너로 10분짜리 빌드를 5번 실행한다고 가정할 때, 한 달(20일 근무 기준) 동안 차감되는 실행 시간은 몇 분인가요? 무료 한도를 초과하지 않으려면 어떤 조치를 취할 수 있을까요?

---

[📖 목차](00-목차.md) | [다음: 2장. 첫 번째 워크플로 작성 ▶](ch02-첫번째워크플로작성.md)
