# 17장. CI 파이프라인 연동과 Flaky 테스트 관리

[◀ 이전: 16장. 코드 커버리지와 뮤테이션 테스트](ch16-코드커버리지와뮤테이션테스트.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 주문·결제 모듈 TDD 프로젝트 ▶](ch18-실전주문결제모듈TDD프로젝트.md)

---

아무리 좋은 테스트 스위트를 만들어도 개발자가 로컬에서 가끔 돌려 보는 수준에 그치면 곧 깨지고 방치됩니다. 반대로 모든 테스트가 CI(Continuous Integration)에서 매 PR마다 자동으로 실행되고, 실패 시 머지를 막아 준다면 테스트는 팀의 가장 신뢰할 수 있는 안전망이 됩니다.

하지만 CI 도입 직후 팀들이 가장 많이 겪는 고통은 **Flaky(불안정) 테스트**입니다. 코드 변경과 무관하게 때로는 통과하고 때로는 실패하는 테스트가 늘어나면, 개발자들은 "일단 다시 돌려 보자"는 습관에 빠지고 결국 진짜 버그가 났을 때도 경고를 무시하게 됩니다.

이 장에서는 **GitHub Actions**를 중심으로 다중 언어 테스트 실행, JUnit XML 리포트 업로드, 테스트 병렬화 및 샤딩(Sharding)을 구성하는 방법과, Flaky 테스트의 원인을 진단하고 **격리(Quarantine)**·추적·제거하는 실무 워크플로를 다룹니다.

---

## 17.1 CI 테스트 파이프라인의 계층 설계

모든 테스트를 매 커밋마다 한꺼번에 돌리면 피드백 루프가 느려집니다. 빠른 피드백과 높은 신뢰도를 동시에 얻으려면 테스트의 속도와 안정성에 따라 파이프라인을 계층으로 나누어야 합니다.

```mermaid
flowchart TD
    A["Push / PR 생성"] --> B["Stage 1: Fast Gate (~1-2분)<br/>린트 + 단위 테스트"]
    B --> C{"통과?"}
    C -->|예| D["Stage 2: Integration (~5-10분)<br/>통합 테스트 + Diff 커버리지"]
    C -->|아니오| E["즉시 실패 알림"]
    D --> F["PR 머지 가능"]
    G["Nightly 스케줄 (매일 새벽)"] --> H["전체 E2E + 뮤테이션 테스트<br/>+ Flaky 탐지 반복 실행"]
```

| 단계 | 실행 시점 | 포함 대상 | 목표 시간 |
| :--- | :--- | :--- | :--- |
| **Stage 1 (Fast Gate)** | 매 Push / PR | 정적 분석, 컴파일, 단위 테스트 | 2분 이내 |
| **Stage 2 (PR Check)** | PR | 통합 테스트(Testcontainers 등), 커버리지 리포트 | 10분 이내 |
| **Stage 3 (Nightly)** | 매일 새벽 / 배포 전 | E2E, 뮤테이션 테스트, 성능/부하 테스트, Flaky 탐지 | 30분~1시간 |

> [!TIP]
> PR이 열렸을 때 Stage 1이 실패하면 Stage 2를 기다릴 필요 없이 즉시 실패를 피드백하세요. 개발자의 컨텍스트 스위칭 비용을 크게 줄일 수 있습니다.

---

## 17.2 GitHub Actions 테스트 리포트 연동

CI 로그 텍스트를 끝까지 스크롤하며 실패한 테스트를 찾는 일은 비효율적입니다. 표준 포맷인 **JUnit XML** 리포트를 생성하고 PR 화면에 요약과 어노테이션을 띄우면 실패 원인을 수 초 안에 파악할 수 있습니다.

### Python (pytest) GitHub Actions 워크플로

