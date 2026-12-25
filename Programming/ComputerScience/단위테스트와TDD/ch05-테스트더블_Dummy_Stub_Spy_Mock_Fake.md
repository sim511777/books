# 5장. 테스트 더블 — Dummy, Stub, Spy, Mock, Fake

[◀ 이전: 4장. 테스트 주도 설계 사고방식과 예제 실전](ch04-테스트주도설계사고방식과예제실전.md) | [📖 목차](00-목차.md) | [다음: 6장. 의존성 분리와 테스트 가능한 설계 ▶](ch06-의존성분리와테스트가능한설계.md)

순수한 계산 로직만 있는 단위 테스트는 쉽습니다. 하지만 실무 코드는 데이터베이스에 주문을 저장하고, 외부 결제 API를 호출하며, 이메일을 발송합니다. 단위 테스트에서 진짜 결제 게이트웨이를 호출하거나 운영 SMTP 서버로 메일을 보낼 수는 없습니다.

이때 테스트 대상(SUT, System Under Test)이 의존하는 협력 객체(DOC, Depended-On Component)를 대신하는 대역을 **테스트 더블(Test Double)**이라고 부릅니다. 영화의 스턴트 더블에서 유래한 이 용어는 제라드 메스자로스(Gerard Meszaros)가 5가지 유형으로 명확히 분류했습니다. 이 장에서는 **Dummy, Stub, Spy, Mock, Fake**의 차이를 정확히 이해하고, 각 유형을 언제 쓰고 언제 피해야 하는지 다룹니다.

---

## 5.1 5가지 테스트 더블 한눈에 보기

개발 현장에서는 종종 모든 테스트 대역을 뭉뚱그려 "Mock"이라고 부릅니다. 하지만 다섯 가지 더블은 **검증 목적**과 **상태/행위 중심 여부**가 완전히 다릅니다.

| 유형 | 역할 | 테스트 검증 방식 | 대표적인 사용 예 |
| --- | --- | --- | --- |
| **Dummy** | 매개변수 목록을 채우기 위해서만 전달, 실제로 호출되지 않음 | 검증 대상 아님 | 필수 생성자 인자로 넣는 빈 로거, 더미 `User` 객체 |
| **Stub** | 미리 정해 둔 값(또는 예외)을 돌려주는 가짜 응답기 | **상태 검증** (SUT의 반환값/상태 확인) | 환율 조회 API, 사용자 저장소 `find_by_id()` |
| **Spy** | Stub 기능 + 자신이 어떻게 호출되었는지 기록 | **상태 + 간접 출력 검증** | 발송된 이메일 목록, 기록된 감사 로그 |
| **Mock** | 기대하는 호출(메서드, 인자, 횟수)을 미리 설정하고 충족 여부 확인 | **행위 검증** (협력 객체 호출 확인) | 결제 게이트웨이 `charge()`가 정확히 1회 호출됐는지 검증 |
| **Fake** | 실제와 유사하게 동작하는 가벼운 대체 구현체 | **상태 검증** | `InMemoryOrderRepository`, 인메모리 파일 시스템 |

```mermaid
flowchart TD
    TD["테스트 더블 (Test Double)"]
    TD --> D["Dummy<br/>단순 자리 채우기"]
    TD --> ST["Stub<br/>정해진 값/예외 반환"]
    TD --> SP["Spy<br/>호출 내역 기록 후 사후 검증"]
    TD --> M["Mock<br/>기대 호출 사전 선언 및 행위 검증"]
    TD --> F["Fake<br/>동작하는 경량 구현체"]
```

> [!IMPORTANT]
> **고전파(Classicist / Detroit School) vs 런던파(Mockist / London School)**:
> 고전파는 실제 객체와 Fake/Stub을 선호하고 **최종 상태**를 검증합니다. 런던파는 협력 객체를 Mock으로 격리하고 **메시지(호출)**를 검증합니다. 두 접근법은 상호 보완적이지만, 단위 테스트가 리팩터링에 잘 견디게 만들려면 기본적으로 **상태 검증(Fake/Stub)**을 우선하고, 외부 부수효과(이메일 발송, 결제 호출 등)처럼 관찰할 상태가 없는 경계에서만 **행위 검증(Spy/Mock)**을 사용하는 것이 실무적으로 유리합니다.

---

## 5.2 예제 도메인: 회원가입 서비스

다섯 가지 테스트 더블을 같은 도메인 코드로 비교하기 위해, 간단한 회원가입 서비스를 정의하겠습니다.

