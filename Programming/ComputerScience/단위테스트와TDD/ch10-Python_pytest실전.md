# 10장. Python pytest 실전

[◀ 이전: 9장. 속성 기반 테스트(Property-Based Testing)](ch09-속성기반테스트_PropertyBasedTesting.md) | [📖 목차](00-목차.md) | [다음: 11장. Java JUnit 5와 Mockito 실전 ▶](ch11-Java_JUnit5와Mockito실전.md)

---

`pytest`는 Python 생태계에서 사실상의 표준 테스트 프레임워크다. 표준 라이브러리 `unittest`처럼 무거운 클래스 상속이나 `self.assertEqual` 보일러플레이트 없이도 순수 `assert` 문만으로 풍부한 실패 디프(Diff)를 제공하고, **픽스처(Fixture) 의존성 주입**, **파라미터화(`@pytest.mark.parametrize`)**, **`monkeypatch`**, **마커(Marker)**, 그리고 방대한 **플러그인 생태계**를 결합해 작은 스크립트부터 대규모 백엔드 서비스까지 일관되게 다룰 수 있다. 이 장에서는 실무 프로젝트에서 바로 적용할 수 있는 `pytest` 핵심 패턴과 설정 전략을 정리한다.

## 10.1 권장 프로젝트 구조와 `pyproject.toml` 설정

실무 Python 프로젝트는 `src` 레이아웃을 권장한다. 로컬 디렉터리의 소스 코드가 의도치 않게 임포트되는 실수를 막고, 실제 배포 패키지와 동일한 환경에서 테스트할 수 있기 때문이다.

```text
order-service/
├── pyproject.toml
├── src/
│   └── order_service/
│       ├── __init__.py
│       ├── domain.py
│       └── repository.py
└── tests/
    ├── conftest.py
    ├── unit/
    │   └── test_domain.py
    └── integration/
        └── test_repository.py
```

`pyproject.toml`에 `pytest` 설정을 집중 관리하면 명령줄 옵션을 팀 전체가 공유할 수 있다.

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = [
    "-ra",
    "--strict-markers",
    "--strict-config",
    "--tb=short",
]
markers = [
    "unit: 외부 의존성이 없는 빠른 단위 테스트",
    "integration: DB/네트워크 등 외부 리소스를 사용하는 통합 테스트",
    "slow: 실행 시간이 1초 이상 걸리는 테스트",
]
filterwarnings = [
    "error::RuntimeWarning",
]
```

> [!TIP]
> `--strict-markers` 옵션을 켜 두면 `@pytest.mark.slw` 같은 오탈자를 즉시 에러로 잡아낸다. 대규모 CI 스위트에서 특정 마커가 조용히 누락되는 사고를 방지하는 가장 간단한 습관이다.

## 10.2 픽스처(Fixture)의 원리와 생명주기

`pytest` 픽스처는 **테스트가 필요로 하는 전제 조건을 함수 매개변수로 선언해 주입받는 의존성 주입(DI) 메커니즘**이다. xUnit 계열의 암묵적인 `setUp()` / `tearDown()`과 달리 어떤 테스트가 어떤 자원을 쓰는지 시그니처만 보고 즉시 알 수 있다.

### 스코프(Scope)와 `yield` 정리(Teardown)

```python
# tests/conftest.py
from collections.abc import Generator
import pytest


@pytest.fixture(scope="session")
def app_config() -> dict[str, str]:
    """테스트 세션 전체에서 1회만 생성되는 불변 설정."""
    return {"env": "test", "currency": "KRW"}


@pytest.fixture(scope="function")
def temp_ledger(tmp_path) -> Generator[list[str], None, None]:
    """테스트 함수마다 새로 만들고 종료 시 반드시 정리하는 픽스처."""
    log_file = tmp_path / "ledger.log"
    entries: list[str] = []
    yield entries
    # teardown: yield 이후 코드는 테스트가 실패하더라도 실행된다.
    log_file.write_text("\n".join(entries), encoding="utf-8")
```

| 스코프 | 생성·정리 시점 | 적합한 자원 | 주의점 |
| :--- | :--- | :--- | :--- |
| `function` (기본값) | 각 테스트 함수마다 | 도메인 객체, 빈 저장소, 임시 상태 | 가장 안전한 격리 단위 |
| `class` | 테스트 클래스마다 | 클래스 내 공유 읽기 전용 컨텍스트 | 가변 상태 공유 금지 |
| `module` | `.py` 파일마다 | 비교적 무거운 읽기 전용 픽스처 | 테스트 순서 의존 주의 |
| `session` | 전체 `pytest` 실행당 1회 | DB 컨테이너, 설정 객체, 정적 시드 | 반드시 불변이거나 트랜잭션 롤백 사용 |

### 팩토리 픽스처(Factory Fixture) 패턴

테스트마다 조금씩 다른 속성의 도메인 객체가 필요할 때, 객체를 하나만 돌려주는 픽스처 대신 **객체를 생성해 주는 함수(팩토리)**를 반환하면 중복과 픽스처 폭발을 동시에 막을 수 있다.

```python
# tests/conftest.py
from dataclasses import dataclass
import pytest