```yaml
# .github/workflows/test-python.yml
name: Python Tests

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  unit-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"

      - name: 의존성 설치
        run: pip install -r requirements-dev.txt

      - name: 단위 테스트 및 리포트 생성
        run: |
          pytest tests/unit \
            --junitxml=reports/junit-unit.xml \
            --cov=src --cov-branch --cov-report=xml:reports/coverage.xml

      - name: 테스트 리포트 발행
        if: always()
        uses: mikepenz/action-junit-report@v4
        with:
          report_paths: reports/junit-*.xml
          fail_on_failure: false
          detailed_summary: true

      - name: 리포트 아티팩트 업로드
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: python-test-reports
          path: reports/
          retention-days: 14
```

핵심은 리포트 발행 단계의 `if: always()`입니다. 테스트가 실패해서 이전 스텝이 중단되더라도, 반드시 JUnit XML 리포트를 PR에 게시하고 아티팩트로 저장해야 원인을 분석할 수 있습니다.

### 다중 언어 JUnit XML 생성 옵션 비교

| 프레임워크 | JUnit XML 출력 명령 |
| :--- | :--- |
| **pytest** | `pytest --junitxml=reports/junit.xml` |
| **JUnit 5 (Gradle)** | 기본 생성: `build/test-results/test/TEST-*.xml` |
| **GoogleTest** | `./my_tests --gtest_output=xml:reports/junit.xml` |
| **xUnit (.NET)** | `dotnet test --logger "junit;LogFilePath=reports/junit.xml"` (`JunitXml.TestLogger` 패키지) |

---

## 17.3 테스트 실행 시간 단축: 캐싱과 샤딩

테스트가 수천 개로 늘어나면 단일 러너에서는 15~30분씩 걸리게 됩니다.

### 1. 프로세스 내 병렬 실행

- **pytest**: `pytest -n auto` (`pytest-xdist`)
- **Gradle/JUnit 5**: `tasks.test { maxParallelForks = Runtime.getRuntime().availableProcessors() }`
- **xUnit**: 기본적으로 테스트 클래스(Collection) 단위 병렬 실행 활성화
- **GoogleTest**: `ctest --parallel $(nproc)`

### 2. GitHub Actions 매트릭스 샤딩(Sharding)

단일 머신의 코어 수로도 부족할 때는 테스트 스위트를 여러 CI 러너에 나누어 동시에 실행합니다.

```yaml
jobs:
  shard-test:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        shard: [0, 1, 2, 3]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install pytest pytest-split
      - name: 샤드별 테스트 실행
        run: |
          pytest tests/integration \
            --splits 4 \
            --group ${{ matrix.shard + 1 }} \
            --junitxml=reports/junit-shard-${{ matrix.shard }}.xml
```

`fail-fast: false`로 설정하면 한 샤드가 실패해도 나머지 샤드의 결과를 모두 수집할 수 있어 한 번에 여러 실패를 수정할 수 있습니다.

---

## 17.4 Flaky 테스트의 6가지 주요 원인

Flaky 테스트는 "같은 코드, 같은 테스트를 실행했을 때 결과가 비결정적으로 바뀌는 테스트"입니다. 발생 원인의 대다수는 다음 6가지로 수렴합니다.

| 원인 | 대표 증상 | 근본 해결책 |
| :--- | :--- | :--- |
| **1. 시간/타임존 의존** | 자정 무렵, 월말, 윤년, CI 서버(UTC)에서만 실패 | `Clock` 인터페이스 주입 및 고정 시각 사용 |
| **2. 비결정적 대기 (`sleep`)** | 로컬에선 통과, 느린 CI 러너에서 간헐적 타임아웃 | 고정 `sleep()` 제거, 조건 기반 폴링(Polling) 대기 |
| **3. 공유 상태 및 순서 의존** | 단독 실행은 통과, 전체 실행/병렬 실행에서 실패 | 테스트별 격리(트랜잭션 롤백, 임시 디렉터리, 고유 키) |
| **4. 비결정적 순서/난수** | `set`/`dict` 순회 순서, 고정되지 않은 Random 시드 | 정렬 후 비교, 난수 시드 고정 및 실패 시 시드 로깅 |
| **5. 외부 네트워크/리소스** | 외부 API 레이트 리밋, 포트 충돌 | 테스트 더블(Mock/Fake), 랜덤 포트(`0`) 바인딩 |
| **6. 동시성 레이스 컨디션** | 멀티스레드 테스트에서 간헐적 Assertion 실패 | `CountDownLatch`, `Barrier`, 이벤트 기반 동기화 |

