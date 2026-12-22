# 15장. ViewModel과 StateFlow 아키텍처

📖 [◀ 이전: 14장. Material 3 테마와 다크 모드](ch14-Material3테마와다크모드.md) | [목차](00-목차.md) | [다음: 16장. 비동기 네트워킹과 Room 로컬 저장 ▶](ch16-네트워킹과Room.md)

---

7장과 8장에서 다룬 `remember`와 상태 호이스팅은 작은 화면이나 일시적인 UI 상태(예: 드롭다운 펼침 여부)를 다루기에는 매우 간편합니다. 하지만 기기를 **가로로 회전**하거나 다크 모드를 전환하면 Android는 Activity를 재생성하므로 `remember`에 담긴 데이터는 사라집니다. 또한 네트워크 요청, 데이터베이스 조회, 입력 검증 같은 **비즈니스 로직**까지 Composable 함수 안에 섞여 있으면 코드가 빠르게 복잡해지고 테스트하기도 어려워집니다.

이 장에서는 실무 Android 앱의 표준 패턴인 **`ViewModel` + `StateFlow` 아키텍처**를 살펴봅니다. 단방향 데이터 흐름(UDF)을 앱 계층으로 확장해 화면 회전에도 안전하고, 생명주기를 존중하며, 테스트하기 쉬운 화면 구조를 만들어 봅시다.

---

## 1. `ViewModel`과 `StateFlow`의 전체 구조

화면 상태를 관리하는 책임은 `ViewModel`이 맡고, 데이터를 가져오는 책임은 Repository(Room/Retrofit 등)가 맡으며, 화면에 그리는 책임은 Compose Screen이 맡습니다.

![ViewModel과 StateFlow 아키텍처](images/ch15-viewmodel-stateflow.svg)

이 구조는 다음과 같은 장점을 제공합니다.

1. **구성 변경 생존**: 화면 회전으로 Activity가 재생성되어도 `ViewModel` 인스턴스와 내부 `StateFlow` 값은 메모리에 그대로 유지됩니다.
2. **단방향 데이터 흐름(UDF)**: 상태는 `Repository → ViewModel → Compose Screen` 한 방향으로 흐르고, 사용자 이벤트는 `Compose Screen → ViewModel` 메서드로 전달됩니다.
3. **생명주기 안전성**: `collectAsStateWithLifecycle()`을 사용하면 앱이 백그라운드로 내려갔을 때 불필요한 UI 업데이트와 리소스 낭비를 자동으로 멈춥니다.
4. **테스트 용이성**: Compose UI 없이도 일반 단위 테스트로 `ViewModel`의 상태 변화를 검증할 수 있습니다.

---

## 2. `UiState` 모델링: `data class` vs `sealed interface`

화면을 그리는 데 필요한 모든 데이터는 하나의 불변(immutable) 객체인 `UiState`로 묶는 것이 좋습니다. 상태가 서로 동시에 존재할 수 있는지 여부에 따라 `data class` 또는 `sealed interface`를 선택합니다.

### `sealed interface`: 상호 배타적인 화면 상태

로딩 중, 성공, 실패 화면이 **동시에 나타날 수 없는** 단순한 화면에는 `sealed interface`가 매우 깔끔합니다.

```kotlin
sealed interface ArticleUiState {
    data object Loading : ArticleUiState
    data class Success(val articles: List<Article>) : ArticleUiState
    data class Error(val message: String) : ArticleUiState
}
```

### `data class`: 복합적인 화면 상태

목록이 이미 보이는 상태에서 상단에 검색어, 새로고침 스피너, 오류 메시지를 **함께** 표현해야 하는 실무 화면에는 `data class`가 유리합니다.

```kotlin
data class TodoItem(
    val id: Long,
    val title: String,
    val isDone: Boolean = false
)

data class TodoUiState(
    val items: List<TodoItem> = emptyList(),
    val inputText: String = "",
    val isLoading: Boolean = false,
    val errorMessage: String? = null
)
```