```python
# src/signup.py
from dataclasses import dataclass
from typing import Protocol


@dataclass(frozen=True)
class User:
    email: str
    name: str


class UserRepository(Protocol):
    def find_by_email(self, email: str) -> User | None: ...
    def save(self, user: User) -> None: ...


class EmailSender(Protocol):
    def send_welcome(self, email: str, name: str) -> None: ...


class AuditLogger(Protocol):
    def info(self, message: str) -> None: ...


class DuplicateEmailError(Exception):
    pass


class SignupService:
    def __init__(
        self,
        repo: UserRepository,
        email_sender: EmailSender,
        logger: AuditLogger,
    ) -> None:
        self._repo = repo
        self._email_sender = email_sender
        self._logger = logger

    def register(self, email: str, name: str) -> User:
        if self._repo.find_by_email(email) is not None:
            raise DuplicateEmailError(f"이미 가입된 이메일입니다: {email}")

        user = User(email=email, name=name)
        self._repo.save(user)
        self._email_sender.send_welcome(email, name)
        self._logger.info(f"user_registered:{email}")
        return user
```

이 `SignupService`의 의존성 세 가지(`UserRepository`, `EmailSender`, `AuditLogger`)를 각각의 테스트 더블로 교체해 보겠습니다.

---

## 5.3 유형별 상세 구현과 사용법

### 1) Dummy — 자리만 채우는 객체

Dummy는 테스트 시나리오에서 전혀 중요하지 않은 필수 인자를 채울 때 사용합니다. 호출될 일이 없으므로, 실수로 호출되면 즉시 알 수 있게 예외를 던지게 만들기도 합니다.

```python
class DummyLogger:
    def info(self, message: str) -> None:
        pass  # 아무것도 하지 않음 (또는 NotImplementedError를 발생시킬 수도 있음)
```

테스트에서 `logger`의 동작이 핵심이 아닐 때 `DummyLogger()`를 넘기면, 테스트 코드를 읽는 사람이 "아, 로그는 이 테스트의 관심사가 아니구나"라고 즉시 파악할 수 있습니다.

### 2) Stub — 미리 준비한 답을 돌려주는 객체

Stub은 SUT가 **간접 입력(Indirect Input)**을 받을 때 원하는 상황을 연출하기 위해 사용합니다. 예를 들어 "이미 존재하는 이메일로 가입할 때 예외가 발생한다"를 테스트해 봅시다.

```python
class ExistingUserRepoStub:
    def __init__(self, existing_user: User) -> None:
        self._existing_user = existing_user

    def find_by_email(self, email: str) -> User | None:
        return self._existing_user

    def save(self, user: User) -> None:
        pass


def test_register_raises_when_email_already_exists():
    existing = User(email="alice@example.com", name="Alice")
    repo_stub = ExistingUserRepoStub(existing)
    service = SignupService(repo=repo_stub, email_sender=DummyEmailSender(), logger=DummyLogger())

    with pytest.raises(DuplicateEmailError):
        service.register("alice@example.com", "Alice")
```

여기서 핵심은 `repo_stub.find_by_email`이 호출되었는지 **검증하지 않는다는 점**입니다. Stub은 예외 상황을 만들어 내는 도구일 뿐, 단언(Assert)의 대상은 `DuplicateEmailError` 발생이라는 결과입니다.

### 3) Spy — 호출 흔적을 기록하는 객체

Spy는 Stub처럼 동작하면서도 **어떤 인자로 몇 번 호출되었는지** 내부에 기록해 둡니다. 테스트의 마지막(Assert 단계)에서 기록을 꺼내 검증할 수 있습니다.

```python
class EmailSenderSpy:
    def __init__(self) -> None:
        self.sent_messages: list[tuple[str, str]] = []

    def send_welcome(self, email: str, name: str) -> None:
        self.sent_messages.append((email, name))


def test_register_sends_welcome_email():
    repo = InMemoryUserRepository()
    email_spy = EmailSenderSpy()
    service = SignupService(repo=repo, email_sender=email_spy, logger=DummyLogger())

    service.register("bob@example.com", "Bob")

    assert email_spy.sent_messages == [("bob@example.com", "Bob")]
```

Spy는 **표준 AAA(Arrange-Act-Assert) 흐름을 그대로 유지**할 수 있어 가독성이 뛰어납니다. 프레임워크 없이도 몇 줄짜리 클래스로 손쉽게 만들 수 있다는 것도 큰 장점입니다.

### 4) Mock — 기대하는 상호작용을 검증하는 객체