### 나쁜 예 vs 좋은 예 (시간 의존 + `sleep`)

```python
# 나쁜 예: 시스템 시계와 고정 sleep에 의존
import time
from datetime import datetime

def test_token_expires():
    token = issue_token(ttl_seconds=1)
    time.sleep(1.05)  # CI 부하가 높거나 시계 오차가 있으면 Flaky!
    assert token.is_expired() is True
```

```python
# 좋은 예: FakeClock 주입으로 즉각적이고 결정적인 검증
class FakeClock:
    def __init__(self, current_time: datetime):
        self.current_time = current_time

    def now(self) -> datetime:
        return self.current_time

    def advance_seconds(self, seconds: int) -> None:
        self.current_time += timedelta(seconds=seconds)

def test_token_expires():
    clock = FakeClock(datetime(2026, 1, 1, 12, 0, 0))
    token = issue_token(ttl_seconds=60, clock=clock)

    clock.advance_seconds(59)
    assert token.is_expired(clock) is False

    clock.advance_seconds(1)
    assert token.is_expired(clock) is True
```

`time.sleep()`을 제거하자 테스트 시간이 1.05초에서 **0.1밀리초 미만**으로 줄어들고, 경계값(59초/60초)까지 완벽하게 검증되었습니다.

---

## 17.5 Flaky 테스트 격리(Quarantine)와 수명 주기 관리

Flaky 테스트를 발견했을 때 최악의 대응은 두 가지입니다.
1. **무조건 PR 머지를 막고 팀 전체를 멈추는 것**
2. **아무 조치 없이 `@skip`을 붙이고 영원히 잊어버리는 것**

올바른 실무 전략은 **격리(Quarantine) 워크플로**입니다.

```mermaid
flowchart LR
    A["Flaky 테스트 감지"] --> B["quarantine 마커 부여<br/>+ 이슈 티켓 링크"]
    B --> C["메인 PR 게이트에서는 제외<br/>별도 Non-blocking 잡에서 실행"]
    C --> D["실패율·로그 자동 수집"]
    D --> E{"원인 수정 완료?"}
    E -->|예| F["메인 게이트로 복귀"]
    E -->|아니오 (SLA 초과)| G["삭제 또는 테스트 재설계"]
```

### pytest 마커를 활용한 격리 구성

```python
# tests/integration/test_webhook.py
import pytest

@pytest.mark.quarantine(reason="CI 네트워크 지터로 인한 간헐적 타임아웃", ticket="PROJ-1420")
def test_webhook_retry_delivery():
    ...
```

CI 워크플로에서는 메인 게이트와 격리 잡을 분리합니다.

```yaml
      - name: 안정 테스트 실행 (필수 통과)
        run: pytest -m "not quarantine" --junitxml=reports/junit-stable.xml

      - name: 격리된 Flaky 테스트 실행 (실패해도 머지 차단 안 함)
        continue-on-error: true
        run: pytest -m "quarantine" --junitxml=reports/junit-quarantine.xml
```

### 다른 프레임워크에서의 격리 태그

| 프레임워크 | 격리 태그 문법 | 제외 실행 옵션 |
| :--- | :--- | :--- |
| **pytest** | `@pytest.mark.quarantine` | `-m "not quarantine"` |
| **JUnit 5** | `@Tag("quarantine")` | `useJUnitPlatform { excludeTags("quarantine") }` |
| **GoogleTest** | 테스트 이름에 `Quarantine_` 접두사 | `--gtest_filter=-*Quarantine_*` |
| **xUnit** | `[Trait("Category", "Quarantine")]` | `--filter "Category!=Quarantine"` |