---

## 3. `MutableStateFlow` 캡슐화와 안전한 상태 갱신

`ViewModel` 내부에서는 상태를 변경할 수 있는 `MutableStateFlow`를 `private`으로 숨기고, 외부(Compose UI)에는 읽기 전용인 `StateFlow`만 공개합니다.

```kotlin
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch

class TodoViewModel : ViewModel() {

    private val _uiState = MutableStateFlow(TodoUiState())
    val uiState: StateFlow<TodoUiState> = _uiState.asStateFlow()

    init {
        loadInitialTodos()
    }

    private fun loadInitialTodos() {
        viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true, errorMessage = null) }
            delay(400) // 실제 앱에서는 Repository 호출
            val initial = listOf(
                TodoItem(id = 1L, title = "ViewModel 개념 정리"),
                TodoItem(id = 2L, title = "StateFlow 실습 예제 작성")
            )
            _uiState.update { it.copy(items = initial, isLoading = false) }
        }
    }

    fun onInputChanged(newText: String) {
        _uiState.update { it.copy(inputText = newText) }
    }

    fun addTodo() {
        val trimmed = _uiState.value.inputText.trim()
        if (trimmed.isEmpty()) {
            _uiState.update { it.copy(errorMessage = "할 일을 입력해 주세요.") }
            return
        }
        val newItem = TodoItem(
            id = System.currentTimeMillis(),
            title = trimmed
        )
        _uiState.update { state ->
            state.copy(
                items = state.items + newItem,
                inputText = "",
                errorMessage = null
            )
        }
    }

    fun toggleDone(id: Long) {
        _uiState.update { state ->
            state.copy(
                items = state.items.map { item ->
                    if (item.id == id) item.copy(isDone = !item.isDone) else item
                }
            )
        }
    }

    fun clearError() {
        _uiState.update { it.copy(errorMessage = null) }
    }
}
```

### 왜 `_uiState.value = _uiState.value.copy(...)` 대신 `update { }`를 쓸까요?

여러 코루틴이 동시에 상태를 갱신할 때 `_uiState.value = _uiState.value.copy(...)`는 읽기와 쓰기 사이에 다른 스레드의 변경을 덮어쓸(경쟁 상태, Race Condition) 수 있습니다. 반면 `_uiState.update { current -> current.copy(...) }`는 **원자적(atomic) 비교·교환**으로 안전하게 상태를 갱신합니다.

---

## 4. 생명주기 안전하게 구독하기: `collectAsStateWithLifecycle()`

Compose에서 `StateFlow`를 구독하는 함수는 두 가지가 있습니다.

| 함수 | 백그라운드 동작 | 권장 여부 |
| --- | --- | --- |
| `collectAsState()` | UI가 보이지 않아도 계속 수집 | 단순 멀티플랫폼/특수 상황 |
| `collectAsStateWithLifecycle()` | `Lifecycle.State.STARTED` 미만에서 수집 자동 중단 | **Android Compose 기본 권장** |

Gradle 의존성에 `lifecycle-runtime-compose`와 `lifecycle-viewmodel-compose`를 추가한 뒤 화면에 연결합니다.

```kotlin
dependencies {
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.8.7")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.8.7")
}
```

---

## 5. Stateful Route와 Stateless Screen 분리하기

실무에서는 `ViewModel`을 직접 받는 최상위 **Route(Stateful)** Composable과, 순수 데이터와 콜백만 받는 **Screen(Stateless)** Composable을 분리합니다. 이렇게 하면 `@Preview`와 UI 테스트에서 `ViewModel`이나 네트워크를 준비하지 않고도 원하는 `TodoUiState`를 곧바로 주입할 수 있습니다.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.Button
import androidx.compose.material3.Checkbox
import androidx.compose.material3.LinearProgressIndicator
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.style.TextDecoration
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import androidx.lifecycle.viewmodel.compose.viewModel