Mock은 "이 메서드가 정확히 이 인자로 1번 호출되어야 한다"라는 **행위 계약**을 검증합니다. 보통 `unittest.mock`, Mockito, GMock, NSubstitute 같은 라이브러리로 생성합니다.

```python
from unittest.mock import Mock


def test_register_calls_email_sender_once():
    repo = InMemoryUserRepository()
    email_mock = Mock(spec=EmailSender)
    service = SignupService(repo=repo, email_sender=email_mock, logger=DummyLogger())

    service.register("carol@example.com", "Carol")

    email_mock.send_welcome.assert_called_once_with("carol@example.com", "Carol")
```

`spec=EmailSender`를 지정하는 습관이 매우 중요합니다. `spec`을 생략하면 오타가 난 메서드(`send_welcom`)를 검증해도 통과해 버리는 치명적인 사각지대가 생깁니다.

Java(Mockito)와 C#(NSubstitute)에서도 개념은 완전히 같습니다.

```java
// Java - Mockito
EmailSender emailMock = mock(EmailSender.class);
service.register("carol@example.com", "Carol");
verify(emailMock, times(1)).sendWelcome("carol@example.com", "Carol");
```

```csharp
// C# - NSubstitute
var emailMock = Substitute.For<IEmailSender>();
service.Register("carol@example.com", "Carol");
emailMock.Received(1).SendWelcome("carol@example.com", "Carol");
```

### 5) Fake — 진짜처럼 동작하는 가벼운 구현체

Fake는 실제 프로덕션 구현(예: PostgreSQL 저장소)을 대신할 수 있는 **작동하는 경량 구현체**입니다. 보통 메모리 딕셔너리(`dict`, `HashMap`, `std::unordered_map`)로 구현합니다.

```python
class InMemoryUserRepository:
    def __init__(self) -> None:
        self._users: dict[str, User] = {}

    def find_by_email(self, email: str) -> User | None:
        return self._users.get(email)

    def save(self, user: User) -> None:
        self._users[user.email] = user


def test_register_persists_user_and_rejects_duplicate():
    repo = InMemoryUserRepository()
    service = SignupService(repo=repo, email_sender=EmailSenderSpy(), logger=DummyLogger())

    created = service.register("dave@example.com", "Dave")

    assert repo.find_by_email("dave@example.com") == created
    with pytest.raises(DuplicateEmailError):
        service.register("dave@example.com", "Dave")
```

Fake의 가장 큰 장점은 **여러 테스트에서 재사용 가능**하며, 내부 구현(예: `find_by_email`을 두 번 호출하든 캐싱하든)이 바뀌어도 **결과 상태만 같으면 테스트가 깨지지 않는다**는 점입니다.

---

## 5.4 Mock 남용이 만드는 깨지기 쉬운 테스트

Mock은 강력하지만, 잘못 사용하면 "코드는 멀쩡한데 리팩터링할 때마다 테스트가 수십 개씩 깨지는" **취약한 테스트(Fragile Test)**의 주범이 됩니다.

다음은 전형적인 **과도한 Mocking(Over-Mocking)** 사례입니다.

```python
# 나쁜 예: 내부 구현 세부를 전부 Mock으로 고정
def test_bad_over_mocking():
    repo_mock = Mock(spec=UserRepository)
    repo_mock.find_by_email.return_value = None
    email_mock = Mock(spec=EmailSender)
    logger_mock = Mock(spec=AuditLogger)

    service = SignupService(repo_mock, email_mock, logger_mock)
    service.register("eve@example.com", "Eve")

    repo_mock.find_by_email.assert_called_once_with("eve@example.com")
    repo_mock.save.assert_called_once()
    logger_mock.info.assert_called_once_with("user_registered:eve@example.com")
```

이 테스트의 문제점은 무엇일까요?
- 로그 문구를 `"user_registered:eve@example.com"`에서 `"registered eve@example.com"`으로 다듬기만 해도 핵심 비즈니스 기능과 무관한 테스트가 실패합니다.
- 저장소에 중복 체크 쿼리를 캐시로 바꾸면 `find_by_email` 호출 횟수가 바뀌어 테스트가 깨집니다.
- 실제로 `save()`에 어떤 `User`가 들어갔고 나중에 다시 조회할 수 있는지 전혀 보장하지 못합니다.

