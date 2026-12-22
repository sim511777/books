# 10장. LazyColumn, LazyRow와 LazyGrid

📖 [◀ 이전: 9장. 부수 효과(LaunchedEffect, DisposableEffect)](ch09-부수효과.md) | [목차](00-목차.md) | [다음: 11장. Navigation Compose와 화면 전환 ▶](ch11-NavigationCompose.md)

---

모바일 앱에서 가장 흔하게 만나는 UI는 수십 개에서 수만 개에 이르는 **스크롤 가능한 목록과 격자(Grid)**입니다. Android View 시스템에서는 이를 위해 `RecyclerView`, `Adapter`, `ViewHolder`, `DiffUtil` 같은 상당한 양의 보일러플레이트 코드를 작성해야 했습니다. Jetpack Compose는 이 모든 과정을 훨씬 간결하고 선언적인 **Lazy 레이아웃(`LazyColumn`, `LazyRow`, `LazyVerticalGrid`, `LazyHorizontalGrid`)**으로 대체합니다.

이 장에서는 일반 `Column` 스크롤과 Lazy 레이아웃의 차이를 이해하고, `key`와 `contentType`을 이용한 성능 최적화, 스크롤 상태 제어, 섹션 헤더(`stickyHeader`), 그리드 배치, 그리고 아이템 애니메이션까지 실무에 필요한 패턴을 단계별로 익힙니다.

---

## 10.1 왜 `Column` 대신 Lazy 레이아웃을 사용할까요?

`Column`에 `Modifier.verticalScroll(rememberScrollState())`를 붙여도 스크롤은 가능합니다. 하지만 `Column`은 **화면에 보이지 않는 1,000번째 항목까지 처음부터 모두 Compose하고 배치**합니다. 항목이 10~20개 이하인 설정 화면이나 입력 폼에는 괜찮지만, 데이터가 많아지면 첫 렌더링이 느려지고 메모리를 과도하게 소비합니다.

반면 `LazyColumn`과 `LazyRow`는 **현재 화면(Viewport)에 실제로 보이는 항목만 Compose하고 배치**합니다. 사용자가 스크롤하여 화면 밖으로 벗어난 항목은 해제하고, 새로 들어오는 항목을 필요한 시점에만 생성합니다.

| 구분 | `Column` + `verticalScroll` | `LazyColumn` |
|---|---|---|
| 렌더링 범위 | 모든 자식을 즉시 Compose | 화면에 보이는 항목만 Compose |
| 적합한 데이터 크기 | 소규모(약 10~20개 이하) 고정 UI | 중·대규모 동적 목록(피드, 검색 결과, 채팅 등) |
| 섹션 고정 헤더 | 직접 구현 필요 | `stickyHeader` 기본 지원 |
| 스크롤 위치 API | 픽셀 단위(`ScrollState`) | 항목 인덱스 단위(`LazyListState`) |
| 아이템 애니메이션 | 개별 구현 필요 | `Modifier.animateItem()` 지원 |

---

## 10.2 `LazyColumn`과 `LazyRow` 기본 사용법

Lazy 레이아웃의 내부 블록은 일반 Composable이 아니라 `LazyListScope`라는 전용 DSL입니다. 여기서는 `item`, `items`, `itemsIndexed` 함수를 사용해 목록을 구성합니다.

