# 7장. 상태(State), remember와 리컴포지션

📖 [◀ 이전: 6장. 텍스트, 이미지, 버튼과 Material 3 기초](ch06-텍스트이미지버튼과Material3.md) | [목차](00-목차.md) | [다음: 8장. 상태 호이스팅과 단방향 데이터 흐름(UDF) ▶](ch08-상태호이스팅과UDF.md)

---

지금까지 만든 UI는 모두 고정된 값을 화면에 그리는 정적인 화면이었습니다. 실제 앱에서는 사용자가 버튼을 누르면 숫자가 올라가고, 입력창에 글자를 치면 즉시 텍스트가 바뀌며, 스위치를 켜고 끌 때 화면이 반응해야 합니다.

Jetpack Compose는 **선언적 UI**입니다. "UI 위젯을 찾아 `textView.text = ...`로 직접 수정"하지 않고, **상태(State)를 변경하면 Compose가 해당 상태를 읽는 Composable을 자동으로 다시 실행(리컴포지션, Recomposition)**하여 화면을 갱신합니다. 이 장에서는 Compose 상태 시스템의 핵심인 `State` / `MutableState`, `remember`, `rememberSaveable`, `derivedStateOf`, 그리고 리컴포지션이 언제·어떻게 일어나는지를 차근차근 살펴봅니다.

---

## 1. 일반 지역 변수로는 화면이 바뀌지 않는 이유

먼저 흔히 겪는 실패 예제부터 보겠습니다.

```kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable

@Composable
fun BrokenCounter() {
    var count = 0 // 일반 지역 변수

    Column {
        Text(text = "현재 값: $count")
        Button(onClick = { count++ }) {
            Text("증가")
        }
    }
}
```

이 코드에서 버튼을 아무리 눌러도 화면의 숫자는 계속 `0`입니다. 이유는 두 가지입니다.

1. **변경 감지 불가**: `count`는 평범한 Kotlin `Int` 변수이므로, 값이 바뀌어도 Compose 런타임은 그 사실을 알 수 없어 리컴포지션을 예약하지 않습니다.
2. **값 초기화**: 설령 다른 이유로 `BrokenCounter()`가 다시 실행되더라도, 함수 첫 줄의 `var count = 0`이 다시 실행되면서 값이 `0`으로 초기화됩니다.

이 두 가지 문제를 해결하기 위해 Compose는 **`MutableState`**와 **`remember`**를 제공합니다.

---

## 2. `MutableState`와 `remember`의 동작 원리

### 2.1 `mutableStateOf`로 관찰 가능한 상태 만들기

`mutableStateOf(초깃값)`은 Compose 런타임이 읽기/쓰기를 추적할 수 있는 `MutableState<T>` 객체를 생성합니다.

```kotlin
interface State<out T> {
    val value: T
}

interface MutableState<T> : State<T> {
    override var value: T
}
```

- 어떤 Composable이 실행되는 동안 `state.value`를 **읽으면**, Compose는 그 Composable을 해당 상태의 구독자로 자동 등록합니다.
- 이후 `state.value`에 **다른 값이 쓰이면**, Compose는 이 상태를 읽었던 범위(Scope)만 골라 **리컴포지션**을 예약합니다.

### 2.2 `remember`로 리컴포지션 간 값 유지하기

`remember { ... }`는 최초 컴포지션(Initial Composition) 때만 람다를 실행해 결과를 메모리에 저장하고, 이후 리컴포지션 때는 람다를 다시 실행하지 않고 **저장된 값을 그대로 반환**합니다.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

@Composable
fun WorkingCounter() {
    var count by remember { mutableIntStateOf(0) }

    Column(
        modifier = Modifier.padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Text(text = "현재 값: $count")
        Button(onClick = { count++ }) {
            Text("증가")
        }
    }
}
```

### 2.3 상태를 선언하는 세 가지 문법

Jetpack Compose에서 `remember`와 `mutableStateOf`를 조합하는 방식은 세 가지가 있습니다.

```kotlin
// 1. MutableState 객체 그대로 사용
val countState = remember { mutableStateOf(0) }
// 읽기: countState.value, 쓰기: countState.value++

// 2. 위임(by) 키워드 사용 (가장 널리 쓰임)
var count by remember { mutableStateOf(0) }
// 읽기: count, 쓰기: count++
// 주의: import androidx.compose.runtime.getValue / setValue 필요