@dataclass
class Order:
    order_id: str
    amount: int
    vip: bool = False


@pytest.fixture
def make_order():
    seq = 0

    def _make(*, amount: int = 10_000, vip: bool = False) -> Order:
        nonlocal seq
        seq += 1
        return Order(order_id=f"ORD-{seq:04d}", amount=amount, vip=vip)

    return _make
```

```python
def test_vip_order_gets_discount(make_order):
    order = make_order(amount=50_000, vip=True)
    assert order.order_id == "ORD-0001"
    assert order.vip is True
```

### 내장 픽스처 활용: `tmp_path`, `capsys`, `monkeypatch`

`pytest`는 자주 쓰이는 유틸리티를 기본 픽스처로 제공한다.

| 내장 픽스처 | 역할 | 대표 사용처 |
| :--- | :--- | :--- |
| `tmp_path` | 테스트별 격리된 `pathlib.Path` 임시 디렉터리 | 파일 읽기/쓰기, 리포트 생성 |
| `capsys` | `stdout` / `stderr` 출력 캡처 | CLI 도구 출력 검증 |
| `caplog` | `logging` 모듈 로그 레코드 캡처 | 경고/에러 로그 발생 여부 검증 |
| `monkeypatch` | 환경 변수·속성·함수 임시 교체(자동 복구) | `os.getenv`, 현재 시각, 모듈 상수 |

## 10.3 `monkeypatch` vs `unittest.mock` 실전

외부 의존성을 교체할 때 `pytest`의 `monkeypatch`는 테스트가 끝나면 **자동으로 원래 상태를 복구**해 주므로 누수 걱정이 없다.

```python
# src/order_service/env_config.py
import os


def get_api_base_url() -> str:
    base = os.getenv("PAYMENT_API_URL")
    if not base:
        raise RuntimeError("PAYMENT_API_URL 환경 변수가 설정되지 않았습니다.")
    return base.rstrip("/")
```

```python
# tests/unit/test_env_config.py
import pytest
from order_service.env_config import get_api_base_url


def test_get_api_base_url_strips_trailing_slash(monkeypatch: pytest.MonkeyPatch):
    monkeypatch.setenv("PAYMENT_API_URL", "https://pay.example.com/")
    assert get_api_base_url() == "https://pay.example.com"


def test_get_api_base_url_raises_when_missing(monkeypatch: pytest.MonkeyPatch):
    monkeypatch.delenv("PAYMENT_API_URL", raising=False)
    with pytest.raises(RuntimeError, match="PAYMENT_API_URL"):
        get_api_base_url()
```

### 파일 처리와 로그 캡처 조합

```python
import logging
from pathlib import Path
import pytest


def write_receipt(path: Path, order_id: str, total: int) -> None:
    path.write_text(f"{order_id}:{total}\n", encoding="utf-8")
    logging.getLogger("order").info("영수증 저장 완료: %s", order_id)


def test_write_receipt_creates_file_and_logs(tmp_path: Path, caplog: pytest.LogCaptureFixture):
    target = tmp_path / "receipt.txt"

    with caplog.at_level(logging.INFO, logger="order"):
        write_receipt(target, "ORD-100", 25_000)

    assert target.read_text(encoding="utf-8") == "ORD-100:25000\n"
    assert "영수증 저장 완료: ORD-100" in caplog.text
```

> [!NOTE]
> `monkeypatch`는 **값이나 함수를 간단히 교체**할 때 가장 깔끔하고, 호출 횟수·인자 검증(`assert_called_once_with`)이 필요한 상호작용 검증은 `unittest.mock.Mock` / `create_autospec`을 사용하는 것이 좋다. 이때도 `patch()` 데코레이터보다 `mocker`(pytest-mock)나 `monkeypatch.setattr(..., create_autospec(...))`를 쓰면 자동 복구와 오탈자 방지를 동시에 얻는다.

## 10.4 `@pytest.mark.parametrize` 고급 활용

테스트 케이스마다 의미를 부여하고(`ids`), 특정 케이스에 `xfail`이나 마커를 지정할 때는 `pytest.param(...)`을 사용한다.

```python
import pytest


def calc_shipping_fee(amount: int, is_island: bool) -> int:
    base = 0 if amount >= 50_000 else 3_000
    surcharge = 3_000 if is_island else 0
    return base + surcharge


@pytest.mark.parametrize(
    ("amount", "is_island", "expected"),
    [
        pytest.param(49_999, False, 3_000, id="무료배송_미만_일반"),
        pytest.param(50_000, False, 0, id="무료배송_정확히_일반"),
        pytest.param(50_000, True, 3_000, id="무료배송_도서산간_할증"),
        pytest.param(10_000, True, 6_000, id="일반배송_도서산간_할증"),
    ],
)
def test_calc_shipping_fee(amount: int, is_island: bool, expected: int):
    assert calc_shipping_fee(amount, is_island) == expected
