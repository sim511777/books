# 부록. 빠른 참조 치트시트와 테스트 스멜 체크리스트

[◀ 이전: 18장. 실전 주문·결제 모듈 TDD 프로젝트](ch18-실전주문결제모듈TDD프로젝트.md) | [📖 목차](00-목차.md)

---

이 부록은 실무에서 테스트를 작성하거나 코드 리뷰를 할 때 즉시 펼쳐 볼 수 있는 빠른 참조 자료입니다. **4대 테스트 프레임워크(pytest, JUnit 5, GoogleTest, xUnit) 비교 치트시트**, **테스트 스멜 체크리스트**, 그리고 **자주 만나는 문제 해결 가이드**를 정리했습니다.

---

## A. 4대 테스트 프레임워크 비교 치트시트

### A.1 기본 문법과 실행

| 항목 | Python (`pytest`) | Java (`JUnit 5`) | C++ (`GoogleTest`) | C# (`xUnit`) |
| :--- | :--- | :--- | :--- | :--- |
| **테스트 정의** | `def test_name():` | `@Test void name()` | `TEST(Suite, Name)` | `[Fact] public void Name()` |
| **픽스처 클래스** | 선택 사항 (`class TestX:`) | `class XTest` | `TEST_F(XFixture, Name)` | `public class XTests` |
| **동등성 단언** | `assert a == b` | `assertEquals(expected, actual)` | `EXPECT_EQ(a, b)` / `ASSERT_EQ` | `Assert.Equal(expected, actual)` |
| **참/거짓 단언** | `assert cond` | `assertTrue(cond)` / `assertFalse` | `EXPECT_TRUE(cond)` / `EXPECT_FALSE` | `Assert.True(cond)` / `Assert.False` |
| **Null 단언** | `assert x is None` | `assertNull(x)` / `assertNotNull(x)` | `EXPECT_EQ(x, nullptr)` | `Assert.Null(x)` / `Assert.NotNull(x)` |
| **예외 단언** | `with pytest.raises(Err):` | `assertThrows(Err.class, () -> ...)` | `EXPECT_THROW(expr, Err)` | `Assert.Throws<Err>(() => ...)` |
| **파라미터화** | `@pytest.mark.parametrize(...)` | `@ParameterizedTest` + `@CsvSource` | `TEST_P(...)` + `INSTANTIATE_TEST_SUITE_P` | `[Theory]` + `[InlineData(...)]` |
| **비활성화/격리** | `@pytest.mark.skip` / `mark.x` | `@Disabled` / `@Tag("x")` | `DISABLED_` 접두사 | `[Fact(Skip = "...")]` / `[Trait]` |
| **전/후 처리** | `@pytest.fixture` (`yield`) | `@BeforeEach` / `@AfterEach` | `SetUp()` / `TearDown()` | 생성자 / `Dispose()` (`IDisposable`) |
| **대표 Mock 도구** | `unittest.mock` / `pytest-mock` | `Mockito` | `GMock` | `NSubstitute` / `Moq` |
| **필터 실행** | `pytest -k "keyword"` | `./gradlew test --tests "*Name"` | `./tests --gtest_filter="*Name*"` | `dotnet test --filter "Name~Key"` |
| **병렬 실행** | `pytest -n auto` (`xdist`) | `maxParallelForks` | `ctest --parallel` | 기본 활성화 |
| **JUnit XML 출력** | `--junitxml=out.xml` | 기본 생성 | `--gtest_output=xml:out.xml` | `--logger "junit;LogFilePath=..."` |

### A.2 파라미터화 테스트 한눈에 비교

**Python (`pytest`)**

```python
@pytest.mark.parametrize("a, b, expected", [(1, 2, 3), (0, 5, 5)])
def test_add(a, b, expected):
    assert add(a, b) == expected
```

**Java (`JUnit 5`)**

```java
@ParameterizedTest
@CsvSource({"1, 2, 3", "0, 5, 5"})
void addReturnsSum(int a, int b, int expected) {
    assertEquals(expected, Calculator.add(a, b));
}
```

**C++ (`GoogleTest`)**

```cpp
class AddTest : public ::testing::TestWithParam<std::tuple<int, int, int>> {};

TEST_P(AddTest, ReturnsSum) {
    auto [a, b, expected] = GetParam();
    EXPECT_EQ(Add(a, b), expected);
}

INSTANTIATE_TEST_SUITE_P(Cases, AddTest, ::testing::Values(
    std::make_tuple(1, 2, 3),
    std::make_tuple(0, 5, 5)
));
```

**C# (`xUnit`)**

```csharp
[Theory]
[InlineData(1, 2, 3)]
[InlineData(0, 5, 5)]
public void Add_ReturnsSum(int a, int b, int expected)
{
    Assert.Equal(expected, Calculator.Add(a, b));
}
```