// 3. 구조 분해(Destructuring) 사용
val (countValue, setCount) = remember { mutableStateOf(0) }
// 읽기: countValue, 쓰기: setCount(countValue + 1)
```

> **참고**: `Int`, `Long`, `Float`, `Double` 같은 기본형(Primitive)을 상태로 다룰 때는 `mutableStateOf(0)` 대신 **`mutableIntStateOf(0)`**, `mutableLongStateOf()`, `mutableFloatStateOf()`, `mutableDoubleStateOf()`를 사용하면 박싱(Boxing) 오버헤드를 줄일 수 있습니다.

---

## 3. `remember`의 키(Key) 파라미터

`remember(key1, key2) { ... }`처럼 키를 전달하면, 리컴포지션 시 **키 값이 이전과 달라졌을 때만** 람다를 다시 실행해 값을 새로 계산합니다.

```kotlin
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.remember

@Composable
fun GreetingHeader(firstName: String, lastName: String) {
    val fullName = remember(firstName, lastName) {
        "$lastName $firstName"
    }
    Text(text = "안녕하세요, ${fullName}님")
}
```

무거운 계산 결과(예: 정규식 컴파일, 문자열 파싱, 색상 계산)를 캐싱할 때 매우 유용합니다. 키를 아예 주지 않으면 Composable이 컴포지션 트리에서 완전히 제거될 때까지 처음 계산된 값이 계속 유지됩니다.

---

## 4. `rememberSaveable`: 화면 회전에도 상태 지키기

`remember`는 리컴포지션 동안에는 값을 유지하지만, **화면 회전(Configuration Change)**이나 다크 모드 전환, 시스템에 의한 프로세스 재생성이 일어나면 Activity가 새로 생성되면서 값이 초기화됩니다.

이때 **`rememberSaveable`**을 사용하면 Android의 `Bundle`에 상태를 자동 저장·복원하여 화면이 회전해도 값이 그대로 남습니다.

| 구분 | 리컴포지션 | 화면 회전 / 구성 변경 | 프로세스 재생성 |
| --- | --- | --- | --- |
| 일반 변수 | 초기화됨 | 초기화됨 | 초기화됨 |
| `remember` | **유지됨** | 초기화됨 | 초기화됨 |
| `rememberSaveable` | **유지됨** | **유지됨** | **유지됨** |

```kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

@Composable
fun RotationSafeCounter() {
    var count by rememberSaveable { mutableIntStateOf(0) }

    Column(modifier = Modifier.padding(16.dp)) {
        Text(text = "회전해도 유지되는 값: $count")
        Button(onClick = { count++ }) {
            Text("카운트 +1")
        }
    }
}
```

기본 타입(`Int`, `String`, `Boolean` 등)과 `Parcelable` 객체는 별도 설정 없이 `rememberSaveable`에 저장됩니다. `Parcelable`이 아닌 사용자 정의 클래스는 `mapSaver`나 `listSaver`를 직접 정의해 전달하면 됩니다.

```kotlin
import android.os.Parcelable
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.listSaver
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue

data class City(val name: String, val country: String)

val CitySaver = listSaver<City, String>(
    save = { listOf(it.name, it.country) },
    restore = { City(name = it[0], country = it[1]) }
)

@Composable
fun CitySelector() {
    var selectedCity by rememberSaveable(stateSaver = CitySaver) {
        mutableStateOf(City("서울", "대한민국"))
    }
    // ...
}
```

> **참고**: `rememberSaveable`은 `Bundle` 기반이므로 용량이 큰 목록이나 비트맵, DB 데이터는 절대 여기에 담지 마세요. 화면의 작은 UI 상태(검색어, 선택된 탭, 카운터 등)만 저장하고, 도메인 데이터는 15장의 `ViewModel`에서 관리합니다.

---

## 5. `derivedStateOf`: 불필요한 리컴포지션 줄이기

어떤 상태가 **자주 변하지만**, UI가 실제로 필요로 하는 **파생 결과(Boolean, 요약 값 등)는 가끔만 변할 때** `derivedStateOf`를 사용합니다. 대표적인 예가 스크롤 위치에 따라 "맨 위로 이동" 버튼을 보여 줄지 말지 결정하는 경우입니다.

```kotlin
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.lazy.rememberLazyListState
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.derivedStateOf
import androidx.compose.runtime.getValue
import androidx.compose.runtime.remember
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier

