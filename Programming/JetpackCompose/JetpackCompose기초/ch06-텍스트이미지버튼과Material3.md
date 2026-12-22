# 6장. 텍스트, 이미지, 버튼과 Material 3 기초

📖 [◀ 이전: 5장. 기본 레이아웃(Column, Row, Box)](ch05-기본레이아웃.md) | [목차](00-목차.md) | [다음: 7장. 상태(State), remember와 리컴포지션 ▶](ch07-상태와remember.md)

---

5장에서 `Column`, `Row`, `Box`로 화면의 뼈대를 잡는 방법을 익혔습니다. 이제 그 뼈대 안에 실제로 사용자가 읽고, 보고, 누르는 핵심 UI 컴포넌트들을 채워 넣을 차례입니다.

이 장에서는 Jetpack Compose와 **Material 3(`androidx.compose.material3`)**에서 제공하는 가장 기본적이고 자주 쓰이는 컴포넌트인 **텍스트(`Text`)**, **이미지·아이콘(`Image`, `Icon`)**, **버튼 계열(`Button`, `OutlinedButton`, `TextButton`, `FloatingActionButton`)**, 그리고 화면의 기본 골격을 잡아 주는 **`Surface`**, **`Card`**, **`Scaffold`**, **`TopAppBar`**의 사용법을 실습 중심으로 살펴봅니다.

---

## 1. Material 3의 철학과 기본 컴포넌트

Material 3(M3)는 Google의 최신 디자인 시스템으로, Compose에서는 `androidx.compose.material3` 패키지를 통해 제공됩니다. M3의 핵심은 모든 컴포넌트가 현재 적용된 `MaterialTheme`의 **색상(`colorScheme`)**, **타이포그래피(`typography`)**, **모양(`shapes`)** 토큰을 자동으로 따른다는 점입니다.

따라서 개별 컴포넌트에 `Color(0xFF123456)` 같은 고정 색상이나 `fontSize = 22.sp`를 일일이 적기보다는, `MaterialTheme.colorScheme.primary`나 `MaterialTheme.typography.titleLarge` 같은 의미 기반 토큰을 사용하는 습관을 들이면 나중에 다크 모드나 테마 변경(14장)을 훨씬 수월하게 적용할 수 있습니다.

---

## 2. `Text`: 문자열 표시와 스타일링

`Text`는 화면에 문자열을 출력하는 가장 기본적인 Composable입니다.

### 2.1 기본 스타일과 오버플로우 처리

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.text.font.FontStyle
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextDecoration
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

@Composable
fun TextShowcase() {
    Column(
        modifier = Modifier.padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Text(
            text = "Material 3 제목 스타일",
            style = MaterialTheme.typography.headlineSmall
        )
        Text(
            text = "굵게 강조된 부제목",
            fontSize = 18.sp,
            fontWeight = FontWeight.Bold,
            color = MaterialTheme.colorScheme.primary
        )
        Text(
            text = "기울임꼴과 밑줄이 적용된 텍스트",
            fontStyle = FontStyle.Italic,
            textDecoration = TextDecoration.Underline
        )
        Text(
            text = "이 문장은 매우 길어서 두 줄을 넘어가면 말줄임표로 깔끔하게 잘립니다. Jetpack Compose는 overflow 옵션으로 이를 손쉽게 제어합니다.",
            maxLines = 2,
            overflow = TextOverflow.Ellipsis
        )
    }
}
```

### 2.2 `AnnotatedString`으로 한 문장 안에 여러 스타일 섞기

한 줄의 문장에서 특정 단어만 굵게 만들거나 색을 바꾸고 싶다면 `buildAnnotatedString`과 `SpanStyle`을 사용합니다.

```kotlin
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.SpanStyle
import androidx.compose.ui.text.buildAnnotatedString
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.withStyle

@Composable
fun WelcomeText(userName: String) {
    val styledText = buildAnnotatedString {
        append("환영합니다, ")
        withStyle(
            style = SpanStyle(
                color = Color(0xFF2563EB),
                fontWeight = FontWeight.Bold
            )
        ) {
            append(userName)
        }
        append("님!")
    }

    Text(text = styledText)
}
```

### 2.3 문자열 리소스 불러오기

실제 앱에서는 다국어 지원을 위해 문자열을 코드에 하드코딩하지 않고 `res/values/strings.xml`에 정의한 뒤 `stringResource()`로 읽어옵니다.

```kotlin
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.res.stringResource