```kotlin
data class MemoItem(
    val id: Long,
    val title: String,
    val category: String
)

@Composable
fun MemoListScreen(
    memos: List<MemoItem>,
    onMemoClick: (MemoItem) -> Unit
) {
    LazyColumn(
        modifier = Modifier.fillMaxSize(),
        // 콘텐츠 자체의 여백이므로 스크롤 시 콘텐츠가 화면 끝까지 자연스럽게 지나감
        contentPadding = PaddingValues(16.dp),
        // 항목 사이 간격을 일관되게 지정
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        item(key = "header") {
            Text(
                text = "전체 메모 (${memos.size}개)",
                style = MaterialTheme.typography.titleLarge,
                modifier = Modifier.padding(bottom = 4.dp)
            )
        }

        items(
            items = memos,
            key = { memo -> memo.id },
            contentType = { "memo_card" }
        ) { memo ->
            MemoCard(
                memo = memo,
                onClick = { onMemoClick(memo) }
            )
        }
    }
}

@Composable
private fun MemoCard(
    memo: MemoItem,
    onClick: () -> Unit
) {
    ElevatedCard(
        onClick = onClick,
        modifier = Modifier.fillMaxWidth()
    ) {
        Column(modifier = Modifier.padding(16.dp)) {
            Text(text = memo.category, style = MaterialTheme.typography.labelMedium)
            Spacer(modifier = Modifier.height(4.dp))
            Text(text = memo.title, style = MaterialTheme.typography.titleMedium)
        }
    }
}
```

### `contentPadding` vs `Modifier.padding()`

초보자가 자주 놓치는 디테일 중 하나입니다. `LazyColumn(modifier = Modifier.padding(16.dp))`처럼 외부 `Modifier`에 패딩을 주면 스크롤할 때 아이템이 화면 끝에서 16dp 안쪽의 보이지 않는 선에 잘려 보입니다. 반면 **`contentPadding = PaddingValues(16.dp)`**를 사용하면 초기 상태에서는 여백을 유지하면서도 스크롤 중에는 화면 가장자리까지 자연스럽게 이어집니다.

### 가로 스크롤 `LazyRow`

`LazyRow`는 `LazyColumn`과 API가 거의 같고 방향만 가로입니다. 카테고리 칩 목록이나 추천 콘텐츠 캐러셀에 자주 쓰입니다.

```kotlin
@Composable
fun CategoryFilterRow(
    categories: List<String>,
    selectedCategory: String,
    onSelect: (String) -> Unit
) {
    LazyRow(
        contentPadding = PaddingValues(horizontal = 16.dp),
        horizontalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        items(items = categories, key = { it }) { category ->
            FilterChip(
                selected = category == selectedCategory,
                onClick = { onSelect(category) },
                label = { Text(category) }
            )
        }
    }
}
```

---

## 10.3 `key`와 `contentType`이 중요한 이유

### `key`: 고유 식별자로 상태와 성능 지키기

기본적으로 `LazyColumn`은 **리스트의 위치(index)**를 기준으로 각 항목을 구분합니다. 만약 리스트 맨 앞에 새 항목이 추가되거나 정렬 순서가 바뀌면, 모든 항목의 인덱스가 밀리면서 화면의 모든 항목이 다시 리컴포지션되고 항목별 내부 `remember` 상태도 엉뚱한 데이터에 붙어 버립니다.

`key`에 변하지 않는 고유 ID(데이터베이스 PK 등)를 지정하면 Compose가 항목을 정확히 추적해:
- 실제로 변경된 항목만 리컴포지션합니다.
- 항목이 이동해도 각 항목의 내부 상태가 유지됩니다.
- `animateItem()` 애니메이션이 올바르게 동작합니다.

> **주의**: `key` 값은 **목록 전체에서 유일해야 하며 `Bundle`에 저장 가능한 타입**(`Int`, `Long`, `String` 등)이어야 합니다. 중복된 `key`를 반환하면 런타임에 `IllegalArgumentException`이 발생합니다.

### `contentType`: 서로 다른 레이아웃 재사용 최적화

채팅 화면이나 피드처럼 하나의 목록에 텍스트, 이미지, 광고 카드 등 여러 종류의 항목이 섞여 있다면 `contentType`을 지정하세요. Compose가 같은 타입의 컴포지션 슬롯을 우선적으로 재사용하므로 스크롤 프레임 드롭이 줄어듭니다.

