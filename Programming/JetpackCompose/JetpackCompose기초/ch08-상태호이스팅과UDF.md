# 8장. 상태 호이스팅과 단방향 데이터 흐름(UDF)

📖 [◀ 이전: 7장. 상태(State), remember와 리컴포지션](ch07-상태와remember.md) | [목차](00-목차.md) | [다음: 9장. 부수 효과(LaunchedEffect, DisposableEffect) ▶](ch09-부수효과.md)

---

7장에서는 `remember`와 `MutableState`로 Composable 내부에 상태를 보관하고 화면을 갱신하는 방법을 배웠습니다. 그런데 모든 Composable이 각자 내부에 상태를 품고 있으면 화면이 조금만 복잡해져도 문제가 생깁니다. 두 개의 컴포넌트가 같은 값을 공유해야 하거나, 부모가 자식의 상태를 초기화해야 하거나, 단위 테스트·`@Preview`에서 특정 상태의 화면을 확인하고 싶을 때 막히게 됩니다.

이 문제를 해결하는 Jetpack Compose의 핵심 아키텍처 패턴이 바로 **상태 호이스팅(State Hoisting)**과 **단방향 데이터 흐름(Unidirectional Data Flow, UDF)**입니다. 이 장에서는 상태를 어디까지 끌어올려야 하는지, Stateless/Stateful Composable을 어떻게 나누는지, 그리고 실전에서 상태를 구조화하는 패턴까지 자세히 살펴봅니다.

---

## 1. 상태 호이스팅(State Hoisting)이란?

**상태 호이스팅**은 Composable을 **상태를 갖지 않는(Stateless)** 형태로 만들기 위해, 내부의 상태를 **호출자(부모)**로 끌어올리는 패턴입니다.

Jetpack Compose에서 상태를 끌어올릴 때는 내부 `remember` 상태를 제거하고 대신 **두 개의 파라미터**를 추가합니다.

1. **`value: T`** — 화면에 표시할 **현재 값** (상태가 아래로 내려감)
2. **`onValueChange: (T) -> Unit`** — 값 변경을 **요청하는 이벤트 람다** (이벤트가 위로 올라감)

`value`/`onValueChange`라는 이름은 `TextField`처럼 일반적인 입력 값에 쓰이지만, 상황에 따라 더 명확한 도메인 이름(`checked`/`onCheckedChange`, `count`/`onIncrement`, `query`/`onQueryChange` 등)을 사용하는 것이 좋습니다.

![상태 호이스팅과 단방향 데이터 흐름](images/ch08-udf-hoisting.svg)

위 그림처럼 데이터와 이벤트가 오직 한 방향으로만 순환하는 구조를 **단방향 데이터 흐름(UDF)**이라고 합니다.

- **상태(State)는 아래로 흐릅니다**: State Holder(부모 Composable 또는 `ViewModel`)가 상태의 **단일 진실 공급원(Single Source of Truth, SSOT)** 역할을 하며, 현재 상태를 자식 Stateless Composable에 전달합니다.
- **이벤트(Event)는 위로 흐릅니다**: 사용자가 버튼을 누르거나 글자를 입력하면, 자식 Composable은 상태를 직접 수정하지 않고 콜백(`onClick`, `onValueChange` 등)을 호출해 부모에게 "이 이벤트가 일어났다"고 알립니다.

---

## 2. Stateful vs Stateless 리팩터링 예제

7장에서 작성한 카운터 예제를 상태 호이스팅 패턴으로 리팩터링해 보겠습니다.

### 2.1 리팩터링 전 (Stateful만 존재)

```kotlin
@Composable
fun CounterOnlyStateful() {
    var count by rememberSaveable { mutableIntStateOf(0) }

    Column {
        Text(text = "현재 값: $count")
        Button(onClick = { count++ }) {
            Text("증가")
        }
    }
}
```

이 Composable은 재사용성이 떨어집니다. 예를 들어 다른 화면에서 "초기값을 `10`으로 시작"하거나, "증가할 때마다 로그를 남기거나", "최대 `5`까지만 증가"하도록 바꾸려면 함수 내부를 직접 고쳐야 합니다.

### 2.2 리팩터링 후 (Stateful 래퍼 + Stateless 본체)

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.OutlinedButton
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp

// Stateful: 상태를 소유하고 Stateless 버전에 전달
@Composable
fun CounterScreen(modifier: Modifier = Modifier) {
    var count by rememberSaveable { mutableIntStateOf(0) }

    CounterContent(
        count = count,
        onIncrement = { count++ },
        onReset = { count = 0 },
        modifier = modifier
    )
}