@Composable
fun GreetingFromResource(userName: String) {
    // strings.xml에 <string name="welcome_msg">안녕하세요, %1$s님</string>이 있다고 가정
    // Text(text = stringResource(id = R.string.welcome_msg, userName))
    Text(text = "안녕하세요, ${userName}님")
}
```

---

## 3. `Image`와 `Icon`: 시각 요소 다루기

### 3.1 `Image`와 `ContentScale`

앱 내부의 `drawable` 리소스를 표시할 때는 `painterResource()`와 `Image`를 함께 사용합니다.

```kotlin
import androidx.compose.foundation.Image
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.res.painterResource
import androidx.compose.ui.unit.dp

@Composable
fun ThumbnailImage(resId: Int, description: String) {
    Image(
        painter = painterResource(id = resId),
        contentDescription = description,
        contentScale = ContentScale.Crop,
        modifier = Modifier
            .size(96.dp)
            .clip(RoundedCornerShape(12.dp))
    )
}
```

`contentDescription`은 스크린 리더(TalkBack) 같은 접근성 도구가 이미지를 읽어 줄 때 사용하는 설명입니다. 순수하게 장식 목적이라 읽을 필요가 없는 이미지라면 `null`을 전달합니다.

자주 사용하는 `ContentScale` 옵션은 다음과 같습니다.

| `ContentScale` | 동작 |
| --- | --- |
| `ContentScale.Fit` | 이미지 비율을 유지하며 영역 안에 전체가 보이도록 맞춥니다(기본값). |
| `ContentScale.Crop` | 이미지 비율을 유지하며 영역을 빈틈없이 채웁니다. 넘치는 부분은 잘립니다. |
| `ContentScale.FillBounds` | 비율을 무시하고 영역의 가로·세로에 억지로 맞춥니다. |
| `ContentScale.Inside` | 이미지가 영역보다 클 때만 축소하고, 작으면 원본 크기를 유지합니다. |

### 3.2 `Icon`과 Material 아이콘

단색 벡터 아이콘(뒤로 가기, 검색, 좋아요 등)은 `Image` 대신 **`Icon`**을 사용하는 것이 좋습니다. `Icon`은 `MaterialTheme`의 기본 콘텐츠 색상(`LocalContentColor`)을 자동으로 따라가므로 다크 모드에서도 자연스럽게 어울립니다.

```kotlin
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Favorite
import androidx.compose.material.icons.outlined.Home
import androidx.compose.material3.Icon
import androidx.compose.material3.MaterialTheme
import androidx.compose.runtime.Composable

@Composable
fun StatusIcons() {
    Icon(
        imageVector = Icons.Filled.Favorite,
        contentDescription = "좋아요",
        tint = MaterialTheme.colorScheme.error
    )
    Icon(
        imageVector = Icons.Outlined.Home,
        contentDescription = "홈"
    )
}
```

> **참고**: 기본 `Icons.Filled` 외에 확장 아이콘 세트를 사용하려면 `build.gradle.kts`에 `androidx.compose.material:material-icons-extended` 의존성을 추가해야 합니다.

---

## 4. 버튼 계열 컴포넌트

Material 3는 화면에서 동작의 **중요도(강조 수준)**에 따라 여러 종류의 버튼을 제공합니다.

| 컴포넌트 | 시각적 강조 | 권장 용도 |
| --- | --- | --- |
| `Button` | 가장 높음 (채워진 배경) | 화면의 핵심 행동(저장, 결제, 로그인) |
| `FilledTonalButton` | 중간 (연한 톤 배경) | 보조 행동 중 비교적 중요한 작업 |
| `OutlinedButton` | 보통 (테두리만 있음) | 취소, 이전 단계 등 대안 행동 |
| `TextButton` | 낮음 (배경·테두리 없음) | 다이얼로그 버튼, 링크형 액션 |
| `IconButton` | 아이콘 중심 | 상단 앱 바 액션, 좋아요 토글 |
| `FloatingActionButton` | 떠 있는 주요 버튼 | 화면 대표 생성 액션(새 메모, 글쓰기) |

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.width
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Add
import androidx.compose.material3.Button
import androidx.compose.material3.ButtonDefaults
import androidx.compose.material3.FilledTonalButton
import androidx.compose.material3.Icon
import androidx.compose.material3.OutlinedButton
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

@Composable
fun ButtonShowcase(
    onSave: () -> Unit,
    onDraft: () -> Unit,
    onCancel: () -> Unit,
    onSkip: () -> Unit
) {
    Column(
        modifier = Modifier.padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Button(onClick = onSave) {
            Icon(
                imageVector = Icons.Default.Add,
                contentDescription = null,
                modifier = Modifier.size(ButtonDefaults.IconSize)
            )
            Spacer(modifier = Modifier.width(ButtonDefaults.IconSpacing))
            Text("새 항목 저장")
        }

        FilledTonalButton(onClick = onDraft) {
            Text("임시 저장")
        }

        OutlinedButton(onClick = onCancel) {
            Text("취소")
        }

        TextButton(onClick = onSkip) {
            Text("나중에 하기")
        }

        Button(onClick = onSave, enabled = false) {
            Text("비활성화된 버튼")
        }
    }
}
```