> [!WARNING]
> **내가 소유하지 않은 타입은 Mock하지 마세요(Don't Mock What You Don't Own).**
> `requests.get`, `boto3` 클라이언트, 서드파티 SDK를 직접 Mock으로 덮으면, 라이브러리의 실제 응답 포맷이나 예외 동작이 바뀌었을 때 단위 테스트는 모두 초록색인데 운영에서만 장애가 발생합니다. 외부 라이브러리 앞에는 얇은 **어댑터(Adapter) 인터페이스**를 두고, 그 어댑터를 테스트 더블로 대체하세요.

---

## 5.5 테스트 더블 선택 의사결정 가이드

어떤 테스트 더블을 써야 할지 고민될 때 아래 기준을 순서대로 확인해 보세요.

1. **진짜 객체를 쓸 수 있는가?** (값 객체, 도메인 엔티티, 순수 함수) → 더블을 쓰지 말고 **실제 객체**를 사용하세요.
2. **인자 자리만 채우면 되는가?** → **Dummy**를 사용하세요.
3. **정해진 입력이나 예외만 흘려보내면 되는가?** → **Stub**을 사용하세요.
4. **저장소처럼 쓰기-읽기 일관성이 필요한가?** → **Fake**(인메모리 구현)를 사용하세요.
5. **외부 세계로 나가는 부수효과(이메일, 결제, 알림)가 발생했는지 확인해야 하는가?** → **Spy** 또는 **Mock**을 사용하세요.

> [!TIP]
> 인메모리 Fake는 "실제 DB와 100% 똑같이 동작한다"고 가정하면 위험합니다. Fake 자체에도 최소한의 **계약 테스트(Contract Test)**를 작성하고, 14장에서 배울 통합 테스트(Testcontainers 등)로 실제 DB와의 동작 차이를 반드시 검증해야 합니다.

---

## 요약

- 테스트 더블은 목적에 따라 **Dummy(자리 채우기)**, **Stub(미리 정한 응답 반환)**, **Spy(호출 기록 및 사후 검증)**, **Mock(기대 호출 검증)**, **Fake(경량 실제 구현체)**로 나뉩니다.
- 테스트의 유지보수성을 높이려면 **상태 검증(실제 객체, Fake, Stub)**을 기본으로 삼고, **행위 검증(Spy, Mock)**은 외부 부수효과 경계에 집중하세요.
- Mock을 쓸 때는 반드시 `spec`이나 타입 기반 프록시를 사용해 존재하지 않는 메서드 호출을 검증하는 실수를 막아야 합니다.
- 서드파티 라이브러리를 직접 Mock하지 말고, 내 도메인에 맞는 어댑터 인터페이스로 감싼 뒤 테스트 더블을 주입하세요.

---

## 연습문제

1. **구분 연습**: 아래 각 시나리오에 가장 알맞은 테스트 더블 유형을 고르고 이유를 설명하세요.
   - (a) 환율 API가 `1,350.0`을 반환할 때 상품 원화 가격이 올바르게 계산되는지 확인
   - (b) 주문 완료 시 Slack 알림 전송기가 정확히 1번 호출되는지 확인
   - (c) 주문 금액 계산 테스트에 필요하지만 호출되지 않는 `TaxLogger` 인자 전달
   - (d) 장바구니에 상품을 추가하고 삭제한 뒤 다시 조회하는 흐름 테스트
2. **Fake 구현**: 본문의 `InMemoryUserRepository`에 `delete(email: str)`와 `list_all()` 메서드를 추가하고, `Fake` 자체가 중복 이메일 저장을 거부하도록 개선한 뒤 단위 테스트를 작성해 보세요.
3. **취약한 테스트 리팩터링**: 본문 5.4절의 `test_bad_over_mocking()`을 Fake와 Spy 조합으로 리팩터링하여, 로그 문구 변경에는 깨지지 않으면서도 "사용자 저장 + 환영 이메일 발송"이라는 핵심 계약은 그대로 검증하도록 고쳐 보세요.
4. **어댑터 감싸기**: 외부 HTTP 클라이언트를 직접 호출해 날씨 정보를 받아오는 코드를 `WeatherClient` 프로토콜(또는 인터페이스)로 감싸고, Stub을 주입해 "맑음 / 비 / 타임아웃 예외" 세 가지 경우를 테스트해 보세요.

[◀ 이전: 4장. 테스트 주도 설계 사고방식과 예제 실전](ch04-테스트주도설계사고방식과예제실전.md) | [📖 목차](00-목차.md) | [다음: 6장. 의존성 분리와 테스트 가능한 설계 ▶](ch06-의존성분리와테스트가능한설계.md)