```kotlin
sealed interface FeedRow {
    val id: String
    data class Banner(override val id: String, val message: String) : FeedRow
    data class Article(override val id: String, val title: String) : FeedRow
}

LazyColumn {
    items(
        items = rows,
        key = { it.id },
        contentType = { row ->
            when (row) {
                is FeedRow.Banner -> "banner"
                is FeedRow.Article -> "article"
            }
        }
    ) { row ->
        when (row) {
            is FeedRow.Banner -> BannerRow(row.message)
            is FeedRow.Article -> ArticleRow(row.title)
        }
    }
}
```

---

## 10.4 스크롤 상태 제어와 "맨 위로" 버튼

`rememberLazyListState()`를 사용하면 현재 스크롤 위치를 읽거나 코드로 원하는 항목까지 스크롤할 수 있습니다. 9장에서 배운 `derivedStateOf`와 `rememberCoroutineScope`를 함께 조합하는 패턴이 실무의 정석입니다.

```kotlin
@Composable
fun ScrollableMemoListWithFab(memos: List<MemoItem>) {
    val listState = rememberLazyListState()
    val coroutineScope = rememberCoroutineScope()

    // 스크롤이 첫 번째 항목을 벗어났을 때만 버튼 표시
    val showScrollToTop by remember {
        derivedStateOf { listState.firstVisibleItemIndex > 1 }
    }

    Scaffold(
        floatingActionButton = {
            if (showScrollToTop) {
                SmallFloatingActionButton(
                    onClick = {
                        coroutineScope.launch {
                            // 부드럽게 최상단(0번 인덱스)으로 스크롤
                            listState.animateScrollToItem(index = 0)
                        }
                    }
                ) {
                    Icon(Icons.Default.KeyboardArrowUp, contentDescription = "맨 위로")
                }
            }
        }
    ) { innerPadding ->
        LazyColumn(
            state = listState,
            contentPadding = PaddingValues(16.dp),
            verticalArrangement = Arrangement.spacedBy(8.dp),
            modifier = Modifier
                .fillMaxSize()
                .padding(innerPadding)
        ) {
            items(memos, key = { it.id }) { memo ->
                MemoCard(memo = memo, onClick = {})
            }
        }
    }
}
```

즉시 이동이 필요할 때는 `listState.scrollToItem(index)`를, 부드러운 애니메이션이 필요할 때는 `listState.animateScrollToItem(index)`를 사용합니다. 두 함수 모두 `suspend` 함수이므로 코루틴 스코프 안에서 호출해야 합니다.

---

## 10.5 `stickyHeader`로 섹션 헤더 고정하기

연락처 목록이나 날짜별 가계부처럼 그룹 헤더가 스크롤 중 상단에 고정되어야 할 때는 `stickyHeader`를 사용합니다.

```kotlin
@OptIn(ExperimentalFoundationApi::class)
@Composable
fun GroupedContactList(grouped: Map<Char, List<String>>) {
    LazyColumn(modifier = Modifier.fillMaxSize()) {
        grouped.forEach { (initial, names) ->
            stickyHeader(key = "header_$initial") {
                Surface(
                    color = MaterialTheme.colorScheme.secondaryContainer,
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Text(
                        text = initial.toString(),
                        style = MaterialTheme.typography.titleSmall,
                        modifier = Modifier.padding(horizontal = 16.dp, vertical = 8.dp)
                    )
                }
            }

            items(
                items = names,
                key = { name -> "${initial}_$name" }
            ) { name ->
                Text(
                    text = name,
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(horizontal = 16.dp, vertical = 12.dp)
                )
                HorizontalDivider()
            }
        }
    }
}
```

`stickyHeader` 안의 `Surface`처럼 **불투명한 배경색**을 반드시 지정해야 아래를 지나가는 항목 텍스트가 헤더 뒤로 비쳐 보이지 않습니다.

---

## 10.6 `LazyVerticalGrid`와 `LazyHorizontalGrid`

사진 갤러리, 상품 목록, 앱 서랍처럼 격자 배치가 필요할 때는 `LazyVerticalGrid`를 사용합니다. 열 개수는 `columns` 파라미터로 유연하게 결정할 수 있습니다.