버튼의 내부 콘텐츠는 `RowScope` 람다로 정의되므로, 위 예제처럼 `Icon`과 `Text`를 자연스럽게 나란히 배치할 수 있습니다. `ButtonDefaults.IconSize`와 `ButtonDefaults.IconSpacing`을 사용하면 Material 3 가이드라인에 맞는 정확한 크기와 간격이 적용됩니다.

---

## 5. `Surface`, `Card`, `HorizontalDivider`

### 5.1 `Surface`

`Surface`는 Material 디자인에서 배경색, 모양(`shape`), 테두리(`border`), 그림자(`shadowElevation`), 그리고 내부 텍스트/아이콘의 기본 색상(`contentColor`)을 한 번에 묶어 관리하는 컨테이너입니다.

```kotlin
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

@Composable
fun InfoBanner(message: String) {
    Surface(
        color = MaterialTheme.colorScheme.secondaryContainer,
        contentColor = MaterialTheme.colorScheme.onSecondaryContainer,
        shape = RoundedCornerShape(12.dp),
        tonalElevation = 2.dp
    ) {
        Text(
            text = message,
            modifier = Modifier.padding(horizontal = 16.dp, vertical = 12.dp)
        )
    }
}
```

`Surface`에 `color`로 `secondaryContainer`를 주고 `contentColor`로 `onSecondaryContainer`를 지정하면, 내부의 모든 `Text`와 `Icon`이 별도 색 지정 없이도 대비가 뚜렷한 색상을 자동으로 상속받습니다.

### 5.2 `Card`와 `HorizontalDivider`

`Card`는 `Surface`를 기반으로 카드형 UI에 알맞은 기본 모양과 색상을 미리 설정해 둔 컴포넌트입니다. `ElevatedCard`, `OutlinedCard` 변형도 함께 제공됩니다.

```kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Card
import androidx.compose.material3.HorizontalDivider
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

@Composable
fun NoticeCard(title: String, body: String, date: String) {
    Card(
        modifier = Modifier
            .fillMaxWidth()
            .padding(16.dp)
    ) {
        Column(modifier = Modifier.padding(16.dp)) {
            Text(text = title, style = MaterialTheme.typography.titleMedium)
            Spacer(modifier = Modifier.height(8.dp))
            Text(text = body, style = MaterialTheme.typography.bodyMedium)
            HorizontalDivider(modifier = Modifier.padding(vertical = 12.dp))
            Text(
                text = date,
                style = MaterialTheme.typography.labelSmall,
                color = MaterialTheme.colorScheme.onSurfaceVariant
            )
        }
    }
}
```

---

## 6. `Scaffold`로 화면 골격 만들기