@Composable
fun ScrollableWithTopButton(items: List<String>) {
    val listState = rememberLazyListState()

    // listState.firstVisibleItemIndex는 스크롤마다 바뀌지만,
    // showButton은 0 <-> 1 이상 경계를 넘을 때만 변경됨!
    val showButton by remember {
        derivedStateOf {
            listState.firstVisibleItemIndex > 0
        }
    }

    Box(modifier = Modifier.fillMaxSize()) {
        LazyColumn(state = listState) {
            items(items) { item ->
                Text(text = item)
            }
        }
        if (showButton) {
            Button(
                onClick = { /* 상단 스크롤 */ },
                modifier = Modifier.align(Alignment.BottomCenter)
            ) {
                Text("맨 위로")
            }
        }
    }
}
```

만약 `val showButton = listState.firstVisibleItemIndex > 0`이라고 직접 썼다면, 사용자가 스크롤할 때마다 `ScrollableWithTopButton` 전체가 매 프레임 리컴포지션됩니다. `remember { derivedStateOf { ... } }`로 감싸면 결과 값이 `false` → `true` 또는 `true` → `false`로 **실제로 바뀔 때만** 리컴포지션이 발생합니다.

---

## 6. 컬렉션 상태와 불변성(Immutability) 주의사항

Compose의 `MutableState<List<T>>`를 사용할 때 매우 자주 하는 실수가 있습니다. `MutableList`를 넣고 `.add()`로 내부만 변경하면 **리스트 객체의 참조 주소가 바뀌지 않기 때문에 Compose가 변경을 감지하지 못합니다**.

```kotlin
// 잘못된 예: 같은 리스트 참조를 수정하므로 리컴포지션이 안 일어날 수 있음
val items = remember { mutableStateOf(mutableListOf("사과")) }
// items.value.add("바나나") // 변경 감지 실패!

// 올바른 예 1: 불변 List를 교체
var immutableItems by remember { mutableStateOf(listOf("사과")) }
immutableItems = immutableItems + "바나나" // 새 리스트 참조 → 리컴포지션 발생!

// 올바른 예 2: Compose 전용 관찰 가능 리스트 사용
val observableItems = remember { mutableStateListOf("사과") }
observableItems.add("바나나") // 추가·삭제를 Compose가 즉시 감지!
```

실무에서는 **불변 컬렉션(`List`, `Set`, `Map`)과 `data class`의 `.copy()`**를 조합해 상태를 교체하는 방식이 예측 가능하고 스레드 안전성도 높아 가장 권장됩니다.

---

## 7. 리컴포지션이 일어나는 핵심 규칙

상태를 다룰 때 다음 세 가지 원칙을 항상 기억하세요.

1. **Composable 함수는 어떤 순서로든, 심지어 병렬로 실행될 수 있습니다.**
2. **상태가 바뀌지 않은 Composable은 건너뛰기(Skipping)됩니다.** 이를 위해 가능한 한 상태를 **실제로 읽는 가장 작은 범위**에서 읽는 것이 유리합니다.
3. **Composable 함수 본문에서 직접 부수 효과(네트워크 호출, DB 쓰기, 전역 변수 수정)를 수행하지 마세요.** 부수 효과는 9장에서 다룰 `LaunchedEffect`, `DisposableEffect` 등으로 안전하게 격리해야 합니다.

---

## 요약

- 일반 지역 변수는 리컴포지션 시 초기화되고 변경이 감지되지 않으므로, UI 상태는 반드시 **`mutableStateOf`**로 감싸고 **`remember`**로 저장합니다.
- 기본형 상태에는 `mutableIntStateOf`, `mutableFloatStateOf` 등을 사용해 박싱 비용을 줄일 수 있습니다.
- 화면 회전이나 구성 변경 후에도 유지해야 하는 작은 UI 상태에는 **`rememberSaveable`**을 사용합니다.
- 입력 상태는 자주 변하지만 계산 결과는 가끔만 변하는 경우 **`remember { derivedStateOf { ... } }`**로 불필요한 리컴포지션을 방지합니다.
- 컬렉션 상태를 다룰 때는 가변 리스트를 직접 수정하지 말고, **불변 `List`를 교체**하거나 **`mutableStateListOf`**를 사용해야 변경이 감지됩니다.

---

## 연습문제

1. `var count = 0`을 사용한 `BrokenCounter`가 버튼을 눌러도 숫자가 바뀌지 않는 이유를 **두 가지**로 나누어 설명해 보세요.
2. `remember`와 `rememberSaveable`의 차이를 설명하고, 각각 어떤 상황에서 사용하는 것이 적절한지 예시를 2개씩 들어 보세요.
3. `remember { mutableStateOf(0) }`의 값을 읽고 쓰는 세 가지 문법(`value`, `by`, 구조 분해)으로 각각 카운터 버튼 코드를 작성해 보세요.
4. 입력된 텍스트 길이가 5자 이상일 때만 "제출" 버튼이 활성화되는 `NameInputForm`을 만들고, `derivedStateOf`가 적합한지 여부를 생각해 보세요.
5. `remember { mutableStateOf(mutableListOf<String>()) }` 대신 `mutableStateOf(listOf<String>())` 또는 `mutableStateListOf<String>()`을 사용해야 하는 이유를 설명하고, 항목을 추가하는 올바른 코드를 작성해 보세요.

---

📖 [◀ 이전: 6장. 텍스트, 이미지, 버튼과 Material 3 기초](ch06-텍스트이미지버튼과Material3.md) | [목차](00-목차.md) | [다음: 8장. 상태 호이스팅과 단방향 데이터 흐름(UDF) ▶](ch08-상태호이스팅과UDF.md)