---

## B. 테스트 스멜(Test Smell) 코드 리뷰 체크리스트

PR 리뷰 시 아래 항목 중 하나라도 해당하면 테스트의 유지보수성이나 신뢰도가 떨어지고 있다는 신호입니다.

### 구조와 가독성
- [ ] **AAA/Given-When-Then 경계가 불분명함**: 준비, 실행, 검증이 여러 번 뒤섞여 있음.
- [ ] **테스트 이름이 구현을 설명함**: `test_calls_save_method`처럼 내부 호출이 아니라 행위/결과를 드러내야 함.
- [ ] **테스트 안에 분기/반복문 로직이 있음**: `if`, `for`가 많으면 테스트 자체에 버그가 숨어듦.
- [ ] **과도한 픽스처/매직 넘버**: 테스트를 이해하려고 상단 200줄의 셋업 코드를 계속 스크롤해야 함.

### 신뢰성과 결정성
- [ ] **Assertion 없는 테스트 (Smoke/Fake Coverage)**: 코드 실행만 하고 결과를 검증하지 않음.
- [ ] **너무 약한 Assertion**: `assert result is not None`처럼 잘못된 값도 통과시킴.
- [ ] **고정 `sleep()` 사용**: 느린 CI 환경에서 Flaky 테스트의 1순위 원인.
- [ ] **현재 시각·타임존·난수 직접 의존**: `Clock`이나 시드를 주입하지 않아 실행 시점에 따라 실패함.
- [ ] **테스트 간 상태 공유**: 실행 순서나 병렬 실행 여부에 따라 결과가 바뀜.

### 유지보수성과 Mock 남용
- [ ] **구현 세부 사항 과도 검증**: 리팩터링만으로 깨지는 `verify()` 호출 남발.
- [ ] **Mock이 Mock을 반환함 (Mock Train)**: 디미터 법칙 위반으로 설계 개선이 필요한 신호.
- [ ] **거대한 통합 테스트에 모든 규칙 검증을 몰아넣음**: 테스트 피라미드가 역전되어 실행 속도가 느려짐.
- [ ] **무분별한 `@skip` / `@Disabled`**: 이슈 티켓과 만료 기한 없는 방치 테스트.

---

## C. 자주 만나는 문제 해결 가이드 (Troubleshooting)

| 증상 | 주요 원인 | 해결 방법 |
| :--- | :--- | :--- |
| **로컬에서는 통과, CI에서만 실패** | 타임존(UTC), 로케일, 파일 경로 구분자(`\`, `/`), CPU 성능 차이로 인한 타이밍 이슈 | `Clock` 고정, `pathlib`/플랫폼 중립 경로 API 사용, `sleep` 제거 |
| **단독 실행은 통과, 전체 실행 시 실패** | 전역 변수·싱글턴·환경 변수·임시 파일·DB 레코드 오염 | 테스트별 격리 픽스처, 트랜잭션 롤백, `monkeypatch` 자동 원복 |
| **커버리지는 높은데 버그가 계속 터짐** | Assertion 누락, 분기 커버리지 미확인, 경계값 테스트 부재 | 분기 커버리지 전환, 핵심 도메인에 뮤테이션 테스트 도입 |
| **리팩터링할 때마다 수십 개 테스트가 깨짐** | `private` 메서드 또는 내부 협력 객체 호출 순서에 강결합 | 공개 API의 **관측 가능한 결과(상태/반환값)** 중심으로 테스트 전환 |
| **통합 테스트가 너무 느림** | 테스트마다 컨테이너 재기동, 불필요한 DB 테스트 남발 | 비즈니스 규칙은 단위 테스트로 이동, 컨테이너는 스위트 단위로 재사용 |

---

## D. 추천 참고 자료

- **도서**
  - Kent Beck, *Test-Driven Development: By Example* — TDD 사이클과 테스트 리스트의 고전.
  - Gerard Meszaros, *xUnit Test Patterns* — 테스트 더블과 테스트 스멜의 표준 용어집.
  - Michael Feathers, *Working Effectively with Legacy Code* — Characterization Test와 Seam 기법.
  - Vladimir Khorikov, *Unit Testing Principles, Practices, and Patterns* — 현대적 단위 테스트 설계 원칙.
- **공식 문서**
  - pytest: `https://docs.pytest.org/`
  - JUnit 5 User Guide: `https://junit.org/junit5/docs/current/user-guide/`
  - GoogleTest / GMock Primer: `https://google.github.io/googletest/`
  - xUnit.net: `https://xunit.net/`
  - Testcontainers: `https://testcontainers.com/`

---

[◀ 이전: 18장. 실전 주문·결제 모듈 TDD 프로젝트](ch18-실전주문결제모듈TDD프로젝트.md) | [📖 목차](00-목차.md)