// Stateless: 상태를 소유하지 않고, 전달받은 값과 이벤트만 사용
@Composable
fun CounterContent(
    count: Int,
    onIncrement: () -> Unit,
    onReset: () -> Unit,
    modifier: Modifier = Modifier
) {
    Column(
        modifier = modifier.padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Text(text = "현재 값: $count")
        Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
            Button(onClick = onIncrement) {
                Text("증가")
            }
            OutlinedButton(
                onClick = onReset,
                enabled = count > 0
            ) {
                Text("초기화")
            }
        }
    }
}

@Preview(showBackground = true)
@Composable
fun CounterContentPreview() {
    CounterContent(
        count = 5,
        onIncrement = {},
        onReset = {}
    )
}
```

이 구조가 주는 장점은 매우 큽니다.

| 장점 | 설명 |
| --- | --- |
| **단일 진실 공급원(SSOT)** | 상태를 소유하는 곳이 단 한 곳이므로, 여러 위젯 간 값이 어긋나는 버그가 줄어듭니다. |
| **재사용성** | `CounterContent`는 어떤 상태 소스와도 결합할 수 있습니다(`remember`, `ViewModel`, 테스트용 더미 값 등). |
| **테스트와 프리뷰 용이성** | `@Preview`나 UI 테스트에서 원하는 값(`count = 5`)을 바로 넣어 렌더링을 검증할 수 있습니다. |
| **예측 가능성** | 상태 변경 로직이 부모 한곳에 모여 있어 디버깅과 유지보수가 쉬워집니다. |

---

## 3. 상태를 얼마나 높이 끌어올려야 할까?

상태를 무조건 화면 최상단이나 `ViewModel`까지 올릴 필요는 없습니다. 공식 가이드라인이 제시하는 **세 가지 규칙**을 따르세요.

1. **해당 상태를 읽는 모든 Composable의 가장 낮은 공통 조상(Lowest Common Ancestor)**까지 끌어올립니다.
2. **해당 상태를 변경할 수 있는 가장 높은 위치**까지 끌어올립니다.
3. **두 상태가 같은 이벤트에 반응해 함께 변해야 한다면**, 둘을 같은 곳으로 끌어올립니다.

### 예제: 여러 자식이 상태를 공유하는 경우

검색창(`SearchBar`)과 검색 결과 목록(`ResultList`)은 모두 `query` 상태를 필요로 합니다. 이때 `query`는 두 자식의 가장 낮은 공통 조상인 `SearchScreen`으로 호이스팅해야 합니다.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

@Composable
fun SearchScreen(allItems: List<String>) {
    var query by rememberSaveable { mutableStateOf("") }
    val filteredItems = allItems.filter { it.contains(query, ignoreCase = true) }

    Column(
        modifier = Modifier.padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        SearchBar(
            query = query,
            onQueryChange = { query = it }
        )
        SearchResultSummary(
            query = query,
            resultCount = filteredItems.size
        )
        filteredItems.forEach { item ->
            Text(text = "• $item")
        }
    }
}

@Composable
fun SearchBar(
    query: String,
    onQueryChange: (String) -> Unit,
    modifier: Modifier = Modifier
) {
    OutlinedTextField(
        value = query,
        onValueChange = onQueryChange,
        label = { Text("검색어 입력") },
        singleLine = true,
        modifier = modifier.fillMaxWidth()
    )
}

@Composable
fun SearchResultSummary(query: String, resultCount: Int) {
    val message = if (query.isBlank()) {
        "전체 ${resultCount}개 항목"
    } else {
        "'$query' 검색 결과: ${resultCount}건"
    }
    Text(text = message)
}
```

`SearchBar`는 `query`를 직접 소유하지 않고 받아서 보여 주기만 합니다. 사용자가 글자를 입력하면 `onQueryChange`가 호출되고, `SearchScreen`이 `query`를 갱신하면 `SearchBar`와 `SearchResultSummary`, 그리고 필터링된 목록이 모두 한 번에 일관되게 업데이트됩니다.

---

## 4. `TextField`와 제어된 컴포넌트(Controlled Component)

Compose의 `TextField` / `OutlinedTextField`는 XML의 `EditText`와 달리 **내부에 문자열 상태를 직접 들고 있지 않습니다**. `value`와 `onValueChange`를 반드시 넘겨야 글자가 입력되는 **대표적인 상태 호이스팅 컴포넌트**입니다.

이 덕분에 입력값을 가로채서 **가공하거나 검증**하기가 매우 쉽습니다.

```kotlin
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable

@Composable
fun DigitOnlyTextField(
    value: String,
    onValueChange: (String) -> Unit,
    maxLength: Int = 6
) {
    OutlinedTextField(
        value = value,
        onValueChange = { input ->
            // 숫자인지 검사하고 최대 길이 이내일 때만 부모 상태 갱신을 요청
            if (input.length <= maxLength && input.all { it.isDigit() }) {
                onValueChange(input)
            }
        },
        label = { Text("인증번호 6자리") },
        singleLine = true
    )
}
```