| `GridCells` 옵션 | 동작 방식 | 적합한 용도 |
|---|---|---|
| `GridCells.Fixed(count)` | 화면 너비와 무관하게 고정된 열 개수(예: 2열, 3열) | 스마트폰 전용 카드 목록 |
| `GridCells.Adaptive(minSize)` | 최소 너비를 보장하면서 가능한 만큼 열 개수 자동 계산 | 태블릿/폴더블/가로 모드 대응 갤러리 |
| `GridCells.FixedSize(size)` | 각 셀의 정확한 크기를 고정 | 아이콘 팔레트 등 정밀 격자 |

```kotlin
data class ProductItem(
    val id: Long,
    val name: String,
    val price: Int
)

@Composable
fun ProductGridScreen(products: List<ProductItem>) {
    LazyVerticalGrid(
        columns = GridCells.Adaptive(minSize = 150.dp),
        contentPadding = PaddingValues(16.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp),
        horizontalArrangement = Arrangement.spacedBy(12.dp),
        modifier = Modifier.fillMaxSize()
    ) {
        // 전체 열을 차지하는 배너 헤더 배치
        item(
            key = "banner",
            span = { GridItemSpan(maxLineSpan) }
        ) {
            Surface(
                color = MaterialTheme.colorScheme.primaryContainer,
                shape = MaterialTheme.shapes.medium
            ) {
                Text(
                    text = "이번 주 추천 상품",
                    style = MaterialTheme.typography.titleMedium,
                    modifier = Modifier.padding(16.dp)
                )
            }
        }

        items(
            items = products,
            key = { it.id }
        ) { product ->
            Card(modifier = Modifier.fillMaxWidth()) {
                Column(modifier = Modifier.padding(12.dp)) {
                    Text(text = product.name, style = MaterialTheme.typography.titleSmall)
                    Spacer(modifier = Modifier.height(4.dp))
                    Text(
                        text = "${product.price}원",
                        style = MaterialTheme.typography.bodyMedium
                    )
                }
            }
        }
    }
}
```

`span = { GridItemSpan(maxLineSpan) }`를 지정하면 `GridCells.Adaptive`처럼 열 개수가 동적으로 변하는 상황에서도 헤더나 섹션 제목이 항상 전체 가로 폭을 차지합니다.

---

## 10.7 아이템 애니메이션과 빈 상태 처리

목록 항목이 추가·삭제·재배치될 때 자연스럽게 움직이게 하려면 `items` 블록 내부 아이템의 루트 `Modifier`에 `animateItem()`을 붙입니다. 이때 **`key`가 반드시 지정되어 있어야** Compose가 이동 전후의 항목을 매칭할 수 있습니다.

```kotlin
LazyColumn(
    verticalArrangement = Arrangement.spacedBy(8.dp),
    contentPadding = PaddingValues(16.dp)
) {
    if (memos.isEmpty()) {
        item(key = "empty") {
            Box(
                modifier = Modifier
                    .fillParentMaxHeight(0.7f)
                    .fillMaxWidth(),
                contentAlignment = Alignment.Center
            ) {
                Text("등록된 메모가 없습니다.")
            }
        }
    } else {
        items(items = memos, key = { it.id }) { memo ->
            MemoCard(
                memo = memo,
                onClick = { onMemoClick(memo) },
                modifier = Modifier.animateItem()
            )
        }
    }
}
```

빈 화면(Empty state)에서는 `Modifier.fillParentMaxHeight(...)`를 사용하면 `LazyColumn` 뷰포트 높이에 비례해 안내 문구를 화면 중앙에 깔끔하게 배치할 수 있습니다.

---

## 10.8 중첩 스크롤과 자주 하는 실수

### 같은 방향의 스크롤 컨테이너 중첩 금지

`LazyColumn` 안에 또 다른 `LazyColumn`을 넣거나, `Column(Modifier.verticalScroll(...))` 안에 `LazyColumn`을 넣으면 **무한 높이 제약(infinite height constraints)** 때문에 런타임 예외(`IllegalStateException: Vertically scrollable component was measured with an infinity maximum height constraints`)가 발생합니다.