실제 Android 화면은 상단 앱 바(`TopAppBar`), 하단 내비게이션 바(`NavigationBar`), 떠 있는 액션 버튼(`FloatingActionButton`), 스낵바(`SnackbarHost`), 그리고 중앙 본문 영역이 조화롭게 배치되어야 합니다. **`Scaffold`**는 이러한 Material 3 화면 슬롯(Slot)을 손쉽게 배치해 주는 표준 레이아웃입니다.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Add
import androidx.compose.material.icons.filled.Search
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.FloatingActionButton
import androidx.compose.material3.Icon
import androidx.compose.material3.IconButton
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.material3.TopAppBar
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun MemoHomeScreen(
    onSearchClick: () -> Unit,
    onAddClick: () -> Unit
) {
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("내 메모") },
                actions = {
                    IconButton(onClick = onSearchClick) {
                        Icon(
                            imageVector = Icons.Default.Search,
                            contentDescription = "검색"
                        )
                    }
                }
            )
        },
        floatingActionButton = {
            FloatingActionButton(onClick = onAddClick) {
                Icon(
                    imageVector = Icons.Default.Add,
                    contentDescription = "메모 추가"
                )
            }
        }
    ) { innerPadding ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(innerPadding)
                .padding(16.dp),
            verticalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            Text(text = "여기에 본문 콘텐츠가 표시됩니다.")
        }
    }
}
```

### `innerPadding`을 반드시 적용해야 하는 이유

`Scaffold`의 본문 람다가 전달하는 **`innerPadding: PaddingValues`**에는 상단 앱 바, 하단 바, 시스템 바 인셋만큼의 여백이 담겨 있습니다. 본문 루트 컨테이너에 `.padding(innerPadding)`을 적용하지 않으면 본문 상단이 `TopAppBar` 뒤에 가려지는 버그가 발생합니다.

> **참고**: `TopAppBar`는 Material 3 버전에서 `@OptIn(ExperimentalMaterial3Api::class)` 애노테이션을 요구할 수 있습니다. 이는 API 시그니처가 일부 조정될 여지가 있다는 표시이며, 실제 프로덕션에서도 널리 안정적으로 사용됩니다.

---

## 요약

- Material 3 컴포넌트는 `MaterialTheme`의 `colorScheme`, `typography`, `shapes` 토큰을 사용해 일관된 디자인과 다크 모드 대응을 쉽게 구현합니다.
- **`Text`**는 `maxLines`·`overflow`로 긴 문장을 제어하고, **`buildAnnotatedString`**으로 한 문장 안에 여러 스타일을 섞을 수 있습니다.
- **`Image`**는 `ContentScale`과 접근성용 `contentDescription`을 함께 지정하며, 단색 벡터 아이콘은 **`Icon`**을 사용합니다.
- 버튼은 강조 수준에 따라 `Button`, `FilledTonalButton`, `OutlinedButton`, `TextButton`, `IconButton`, `FloatingActionButton` 중에서 선택합니다.
- **`Surface`**와 **`Card`**는 배경색·모양·그림자·콘텐츠 색상을 일관되게 묶어 줍니다.
- **`Scaffold`**는 상단 바·하단 바·FAB 등의 표준 화면 슬롯을 제공하며, 본문에는 반드시 **`innerPadding`**을 적용해야 합니다.

---

## 연습문제

1. `buildAnnotatedString`을 사용해 "총 **3개**의 알림이 도착했습니다."에서 숫자 `3`만 굵은 파란색(`Color(0xFF2563EB)`)으로 강조하는 Composable을 작성해 보세요.
2. `Image`의 `ContentScale.Fit`과 `ContentScale.Crop`의 차이점을 설명하고, 정사각형 프로필 썸네일에 어느 쪽이 더 적합한지 이유와 함께 적어 보세요.
3. 하나의 `Row` 안에 `OutlinedButton`("취소")과 `Button`("확인")을 1:1 너비(`weight(1f)`)로 배치하고, 두 버튼 사이에 `12.dp` 간격을 둔 확인 바를 구현해 보세요.
4. `Card`와 `HorizontalDivider`를 사용해 제목, 부제목, 구분선, 작성 날짜를 표시하는 간단한 공지사항 카드를 작성해 보세요.
5. `Scaffold`와 `TopAppBar`, `FloatingActionButton`을 조합해 "장바구니" 화면의 기본 골격을 만들고, `innerPadding`을 누락했을 때 어떤 시각적 문제가 발생하는지 설명해 보세요.

---

📖 [◀ 이전: 5장. 기본 레이아웃(Column, Row, Box)](ch05-기본레이아웃.md) | [목차](00-목차.md) | [다음: 7장. 상태(State), remember와 리컴포지션 ▶](ch07-상태와remember.md)