---

## 5. 상태가 많아질 때: `data class`와 State Holder

화면 하나에 상태 변수가 5~10개로 늘어나면 파라미터로 `value1`, `onValue1Change`, `value2`, `onValue2Change`를 하나씩 넘기기 번거로워집니다. 이때는 **관련 상태를 불변 `data class` 하나로 묶어** 전달하면 API가 깔끔해집니다.

```kotlin
import androidx.compose.runtime.Immutable

@Immutable
data class LoginUiState(
    val email: String = "",
    val password: String = "",
    val isLoading: Boolean = false,
    val errorMessage: String? = null
) {
    val isSubmitEnabled: Boolean
        get() = email.contains("@") && password.length >= 6 && !isLoading
}
```

UI 로직이 복잡해지면 일반 Kotlin 클래스로 **Plain State Holder**(예: `remember { MyScreenState(...) }`)를 만들거나, 비즈니스 로직·네트워크·DB와 결합되는 화면 수준 상태라면 15장에서 다룰 **`ViewModel` + `StateFlow`**로 끌어올립니다.

| 상태의 성격 | 권장 위치 |
| --- | --- |
| 순수 UI 요소의 내부 상태 (예: 섹션 펼침/접힘, 툴팁 표시) | Composable 내부 (`remember` / `rememberSaveable`) |
| 여러 UI 요소가 공유하는 복잡한 UI 로직 | Plain State Holder 클래스 |
| 화면 데이터 및 비즈니스 로직 (API, DB, 유효성 검사) | `ViewModel` + `StateFlow` (15장) |

---

## 6. 흔한 안티패턴과 주의점

1. **양방향으로 상태를 중복 저장하지 않기**: 부모가 `query`를 내려줬는데 자식이 또 `var localQuery by remember { mutableStateOf(query) }`로 복사해 쓰면 두 값이 어긋납니다. 꼭 필요한 경우가 아니라면 단일 진실 공급원을 유지하세요.
2. **가변 `MutableState` 자체를 파라미터로 넘기지 않기**: `fun Child(state: MutableState<String>)`처럼 넘기면 자식이 부모 모르게 상태를 변경할 수 있어 UDF가 깨집니다. 대신 `value: String`과 `onValueChange: (String) -> Unit`으로 분리해 전달하세요.
3. **Composable 안의 상태를 너무 일찍 전역화하지 않기**: 펼침/접힘 애니메이션 상태나 스크롤 위치 같은 순수 UI 상태를 무조건 `ViewModel`로 옮기면 오히려 코드만 복잡해집니다.

---

## 요약

- **상태 호이스팅**은 Composable 내부 상태를 호출자로 끌어올려 **`value: T`**와 **`onValueChange: (T) -> Unit`** 파라미터로 받는 패턴입니다.
- **단방향 데이터 흐름(UDF)**에서는 **상태가 아래로** 흐르고, **이벤트가 위로** 흐릅니다.
- Stateful Composable(상태 소유)과 Stateless Composable(UI 표현)을 분리하면 재사용성, 테스트 용이성, `@Preview` 활용도가 크게 높아집니다.
- 상태는 **가장 낮은 공통 조상**, 그리고 **변경 가능한 가장 높은 위치**까지만 끌어올리면 충분합니다.
- 상태 변수가 많아지면 불변 **`data class`**로 묶고, `MutableState<T>` 자체를 자식에 넘기지 않도록 주의하세요.

---

## 연습문제

1. 상태 호이스팅과 단방향 데이터 흐름(UDF)의 개념을 각각 한 문장으로 정의하고, 두 개념이 서로 어떻게 연결되는지 설명해 보세요.
2. 내부에 `var isChecked by remember { mutableStateOf(false) }`를 가진 `FavoriteToggleButton`을 Stateful 래퍼와 Stateless 본체로 리팩터링하고, `@Preview`에서 `isChecked = true` 상태를 미리 보는 코드를 작성해 보세요.
3. `FilterChipsRow`와 `ItemCountLabel`이 공통으로 `selectedCategory: String` 상태를 사용해야 합니다. 두 컴포넌트를 담는 `CatalogScreen`을 UDF 패턴으로 구현해 보세요.
4. `OutlinedTextField`를 감싸서 영문 대문자와 숫자만 최대 10자까지 입력되는 `ProductCodeInput` Stateless Composable을 만들어 보세요.
5. `fun Child(count: MutableState<Int>)`가 왜 안티패턴인지 설명하고, 이를 올바른 Compose 시그니처로 고쳐 보세요.

---

📖 [◀ 이전: 7장. 상태(State), remember와 리컴포지션](ch07-상태와remember.md) | [목차](00-목차.md) | [다음: 9장. 부수 효과(LaunchedEffect, DisposableEffect) ▶](ch09-부수효과.md)