> [!WARNING]
> **자동 재시도(Retry) 남용 주의**: `pytest-rerunfailures`나 CI 자동 재시도를 메인 게이트에 무작정 켜면 진짜 동시성 버그와 레이스 컨디션을 감추게 됩니다. 재시도는 **임시 완화책**으로만 쓰고, 반드시 실패한 첫 번째 실행을 로그와 메트릭으로 기록해 격리 티켓을 생성하세요.

### Flaky 테스트 탐지 자동화

PR 단계에서는 모르고 통과했던 Flaky 테스트를 야간 배치에서 미리 잡아내려면, 새로 추가되거나 의심되는 테스트를 N회 반복 실행하면 됩니다.

```bash
# pytest-repeat 예시: 특정 테스트를 50회 연속 실행
pytest tests/integration/test_webhook.py --count=50 -x
```

```bash
# GoogleTest 기본 내장 옵션: 50회 반복 실행하며 실패 시 즉시 중단
./my_tests --gtest_repeat=50 --gtest_break_on_failure --gtest_filter="*Webhook*"
```

---

## 17.6 팀 차원의 Flaky 관리 지표

Flaky 테스트는 기술 문제이자 **운영 지표**입니다. 다음 지표를 월간 단위로 추적하면 테스트 스위트의 건강 상태를 정량적으로 관리할 수 있습니다.

- **테스트 신뢰도(Pass Rate on Same Commit)**: 동일 커밋에서 재실행 없이 첫 시도에 통과하는 비율 (목표: 99% 이상)
- **격리 테스트 수 및 체류 기간**: `quarantine` 태그가 붙은 테스트 개수와 평균 체류 일수 (권장 SLA: 2주 내 수정 또는 삭제)
- **Top 10 느린/불안정 테스트**: CI 실행 시간과 재시도 횟수 상위 테스트 목록

---

## 요약

- CI 테스트 파이프라인은 **Fast Gate(단위) → PR Check(통합) → Nightly(E2E·뮤테이션)** 계층으로 나누어 속도와 신뢰도를 모두 확보합니다.
- **JUnit XML 리포트**와 `if: always()` 아티팩트 업로드를 설정하면 실패 원인을 로그 스크롤 없이 즉시 파악할 수 있습니다.
- Flaky 테스트의 원인은 대부분 **시간, `sleep`, 공유 상태, 난수/순서, 외부 네트워크, 동시성** 6가지입니다.
- **Quarantine(격리) 워크플로**를 통해 불안정 테스트가 팀의 배포 속도를 저해하지 않도록 분리하되, 이슈 티켓과 SLA를 부여해 반드시 복귀시키거나 삭제합니다.

---

## 연습문제

1. **GitHub Actions 리포트 구성**: 자신의 프로젝트에 단위 테스트를 실행하고 JUnit XML 리포트와 커버리지 XML을 아티팩트로 업로드하는 `.github/workflows/test.yml` 파일을 작성하세요. 실패 시에도 리포트가 업로드되도록 `if: always()`를 포함하세요.
2. **Flaky 테스트 리팩터링**: `time.sleep()`이나 현재 시스템 시각(`datetime.now()`, `Instant.now()`, `DateTime.Now`)에 의존하는 테스트를 하나 찾아, Fake Clock과 조건 기반 대기로 교체한 뒤 50회 반복 실행해 안정성을 확인하세요.
3. **Quarantine 파이프라인 설계**: 프로젝트의 테스트 프레임워크에 맞는 격리 마커/태그를 정의하고, "안정 테스트(필수)"와 "격리 테스트(비차단)" 두 단계로 실행하는 명령어를 작성하세요.
4. **샤딩 계획 수립**: 통합 테스트 400개가 단일 머신에서 16분 걸린다고 가정할 때, 4개 샤드로 분리해 5분 이내로 줄이는 GitHub Actions `matrix` 전략과 테스트 격리 주의 사항을 정리하세요.

---

[◀ 이전: 16장. 코드 커버리지와 뮤테이션 테스트](ch16-코드커버리지와뮤테이션테스트.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 주문·결제 모듈 TDD 프로젝트 ▶](ch18-실전주문결제모듈TDD프로젝트.md)