@Composable
fun TodoRoute(
    viewModel: TodoViewModel = viewModel()
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    TodoScreen(
        uiState = uiState,
        onInputChanged = viewModel::onInputChanged,
        onAddClick = viewModel::addTodo,
        onToggleDone = viewModel::toggleDone
    )
}

@Composable
fun TodoScreen(
    uiState: TodoUiState,
    onInputChanged: (String) -> Unit,
    onAddClick: () -> Unit,
    onToggleDone: (Long) -> Unit,
    modifier: Modifier = Modifier
) {
    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        if (uiState.isLoading) {
            LinearProgressIndicator(modifier = Modifier.fillMaxWidth())
        }

        Row(
            modifier = Modifier.fillMaxWidth(),
            verticalAlignment = Alignment.CenterVertically,
            horizontalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            OutlinedTextField(
                value = uiState.inputText,
                onValueChange = onInputChanged,
                label = { Text("새 할 일") },
                isError = uiState.errorMessage != null,
                supportingText = uiState.errorMessage?.let { msg -> { Text(msg) } },
                modifier = Modifier.weight(1f),
                singleLine = true
            )
            Button(onClick = onAddClick) {
                Text("추가")
            }
        }

        LazyColumn(verticalArrangement = Arrangement.spacedBy(4.dp)) {
            items(uiState.items, key = { it.id }) { item ->
                Row(
                    modifier = Modifier.fillMaxWidth(),
                    verticalAlignment = Alignment.CenterVertically
                ) {
                    Checkbox(
                        checked = item.isDone,
                        onCheckedChange = { onToggleDone(item.id) }
                    )
                    Text(
                        text = item.title,
                        style = MaterialTheme.typography.bodyLarge,
                        textDecoration = if (item.isDone) {
                            TextDecoration.LineThrough
                        } else {
                            TextDecoration.None
                        }
                    )
                }
            }
        }
    }
}

@Preview(showBackground = true)
@Composable
private fun TodoScreenPreview() {
    TodoScreen(
        uiState = TodoUiState(
            items = listOf(
                TodoItem(1L, "장보기", isDone = true),
                TodoItem(2L, "Compose 복습하기", isDone = false)
            )
        ),
        onInputChanged = {},
        onAddClick = {},
        onToggleDone = {}
    )
}
```

---

## 6. Repository의 `Flow`를 `StateFlow`로 변환하기

16장에서 다룰 Room이나 DataStore는 변경 사항을 `Flow<List<TodoItem>>` 형태로 방출합니다. 이때 `ViewModel`에서는 `stateIn()` 연산자로 Cold `Flow`를 Hot `StateFlow`로 변환합니다.

```kotlin
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.map
import kotlinx.coroutines.flow.stateIn

interface TodoRepository {
    fun observeTodos(): Flow<List<TodoItem>>
}

class TodoListViewModel(
    repository: TodoRepository
) : ViewModel() {

    val uiState: StateFlow<TodoUiState> = repository.observeTodos()
        .map { items -> TodoUiState(items = items, isLoading = false) }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(stopTimeoutMillis = 5_000),
            initialValue = TodoUiState(isLoading = true)
        )
}
```

> **팁**: `SharingStarted.WhileSubscribed(5_000)`은 화면을 회전하는 짧은 순간(5초 이내)에는 상위 `Flow`를 끊지 않고 유지하다가, 앱이 실제로 백그라운드로 이동해 구독자가 5초 이상 없을 때만 업스트림 수집을 중단해 배터리와 리소스를 아껴 줍니다.

---

## 7. 생성자 인자가 있는 `ViewModel`과 `Factory`

`TodoListViewModel(repository: TodoRepository)`처럼 생성자 파라미터가 있는 `ViewModel`은 기본 `viewModel()` 호출만으로 생성할 수 없습니다. Hilt 같은 의존성 주입(DI) 프레임워크를 쓰기 전 단계에서는 `viewModelFactory` DSL로 간단히 팩토리를 정의할 수 있습니다.

```kotlin
import androidx.lifecycle.ViewModelProvider
import androidx.lifecycle.viewmodel.initializer
import androidx.lifecycle.viewmodel.viewModelFactory