해결 방법은 간단합니다.
- **세로 목록 안에 여러 섹션이 있다면** 중첩하지 말고 **하나의 `LazyColumn`** 안에 `item`, `items`, `stickyHeader`를 순서대로 배치하세요.
- **세로 목록 안에 가로 목록**(`LazyColumn` 내부의 `LazyRow`)은 방향이 서로 다르므로 완전히 안전합니다.

### 성능 체크리스트

- 모든 `items`에 유일하고 안정적인 `key`를 지정했는가?
- 서로 다른 종류의 항목이 섞인 경우 `contentType`을 지정했는가?
- `LazyColumn` 내부에서 `list.sorted()`나 `list.filter()`처럼 비용이 큰 연산을 매 리컴포지션마다 실행하고 있지 않은가? (`remember(list, query)` 또는 `ViewModel`에서 미리 계산하세요.)
- 외부 `Modifier.padding()` 대신 `contentPadding`을 사용하고 있는가?

---

## 요약

- `LazyColumn`, `LazyRow`, `LazyVerticalGrid`는 화면에 보이는 항목만 Compose하고 배치하므로 대규모 목록에 필수적입니다.
- `contentPadding`과 `Arrangement.spacedBy(...)`를 사용하면 스크롤 경험과 항목 간격을 깔끔하게 관리할 수 있습니다.
- `key`는 상태 보존·부분 리컴포지션·애니메이션에 필수이며, `contentType`은 이종 항목 목록의 재사용 효율을 높입니다.
- `rememberLazyListState()`와 `derivedStateOf`를 조합하면 성능 저하 없이 "맨 위로" 버튼을 구현할 수 있습니다.
- `stickyHeader`는 그룹 헤더를 상단에 고정하며, 불투명한 배경을 지정해야 합니다.
- `LazyVerticalGrid`는 `GridCells.Fixed`, `GridCells.Adaptive`와 `GridItemSpan(maxLineSpan)`으로 반응형 격자를 손쉽게 만듭니다.
- 같은 방향의 스크롤 컨테이너를 중첩하지 말고, 하나의 `LazyColumn`에 여러 섹션을 평평하게 구성하세요.

## 연습문제

1. **카테고리 + 목록 조합**: 상단에는 `LazyRow`로 카테고리 필터 칩을 배치하고, 아래에는 선택된 카테고리의 항목만 보여 주는 `LazyColumn`을 구현하세요.
2. **정렬과 `animateItem()`**: `key`와 `Modifier.animateItem()`을 적용한 목록에 "이름순 정렬" / "최신순 정렬" 토글 버튼을 추가해 항목이 부드럽게 재배치되는지 확인하세요.
3. **맨 위로 버튼**: 100개의 더미 데이터를 표시하는 `LazyColumn`에서 5번째 항목 이상으로 스크롤했을 때만 우측 하단에 "맨 위로" 버튼이 나타나도록 `derivedStateOf`와 `animateScrollToItem(0)`으로 구현하세요.
4. **반응형 사진/상품 그리드**: `LazyVerticalGrid(columns = GridCells.Adaptive(140.dp))`를 사용해 화면 너비에 따라 열 개수가 자동으로 조절되는 목록과 전체 너비 헤더(`GridItemSpan(maxLineSpan)`)를 만들어 보세요.
5. **날짜별 `stickyHeader` 목록**: 일기 또는 지출 내역을 날짜별로 그룹화(`groupBy`)한 뒤 `stickyHeader`로 날짜가 상단에 고정되는 화면을 구현하세요.

---

📖 [◀ 이전: 9장. 부수 효과(LaunchedEffect, DisposableEffect)](ch09-부수효과.md) | [목차](00-목차.md) | [다음: 11장. Navigation Compose와 화면 전환 ▶](ch11-NavigationCompose.md)