```

실행 시 `id`가 그대로 출력되어 어떤 비즈니스 규칙이 깨졌는지 즉시 파악할 수 있다.

```text
$ pytest -v tests/unit/test_shipping.py
test_shipping.py::test_calc_shipping_fee[무료배송_미만_일반] PASSED          [ 25%]
test_shipping.py::test_calc_shipping_fee[무료배송_정확히_일반] PASSED        [ 50%]
test_shipping.py::test_calc_shipping_fee[무료배송_도서산간_할증] PASSED        [ 75%]
test_shipping.py::test_calc_shipping_fee[일반배송_도서산간_할증] PASSED        [100%]

============================== 4 passed in 0.01s ==============================
```

### 간접 파라미터화(`indirect=True`)

파라미터 값을 테스트 함수가 아니라 **픽스처**로 넘겨 사전 준비 로직에 활용하고 싶을 때 사용한다.

```python
@pytest.fixture
def user(request: pytest.FixtureRequest):
    return {"role": request.param, "active": True}


@pytest.mark.parametrize("user", ["admin", "manager"], indirect=True)
def test_privileged_user_can_access_dashboard(user):
    assert user["role"] in {"admin", "manager"}
```

## 10.5 실무 필수 CLI 옵션과 플러그인

```bash
# 직전 실행에서 실패한 테스트만 재실행
pytest --lf

# 실패한 테스트를 먼저 실행하고 나머지 실행
pytest --ff

# 키워드(-k) 및 마커(-m) 필터링
pytest -k "shipping and not island"
pytest -m "unit and not slow"

# 가장 느린 상위 10개 테스트 측정
pytest --durations=10

# 병렬 실행 (pytest-xdist)
pytest -n auto

# 커버리지 측정 (pytest-cov)
pytest --cov=order_service --cov-report=term-missing
```

| 플러그인 | 용도 |
| :--- | :--- |
| `pytest-cov` | 라인/브랜치 커버리지 리포트 생성 |
| `pytest-xdist` | 멀티 코어 병렬 테스트 실행 (`-n auto`) |
| `pytest-asyncio` | `async/await` 비동기 테스트 지원 |
| `pytest-mock` | `monkeypatch`처럼 자동 복구되는 `mocker` 픽스처 제공 |
| `hypothesis` | 속성 기반 테스트(PBT) 통합 |

## 10.6 흔한 실수와 안티패턴

- **`autouse=True` 남용**: 테스트 코드만 읽어서는 어떤 픽스처가 개입했는지 알 수 없는 "마법"이 되어 디버깅 난이도가 급상승한다. 정말 전역 안전장치(예: 외부 HTTP 호출 차단)가 필요할 때만 제한적으로 사용한다.
- **거대한 `conftest.py` 하나에 모든 픽스처 몰아넣기**: 하위 디렉터리별로 `conftest.py`를 계층 분리하고, 공유가 불필요한 픽스처는 해당 테스트 파일에 둔다.
- **함수를 선언한 곳이 아닌 잘못된 경로를 `monkeypatch.setattr`하기**: Python은 `from pkg.mod import fn`으로 가져온 **참조하는 쪽 네임스페이스**를 패치해야 효과가 난다.

## 요약

- `src` 레이아웃과 `pyproject.toml`의 `--strict-markers`, `filterwarnings` 설정으로 일관되고 실수 없는 테스트 환경을 구축한다.
- 픽스처는 명시적 의존성 주입 수단이며, `yield`로 정리 로직을 보장하고 팩토리 픽스처로 유연한 테스트 데이터 생성을 지원한다.
- `tmp_path`, `capsys`, `caplog`, `monkeypatch` 등 내장 픽스처를 적극 활용해 격리되고 자동 복구되는 테스트를 작성한다.
- `pytest.param(..., id=...)`로 실패 리포트의 가독성을 높이고, `--lf`, `--durations`, `pytest-xdist`, `pytest-cov`로 개발 피드백 루프를 단축한다.

## 연습문제

1. **팩토리 픽스처 리팩터링**: 기존에 중복된 `Order(...)` 생성 코드를 가진 4개의 테스트를 작성한 뒤, `make_order` 팩토리 픽스처로 중복을 제거하고 `conftest.py`로 분리하라.
2. **환경 변수 테스트**: `APP_ENV` 환경 변수에 따라 `"prod"`, `"staging"`, 미설정(기본값 `"dev"`), 잘못된 값(예외 발생)을 처리하는 함수를 구현하고, `monkeypatch.setenv` / `monkeypatch.delenv`로 모든 분기를 검증하라.
3. **임시 파일과 마커 조합**: `tmp_path`에 CSV 파일을 생성해 파싱하는 통합 테스트에 `@pytest.mark.integration` 마커를 붙이고, `pytest -m "not integration"` 실행 시 해당 테스트가 제외되는지 확인하라.
4. **느린 테스트 탐지**: 의도적으로 지연이 있는 테스트를 포함해 `pytest --durations=5`를 실행하고, 가장 느린 테스트를 최적화하는 리팩터링을 수행하라.

---

[◀ 이전: 9장. 속성 기반 테스트(Property-Based Testing)](ch09-속성기반테스트_PropertyBasedTesting.md) | [📖 목차](00-목차.md) | [다음: 11장. Java JUnit 5와 Mockito 실전 ▶](ch11-Java_JUnit5와Mockito실전.md)