fun provideTodoListViewModelFactory(
    repository: TodoRepository
): ViewModelProvider.Factory = viewModelFactory {
    initializer {
        TodoListViewModel(repository = repository)
    }
}
```

이제 Route에서는 `viewModel(factory = provideTodoListViewModelFactory(repository))`처럼 전달해 사용할 수 있습니다. 앱 규모가 커지면 이러한 팩토리 보일러플레이트를 **Hilt**의 `@HiltViewModel`과 `hiltViewModel()`로 대체합니다.

---

## 8. 자주 하는 실수와 체크리스트

1. **`ViewModel`에 `Activity`나 `Context`를 저장하지 마세요**: `ViewModel`은 화면 회전 후에도 살아남으므로 이전 `Activity`를 참조하면 메모리 누수(Memory Leak)가 발생합니다.
2. **하위 Composable에 `ViewModel` 자체를 넘기지 마세요**: `TodoScreen`이나 개별 아이템 카드에는 필요한 데이터(`uiState`, `item`)와 이벤트 람다만 넘겨야 재사용성과 프리뷰 작성이 유지됩니다.
3. **일회성 스낵바·메시지는 상태로 소비(consume)하세요**: `errorMessage: String?`을 `UiState`에 두고 스낵바를 표시한 직후 `clearError()`를 호출하면, 화면을 회전해도 같은 스낵바가 반복해서 뜨지 않습니다.
4. **지나치게 많은 `StateFlow`로 쪼개기보다 `UiState`로 묶으세요**: 서로 밀접하게 관련된 값은 하나의 `UiState`로 관리해야 화면이 일관성 없는 중간 상태로 그려지는 것을 막을 수 있습니다.

---

## 요약

- `ViewModel`은 화면 회전 같은 구성 변경에도 상태를 유지하며 비즈니스 로직을 Compose UI로부터 분리합니다.
- `MutableStateFlow`는 `private`으로 숨기고 읽기 전용 `StateFlow`만 공개하며, 갱신할 때는 경쟁 상태에 안전한 `_uiState.update { }`를 사용합니다.
- Android Compose에서는 생명주기 안전하게 수집을 중단·재개하는 `collectAsStateWithLifecycle()`을 기본으로 사용합니다.
- `Route`(Stateful)와 `Screen`(Stateless)을 분리하면 `@Preview`와 UI 테스트가 쉬워집니다.
- Repository의 `Flow`는 `stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), ...)`로 `StateFlow`로 변환해 노출합니다.

---

## 연습문제

1. `TodoViewModel`에 할 일을 삭제하는 `deleteTodo(id: Long)` 함수와 완료된 항목만 모두 지우는 `clearCompleted()` 함수를 추가해 보세요.
2. `TodoUiState`에 `filter: TodoFilter` (`ALL`, `ACTIVE`, `DONE`) 상태를 추가하고, 필터 칩을 눌러 목록을 걸러 보도록 구현해 보세요.
3. `TodoRoute`와 `TodoScreen`에 `SnackbarHost`를 추가하고, `errorMessage`가 `null`이 아닐 때 스낵바를 띄운 뒤 `viewModel.clearError()`를 호출해 보세요.
4. `sealed interface`와 `data class`로 화면 상태를 표현할 때 각각 어떤 장단점이 있는지, 현재 프로젝트의 검색 화면을 예로 들어 정리해 보세요.
5. `TodoViewModel`을 대상으로 `addTodo()`와 `toggleDone()`이 예상대로 `uiState`를 갱신하는지 확인하는 JUnit 단위 테스트를 작성해 보세요.

---

📖 [◀ 이전: 14장. Material 3 테마와 다크 모드](ch14-Material3테마와다크모드.md) | [목차](00-목차.md) | [다음: 16장. 비동기 네트워킹과 Room 로컬 저장 ▶](ch16-네트워킹과Room.md)
